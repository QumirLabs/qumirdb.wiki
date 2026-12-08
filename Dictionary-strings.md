# Dictionary strings (in development)

Work in progress: qumirdb PR #862 (step 1) and PR #884 (step 2, stacked on #862), neither merged yet.
Step 1 is the representation plus a scan that decodes right away, behind `[scan] dictionary_strings`
(off by default). Step 2 decodes late: filters, projections, limits and aggregates read the codes
(see [Late decoding](#late-decoding-step-2-pr-884-not-merged-yet)). The later steps evaluate predicates on the
dictionary entries (#790, step 3), and add a group-by memo, decoding inside copies, and
dictionary pruning (steps 4 to 6). The scan reader this builds on is #857 (#811 step 1).

Terms used below:
- **DictString**: the lowered-plan type `(Code i32, Dict <ptr StringDictionary>)`. The SQL type stays VARCHAR, and `SqlValueType` maps DictString back to it.
- **dictionary**: `TStringDictionary {Size, Offsets (i64), Data, Hashes, Unique}`, which `TColumn::Dictionary` points to. Size is at least 1, so code 0 of a NULL row is in bounds.
- **chunk**: a Parquet column chunk, which is one column of one row group.
- **batch**: one row set of the scan.

## Scan

| Case | Variants | Rule |
|---|---|---|
| Column choice | `[scan] dictionary_strings = false`, plan export | no column is read as codes |
| | string column read by the column scan | as codes when every chunk the source reads has a dictionary page, encoding stats with only `RLE_DICTIONARY`/`PLAIN_DICTIONARY` data pages, and `2 * dictionary < chunk` (the #233 threshold) |
| | other columns (Arrow-read, no stats, PLAIN pages in a chunk) | dense |
| Where it is chosen | | `LowerSource`, once per source over the union of the split row groups; `TParquetScanNode::DictionaryColumns` carries the choice |
| Codes of a chunk | all dictionary pages | `ReadBatchWithDictionary`; the dictionary is copied once per chunk |
| | PLAIN pages (the footer rule excludes them; a caller of `MakeSource` may still ask, as the tests do) | a batch dictionary of the values, codes 0..n-1, `Unique = false` |
| NULL | | code 0 |
| A batch across row groups | Arrow-read columns beside the code column (batches of 2^18 rows; SF100 lineitem row groups have about 1M rows) | one joined dictionary, codes shifted by the part, `Unique = false` |
| | only column-scan columns | one batch per row group, the chunk dictionary itself |
| `Unique` | copied chunk dictionary | entries sorted by hash; equal hashes compared by bytes |
| `Hashes` | `TDictionaryColumn::NeedHashes` | a `qdb_string_hash_bytes` per entry, for every kind of dictionary; null otherwise. Always false in step 1 |

## After the scan

| Case | Variants | Rule |
|---|---|---|
| Decode | source with dictionary columns (step 1) | a `dict-decode` exec stage: a one-to-one connection, then a project task per lane with `qdb_dict_view` per DictString column; other columns pass through. Step 2 moves it to the first stage that reads strings |
| Types | exec plan, instrumentation | DictString at the source stage (`TLoweredExecStage::DictionaryColumns`), dense after `dict-decode` |
| Filter column narrowing (`BuildFilterColumnPlan`) | step 1 | never sees DictString: the decode comes before runtime filters and filters |
| | step 2 (late decode) | keeps the DictString type of the narrowed columns |
| Network | qdbd wire format | rejects `TValueLayout::Dictionary` ("dictionary column on the wire"): codes index a dictionary of their process |
| | partitioner | a node whose outbound rowset edge carries codes takes its consumer's color, so cuts carry dense rows |
| Dense columns built by kernels | | leave `TColumn::Dictionary` unwritten; only DictString columns read it |

## Tests

| What | Where |
|---|---|
| Codes, NULLs, all-NULL row group, row-group boundaries, hashes on and off, Unique, ABI size | `test_io` |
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

## Late decoding (step 2: PR #884, not merged yet)

Step 2 keeps codes until the first stage that reads strings. A scan reads codes only when the stage after it takes them.

Terms used below:
- **code use** (`TCodeUse` in `plan_lowerer.cpp`): how the consumer of a stage's rows takes DictString columns.
  - `Accept`: the consumer reads codes.
  - `Hashed`: the columns it hashes (aggregate keys).
  - `Dense`: the columns decoded before any row is dropped.
- **decode stage**: a `dict-decode` exec stage. It has one project task per lane, reading a one-to-one connection.

| SQL construct | Variants | Rule |
|---|---|---|
| Scan | consumer accepts codes | the column-choice rule of step 1, minus the `Dense` columns |
| | consumer does not accept codes | dense: codes decoded at once cost more than a dense read (step 1: +8–16%) |
| | `Hashed` column | `TDictionaryColumn::NeedHashes`, so the dictionary carries `Hashes` |
| Filter (`WHERE`, `HAVING` on the input) | | reads codes; its input use is `Accept` with no `Dense`: rows are dropped from here on |
| Projection | ident projection | passes the code column through; `Hashed` and `Dense` map through the rename |
| | computed projection | reads the codes through `qdb_dict_view` |
| | consumer does not accept codes | its pass-through columns join `Dense` |
| `LIMIT` | one lane | reads codes, like a filter |
| | several lanes | the gather takes strings |
| Runtime filter (join pushdown) | probe key not in a dictionary column | rows pass as codes |
| | probe key in a dictionary column | the key is read dense; if it is still DictString, a decode stage runs before the filter chain |
| Aggregate | single lane, global cascade, grouped cascade, join-partition aggregate | reads codes; its keys are `Hashed` |
| | sum-runs cascade, repartition without a partial aggregate | strings |
| | partial pass-through (rows the partial hands on unreduced) | its project decodes (`decodeCodes`) |
| Aggregate key of type DictString | lookup | the code |
| | hash | `qdb_dict_hash`: `Hashes[code]` if present, otherwise the hash of the entry. Equals `qdb_string_hash` of the string, so codes of different dictionaries and dense strings meet in one table and one partition |
| | equality | code vs code: `qdb_dict_eq`; code vs stored string: the view against `OwnedString` |
| | stored | `OwnedString` copied from the view. A NULL row (code 0, an arbitrary entry) copies nothing |
| | output | VARCHAR (`SqlValueType`) |
| | kernel cache | the physical key name uses `dstr`, so cached string-key kernels are not reused |
| `MIN`, `MAX`, other string reducers | code argument | read through `qdb_dict_view` |
| Expressions (`ExpandDictString`, before `ExpandNullable`) | code column | `qdb_dict_view(col)`; casts, UDFs, `LIKE` and comparisons with dense values read the view per row |
| | `a = b`, `a <> b`, both code columns | `qdb_dict_eq` (negated for `<>`). Same dictionary and same code: equal. Same dictionary, different codes, `Unique`: not equal. Otherwise the views are compared |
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

A/B in progress (TPC-H SF100 decimal and TPC-DS SF100, off vs on); the table follows when it ends.

