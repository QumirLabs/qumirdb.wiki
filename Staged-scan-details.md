# Staged scan: when it applies and measurements

Work in progress: the staged scan is in PR #468 (stack #464, #466, #468), not merged yet. The architecture is in `docs/arch/staged_scan.md` of that PR.

Terms used below:
- **wide column**: more than 16 bytes per row uncompressed in the Parquet metadata (`total_uncompressed_size / rows` over the row groups); **narrow** otherwise.
- **lanes**: scan tasks of the source after row-group pruning; **workers**: `[scheduler] workers`, 1 in single-threaded mode.
- **stage 0**: the columns read densely with Arrow; every narrow column the scan needs is read there.

| Query shape | Separate filter task | Staged scan | Rule |
|---|---|---|---|
| Filter over Parquet whose columns are all narrow (TPC-H Q6, Q12) | yes | no | nothing wide is left after stage 0 |
| Wide filter column after narrow conjuncts, many lanes (ClickBench q21, q22) | no | `[narrow conjuncts][wide 1][wide 2]` | a wide column after stage 0 and lanes >= workers |
| Narrow filter, wide payload, many lanes | no | stage 0 + payload | as above |
| The first conjunct is on the only wide column (TPC-H Q13 `o_comment`) | yes | no | the wide column is stage 0 itself |
| Small or pruned scan, lanes < workers (TPC-DS dimensions, TPC-H `customer`, ClickBench q36-q39 after row-group pruning) | yes | no | keeps the overlap of the scan and filter tasks |
| Non-Parquet source, `[scan] staged_filter = false`, plan export | yes | no | |

On the A/B data sets the staged scan applies only to ClickBench q21 and q22; no TPC-H or TPC-DS SF10 scan has both a wide column after stage 0 and a lane per worker.

## Page measurements on hits.parquet

From the design in task_ebf3f3435d7c4334908f57db4c8859c3 (parquet-cli `pages`, DuckDB):
- A URL page holds about 13,000 rows (7484 pages); Title has 7393 pages, UserID 369.
- q21: `SearchPhrase <> ''` keeps 13.2% of the rows; they touch 7454 of the 7484 URL pages, so the saving is the copy of the URL values, not their decompression.
- q22: the rows left after `Title LIKE '%Google%'` touch 2060 of the 7484 URL pages: 72.5% of the URL pages are skipped before decompression.

## Why narrow columns stay in stage 0

The first A/B staged every conjunct: TPC-H Q6 read `[l_quantity][l_discount][l_shipdate]` and a payload, and regressed by 24% (CPU 1.39 -> 1.71 s); TPC-DS q37/q82 regressed by 56% on `inventory`. With `staged_filter=false` the same binary matched master, so the cost was the staging itself: per stage a kernel call, a pass over the selection and a separate column read, while a narrow column is cheap to decode. TPC-H Q22 (2 lanes of `customer`) kept its CPU time but lost 40% in wall time: fused, a lane runs its scan and filter on one worker.

## A/B

Final tables: PR #468 comment. Master 9fcf9ff8 vs the stack head, 1 warm-up and 3 alternating passes, medians: ClickBench -2.6% (q21 -14%, q22 -33%), TPC-H SF10 -0.6%, TPC-DS SF10 +0.2% (no staged scans there; the per-query spread is noise).
