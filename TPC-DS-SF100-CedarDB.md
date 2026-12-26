# TPC-DS SF100: CedarDB, DuckDB and QumirDB on one x86 host

The 103 TPC-DS queries at SF100 in CedarDB, DuckDB and QumirDB. The TPC-H run on the same host is
[here](TPC-H-SF100-CedarDB); the machine, the CedarDB settings and the meaning of "hot" and "first" are the same.

## Setup

| Item | Value |
|---|---|
| Date | 2026-12-26 |
| Machine | Ryzen AI Max Pro 385, 8 cores / 16 threads, 64 GB, NVMe, Ubuntu 26.04 |
| QumirDB | master `965bee37`, Release, LLVM kernels, default settings |
| DuckDB | 2.0.1, 16 threads, `integer_division=true` |
| CedarDB | v2026-12-21 Community Edition, `memorysize` 42G, own storage: 25 GB, loaded from Parquet in 167 s, no keys |
| Data | `tpcds/pq100`: Parquet, 30 GB, money columns `DOUBLE` |
| Query text | `benchmark/tpcds/queries`, the SF100 variants. For DuckDB and CedarDB `+ 14 days` is written as an interval, and the alias `at` of q90 is renamed |
| Method | 2 rounds, the second in reverse order, best per query; one process per query; Parquet files read into the page cache before each QumirDB and DuckDB pass; CedarDB runs each query 3 times in one process |

## Sums, seconds

| | Sum of 103 queries |
|---|---:|
| CedarDB own storage, hot | 65.2 |
| CedarDB own storage, first (from disk) | 105.8 |
| DuckDB on Parquet, process | 116.2 |
| QumirDB on Parquet, execution | 189.6 |
| QumirDB, kernel compilation on top of it | 100.2 |

- The two rounds of a column differ by 5% or less.
- QumirDB keeps 14.9 of 16 threads busy (2829 CPU seconds).
- QumirDB is faster than DuckDB in 26 queries and faster than hot CedarDB in q23_1, q23_2 and q72.

The ten queries where QumirDB loses most to DuckDB hold 46 of the 73 seconds:

| Query | QumirDB | DuckDB | CedarDB hot |
|---|---:|---:|---:|
| q23_2 | 12.9 | 3.3 | 13.54 |
| q64 | 8.5 | 2.0 | 0.08 |
| q04 | 11.0 | 5.1 | 2.37 |
| q78 | 8.8 | 3.7 | 2.37 |
| q11 | 6.9 | 3.1 | 1.52 |
| q97 | 4.9 | 1.2 | 0.85 |
| q14_2 | 6.6 | 3.0 | 2.04 |
| q14_1 | 6.4 | 3.1 | 1.21 |
| q28 | 5.4 | 3.1 | 0.31 |
| q23_1 | 12.9 | 10.6 | 14.35 |

## Answers

| Engine | Scale | Result |
|---|---|---|
| CedarDB | SF1, SF10 | all 103 equal DuckDB |
| CedarDB | SF100 | 101 equal; q65 differs where the query does not fix the answer, in q49 the difference comes from DuckDB |

- q65 sorts by store name and item description and takes 100 rows. Only its last group of equal keys differs, the one that the limit cuts.
- q49: 26 rows differ in `currency_rank`, by 1 to 4. CedarDB gives the same ranks as QumirDB: both divide the decimals exactly,
  while DuckDB divides them as `DOUBLE`, which splits some equal quotients.
- Integer division: CedarDB follows PostgreSQL (`5 / 2 = 2`), DuckDB gives 2.5 by default, and QumirDB does too.
  It changes the answers of q21, q34, q73, q78 and q83, so DuckDB ran with `integer_division=true`. For QumirDB this is issue #1135.

## All queries, seconds

| Query | CedarDB hot | CedarDB first | QumirDB exec | QumirDB JIT | DuckDB process |
|---|---:|---:|---:|---:|---:|
| q01 | 0.037 | 0.100 | 0.208 | 0.87 | 0.284 |
| q02 | 0.322 | 0.298 | 0.785 | 0.86 | 0.571 |
| q03 | 0.030 | 0.338 | 0.509 | 0.81 | 0.511 |
| q04 | 2.373 | 2.903 | 10.987 | 1.17 | 5.060 |
| q05 | 0.588 | 0.985 | 1.397 | 1.29 | 1.341 |
| q06 | 0.055 | 0.460 | 0.460 | 1.17 | 0.546 |
| q07 | 0.078 | 0.875 | 1.078 | 0.74 | 0.793 |
| q08 | 0.054 | 0.228 | 0.730 | 0.92 | 0.600 |
| q09 | 0.352 | 0.670 | 4.289 | 0.97 | 3.722 |
| q10 | 0.079 | 0.394 | 0.504 | 1.01 | 0.371 |
| q11 | 1.521 | 1.869 | 6.943 | 1.01 | 3.052 |
| q12 | 0.015 | 0.109 | 0.173 | 0.89 | 0.227 |
| q13 | 0.049 | 0.760 | 2.290 | 0.87 | 1.417 |
| q14_1 | 1.214 | 1.643 | 6.396 | 1.68 | 3.101 |
| q14_2 | 2.043 | 2.447 | 6.578 | 1.49 | 3.041 |
| q15 | 0.065 | 0.139 | 0.192 | 0.68 | 0.138 |
| q16 | 0.053 | 0.255 | 0.098 | 0.76 | 0.163 |
| q17 | 0.206 | 0.889 | 1.097 | 1.29 | 0.821 |
| q18 | 0.083 | 0.450 | 0.318 | 1.18 | 0.388 |
| q19 | 0.046 | 0.538 | 0.862 | 1.04 | 0.718 |
| q20 | 0.024 | 0.138 | 0.076 | 0.89 | 0.156 |
| q21 | 0.121 | 0.287 | 0.127 | 0.77 | 0.100 |
| q22 | 1.015 | 1.277 | 2.319 | 0.84 | 1.069 |
| q23_1 | 14.350 | 16.120 | 12.896 | 1.13 | 10.640 |
| q23_2 | 13.543 | 14.952 | 12.925 | 1.53 | 3.346 |
| q24_1 | 0.231 | 0.697 | 0.712 | 1.53 | 0.880 |
| q24_2 | 0.231 | 0.696 | 0.703 | 1.52 | 0.893 |
| q25 | 0.102 | 0.843 | 1.091 | 1.00 | 0.922 |
| q26 | 0.039 | 0.342 | 0.132 | 0.74 | 0.216 |
| q27 | 0.077 | 0.848 | 1.117 | 0.93 | 0.844 |
| q28 | 0.309 | 0.564 | 5.417 | 0.72 | 3.111 |
| q29 | 0.145 | 0.844 | 1.034 | 1.06 | 0.869 |
| q30 | 0.034 | 0.089 | 0.164 | 1.14 | 0.349 |
| q31 | 0.248 | 0.416 | 1.276 | 1.00 | 1.040 |
| q32 | 0.026 | 0.138 | 0.058 | 0.67 | 0.121 |
| q33 | 0.081 | 0.757 | 0.835 | 0.72 | 0.752 |
| q34 | 0.072 | 0.489 | 0.989 | 0.82 | 0.564 |
| q35 | 0.263 | 0.541 | 0.880 | 1.06 | 0.815 |
| q36 | 0.289 | 0.544 | 1.994 | 0.94 | 2.211 |
| q37 | 0.041 | 0.318 | 0.131 | 0.67 | 0.149 |
| q38 | 0.513 | 0.738 | 2.125 | 0.55 | 0.994 |
| q39_1 | 0.259 | 0.460 | 0.327 | 0.92 | 0.306 |
| q39_2 | 0.254 | 0.456 | 0.320 | 0.91 | 0.299 |
| q40 | 0.026 | 0.213 | 0.210 | 0.87 | 0.130 |
| q41 | 0.002 | 0.019 | 0.010 | 0.77 | 0.074 |
| q42 | 0.040 | 0.331 | 0.559 | 0.88 | 0.507 |
| q43 | 0.108 | 0.318 | 0.876 | 0.87 | 0.508 |
| q44 | 0.025 | 0.422 | 2.141 | 0.85 | 1.733 |
| q45 | 0.044 | 0.150 | 0.306 | 0.90 | 0.368 |
| q46 | 0.120 | 0.855 | 1.738 | 0.85 | 1.258 |
| q47 | 0.926 | 1.324 | 3.692 | 1.44 | 1.466 |
| q48 | 0.061 | 0.614 | 1.641 | 0.69 | 0.930 |
| q49 | 0.072 | 0.864 | 1.484 | 1.03 | 1.327 |
| q50 | 0.291 | 0.737 | 0.747 | 1.11 | 0.872 |
| q51 | 2.013 | 2.573 | 3.974 | 0.78 | 2.775 |
| q52 | 0.041 | 0.337 | 0.557 | 0.82 | 0.537 |
| q53 | 0.044 | 0.489 | 0.622 | 0.85 | 0.423 |
| q54 | 0.128 | 0.583 | 0.666 | 1.38 | 0.309 |
| q55 | 0.035 | 0.335 | 0.552 | 0.81 | 0.503 |
| q56 | 0.056 | 0.749 | 0.801 | 0.83 | 0.562 |
| q57 | 0.410 | 0.561 | 1.477 | 1.37 | 0.503 |
| q58 | 0.063 | 0.531 | 0.627 | 0.95 | 0.623 |
| q59 | 0.534 | 0.702 | 1.811 | 1.08 | 1.379 |
| q60 | 0.077 | 0.768 | 0.898 | 0.83 | 0.792 |
| q61 | 0.002 | 0.003 | 0.012 | 0.84 | 0.240 |
| q62 | 0.096 | 0.159 | 0.503 | 0.84 | 0.201 |
| q63 | 0.044 | 0.489 | 0.626 | 0.85 | 0.416 |
| q64 | 0.075 | 1.530 | 8.536 | 2.09 | 1.995 |
| q65 | 0.597 | 1.172 | 2.609 | 0.94 | 1.873 |
| q66 | 0.054 | 0.336 | 0.551 | 1.60 | 0.409 |
| q67 | 7.295 | 7.951 | 9.448 | 1.18 | 8.872 |
| q68 | 0.052 | 0.844 | 1.603 | 0.97 | 1.098 |
| q69 | 0.111 | 0.404 | 0.502 | 1.02 | 0.439 |
| q70 | 0.264 | 0.389 | 3.156 | 1.31 | 1.122 |
| q71 | 0.092 | 0.748 | 0.924 | 0.84 | 0.768 |
| q72 | 2.336 | 2.831 | 0.619 | 1.74 | 0.928 |
| q73 | 0.047 | 0.512 | 0.746 | 0.72 | 0.455 |
| q74 | 1.057 | 1.328 | 3.896 | 0.92 | 1.671 |
| q75 | 0.794 | 1.852 | 3.548 | 1.28 | 1.752 |
| q76 | 0.091 | 0.723 | 1.179 | 0.98 | 1.022 |
| q77 | 0.100 | 0.660 | 1.175 | 1.36 | 1.132 |
| q78 | 2.367 | 2.917 | 8.771 | 0.95 | 3.687 |
| q79 | 0.211 | 0.915 | 1.737 | 0.80 | 1.282 |
| q80 | 0.115 | 1.082 | 2.061 | 1.19 | 1.411 |
| q81 | 0.035 | 0.100 | 0.149 | 1.23 | 0.383 |
| q82 | 0.066 | 0.436 | 0.260 | 0.66 | 0.224 |
| q83 | 0.014 | 0.105 | 0.077 | 0.94 | 0.151 |
| q84 | 0.005 | 0.052 | 0.091 | 0.61 | 0.148 |
| q85 | 0.024 | 0.168 | 0.460 | 1.40 | 0.402 |
| q86 | 0.074 | 0.131 | 0.351 | 0.91 | 0.247 |
| q87 | 0.523 | 0.719 | 2.796 | 0.54 | 1.111 |
| q88 | 0.316 | 0.584 | 4.162 | 0.63 | 2.261 |
| q89 | 0.089 | 0.530 | 0.902 | 1.00 | 0.542 |
| q90 | 0.018 | 0.069 | 0.182 | 0.53 | 0.171 |
| q91 | 0.005 | 0.035 | 0.060 | 0.80 | 0.123 |
| q92 | 0.015 | 0.103 | 0.257 | 0.76 | 0.276 |
| q93 | 0.215 | 0.619 | 0.645 | 0.75 | 0.784 |
| q94 | 0.029 | 0.154 | 0.328 | 0.77 | 0.318 |
| q95 | 0.080 | 0.200 | 0.745 | 0.79 | 0.894 |
| q96 | 0.046 | 0.313 | 0.488 | 0.46 | 0.309 |
| q97 | 0.853 | 1.471 | 4.950 | 0.55 | 1.178 |
| q98 | 0.057 | 0.368 | 0.632 | 0.82 | 0.592 |
| q99 | 0.274 | 0.379 | 0.937 | 0.84 | 0.229 |
