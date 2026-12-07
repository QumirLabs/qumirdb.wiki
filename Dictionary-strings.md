# Dictionary strings (in development)

Work in progress: qumirdb PR #862, not merged yet. It is step 1 of the DictString plan:
the representation plus a scan that decodes right away, behind `[scan] dictionary_strings`
(off by default). The later steps decode late (step 2), evaluate predicates on the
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
| Decode | source with dictionary columns | a `dict-decode` exec stage: a one-to-one connection, then a project task per lane with `qdb_dict_view` per DictString column; other columns pass through |
| Types | exec plan, instrumentation | DictString at the source stage (`TLoweredExecStage::DictionaryColumns`), dense after `dict-decode` |
| Filter column narrowing (`BuildFilterColumnPlan`) | step 1 | never sees DictString: the decode comes before runtime filters and filters |
| | step 2 (late decode) | must keep the DictString type of the narrowed columns |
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
