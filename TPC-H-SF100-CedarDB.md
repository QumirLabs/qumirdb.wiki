# TPC-H SF100: CedarDB, DuckDB and QumirDB on one x86 host

One run of the 22 TPC-H queries at SF100 in CedarDB, DuckDB and QumirDB, and two questions about it: what CedarDB
keeps in memory between queries, and what the same data costs QumirDB when it sits in the OS page cache as Parquet.
Context: [Scan fusion](Scan-fusion), [TPC-H decimal data](TPC-H-decimal-data).

## Setup

| Item | Value |
|---|---|
| Date | 2026-12-25 |
| Machine | Ryzen AI Max Pro 385, 8 cores / 16 threads, 64 GB, NVMe, Ubuntu 26.04 |
| QumirDB | master `a6b10970`, Release, LLVM kernels, default settings |
| DuckDB | 2.0.1, 16 threads |
| CedarDB | v2026-12-21 Community Edition, `memorysize` 42G (leaves room for other services), the rest default |
| Data | `decimal/pq100`: `DECIMAL(15,2)` as `INT64`, ZSTD, 26 GB; the CedarDB database made from it with `create table as`, no keys: 27 GB |
| Method | 3 rounds, order of the engines reversed every second round, best per query; one process per query; Parquet files read into the page cache before each QumirDB, DuckDB and CedarDB-on-Parquet pass |
| Query text | the same for all engines |

| Column | What it is |
|---|---|
| CedarDB own, hot | own storage, best of executions 2 to 4 in one process, execution time |
| CedarDB own, first | own storage, execution 1 in a new process: the columns come from disk |
| CedarDB on Parquet | views on the Parquet files, best of 2 executions, execution time |
| qdb exec | execution time, without planning and kernel compilation |
| qdb process, DuckDB process | wall time of the process |

## Times, seconds

| Query | CedarDB own, hot | CedarDB own, first | CedarDB on Parquet | qdb exec | qdb process | DuckDB process |
|---|---:|---:|---:|---:|---:|---:|
| Q1 | 0.542 | 0.928 | 1.513 | 1.636 | 2.275 | 1.652 |
| Q2 | 0.068 | 0.212 | 0.528 | 0.663 | 1.892 | 0.449 |
| Q3 | 0.869 | 1.128 | 2.126 | 1.565 | 2.320 | 1.655 |
| Q4 | 0.995 | 1.371 | 1.538 | 0.835 | 1.509 | 0.836 |
| Q5 | 1.056 | 1.526 | n/a | 1.794 | 2.782 | 1.641 |
| Q6 | 0.071 | 0.764 | 0.936 | 0.662 | 0.842 | 0.773 |
| Q7 | 0.606 | 1.322 | 3.803 | 1.823 | 2.864 | 1.689 |
| Q8 | 0.421 | 1.472 | 5.658 | 1.727 | 2.868 | 1.917 |
| Q9 | 3.688 | 4.504 | n/a | 4.598 | 5.819 | 3.629 |
| Q10 | 1.332 | 2.092 | 2.148 | 2.447 | 3.409 | 1.908 |
| Q11 | 0.238 | 0.366 | 0.388 | 0.384 | 1.211 | 0.365 |
| Q12 | 0.315 | 0.914 | 1.547 | 0.931 | 1.620 | 0.882 |
| Q13 | 4.304 | 4.938 | 5.009 | 2.287 | 2.902 | 3.109 |
| Q14 | 0.189 | 1.266 | 1.130 | 0.992 | 1.555 | 1.206 |
| Q15 | 0.131 | 1.072 | 1.001 | 1.118 | 1.768 | 1.131 |
| Q16 | 0.442 | 0.542 | 0.789 | 0.648 | 1.679 | 0.553 |
| Q17 | 0.215 | 0.933 | n/a | 1.273 | 2.000 | 1.382 |
| Q18 | 0.853 | 1.497 | 2.198 | 2.770 | 4.029 | 2.828 |
| Q19 | 0.080 | 1.079 | 1.241 | 1.080 | 1.598 | 1.127 |
| Q20 | 0.204 | 1.322 | 1.683 | 0.901 | 1.781 | 1.180 |
| Q21 | 1.859 | 2.567 | 11.969 | 2.817 | 3.892 | 3.030 |
| Q22 | 0.359 | 0.437 | 0.485 | 0.907 | 1.588 | 0.591 |
| **Sum** | **18.8** | **32.3** | **45.7** (19 queries) | **33.9** | **52.2** | **33.5** |
| Sum of the queries that run everywhere | 13.9 | 25.3 | 45.7 | 26.2 | 41.6 | 26.9 |

- Rounds differ by 4% or less in every column.
- n/a: Q5, Q9 and Q17 stop with `Working memory is exhausted`. This is the 42G limit of this run (up to 32 GB of work
  memory), not a missing feature. They were not tried with a larger limit.

## What CedarDB keeps in memory

It keeps the columns, compressed. It does not keep results, plans or hash tables. One process, own storage, seconds:

| Query | First time | Same text again | New dates and constants |
|---|---:|---:|---:|
| Q1 | 0.922 | 0.530–0.533 | 0.510–0.531 |
| Q3 | 1.045 | 0.871–0.953 | 0.901–0.905 |
| Q6 | 0.059 | 0.058–0.059 | 0.059 |
| Q9 | 4.472 | 3.724–3.765 | 3.698–3.710 |
| Q14 | 0.184 | 0.181–0.185 | 0.178–0.186 |
| Q18 | 3.663 | 1.573–2.293 | 0.867–0.940 |

- Q6 and Q14 are at full speed the first time the process sees them: earlier queries had already loaded their columns.
- New constants cost nothing, although Q3 must build a new hash table for them.
- `\layout` reports all 600,037,902 rows of `lineitem` as compressed, in blocks of 2^18 rows.
- Q6 reads 5.0 bytes per row from DRAM. Its four columns take 28 bytes per row as plain values.
- Not explained: Q18 speeds up over several executions, also with new constants.

## What the same data costs QumirDB

Q6 needs about the same number of stored bytes in both engines. The difference is the work to use them.

| Query | Engine | Seconds | DRAM read, GB | CPU, s | Instructions, 10^9 |
|---|---|---:|---:|---:|---:|
| Q1 | CedarDB own, hot | 0.534 | 6.7 | 8.4 | 103 |
| | qdb | 1.878 | 21.9 | 24.9 | 305 |
| Q3 | CedarDB own, hot | 0.898 | 14.1 | 14.0 | 19 |
| | qdb | 1.680 | 53.8 | 24.0 | 188 |
| Q6 | CedarDB own, hot | 0.057 | 3.0 | 0.9 | 2 |
| | qdb | 0.670 | 10.5 | 10.5 | 116 |
| Q9 | CedarDB own, hot | 3.704 | 74.6 | 57.8 | 68 |
| | qdb | 4.688 | 198.2 | 66.0 | 323 |
| Q13 | CedarDB own, hot | 4.296 | 55.4 | 67.7 | 54 |
| | qdb | 2.342 | 71.3 | 34.8 | 212 |
| Q14 | CedarDB own, hot | 0.174 | 5.6 | 2.6 | 3 |
| | qdb | 1.107 | 23.7 | 15.1 | 153 |
| Q19 | CedarDB own, hot | 0.065 | 3.2 | 1.0 | 7 |
| | qdb | 1.109 | 26.0 | 17.2 | 165 |

DRAM read is `l2_fill_rsp_src.dram_io_near` × 64 bytes. The qdb rows count the whole process, with planning and compilation.

Where the CPU time of qdb goes, percent of samples:

| Query | Copied from the page cache, GB | ZSTD | Parquet decode | OS kernel | Query kernels | Other |
|---|---:|---:|---:|---:|---:|---:|
| Q1 | 4.1 | 24 | 19 | 3 | 46 | 5 |
| Q6 | 3.7 | 55 | 22 | 10 | 7 | 7 |
| Q14 | 5.7 | 50 | 14 | 10 | 11 | 19 |
| Q19 | 5.7 | 47 | 21 | 10 | 9 | 17 |

- The page cache holds ZSTD pages. Every query copies, decompresses and decodes them again, and keeps nothing.
- In Q6 the filter and the sum are 7% of the CPU time. ZSTD, decoding and the OS kernel are 87%.
- Q6 in qdb is limited by the CPU, not by memory: 10.5 GB in 0.67 s is 16 GB/s, and the cores of this host can read about 60 GB/s.
  CedarDB reads 53 GB/s in Q6, close to that limit.
- Q13 is the opposite case: qdb needs half of the CPU time of CedarDB.

## Answers

Checked against DuckDB: exact values, any order among equal sort keys.

| Engine | Result |
|---|---|
| CedarDB on Parquet | all 19 queries that ran are right |
| CedarDB own | 21 of 22 are right; Q22 misses one customer |

Q22, country 29: 91123 customers in CedarDB, 91124 in DuckDB, QumirDB and CedarDB on Parquet. The missing customer
(`c_custkey` 3816516) has a balance of 4998.77, and the average it is compared with is 4998.769056…, so it belongs in the answer.
The average itself is right. A strict comparison `column > (subquery)` or `column < (subquery)` in a scan of own storage
loses the rows equal to the threshold rounded to the scale of the column: `>` when it rounds up (1.666… to 1.67), `<` when it
rounds down (1.333… to 1.33). `>=`, `<=`, a literal threshold and `column - (subquery) > 0` gave right answers.
It repeats in a new database with 16 rows:

```sql
create table a(v numeric(15,2));
insert into a values (1.00), (2.00), (2.00);  -- avg(v) = 1.666...
create table t as
  select i as id, cast(1.60 + (i % 16) * 0.01 as numeric(15,2)) as v from generate_series(1, 16) g(i);
select count(*) from t where v >  (select avg(v) from a);      -- 8, the right answer is 9
select count(*) from t where v - (select avg(v) from a) > 0;   -- 9
```
