# TPC-H decimal data (SF1, SF10)

Local TPC-H Parquet data where the money columns are `DECIMAL(15,2)` instead of
`DOUBLE`. It is used to test and benchmark QumirDB's DECIMAL support against
DuckDB. The DOUBLE data stays in `~/Projects/tpch/pq{1,10,100}` and is not
affected.

## Layout

```
~/Projects/tpch/
  pq1/ pq10/ pq100/           DOUBLE variant (unchanged)
  decimal/
    pq1/                      DECIMAL(15,2), SF1,  245 MB, 8 tables
    pq10/                     DECIMAL(15,2), SF10, 2.5 GB, 8 tables
  pq1_decimal  -> decimal/pq1     compatibility symlinks (old names, 2026-05-30)
  pq10_decimal -> decimal/pq10
  duckdb-results-decimal/     DuckDB references for the decimal data (see below)
```

`decimal/` is a complete runner base directory: `benchmark/tpch/run_tpch.sh`
discovers `pq*` under it and takes the scale parameters from the repository
(`benchmark/tpch/params/sf<N>.sh`), so no runner change is needed:

```sh
RENDER_ONLY=1 MODE=sql OUT_DIR=/tmp/render bash benchmark/tpch/run_tpch.sh ~/Projects/tpch/decimal
MODE=sql QDB_ARGS="--jit:cache_dir=$PWD/build/jit-cache" OUT_DIR=build/results/tpch-decimal \
  bash benchmark/tpch/run_tpch.sh ~/Projects/tpch/decimal 1
```

## Files

Generated on 2026-05-30 with dbgen (`TPC-H V3.0.1/dbgen`) and
`~/Projects/tpch/tbl2parquet/tbl2parquet --input <tbl dir> --output <dir> --decimal`
(writer `parquet-cpp-arrow version 24.0.0`). The `.tbl` sources were deleted
afterwards. To regenerate, rebuild `tbl2parquet` first (`make` in its directory;
the old binary links against `libparquet.2400`, which Homebrew no longer ships).

Schema: keys `INT32`, dates `INT32`/`DATE`, strings `BYTE_ARRAY`, and the nine
money columns `FIXED_LEN_BYTE_ARRAY(7)` with converted type `DECIMAL`,
precision 15, scale 2: `c_acctbal`, `s_acctbal`, `p_retailprice`,
`ps_supplycost`, `o_totalprice`, `l_quantity`, `l_extendedprice`, `l_discount`,
`l_tax`. Row groups and row counts match the DOUBLE files (lineitem: 11 row
groups / 6 001 215 rows at SF1, 59 / 59 986 052 at SF10). Column statistics
(min/max) are present.

Integrity check (DuckDB 1.5.6): `count(*)` of all 8 tables equals the DOUBLE
variant at both scales; `sum(l_extendedprice)` is 229577310901.20 at SF1
(DOUBLE rounds to the same) and 2293813156773.36 at SF10 (the DOUBLE sum rounds
to .37: accumulated floating-point error over 60M rows, not a data difference).

An alternative with `INT64` physical storage is DuckDB's tpch extension
(`CALL dbgen(sf=…)` produces `DECIMAL(15,2)`; `COPY … TO '…parquet'`). A
`DECIMAL(38,2)` / `FIXED_LEN_BYTE_ARRAY(16)` variant has not been generated.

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
