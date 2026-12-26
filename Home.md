Welcome to the qumirdb wiki!

## Development

- [Settings reference](Settings-reference) — the ini config: sources and their order, every section and key with its type, default and meaning.
- [SQL query regression tests](SQL-regression-tests) — suite manifests, table fixtures, statistics, plans, results, and canonization.
- [Fuzzing](Fuzzing) — the libFuzzer targets of the SQL pipeline, local runs, and the nightly ClusterFuzzLite job with its issue gate (PR #589).
- [TPC-H decimal data (SF1, SF10)](TPC-H-decimal-data) — the `DECIMAL(15,2)` Parquet variant under `~/Projects/tpch/decimal`, how it was made, and the DuckDB references for it.
- [New decorrelation pipeline (in development)](Decorrelation-pipeline) — the new builder in `qdb/plan/build/`, dependent joins and outer references, `--optimizer:decorrelation=new`, status and next steps.
- [HOP windows (in development)](HOP-windows) — `HOP(input, time, slide, size [, offset])`: what is merged, the per-window semantics (the window is the first key of an aggregate), what is refused for now, and the steps (optimizer, task graph and window names merged; watermarks in progress: lanes carry them, kernels next).
- [Kafka tables (in development)](Kafka-tables) — a topic as a `qdbd` table: the `.kafka` file, the `raw` codec, the Kafka actor, and reads without an end.
- [Stream correctness plan (proposed)](Stream-correctness-plan) — event-time disorder bound, late rows, idle partitions, duplicate keys, progress in the answer and a synthetic stream source, after the watermarks plan.
- [Chunked results (in development)](Chunked-results) — `qdbd` streams `/api/run` answers as HTTP chunks with backpressure; timing headers and trailers, and errors after the headers (PR #1212).
- [Scan fusion and windowed scans](Scan-fusion) — #1206 (merged): a Parquet scan lane runs inside the pipeline that reads it and decodes its batch one cache-sized window at a time; before and after on q6, the output sink, the per-window runtime filter, the window pool, measurements, caveats and next steps.
- [Float32 engine plan](Float32-engine-plan) — REAL (Parquet FLOAT) as a 4-byte `f32` through the engine: SQL rules now and after (PostgreSQL, with DuckDB differences), and six PR stages.
- [Window functions: parallelism inside a partition (in development)](Window-parallelism) — issue #324: when the hash scheme by `PARTITION BY` is enough, the range scheme with sampled splitters and carries, what crosses a range boundary per function, and the PR stages.
- [Browser Parquet column reader in oz (plan)](Browser-Parquet-reader-plan) — column chunk bytes from OPFS straight into the wasm arena, pages decoded in oz; decisions, the Chrome probe, and the PR steps.
- [Kernel runner: LLVM and Qumir VM backends (plan)](Kernel-runner-VM-plan) — issue #109: what blocks kernels on the Qumir VM, the minimal Qumir API, per-call VM instances, and six PR stages.
- [Qumir VM performance on query kernels](Qumir-VM-performance) — TPC-H SF1 profile of the VM backend, measured speedups (register windows, IR passes) and the next steps.
- [TPC-H SF10 on REAL (f32)](TPC-H-SF10-REAL-f32) — exec time of `float`, `double` and `decimal` data in QumirDB and DuckDB, correctness against DuckDB, the q6 boundary.
- [TPC-H SF100: CedarDB, DuckDB and QumirDB](TPC-H-SF100-CedarDB) — one x86 host: times per query, what CedarDB keeps in memory between queries, what Parquet in the page cache costs QumirDB, and a wrong Q22 answer in CedarDB.
- [TPC-DS SF100: CedarDB, DuckDB and QumirDB](TPC-DS-SF100-CedarDB) — the same host: 103 queries, sums and times per query, where QumirDB loses most, and the answers.
- [CedarDB: strict comparison with an aggregate loses rows](CedarDB-Q22-rounding-bug) — the wrong Q22 answer at SF100: a 16-row example, what is affected, version, data and query parameters for a report.
- [TPC-H SF10 investigation (2026-11)](TPC-H-SF10-investigation-2026-11) — working notes on the QDB vs DuckDB execution gap, per-query findings and optimizer ideas from the `optimizer-experiments` branch.
- [Lean proofs](Lean-proofs) — what QumirLabs/qumirdb-lean proves, component by component: the theorems, the oz code or C++ model and commit each covers, the assumptions, and how the nightly dump check ties them to qumirdb.
- [Demo Lab engine entry points](Demo-Lab-engine-entry-points) — what master offers a demo wrapper or a future SDK: SQL text and literals, SQL AST, s-expression plans and `--plan-export`, sources, native UDFs, execution limits and errors, and the SQL coverage of the demo queries (stage 0 of the Demo Lab plan).

## Implementation and operations

- [Pipeline kernel](Pipeline-kernel) — merged in #1085: filters, projects and dict-decodes run with an aggregate sink as one kernel per task, in windows sized from the L2; the project loops and the error rule, unselected slots, the keyless global aggregate, string offsets, instrumentation, and what comes next.
Fundamental architecture remains in [docs/arch](https://github.com/resetius/qumirdb/tree/master/docs/arch).
Detailed formats, settings, source references, and operational recipes live here.

- [Optimizer implementation and diagnostics](Optimizer-implementation)
- [Aggregation implementation](Aggregation-implementation)
- [Join implementation](Join-implementation)
- [Sort implementation](Sort-implementation) — the radix sort of row ids: which sort each key type takes and its work slots, key arrays, skipped passes, NULL placement, and the float order of the comparators.
- [Top-sort prototype kernel (history)](Top-sort-history) — `top_sort.oz`: the code, how it appeared, and how the top-N grew from it.
- [Radix sort kernels (history)](Radix-sort-history) — the deleted radix sort wrappers and `sort_strings.oz`: how the key, the counting pass and the string prefix work, the code, and how the sort grew into today's row-id sort.
- [QumirDB hash join speedup](Local-join-speedup) — the salted pointer join table: before and after, the Q18 and q74 investigations, hash bits and JIT inlining.
- [An adaptive hash table for GROUP BY](Adaptive-aggregate-hash-table) — the row layout for large aggregates, chosen from estimates and at rehash: the problem, the measurements, the algorithm and the results.
- [Kernel compilation details](Kernel-compilation-details)
- [Scheduler implementation](Scheduler-implementation)
- [Operator instrumentation](Operator-instrumentation) — CLI components, counter semantics, task ownership and browser support.
- [Column value representation](Column-value-details)
- [Scan parallelism settings and comparison](Scan-parallelism-details)
- [Late materialization settings and lookup](Late-materialization-details)
- [Staged scan: when it applies and measurements](Staged-scan-details) — work in progress (PR #468).
- [Dictionary strings](Dictionary-strings) — DictString codes from the Parquet scan, the column rule, the decode stage, and why codes never cross a cut; on by default since #1060; steps 3 and 4 (dictionary tables, one code space per graph) merged in #1088.
- [Hash partitioning properties](Hash-partitioning-properties) — the partitioning each lowered operator derives, when a join, aggregate or window reads its input lane to lane, and which join side shuffles; work in progress (PR #874).
- [SQL expression pseudo-calls](SQL-expression-pseudo-calls)
- [Decimal arithmetic typing](Decimal-arithmetic-typing) — the result type of every operator with a DECIMAL operand, and how the product rule compares with DuckDB.
- [Rust toolchain and service setup](Rust-toolchain)
- [Historical implementation sections](Architecture-implementation-archive)
- [Prototype tests (history)](Prototype-tests-history) — the test-local C++ prototypes of the join and aggregate tables, window frame, scheduler and radix sort removed from `test/`, with links to the last commit that has them.
- [Huge pages and streaming buffers (Cortex-A76)](Huge-pages-and-streaming-buffers) — why glibc THP-backed batch buffers made q6 slower on the rpi5: measured counters, L2 set aliasing of same-offset 2 MiB columns, what is still a hypothesis, rules and an A/B checklist.
