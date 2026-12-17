Superseded by [[Pipeline kernel|Pipeline-kernel]] (implemented in #1085).

This page estimates the gain of the design in [[Kernel fusion pipeline state|Kernel-fusion-pipeline-state]]. It is analysis only, at origin/master 6bd6ba61, made on 2026-12-12.

"Pipeline fusion" here means execution-level fusion. `BuildFusedProgram` (qdb/kernel/finalize_fused.h) is compile-level fusion: it links a query's stage kernels into one module and keeps every task boundary. docs/arch/kernel-compilation-phases.md says the same.

**Verdict:** not as a general redesign now.
- At SF1, fusion can remove about 4% of TPC-H and 6–8% of TPC-DS execution CPU.
- Warm-cache JIT is 7–10× the execution time.
- Until scan lanes are morsel-driven, fusion risks wall time.
- One shape pays off: a partitioned join probe feeding its consumer (DS q78, q67, H q9).

## Setup

- **Build and machine:** Release build with `-DQDB_LLVM_LINK_SHARED=ON`, on an M5 Pro (6 Super + 12 Performance cores, 18 workers by default).
- **Data:** TPC-H `pq1_decimal` and TPC-DS `pq1`, with a warm JIT cache.
- **Timing:** exec is the "Returned … in" wall time, and CPU is process CPU during execution.
  - Single queries ran in ABBA order (threaded vs `--scheduler:mode=single`), n=16 per configuration.
  - The suites ran one ABBA round, n=2.
- **Profiles:** taken with `sample` at 1 ms. JIT frames are attributed to the nearest named host frame.
- **Instrumented runs** were used only for counts, since instrumentation distorts timing (q1 goes from 27 to 101 ms).
- **Raw outputs and scripts:** `/Volumes/CORSAIR/Projects/bench-stand-runs/fusion-estimate-2026-12-12`.

## Task boundaries today

"Streaming" connections link two streaming operators, and fusion could remove them. Exchanges and breaker outputs stay.

| Query | Task nodes / executions | Streaming conns : pushes | Exchange pushes | Streaming share of pushes | Removable chains |
|---|---|---|---|---|---|
| H q1 | 50 / 424 | 4 : 90 | 18 | 73% | lineitem source→filter→project→partial agg |
| H q3 | 75 / 1355 | 14 : 210 | 62 | 73% | source→RF→filter→shuffle; join→project→partial agg |
| H q5 | 103 / 1742 | 25 : 250 | 114 | 67% | source→RF→shuffle; join→RF→shuffle; join→project→shuffle |
| H q9 | 92 / 1330 | 20 : 246 | 144 | 61% | source→RF→shuffle; join→project→shuffle; join→join |
| H q18 | 125 / 1587 | 14 : 124 | 177 | 36% | source→partial agg; source→RF→shuffle; join→agg |
| DS q3 | 40 / 334 | 10 : 42 | 33 | 51% | store_sales source→RF→shuffle; join→shuffle |
| DS q42 | 44 / 375 | 12 : 58 | 33 | 59% | as q3, plus join→RF→shuffle |
| DS q67 | 97 / 2109 | 15 : 238 | 211 | 46% | join→shuffle; join→project→partial agg |
| DS q78 | 94 / 3157 | 34 : 768 | 179 | 80% | join→RF, RF→shuffle, join→join, join→filter→project→top-sort |

- **Pushes are few:** tens per boundary, with Parquet batches of 262144 rows.
- **Little data crosses post-filter boundaries,** because runtime filters cut most rows before the first exchange. Lineitem drops from 6M rows to 583K in q3 and to 63 in q18.

## Cost of the boundaries (threaded; columns from Scan on are % of execution CPU)

| Query | Exec wall ms | CPU ms | JIT ms | Scan | Shuffle | Join gather | Sched + queue | Alloc/memset/release | Project JIT |
|---|---|---|---|---|---|---|---|---|---|
| H q1 | 27.4 | 232 | 123 | 59 | 0.1 | 0 | 1.6 | 1.0 | 3.6 |
| H q3 | 35.9 | 196 | 179 | 59 | 4.5 | 0.6 | 3.5 | 0.6 | 0 |
| H q5 | 31.2 | 188 | 285 | 60 | 5.7 | 3.0 | 9.8 | 0.9 | 0 |
| H q9 | 57.3 | 321 | 298 | 49 | 11.9 | 7.9 | 2.6 | 0.8 | 0.8 |
| H q18 | 33.1 | 176 | 289 | 49 | 6.6 | 0 | 4.4 | 0.4 | 0 |
| DS q3 | 18.9 | 70 | 231 | 75 | 3.3 | 0.1 | 3.9 | 0.5 | 0 |
| DS q42 | 20.2 | 77 | 232 | 68 | 4.6 | 1.4 | 5.3 | 0.6 | 0 |
| DS q67 | 81.0 | 541 | 398 | 11 | 12.7 | 9.0 | 2.1 | 0.4 | 0.2 |
| DS q78 | 49.1 | 451 | 388 | 31 | 16.9 | 18.0 | 3.3 | 1.1 | 0.9 |
| TPC-H (22) | 650–684 | 3750 | 4800–5100 | 57 | 7.0 | 1.9 | 3.0 | 1.0 | 0.8 |
| TPC-DS (103) | 3600–3610 | 19900 | 36000–40000 | 49 | 10.9 | 7.0 | 4.0 | 1.2 | 0.9 |

- **Queue hops are nearly free (about 0.1% of CPU).** "Sched" is mostly the `__ulock_wake` from `WorkAvailable_.release()` on every `Schedule` (threaded_scheduler.cpp). In single-threaded mode it is about 0.1%.
- **Parquet decode dominates.** Threaded mode costs 17–63% more CPU than single-threaded, mostly from shuffles, wakeups and slower cores.
- **Microbenchmark:** synthetic filter→project→partial aggregate over 6M rows.

  | Variant | ns/row |
  |---|---|
  | materialized, new buffers | 2.27–2.49 |
  | materialized, reused buffers | 2.14–2.31 |
  | fused | 1.54–1.66 |

  Batch size made no difference. The saving is about 2% of q1 CPU.

## Expected gain (% of execution CPU)

| Variant | H q1 | H q3 | H q5 | H q9 | H q18 | DS q3 | DS q42 | DS q67 | DS q78 | TPC-H | TPC-DS |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Queue hops only | 1.2 | 2.6 | 6.5 | 1.6 | 1.6 | 2.0 | 3.1 | 1.0 | 2.6 | 1.8 | 2.4 |
| Pipeline fusion, expected | 3.1–4.0 | 3.4–3.6 | 8.3–9.2 | 5.0–7.6 | 1.9 | 2.5 | 4.1–4.6 | 4.1–6.8 | 9.3–15.0 | 3.6–4.3 | 6.0–8.3 |
| Ceiling | 6.2 | 4.7 | 13.7 | 12.1 | 4.8 | 4.5 | 7.3 | 11.6 | 23.3 | 6.7 | 13.2 |

- **"Pipeline fusion, expected"** is the hops plus alloc, 25–50% of project JIT, and 30–60% of join gather. The project and join factors come from a model, not a measurement.
- **At SF1 that is about 25–30 ms of TPC-H exec and 0.2–0.3 s of TPC-DS exec.** A 5% JIT increase from bigger fused functions would cost more than this whole gain.
- **SF100 is not measured.** Builds no longer fit in cache there, and vectorized probes hide misses better than tuple-at-a-time code (T. Kersten et al., "Everything You Always Wanted to Know About Compiled and Vectorized Queries But Were Afraid to Ask", PVLDB 11(13), 2018, doi:10.14778/3275366.3275370).

## Risks

| Area | What breaks |
|---|---|
| Pipeline parallelism | Spare workers now run the operators downstream of the scan lanes. A fused pipeline runs on its lane only: with 6 workers (= the scan lanes), q1 is +32% and q18 +12% wall. Fusion needs morsel-driven dispatch with lane count independent of row groups first (V. Leis et al., "Morsel-Driven Parallelism", SIGMOD 2014, doi:10.1145/2588555.2610507). |
| Probe cursor | Every join level must suspend inside its match chain, without re-raising deferred row errors or double-counting into the sink. A full shuffle partition and the runtime filter build's storage requests are forced yields. |
| Build sharing | Most joins are partitioned, so probe pipelines start at a shuffle output. A lane-shared build needs #952. Outer, semi and anti builds are not read-only, and the symmetric join cannot be a probe pipeline. |
| Runtime filters | A fused probe starts only after the filter is published, which loses the scan/build overlap. |
| Instrumentation | Per-node CPU cannot be split inside one loop without timers, and rows need generated counters. `materialized_bytes` loses meaning, and stats goldens change. |
| Compile time | The query module is recompiled every time, and fused functions are larger. In the VM every IR temp takes a register slot. |
| Browser | Plan export forces the symmetric join, so the browser would keep an unfused path: two execution paths. |

## Recommendation

1. **Cheaper levers first:**
   - wake workers only when some are idle (up to 1.6–9.8% CPU, which covers all of the queue-hops gain);
   - reuse project buffers and skip the zero-fill;
   - Parquet decode (49–75%) and shuffle (4–17%) matter more than any boundary.
2. **Do not start with scan→filter→project→partial aggregate.** It gains 2–4% CPU and risks −30% wall until lanes are morsel-driven.
3. **If fusion is pursued,** prototype a partitioned probe pipeline: shuffle output → row-join probe → filter/project/RF probe → shuffle scatter or partial aggregate. Its build is per partition, so it does not need #952. It removes the double materialization of join gather and scatter.
4. **Decision measurement:**
   - q78, q67, q9 and the full TPC-DS suite at SF10 and SF100, in ABBA order with an A/A control;
   - exec wall and CPU, plus warm JIT and VM compile time.
   - Go only if TPC-DS SF100 exec improves by at least 5% and the JIT increase stays below the gain.
