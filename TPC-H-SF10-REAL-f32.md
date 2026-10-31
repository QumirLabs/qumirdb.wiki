# TPC-H SF10 on REAL (f32)

TPC-H SF10 with the money columns stored as Parquet `FLOAT` (QumirDB `REAL`, 4-byte `f32`), compared with the
`DOUBLE` and `DECIMAL(15,2)` variants of the same data, in QumirDB and DuckDB. Context: [Float32 engine plan](Float32-engine-plan),
[TPC-H decimal data](TPC-H-decimal-data).

## Setup

| Item | Value |
|---|---|
| Date | 2026-10-31 |
| Machine | Apple M5 Pro, 18 cores; DuckDB `threads=18` |
| QumirDB | origin/master `b29542d4` (all f32 stages merged), RelWithDebInfo |
| DuckDB | 1.5.6 |
| DOUBLE data | `~/Projects/tpch/pq10` |
| DECIMAL data | `~/Projects/tpch/decimal/pq10`, `DECIMAL(15,2)` as `INT64` |
| FLOAT data | `~/Projects/tpch/float/pq10`, made from `pq10` by the one-off converter `double2float` |
| FLOAT columns | `l_quantity`, `l_extendedprice`, `l_discount`, `l_tax`, `o_totalprice`, `ps_supplycost`, `p_retailprice`, `s_acctbal`, `c_acctbal`: Parquet `FLOAT`, `REQUIRED` |
| File layout | same row groups, ZSTD, page index and statistics as `pq10`; the `stats` JSON min/max/histogram rounded to float (ndv unchanged) |
| Time | exec time: QumirDB `Returned N rows in X seconds` (`--format null --timing`, own `--jit:cache_dir`); DuckDB `Run Time (s): real` |
| Method | 1 warm-up pass + 3 passes, engine and data-set order rotated per pass, median per query |
| Machine state | idle, under the heavy-work lock; load average at start 1.98 (1 min) |
| SQL text | same for all sets and both engines; see "Query text" below |

## Exec time, seconds (median of 3)

| q | qdb-float | qdb-double | qdb-decimal | duck-float | duck-double | duck-decimal | qdb float/double | qdb float/decimal |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| q1 | 0.148 | 0.169 | 0.184 | 0.219 | 0.231 | 0.202 | 0.87 | 0.80 |
| q2 | 0.084 | 0.087 | 0.089 | 0.055 | 0.057 | 0.055 | 0.96 | 0.93 |
| q3 | 0.144 | 0.169 | 0.163 | 0.137 | 0.154 | 0.150 | 0.85 | 0.88 |
| q4 | 0.108 | 0.108 | 0.108 | 0.093 | 0.090 | 0.090 | 1.00 | 1.00 |
| q5 | 0.183 | 0.206 | 0.204 | 0.132 | 0.148 | 0.143 | 0.89 | 0.90 |
| q6 | 0.053 | 0.078 | 0.083 | 0.069 | 0.086 | 0.080 | 0.68 | 0.63 |
| q7 | 0.166 | 0.185 | 0.185 | 0.133 | 0.150 | 0.145 | 0.89 | 0.89 |
| q8 | 0.143 | 0.160 | 0.159 | 0.149 | 0.169 | 0.161 | 0.89 | 0.90 |
| q9 | 0.290 | 0.321 | 0.317 | 0.289 | 0.317 | 0.310 | 0.90 | 0.92 |
| q10 | 0.286 | 0.315 | 0.317 | 0.329 | 0.353 | 0.351 | 0.91 | 0.90 |
| q11 | 0.035 | 0.038 | 0.033 | 0.036 | 0.036 | 0.039 | 0.93 | 1.07 |
| q12 | 0.152 | 0.152 | 0.151 | 0.109 | 0.108 | 0.109 | 1.00 | 1.00 |
| q13 | 0.281 | 0.277 | 0.275 | 0.231 | 0.235 | 0.236 | 1.01 | 1.02 |
| q14 | 0.078 | 0.096 | 0.094 | 0.112 | 0.129 | 0.124 | 0.82 | 0.83 |
| q15 | 0.055 | 0.072 | 0.075 | 0.075 | 0.090 | 0.089 | 0.77 | 0.74 |
| q16 | 0.121 | 0.122 | 0.121 | 0.071 | 0.076 | 0.072 | 0.99 | 1.00 |
| q17 | 0.139 | 0.158 | 0.155 | 0.113 | 0.133 | 0.128 | 0.88 | 0.90 |
| q18 | 0.184 | 0.209 | 0.198 | 0.195 | 0.197 | 0.208 | 0.88 | 0.93 |
| q19 | 0.198 | 0.215 | 0.204 | 0.182 | 0.201 | 0.200 | 0.92 | 0.97 |
| q20 | 0.126 | 0.128 | 0.127 | 0.137 | 0.141 | 0.143 | 0.99 | 0.99 |
| q21 | 0.311 | 0.310 | 0.312 | 0.384 | 0.386 | 0.383 | 1.01 | 1.00 |
| q22 | 0.064 | 0.067 | 0.069 | 0.132 | 0.137 | 0.152 | 0.95 | 0.93 |
| **sum** | **3.350** | **3.642** | **3.625** | **3.382** | **3.624** | **3.570** | **0.92** | **0.92** |

The last two columns are qdb-float divided by qdb-double and by qdb-decimal (below 1 means float is faster).

| Summary | Value |
|---|---|
| qdb float vs double / decimal (sum) | 3.350 s vs 3.642 s / 3.625 s, about 8% less |
| duck float vs double / decimal (sum) | 3.382 s vs 3.624 s / 3.570 s |
| Queries without money columns (q4, q12, q13, q16, q20, q21) | equal across the sets |
| q6 | float is faster partly because it reads fewer rows (see "q6 boundary" below) |

Float saves time in qdb because the columns are 4 bytes and there is less to decode. Raw timings: one row per
(set, engine, pass, query).

## Correctness

All 22 queries run on `float/pq1` and `float/pq10`. No wrong results were found. Row counts, keys, order and all text
columns are equal to DuckDB on the same files, except q11 (see below). Max relative difference per query:

| q | SF10 qdb-f32 vs duck-f32 | SF1 qdb-f32 vs duck-f32 | SF10 qdb-f32 vs qdb-f64 |
|---|---:|---:|---:|
| q1 | 5.37e-08 (num) | 3.86e-08 (num) | 5.37e-08 (num) |
| q2 | 0.00e+00 (ok) | 0.00e+00 (ok) | 0.00e+00 (ok) |
| q3 | 1.59e-08 (num) | 2.22e-08 (num) | 1.62e-08 (num) |
| q4 | 0.00e+00 (ok) | 0.00e+00 (ok) | 0.00e+00 (ok) |
| q5 | 1.51e-09 (num) | 9.69e-10 (num) | 4.18e-10 (num) |
| q6 | 1.67e-01 (num) | 6.67e-01 (num) | 1.67e-01 (num) |
| q7 | 1.70e-09 (num) | 3.69e-09 (num) | 1.13e-10 (num) |
| q8 | 2.43e-09 (num) | 6.38e-09 (num) | 2.33e-09 (num) |
| q9 | 3.02e-09 (num) | 5.35e-09 (num) | 1.24e-09 (num) |
| q10 | 3.23e-08 (num) | 2.31e-08 (num) | 1.45e-08 (num) |
| q11 | 3.61e+00 (num) | 5.84e-08 (num) | 3.00e+01 (num) |
| q12 | 0.00e+00 (ok) | 0.00e+00 (ok) | 0.00e+00 (ok) |
| q13 | 0.00e+00 (ok) | 0.00e+00 (ok) | 0.00e+00 (ok) |
| q14 | 1.39e-10 (num) | 5.83e-11 (num) | 2.85e-11 (num) |
| q15 | 3.99e-09 (num) | 6.75e-09 (num) | 2.02e-09 (num) |
| q16 | 0.00e+00 (ok) | 0.00e+00 (ok) | 0.00e+00 (ok) |
| q17 | 8.57e-09 (num) | 1.65e-08 (num) | 8.52e-09 (num) |
| q18 | 1.14e-08 (num) | 0.00e+00 (ok) | 5.37e-08 (num) |
| q19 | 1.45e-09 (num) | 4.57e-09 (num) | 2.08e-10 (num) |
| q20 | 0.00e+00 (ok) | 0.00e+00 (ok) | 0.00e+00 (ok) |
| q21 | 0.00e+00 (ok) | 0.00e+00 (ok) | 0.00e+00 (ok) |
| q22 | 5.52e-08 (num) | 3.35e-08 (num) | 5.50e-08 (num) |

Differences up to about 5.5e-8 relative (q1, q18, q22) come from three rules:

| Construct | QumirDB | DuckDB | Effect |
|---|---|---|---|
| `sum(REAL)` | `REAL` (PostgreSQL rule) | `DOUBLE` | q1 `sum_*`, q22 `totacctbal`, q18 `o_totalprice` print with f32 precision, about 6e-8 relative (for example `566065758208` vs `566065727788.87`, half an ULP of 65536) |
| `REAL op non-REAL` | computed in `DOUBLE` (PostgreSQL rule) | computed in `FLOAT` | `l_extendedprice * (1 - l_discount)` and similar differ in the sums by 1e-9..3e-8 (q3, q5, q7-q10, q14, q15, q17, q19; q11 `ps_supplycost * ps_availqty`) |
| Printing a `REAL` | shortest f32 text (`437397.12`) | double expansion of the f32 (`437397.125`) | text only, values equal |

`avg` is `DOUBLE` in both engines. The same size of differences shows between DuckDB float and DuckDB double
(q1 1.2e-8, q18 5e-8, q10 3e-8).

q11 at SF10: the 3.6 and 30 in the table compare rows by position. Near-equal values are ordered differently (same 10265 keys,
value-by-key max difference 6e-8); 6 ordering ties already differ in the DOUBLE set.

### q6 boundary

| Item | Value |
|---|---|
| Predicate | `l_discount between 0.01 and 0.03` |
| QumirDB | `REAL` column against a decimal literal: compared in `DOUBLE` (PostgreSQL convention) |
| DuckDB | compared in `FLOAT` |
| Effect | `float(0.01) < 0.01`, so rows with `l_discount = 0.01` are dropped: 381 492 of 1 144 477 candidate rows (SF1: one third of the revenue). `float(0.03) < 0.03`, so the 0.03 rows (381 381) stay |
| Revenue | 343327616 vs 412041133.86 (-16.7%) |
| With `0.01::real and 0.03::real` | 412041120 (f32 rounding of 412041133.86) and the same count 1 144 477 as DuckDB |

This is a deliberate type-rule difference (PostgreSQL convention), not a bug; no issue was filed. q6 is the only TPC-H query
with a decimal literal next to a `REAL` column.

### Precision effect: qdb float vs qdb double (SF10)

Same keys and row counts in all queries. Differences from f32 rounding of the inputs and of `REAL` sums: q1 5e-8, q18 5e-8
(`o_totalprice` 558289.2 vs 558289.17: f32 step 0.0625), q22 5.5e-8, q3 1.6e-8, q10 1.5e-8, q17 8.5e-9, q9 1.2e-9,
q5 4e-10, q7 1e-10, q14 3e-11. q2, q4, q12, q13, q16, q20, q21 are identical; q6 differs by the boundary effect above.

## Query text

| Adjustment | Reason |
|---|---|
| `date + interval 'N' month or year` folded to literal dates | #225 (month/year intervals are 30/365 days; q4 and q14 differ from DuckDB, also on DOUBLE) |
| q11 fraction `0.00001` | the SF1 value `0.0001` returns 0 rows at SF10 on every set (qdb prints a header, DuckDB prints nothing) |
| Dates normalized in the comparison | #226 (dates print as day numbers in CSV) |
| q10 compared with `--format "<escape>csv"` | #419 (CSV without quoting is broken) |
| q14 decimal division | #405, not hit here: it occurs only in the decimal set |

Previously known issues are not new findings; no new GitHub issues came from these runs.
