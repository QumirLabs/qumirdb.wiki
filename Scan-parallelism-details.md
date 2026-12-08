# Scan parallelism settings and comparison

Implementation reference checked against [`f5e786f`](https://github.com/resetius/qumirdb/commit/f5e786f35ed95cdaa452eeaf31da5bca18071771); the lane and partition rules against [`5c5a48e8`](https://github.com/QumirLabs/qumirdb/commit/5c5a48e8e53e07871ef17c9bff2d92a6048cfefe). Fundamental explanations remain in [docs/arch](https://github.com/resetius/qumirdb/tree/master/docs/arch).

The default execution mode is threaded, with one worker per logical CPU reported
by `std::thread::hardware_concurrency()` (at least one if unknown). CLI execution
and native plan-export requests share these defaults. No scheduler flags are
needed; `[scheduler] mode` and `workers` remain explicit overrides.

## Which scan takes how many lanes

How `ChooseScanTaskCount` and `BuildScanSplits`
([scan_split.cpp](https://github.com/QumirLabs/qumirdb/blob/5c5a48e8e53e07871ef17c9bff2d92a6048cfefe/qdb/scheduler/scan_split.cpp),
called from `ScanSplits` in
[plan_lowerer.cpp](https://github.com/QumirLabs/qumirdb/blob/5c5a48e8e53e07871ef17c9bff2d92a6048cfefe/qdb/scheduler/plan_lowerer.cpp),
master `5c5a48e8`) size each source. Terms:

- *Lane*: one scan task reading a contiguous range of row groups (with morsels,
  PR #772, the lanes share their ranges; see [Morsel scans](#morsel-scans)); a source with
  `N` lanes feeds `N` lanes of the operators above it.
- `W`: `[scheduler] workers` (default: one per logical CPU, at least one). `G`: the
  row groups left after row-group pruning (`PruneRowGroups`, the row-group
  predicate). `R`: their rows. `B`: their bytes, the uncompressed bytes of the
  required columns when the required column set is known, else the row group's
  `total_byte_size`.
- `size_tasks = max(1, ceil(R / target_rows_per_task), ceil(B / target_bytes_per_task))`,
  with `[scan] target_rows_per_task` = 1,048,576 and `target_bytes_per_task` =
  67,108,864; a zero target drops that dimension, and missing sizes give 1.
- *Feeds a join*: a join is above the source in the plan (`SourcesFeedingJoins`,
  which also follows shared CTE materializations).

| Source | One lane | `N` lanes | Rule |
|---|---|---|---|
| Parquet source with row-group metadata, threaded scheduler, `[scan] max_tasks = 0` (default), a join above it | when `min(size_tasks, G, W) = 1` | `N = min(size_tasks, G, W)` | the worker cap limits the fan-in of the join's hash shuffle and its queues |
| the same, no join above it | when `min(size_tasks, G, 2 * W) = 1` | `N = min(size_tasks, G, 2 * W)` | extra lanes overlap the scan with the work above it |
| explicit `[scan] max_tasks = M` | `M = 1` (a serial scan) | `N = min(M, G)` | a cap for every source; sizes are not used, and `B` is not projected to the required columns |
| `[scheduler] mode = single`, or `W = 1` | always | never | `ChooseScanTaskCount` returns 1 |
| `[scan] strategy = serial_read` | always, one serial split | never | `auto` is the only other value |
| `[scan] tiny_input_rows = T` (default 0, off) and `R <= T` | always, one serial split | never | `BuildScanSplits` |
| a source without row-group metadata (not an `IScanMetadataSource`) | its original single source task | never | `ScanSplits` returns no split plan |
| every row group pruned (`G = 0`) | one empty source task | never | an engaged empty split plan |

Notes:

- Splits are contiguous ranges of `ceil(G / N)` row groups, so the actual lane
  count is `ceil(G / ceil(G / N))` and can be below `N`: 59 groups capped at 18
  give 15 lanes. With static ranges, uneven row-group sizes give uneven work.
- Filters and projects keep the lane count of their input; a lane count is
  recomputed only at a shuffle, gather or broadcast.
- `--verbose` prints `scan split: source=<alias> scan_tasks=auto max_tasks=<cap>
  tasks=<N> row_groups=<G> rows=<R> bytes=<B>` for every automatically sized
  source.
- These are initial heuristics, not a claim of optimality for every query.

## Scan lanes and join partitions

A hash-shuffled join can take `M_left` and `M_right` input lanes and produce `N`
join partitions. Each key maps to one output partition independently of its
source lane. The two shuffle connections create `(M_left + M_right) * N`
queues. Increasing scan lanes therefore increases graph and queue costs even
when `N` stays constant.

Automatic join partitioning (`JoinPartitions` in `plan_lowerer.cpp`) is
`N = max(1, min(max(M_left, M_right), max(1, W / 2)))`. `[shuffle] partitions`
overrides this count and may choose `N` larger than the input lane counts;
`[shuffle] max_partitions` caps it. A grouped aggregate takes its own count,
`ChooseAggregatePartitionCount` (see
[Aggregation implementation](Aggregation-implementation#which-aggregate-takes-which-parallel-plan)).
Scan sizing does not change this rule; size-based join partitioning would need a
separate estimate of build/probe work and partition memory.

### Partition count from estimated rows (PR #897, not merged yet)

PR #897 (issue #92) sizes the exchanges of windows and grouping sets, and the join under a grouping-sets partial, by the estimated rows of the stage they feed. Terms:

- `W`: the worker count (the plan width under `qdbd`).
- `N`: the input lanes of the exchange (for a join, the larger side).
- Floor: the lane-bound count `min(N, max(W / 2, 1))`, the only rule before the PR.
- Rows rule: `P = clamp(ceil(rows / 1,048,576), floor, W)` (`ChooseShufflePartitionCount`; 1,048,576 is the default scan-task grain). Without an estimate `P` is the floor. `[shuffle] partitions` wins and `[shuffle] max_partitions` bounds the result, as before.

| SQL construct | Partitions | Rows |
|---|---|---|
| Window, hash scheme by `PARTITION BY` or range scheme | rows rule | the window input; `UsesWindowRanges` compares the NDV with the same `P` |
| `GROUP BY ROLLUP / CUBE / GROUPING SETS`, the combine after the partial | rows rule | the aggregate input times the number of sets (`GroupingSetsRows`) |
| Plain grouped aggregate | unchanged: `ChooseAggregatePartitionCount` (see [Aggregation implementation](Aggregation-implementation#which-aggregate-takes-which-parallel-plan)) | |
| Equi-join under a grouping-sets partial, which runs on the join's lanes (through filters and projects) | rows rule | the rows that partial emits (`RowsOnJoinLanes`) |
| Any other equi-join, including one under a plain partial aggregate | floor | |

Why other joins keep the floor: a join does little work per row, and every partition adds output rowsets to each producer lane and producer lanes to the next exchange. On the Mac (`W = 18`, TPC-DS SF10) sizing every join by its rows cost q78 +13%, q80 +15%, q64 +6% against master, with no win elsewhere; forcing `P = 18` everywhere cost 15-28% on q78, q80, q64, q75, q74, q14_1. A plain partial aggregate on the join's lanes is cheap per row too: 8M rows joined into a 50-group aggregate ran 8% slower on 18 partitions than on the 8 scan lanes. The cap itself dates from 40e547b4 (no numbers kept); its known causes since then, the per-partition flush (#850) and the per-lane Bloom (#232), are fixed.

Plain grouped aggregates keep their rule. Sizing them by the rows of their exchange or by their groups, for any key type, cost ClickBench (100M rows, 18 workers) q10 +20%, q11 +32-67%, q14 +8-11%, q33/q34 +2-3% (string keys, the "mixed results" of b8d3e668 again) and TPC-H SF10 q13 +2.5% (rows rule), against ClickBench q12 -6% and q13 -7-13%.

PR #851 (on hold) is the earlier variant of the same scope: 2,097,152 rows per partition, and grouping sets by their input rows without the sets. The A/B numbers of #897 are in the PR.

## Morsel scans

Work in progress: PR #772, not merged yet. The idea is in `docs/arch/scan_parallelism.md` of that PR
(Leis et al., "Morsel-driven parallelism", SIGMOD 2014, doi:10.1145/2588555.2610507).

Terms:

- *Morsel*: a run of consecutive row groups of one split with at least `[scan] morsel_rows` rows
  (default 262,144, one batch of the Parquet reader, `set_batch_size(1 << 18)`); the last morsel of a split
  may be shorter. `BuildScanSplits` cuts them from the footer row counts (`TScanSplit::MorselEnds`).
- *Queue*: `TScanMorselQueue` (`qdb/scheduler/tasks/scan_morsels.h`), one per lowered source in each graph,
  keyed by `TScanMorselsSpec::Queue` in `TNodeTaskContext::ScanMorselQueues`. `MakeParquetScanTask` adds a lane's
  morsels while the graph is built; a lane takes the next one with one atomic cursor once the graph runs.
- `M`: the lanes of the source after row-group pruning.

| Scan | Static ranges (`morsel_rows = 0`) | Morsels (default) | Rule |
|---|---|---|---|
| One lane: serial split, `max_tasks = 1`, one row group, the single scheduler's default | the lane reads its split | the same, no queue | nobody to share with |
| `M >= 2` lanes, row groups of at least `morsel_rows` rows (TPC-H and TPC-DS SF100: 0.2-1M rows) | lane `i` reads range `i` | one row group per morsel; a lane takes the next morsel when it has read the last one | a morsel closes at `morsel_rows` rows |
| `M >= 2` lanes, small row groups (regression fixtures, files written with small groups) | lane `i` reads range `i` | consecutive groups of a range up to `morsel_rows` rows per morsel | batches stay as large as the reader makes them |
| qdbd, the lanes of a scan on several nodes | each node's lanes read their ranges | each fragment's queue holds the morsels of its own lanes only | balanced within a node; a node's share stays the static ranges of its lanes |
| Every row group pruned, or a source without row-group metadata | unchanged | unchanged | no split plan |

Notes:

- The queue is in lane order: the lanes start on neighbouring row groups of the first range and move through
  the file together, so reads stay sequential.
- Each morsel opens its own `TParquetSource` (the Arrow reader and the decimal column scans of its row groups):
  a batch never spans two morsels. Row locators for late materialization come from the morsel's row groups;
  the late lookup sorts locators and does not depend on which lane read a row.
- Row-group pruning runs at lowering, before the cut, so a pruned group is in no morsel. Runtime filters probe
  rows above the scan and are not affected by which lane reads them.
- `--verbose` prints `morsels=<K>` at the end of every `scan split:` line.
- Not done: stealing between nodes. Every qdbd node reads the same path, so a stolen morsel would be a local
  read on the thief; only the assignment would cross the network. One option is a dispenser that keeps the tail
  of every node's morsels and hands it to the fragment whose queue runs dry first, with one morsel per lane
  fetched ahead to hide the round trip. Without shared or replicated storage stealing means shipping rows, and
  cutting the static ranges by rows instead of by group count is the cheaper way to even out the node shares.

## DuckDB comparison

Inspected the local DuckDB checkout at commit
`044a04a7cd39e6e8235f756597ae42dde084e5e5` and checked the corresponding upstream
implementation. For one Parquet file, its source concurrency limit is the
number of row groups (at least one). Multiple files allow the scheduler's full
concurrency. The pipeline then applies source, intermediate-operator and sink
limits and caps the result at `threads`. It launches one pipeline task per
allowed thread. This path does not use projected bytes or a rows-per-task
threshold to choose the Parquet task count.

Row groups are assigned dynamically: a task receives the next group from the
shared file state and can request another after finishing. A larger work pool
therefore does not require a larger number of pipeline tasks. The relevant
code is
[ParquetMultiFileInfo::MaxThreads and ParquetReader::TryInitializeScan](https://github.com/duckdb/duckdb/blob/044a04a7cd39e6e8235f756597ae42dde084e5e5/extension/parquet/parquet_multi_file_info.cpp)
and
[Pipeline::TryGetMaxThreads and LaunchScanTasks](https://github.com/duckdb/duckdb/blob/044a04a7cd39e6e8235f756597ae42dde084e5e5/src/parallel/pipeline.cpp).

Native DuckDB tables have a size-based source limit:
`floor(total_rows / row_group_size) + 1`, followed by the same pipeline and
thread caps. The default native row-group size is 122,880 rows. They also assign
row groups dynamically rather than pinning a range to each task. See
[DataTable::MaxThreads](https://github.com/duckdb/duckdb/blob/044a04a7cd39e6e8235f756597ae42dde084e5e5/src/storage/data_table.cpp),
[the default row-group size](https://github.com/duckdb/duckdb/blob/044a04a7cd39e6e8235f756597ae42dde084e5e5/src/include/duckdb/storage/storage_info.hpp),
and
[RowGroupCollection::NextParallelScan](https://github.com/duckdb/duckdb/blob/044a04a7cd39e6e8235f756597ae42dde084e5e5/src/storage/table/row_group_collection.cpp).

DuckDB's ordinary in-memory hash join merges local build collections into one
hash table and probes that table concurrently. It does not use qdb's dense
graph of scan-to-join queues. Its initial radix partition count is 16 below
100 threads and 32 otherwise; these partitions are distinct from pipeline
tasks. For an external join, it can increase the radix bits when the largest
partition will not fit in the memory reservation, except in a heavily skewed
case. The repartition estimate aims at one quarter of the reservation per
partition. See
[PhysicalHashJoin::Finalize](https://github.com/duckdb/duckdb/blob/044a04a7cd39e6e8235f756597ae42dde084e5e5/src/execution/operator/join/physical_hash_join.cpp)
and
[JoinHashTable::SetRepartitionRadixBits](https://github.com/duckdb/duckdb/blob/044a04a7cd39e6e8235f756597ae42dde084e5e5/src/execution/join_hashtable.cpp).

PR #772 assigns row groups dynamically inside a node as well (see [Morsel scans](#morsel-scans)) and keeps
choosing the lane count from source size and downstream join fan-in.
