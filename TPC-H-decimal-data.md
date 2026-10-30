# TPC-H decimal data (SF1, SF10)

Local TPC-H Parquet data where the money columns are `DECIMAL(15,2)` instead of
`DOUBLE`. It is used to test and benchmark QumirDB's DECIMAL support against
DuckDB. The DOUBLE data stays in `~/Projects/tpch/pq{1,10,100}` and is not
affected.

## Layout

Variants of the same data differ in the Parquet physical type of the
`DECIMAL(15,2)` columns (and, for the DuckDB copy, in the file layout). Row order and values are identical
(checked, see below).

| Directory | Physical type of `DECIMAL(15,2)` | Writer | Size SF1 / SF10 | Use |
|---|---|---|---|---|
| `decimal/pq1`, `decimal/pq10` | `INT64` (precision <= 18) | `double2decimal` (Arrow C++) from the DOUBLE files | 247 MB / 2.5 GB | default decimal data, runner base directory; same layout as the DOUBLE files |
| `decimal-int64-duckdb/pq1`, `.../pq10` | `INT64` | DuckDB 1.5.6 `COPY`, from the FLBA(7) files | 217 MB / 2.2 GB | first INT64 set (2026-10-30), kept for reference; `OPTIONAL` columns, other row groups, not comparable with DOUBLE |
| `decimal-flba7/pq1`, `decimal-flba7/pq10` | `FIXED_LEN_BYTE_ARRAY(7)` | `tbl2parquet --decimal` (Arrow C++) | 245 MB / 2.5 GB | tests of the FLBA decimal reader |
| `pq1_decimal`, `pq10_decimal` (symlinks) | as `decimal-flba7` | | | old names (2026-05-30); they point to the FLBA(7) data, as before |
| `pq1`, `pq10`, `pq100` | `DOUBLE` | | | DOUBLE variant, unchanged |

```
~/Projects/tpch/
  pq1/ pq10/ pq100/           DOUBLE variant (unchanged)
  decimal/pq1, pq10           DECIMAL(15,2) as INT64 (double2decimal, layout of pq1/pq10)
  decimal-int64-duckdb/       DECIMAL(15,2) as INT64 (DuckDB COPY, superseded)
  decimal-flba7/pq1, pq10     DECIMAL(15,2) as FIXED_LEN_BYTE_ARRAY(7)
  pq1_decimal  -> decimal-flba7/pq1
  pq10_decimal -> decimal-flba7/pq10
  duckdb-results-decimal/     DuckDB references for the decimal data (see below)
```

`decimal/` is a complete runner base directory: `benchmark/tpch/run_tpch.sh`
discovers `pq*` under it and takes the scale parameters from the repository
(`benchmark/tpch/params/sf<N>.sh`), so no runner change is needed. The same
works for `decimal-flba7`:

```sh
RENDER_ONLY=1 MODE=sql OUT_DIR=/tmp/render bash benchmark/tpch/run_tpch.sh ~/Projects/tpch/decimal
MODE=sql QDB_ARGS="--jit:cache_dir=$PWD/build/jit-cache" OUT_DIR=build/results/tpch-decimal \
  bash benchmark/tpch/run_tpch.sh ~/Projects/tpch/decimal 1
```

## Files

Generated on 2026-05-30 with dbgen (`TPC-H V3.0.1/dbgen`) and
`~/Projects/tpch/tbl2parquet/tbl2parquet --input <tbl dir> --output <dir> --decimal`
(writer `parquet-cpp-arrow version 24.0.0`); these files are `decimal-flba7/`
(until 2026-10-30 they lived in `decimal/`). The `.tbl` sources were deleted
afterwards. To regenerate, rebuild `tbl2parquet` first (`make` in its directory;
the old binary links against `libparquet.2400`, which Homebrew no longer ships).

The INT64 files in `decimal/` were created on 2026-10-30 from the DOUBLE files
`pq1/`, `pq10/` by `~/Projects/tpch/double2decimal/` (`make`, then
`double2decimal in.parquet out.parquet` per file). It reads each row group,
converts the nine money columns with `llround(v * 100)` to `Decimal128(15,2)`
and writes them as `INT64` (`store_decimal_as_integer`); every other column,
the row group boundaries, the per-column codec, `REQUIRED`, statistics, page
index and the `stats` key-value JSON are kept. In the JSON, `min`, `max` and
`histogram` of the money columns are rewritten to unscaled integers (value * 100);
`ndv` and `null_count` are unchanged. The earlier DuckDB copy is in
`decimal-int64-duckdb/`:

```sql
SET preserve_insertion_order=true;
COPY (SELECT * FROM read_parquet('decimal-flba7/pq10/lineitem.parquet'))
  TO 'decimal-int64-duckdb/pq10/lineitem.parquet' (FORMAT parquet, COMPRESSION zstd, ROW_GROUP_SIZE 1048576);
```

Schema (all variants): keys `INT32`, dates `INT32`/`DATE`, strings
`BYTE_ARRAY`, and the nine money columns with converted type `DECIMAL`,
precision 15, scale 2: `c_acctbal`, `s_acctbal`, `p_retailprice`,
`ps_supplycost`, `o_totalprice`, `l_quantity`, `l_extendedprice`, `l_discount`,
`l_tax`. Column statistics (min/max) are present in both.

| Property | `decimal-flba7` (Arrow) | `decimal` (double2decimal) | `decimal-int64-duckdb` (DuckDB) |
|---|---|---|---|
| `created_by` | `parquet-cpp-arrow version 24.0.0` | Arrow C++ 26.0.0 | `DuckDB version v1.5.6 (build 069cc9f9b5)` |
| money column physical type | `FIXED_LEN_BYTE_ARRAY(7)` | `INT64` | `INT64` |
| compression | ZSTD | ZSTD | ZSTD |
| column repetition | `REQUIRED` | `REQUIRED` | `OPTIONAL` (DuckDB always writes optional columns) |
| `INT32` keys | no converted type | no converted type | converted type `INT_32` |
| row groups | irregular (Arrow writer, up to 1 048 576 rows) | as the DOUBLE files | `ROW_GROUP_SIZE 1048576` |
| lineitem row groups, SF1 / SF10 | 11 / 59 | 11 / 59 | 6 / 58 |
| orders row groups, SF1 / SF10 | 3 / 27 | 3 / 27 | 2 / 15 |

Row counts of all 8 tables are equal to the FLBA(7) files and to the DOUBLE
variant. For every table at both scales a hash of the row number together with
all column values (decimals as text) is equal between `decimal-flba7` and
`decimal-int64-duckdb`, so values and row order are identical. `sum(l_extendedprice)` is
229577310901.20 at SF1 (DOUBLE rounds to the same) and 2293813156773.36 at SF10
(the DOUBLE sum rounds to .37: accumulated floating-point error over 60M rows,
not a data difference). A `DECIMAL(38,2)` / `FIXED_LEN_BYTE_ARRAY(16)` variant
has not been generated.

## DuckDB references

`~/Projects/tpch/duckdb-results-decimal/`, produced on 2026-10-29 with DuckDB
1.5.6 and `~/Projects/tpch/run_duckdb_tpch3.sh` (18 threads, Apple M5 Pro,
one run per query, timing includes process start and CSV output):

```sh
cd ~/Projects/tpch
PQ_DIR=decimal/pq1  SQL_DIR=sql1  OUT_DIR=duckdb-results-decimal bash run_duckdb_tpch3.sh 1
PQ_DIR=decimal/pq10 SQL_DIR=sql10 OUT_DIR=duckdb-results-decimal bash run_duckdb_tpch3.sh 10
```

| File | Content |
| --- | --- |
| `tpch_sf<N>_threads18.csv`, `.log` | per-query seconds (SF1 total 1.27 s, SF10 total 4.61 s) |
| `tpch_sf<N>_threads18_results/q<Q>.csv` | query result rows, CSV with header |
| `tpch_sf<N>_threads18_types/q<Q>.csv` | `DESCRIBE` of each query: result column names and types |
| `schema_pq<N>.csv` | `DESCRIBE` of the 8 tables |

The queries are the same `sql1/`, `sql10/` files as for the DOUBLE references
in `duckdb-results/` (qgen output with the SF-specific substitution parameters),
cleaned the same way by the runner. DuckDB result types to expect on the
decimal data: `sum` of a `DECIMAL(15,2)` expression is `DECIMAL(38,s)`
(`sum_base_price` DECIMAL(38,2), `sum_disc_price` DECIMAL(38,4),
`sum_charge` DECIMAL(38,6)), `avg` is `DOUBLE`, `count` is `BIGINT`, and
projected columns keep `DECIMAL(15,2)`. Values therefore print with a fixed
number of decimals (`37734107.00`), unlike the DOUBLE references.

## QumirDB results (2026-10-30)

Measured on the `FIXED_LEN_BYTE_ARRAY(7)` files (then in `decimal/`, now `decimal-flba7/`).

qdb: origin/master 9d589683 (RelWithDebInfo), `MODE=sql`, `--format csv`, separate
`--jit:cache_dir`, one warm-up pass, then the measured pass; exec time is the
"Exec" column of `run_tpch.sh` (without planning, kernel build and LLVM).
All 22 queries finish `OK` on SF1 and SF10 (both data types). Results and
logs: `~/Projects/tpch/qdb-results-decimal-20261030/`.

The reference in `duckdb-results-decimal/` uses the qgen parameters of `sql1/`,
`sql10/`, the qdb runner uses `benchmark/tpch/params/sf<N>.sh`. They are equal
at SF1 and differ at SF10 (q4, q8, q9, q11, q13, q16, q19, q22, ...). Values were
therefore compared with DuckDB 1.5.6 running the qdb-rendered query files on the
same decimal Parquet files (`duck1/`, `duck10/` in the results directory); the
DuckDB times below are from the original reference logs.

Comparison rule: exact text first; then numbers (relative error 1e-9) and dates
(day number vs ISO date).

| Status | Meaning | SF1 queries | SF10 queries |
|---|---|---|---|
| match | identical text | 1, 5, 6, 7, 9, 11, 12, 13, 16, 19, 21, 22 | 5, 6, 7, 9, 12, 13, 15, 16, 19, 21, 22 |
| match* | identical after removing CSV quotes (#419) | 2, 15, 20 | 2, 20 |
| match (other) | only a rounding or empty result | none | 1 (1 ulp in avg_disc), 11 (0 rows in both) |
| dates / value equal | same values, other print format (#226, #405) | 3, 17, 18 | 3, 17, 18 |
| differs | other values | 4, 8, 10, 14 | 4, 8, 10, 14 |

Causes of the differing queries: q4 and q10 are #225 (month interval is 90 days;
with `interval '90' day` DuckDB returns the qdb rows exactly), q8 and q14 are #405
(DECIMAL / DECIMAL is an exact decimal quotient, DuckDB uses DOUBLE; q17 is the
same with equal value). New issues from this run: #419 (CSV quoting),
#420 (CSV header for empty results and unaliased expressions), #421 (q11 template
threshold is not scaled).

Per query (qdb times: DECIMAL data vs DOUBLE data in `~/Projects/tpch/pq{1,10}`;
DuckDB: decimal data, one run, with process start):

| Query | SF1 | SF10 | Cause / issue | qdb decimal SF1 / SF10, s | qdb DOUBLE SF1 / SF10, s | DuckDB decimal SF1 / SF10, s |
|---|---|---|---|---|---|---|
| q1 | match | match (avg_disc: 1 ulp in 1 cell at SF10) | avg(DECIMAL) is a double in both | 0.092 / 0.392 | 0.041 / 0.177 | 0.06 / 0.33 |
| q2 | match* | match* | *CSV quoting, #419 | 0.031 / 0.133 | 0.020 / 0.089 | 0.05 / 0.10 |
| q3 | dates | dates | o_orderdate prints as day number, #226 | 0.065 / 0.260 | 0.044 / 0.170 | 0.06 / 0.26 |
| q4 | differs | differs | interval '3' month is 90 days, #225 (with 90 days DuckDB = qdb) | 0.026 / 0.114 | 0.027 / 0.113 | 0.05 / 0.16 |
| q5 | match | match |  | 0.058 / 0.325 | 0.033 / 0.213 | 0.06 / 0.22 |
| q6 | match | match |  | 0.056 / 0.228 | 0.016 / 0.087 | 0.03 / 0.12 |
| q7 | match | match |  | 0.050 / 0.268 | 0.025 / 0.190 | 0.06 / 0.19 |
| q8 | differs | differs | DECIMAL/DECIMAL gives scale 7, DuckDB DOUBLE: 0.0269652 vs 0.026965209..., #405 | 0.064 / 0.245 | 0.039 / 0.167 | 0.07 / 0.23 |
| q9 | match | match |  | 0.098 / 0.546 | 0.056 / 0.332 | 0.09 / 0.36 |
| q10 | differs* | differs* | interval '3' month, #225; plus CSV quoting, #419 | 0.068 / 0.437 | 0.043 / 0.322 | 0.10 / 0.43 |
| q11 | match | match (0 rows) | SF10: fixed 0.0001 threshold returns no rows in both; empty output has no header, #420, #421 | 0.025 / 0.056 | 0.012 / 0.033 | 0.02 / 0.06 |
| q12 | match | match |  | 0.043 / 0.155 | 0.043 / 0.156 | 0.04 / 0.14 |
| q13 | match | match |  | 0.087 / 0.283 | 0.088 / 0.283 | 0.15 / 0.26 |
| q14 | differs | differs | DECIMAL/DECIMAL, 16.5865 vs 16.58645338610973, #405 | 0.042 / 0.201 | 0.018 / 0.101 | 0.04 / 0.16 |
| q15 | match* | match | *CSV quoting, #419 | 0.041 / 0.178 | 0.017 / 0.072 | 0.03 / 0.13 |
| q16 | match | match |  | 0.035 / 0.121 | 0.035 / 0.115 | 0.04 / 0.09 |
| q17 | value equal | value equal | sum/7.0 prints scale 6 (326681.612857 vs 326681.61285714287, rel 4e-13), #405 | 0.069 / 0.313 | 0.032 / 0.161 | 0.04 / 0.16 |
| q18 | dates | dates | o_orderdate day number, #226; unaliased sum(l_quantity) is named col5, #420 | 0.080 / 0.359 | 0.043 / 0.217 | 0.06 / 0.24 |
| q19 | match | match |  | 0.089 / 0.398 | 0.050 / 0.218 | 0.06 / 0.25 |
| q20 | match* | match* | *CSV quoting, #419 | 0.044 / 0.191 | 0.029 / 0.130 | 0.04 / 0.16 |
| q21 | match | match |  | 0.048 / 0.320 | 0.047 / 0.326 | 0.09 / 0.40 |
| q22 | match | match |  | 0.021 / 0.082 | 0.019 / 0.067 | 0.03 / 0.16 |
| total | | | | 1.235 / 5.609 | 0.777 / 3.738 | 1.27 / 4.61 |

Decimal data is 1.5-1.6x slower than DOUBLE in total at both scales (the scan of
money columns, #403); queries without money columns (q4, q12, q13, q16, q21) are
equal.

Reproduce:

```sh
cd ~/Projects/qdb-workspaces/issues-master   # any worktree with a built qdb
MODE=sql QDB_ARGS="--jit:cache_dir=$PWD/build/jit-cache --format csv" \
  OUT_DIR=build/results/tpch-decimal bash benchmark/tpch/run_tpch.sh ~/Projects/tpch/decimal 10
# per query output: build/results/tpch-decimal/queries/Q<N>_sf10.stdout
# DuckDB on the same SQL: duckdb -csv -init boot.sql < build/results/tpch-decimal/queries/q<N>_sf10.sql
```

For `decimal/` (double2decimal): row groups, their row counts, codecs and
`REQUIRED` equal the DOUBLE files; non-money columns have the same hash as the
DOUBLE files; money columns equal `decimal-flba7` (hash of the values as text and
per-column sums); `l_extendedprice > 104900.00` reads 1 of 11 row groups of
lineitem SF1, as on the other variants, and row estimates from the `stats` JSON
match `decimal-flba7`.
