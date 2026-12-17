# Dictionary strings

Steps 1 and 2 are merged: #862 (the representation plus a scan that decodes right away) and #884
(late decoding: filters, projections, limits and aggregates read the codes, see
[Late decoding](#late-decoding-step-2-pr-884)). Aggregate keys hash as their strings since #929.
`[scan] dictionary_strings` is on by default since #1060; the default regtests write dictionary-encoded
fixtures, and the nightly `test_reg_plain_fixtures` covers plain string columns. Steps 3 and 4 are
merged in #1088 (`69a9459b`): string predicates on the dictionary entries (#790) and one code space
per query graph, see [Dictionary tables and one code space](#dictionary-tables-and-one-code-space-steps-3-and-4-pr-1088).
Decoding inside copies and dictionary pruning (steps 5 and 6) follow. The scan reader this builds on
is #857 (#811 step 1).

Terms used below:
- **DictString**: the lowered-plan type `(Code i32, Dict <ptr StringDictionary>)`. The SQL type stays VARCHAR, and `SqlValueType` maps DictString back to it.
- **dictionary**: `TStringDictionary {Size, Offsets (i64), Data, Hashes, Codes}`, which `TColumn::Dictionary` points to. Size is at least 1, so code 0 of a NULL row is in bounds. `Hashes` and `Codes` are null unless the column is interned.
- **interned column**: a DictString column that an aggregate groups by (`TDictionaryColumn::Interned`). Its scan hashes the entries and takes their codes from the graph's `TStringCodes`.
- **chunk**: a Parquet column chunk, which is one column of one row group.
- **batch**: one row set of the scan.

## Scan

| Case | Variants | Rule |
|---|---|---|
| Column choice | `[scan] dictionary_strings = false`, plan export | no column is read as codes |
| | string column read by the column scan | as codes when every chunk the source reads has a dictionary page, encoding stats with only `RLE_DICTIONARY`/`PLAIN_DICTIONARY` data pages, and `2 * dictionary < chunk` (the #233 threshold) |
| | other columns (Arrow-read, no stats, PLAIN pages in a chunk) | dense |
| Where it is chosen | | `LowerSource`, once per source over the union of the split row groups; `TParquetScanNode::DictionaryColumns` carries the choice |
| Codes of a chunk | all dictionary pages | the chunk dictionary is copied once per chunk and shared by the batches that index it (`CopyChunkDictionary`) |
| | PLAIN pages (the footer rule excludes them; a caller of `MakeSource` may still ask, as the tests do) | a batch dictionary of the values |
| NULL | | code 0 |
| A batch across row groups | Arrow-read columns beside the code column (batches of 2^18 rows; SF100 lineitem row groups have about 1M rows) | one dictionary that joins theirs, codes shifted by the part |
| | only column-scan columns | one batch per row group, the chunk dictionary itself |
| `Hashes`, `Codes` | interned column | a `qdb_string_hash_bytes` and a code per entry, for every kind of dictionary; null otherwise (see step 4 below) |

## After the scan

| Case | Variants | Rule |
|---|---|---|
| Decode | source with dictionary columns (step 1) | a `dict-decode` exec stage: a one-to-one connection, then a project task per lane with `qdb_dict_view` per DictString column; other columns pass through. Step 2 moves it to the first stage that reads strings |
| Types | exec plan, instrumentation | DictString at the source stage (`TLoweredExecStage::DictionaryColumns`), dense after `dict-decode` |
| Filter column narrowing (`BuildFilterColumnPlan`) | step 1 | never sees DictString: the decode comes before runtime filters and filters |
| | step 2 (late decode) | keeps the DictString type of the narrowed columns |
| Network | qdbd wire format | rejects `TValueLayout::Dictionary` ("dictionary column on the wire"): codes do not leave their graph, connections between graphs carry strings |
| | partitioner | a node whose outbound rowset edge carries codes takes its consumer's color, so cuts carry dense rows |
| Dense columns built by kernels | | leave `TColumn::Dictionary` unwritten; only DictString columns read it |

## Tests

| What | Where |
|---|---|
| Codes, NULLs, all-NULL row group, row-group boundaries, hashes, ABI size | `test_io` |
| Decode stage in the exec plan | `ExecPlanBuilder.DictionaryScanFeedsItsDecodeStage` |
| Cuts and the wire | `DistributedScheduler.CutsOnlyDenseRowsOfDictionaryScans`, `TPartitionerTest.DictionaryCodesStayWithTheirDecoder`, `DistributedSerialization.RejectsDictionaryColumns` |
| The SQL suite | `test_reg_dictionary_strings` (`QDB_TEST_REG_VARIANTS`): `--dictionary-fixtures --scan:dictionary_strings=true`, master goldens |

## Step 1 sanity measurements

Mac (M5 Pro, 18 workers), TPC-H SF100 decimal data, median of 3 runs after a warm-up, setting off vs on:

| Query | off: exec s | on: exec s | Δ exec | off: CPU s | on: CPU s | Δ CPU |
|---|---|---|---|---|---|---|
| q1 | 1.41 | 1.54 | +9% | 23.9 | 25.8 | +8% |
| q19 | 1.39 | 1.62 | +16% | 23.5 | 27.1 | +15% |
| q12 | 1.20 | 1.36 | +13% | 20.3 | 22.8 | +12% |

The answers are the same. The q19 operator stats with the setting on:
- the lineitem source falls from 15.5 to 10.3 CPU s;
- `dict-decode` adds 11.4 CPU s over 620M rows (about 18 ns per row for two columns), spent in the `qdb_dict_view` kernel and the string copy of `project_exec`.

Step 2 decodes after the filter, which keeps about 0.25% of the q19 rows, so this cost goes away there.

## Late decoding (step 2: PR #884)

Step 2 keeps codes until the first stage that reads strings. A scan reads codes only when the stage after it takes them.

Terms used below:
- **code use** (`TCodeUse` in `plan_lowerer.cpp`): how the consumer of a stage's rows takes DictString columns.
  - `Accept`: the consumer reads codes.
  - `Interned`: the columns it groups by (aggregate keys); their scans intern the entries.
  - `Dense`: the columns decoded before any row is dropped.
- **decode stage**: a `dict-decode` exec stage. It has one project task per lane, reading a one-to-one connection.

| SQL construct | Variants | Rule |
|---|---|---|
| Scan | consumer accepts codes | the column-choice rule of step 1, minus the `Dense` columns |
| | consumer does not accept codes | dense: codes decoded at once cost more than a dense read (step 1: +8–16%) |
| | `Interned` column | `TDictionaryColumn::Interned`, so the dictionary carries `Hashes` and `Codes` |
| Filter (`WHERE`, `HAVING` on the input) | | reads codes; its input use is `Accept` with no `Dense`: rows are dropped from here on |
| Projection | ident projection | passes the code column through; `Interned` and `Dense` map through the rename |
| | computed projection | reads the codes through `qdb_dict_view` |
| | consumer does not accept codes | its pass-through columns join `Dense` |
| `LIMIT` | one lane | reads codes, like a filter |
| | several lanes | the gather takes strings |
| Runtime filter (join pushdown) | probe key not in a dictionary column | rows pass as codes |
| | probe key in a dictionary column | the key is read dense; if it is still DictString, a decode stage runs before the filter chain |
| Aggregate | single lane, global cascade, grouped cascade, join-partition aggregate | reads codes; its keys are `Interned` |
| | sum-runs cascade, repartition without a partial aggregate | strings |
| | partial pass-through (rows the partial hands on unreduced) | its project decodes (`decodeCodes`) |
| Aggregate key of type DictString | lookup | the code |
| | hash | `qdb_dict_hash`: `Hashes[code]` if present, otherwise the hash of the entry. Equals `qdb_string_hash` of the string, so codes of different dictionaries and dense strings meet in one table and one partition |
| | equality | `qdb_dict_eq`: two interned codes compare as codes, otherwise the strings compare |
| | stored | `DictKey {Data, Size, Code}`: the string copied from the view and its interned code (-1 if not interned). A NULL row (code 0, an arbitrary entry) copies nothing |
| | output | VARCHAR (`SqlValueType`) |
| | kernel cache | the physical key name uses `dstr`, so cached string-key kernels are not reused |
| `MIN`, `MAX`, other string reducers | code argument | read through `qdb_dict_view` |
| Expressions (`ExpandDictString`, before `ExpandNullable`) | code column | `qdb_dict_view(col)`; casts, UDFs, `LIKE` and comparisons with dense values read the view per row |
| | `a = b`, `a <> b`, both code columns | `qdb_dict_eq` (negated for `<>`). Both interned: the codes are compared. Otherwise the same dictionary and code: equal; else the views are compared |
| Join (keys and payload), sort, top-sort, window, union, CTE spool, late materialization, sink | | strings: a decode stage before them |
| Shuffle, broadcast, gather, graph cuts | | strings; the partitioner keeps every code connection inside one fragment |
| Guard | DictString reaches a consumer that did not accept it | `scheduler lowering: dictionary codes reach a consumer that reads strings` |
| Decode stage | input with a selection | evaluates only the selected rows (`TProjectPlanData::SelectedRowsOnly`); every other project still evaluates the whole batch |
| Filter column narrowing (`BuildFilterColumnPlan`) | | keeps the DictString type of the narrowed columns |

Known gap: #882. Kernels fail to compile when a column has the bare name of a kernel local (`n`, `i`, `cols`). This happens on master too. Decode stages often run after the final projection, where names are bare, so the gap shows up more with the setting on.

### Step 2 tests

| What | Where |
|---|---|
| Lowering rules | `ExecPlanBuilder.DictionaryCodes*`, `ExecPlanBuilder.DictionaryScanOfAStringReaderReadsStrings`, `ExecPlanBuilder.DictionaryStringsOffReadStrings` |
| Code keys and arguments | `AggregateE2E.DictionaryKeysHashAsTheirStrings`, `AggregateE2E.DictionaryKeysGroupByTheirStrings` |
| Selection in the decode | `ProjectE2E.DictDecodeCopiesOnlyTheSelectedRows` |
| Cuts | `DistributedScheduler.CutsOnlyDenseRowsOfDictionaryScans` (codes through a filter and the decode, inside one fragment) |
| SQL suite | `test_reg_dictionary_strings`, master goldens |

### Step 2 measurements

Mac (M5 Pro, 18 workers), this branch's binary, `dictionary_strings` off vs on. Each query: one warm run per setting, then 3 interleaved hot runs; median exec ("Returned N rows in") and CPU.

**TPC-H SF100 decimal:** 29.39 s → 28.42 s exec (−3.3%), CPU 467.4 → 451.6 s (−3.4%). Answers are byte-identical.

| Query | off: exec s | on: exec s | Δ exec | off: CPU s | on: CPU s |
|---|---|---|---|---|---|
| q1 | 1.406 | 1.179 | -16.2% | 24.0 | 19.9 |
| q2 | 0.518 | 0.494 | -4.6% | 5.7 | 5.5 |
| q3 | 1.412 | 1.419 | +0.5% | 23.4 | 23.5 |
| q4 | 1.080 | 1.061 | -1.7% | 17.8 | 17.7 |
| q5 | 1.471 | 1.470 | -0.1% | 24.2 | 24.2 |
| q6 | 0.692 | 0.684 | -1.2% | 11.6 | 11.5 |
| q7 | 1.927 | 1.894 | -1.7% | 27.3 | 27.2 |
| q8 | 1.371 | 1.357 | -1.0% | 22.7 | 22.5 |
| q9 | 2.984 | 2.988 | +0.1% | 47.8 | 47.8 |
| q10 | 2.054 | 1.951 | -5.0% | 33.3 | 31.6 |
| q11 | 0.266 | 0.262 | -1.4% | 4.0 | 4.1 |
| q12 | 1.173 | 1.110 | -5.4% | 19.9 | 18.7 |
| q13 | 1.658 | 1.663 | +0.3% | 26.9 | 26.9 |
| q14 | 0.792 | 0.791 | -0.1% | 13.3 | 13.2 |
| q15 | 0.795 | 0.791 | -0.5% | 13.1 | 13.1 |
| q16 | 0.457 | 0.449 | -1.7% | 5.7 | 5.6 |
| q17 | 1.069 | 1.044 | -2.3% | 17.7 | 17.5 |
| q18 | 1.439 | 1.434 | -0.4% | 22.9 | 22.9 |
| q19 | 1.515 | 1.086 | -28.3% | 25.4 | 17.9 |
| q20 | 0.910 | 0.919 | +1.0% | 13.1 | 13.1 |
| q21 | 3.803 | 3.770 | -0.9% | 59.6 | 59.1 |
| q22 | 0.595 | 0.600 | +0.8% | 7.8 | 7.9 |

The target queries:
- **q19:** −28%. `l_shipmode` and `l_shipinstruct` are filtered as codes and never decoded. Step 1 had +16% here.
- **q1:** −16%. The group-by keys `l_returnflag` and `l_linestatus` are codes with scan hashes. Step 1: +9%.
- **q12:** −5%. Step 1: +13%.
- No query is slower beyond noise; the largest is +1.0%.

**TPC-DS SF100, all 103 queries:** 180.01 s → 179.64 s exec (−0.2%), CPU 2608.8 → 2608.4 s.
- Faster: q81 −10.8%, q30 −5.9%, q84 −4.0%, q01 −3.8%.
- Slower: q41 +9.1% (0.055 → 0.060 s, a 5 ms query over `item` whose many string predicates now read views of codes, plus a decode stage), q83 +3.6%, q12 +2.5%, q33 +2.4%.
- 48 queries differ in text. 47 of those are equal within a relative 1e-9, i.e. the summation order of DOUBLE aggregates. q65 differs only in a tie under `ORDER BY s_store_name, i_item_desc LIMIT 100`: the 100th row is one of two items with the same store and description.

## Dictionary tables and one code space (steps 3 and 4: PR #1088)

Step 3 evaluates a string predicate once per dictionary entry. Step 4 gives the interned columns of a graph one code space.

Terms used below:
- **entry predicate**: a boolean expression over the entries of one DictString column and constants (`EntryPredicateColumn` in `annotate_type.cpp`). Its operations are total and NULL-strict.
- **dictionary table**: one byte per entry of the batch dictionary, the entry predicate's value (`TDictTable`). A row reads its byte by code (`qdb_dict_test`, `qdb_dict_byte`).
- **code space**: the `TStringCodes` of a graph, in `TNodeTaskContext`. It gives each distinct string one code.

| Case | Variants | Rule |
|---|---|---|
| Entry predicate | `=`, `<>`, `<`, `<=`, `>`, `>=`, `BETWEEN` against constants | a table |
| | `LIKE`, `NOT LIKE` with a constant pattern; `IN` with constants and no NULL | a table |
| | upper, lower, `\|\|` inside such a term | evaluated per entry |
| | `AND`, `OR`, `NOT` | a table when every operand reads the entry |
| Not a table | `IS NULL`, `IN` with NULL, casts of the column, two columns, aggregate arguments | per row, through `qdb_dict_view` |
| Where | filter and project expressions, also `LIKE` in a select list and `CASE` conditions | the largest entry predicate of an expression (`HoistEntryPredicate`) |
| NULL | | `ExpandNullable` checks the column's validity around the table read |
| When filled | pipeline step | once per input batch, before the window loop (`Prepare` in `pipeline.oz`) |
| Cost | | at most one evaluation per entry of the batch dictionary, which the scan bounds by a chunk |
| Code space | interned columns of all scans of a graph | equal strings get equal codes, whichever chunk or batch dictionary they come from (`TStringCodes::Intern`) |
| | codes | live only inside a graph; connections between graphs carry strings |
| | columns without interning | no codes; a comparison reads the strings |
| Group key | interned | the key stores its code; equality compares codes, the hash is still `qdb_string_hash` |
| Scan | interning | once per chunk dictionary; new strings are copied outside the lock |

### Steps 3 and 4 tests

| What | Where |
|---|---|
| Tables over several batch dictionaries, NULL, `LIKE` as a value, windows | regtest `operators/dict_predicates`, `dict_predicate_values`, `dict_predicate_windows` |
| Interning of chunk dictionaries, concurrent scans | `IOTest.CopiedDictionaryInternsItsEntries`, `IOTest.ScansInternTheirChunksConcurrently` |
| Interned and plain dictionaries under one group key | `test_aggregate` |
