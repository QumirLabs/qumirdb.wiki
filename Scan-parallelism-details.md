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

- *Lane*: one scan task reading a contiguous range of row groups; a source with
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
| `[scan] strategy = serial_read` | always, one serial split | never | `row_group_range` and `auto` are the same split |
| `[scan] tiny_input_rows = T` (default 0, off) and `R <= T` | always, one serial split | never | `BuildScanSplits` |
| a source without row-group metadata (not an `IScanMetadataSource`) | its original single source task | never | `ScanSplits` returns no split plan |
| every row group pruned (`G = 0`) | one empty source task | never | an engaged empty split plan |

Notes:

- Splits are contiguous ranges of `ceil(G / N)` row groups, so the actual lane
  count is `ceil(G / ceil(G / N))` and can be below `N`: 59 groups capped at 18
  give 15 lanes. Uneven row-group sizes still give uneven work.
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

Dynamic row-group assignment is a separate possible improvement for qdb. It
would help balance row-group work while keeping scan and shuffle lane counts
bounded. The current automatic mode keeps static ranges and chooses their
count from source size and downstream join fan-in.
