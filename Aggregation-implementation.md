# Aggregation implementation

The row layout parts are checked against [`5a4da2b`](https://github.com/QumirLabs/qumirdb/commit/5a4da2b5). Implementation reference checked against [`f5e786f`](https://github.com/resetius/qumirdb/commit/f5e786f35ed95cdaa452eeaf31da5bca18071771). Fundamental explanations remain in [docs/arch](https://github.com/resetius/qumirdb/tree/master/docs/arch).

## Generated and runtime entrypoints

[compiler.cpp](https://github.com/resetius/qumirdb/blob/f5e786f35ed95cdaa452eeaf31da5bca18071771/qdb/kernel/compiler.cpp) calls
`BuildGenericAggregateFusedProgramAst` from [lib.cpp](https://github.com/resetius/qumirdb/blob/f5e786f35ed95cdaa452eeaf31da5bca18071771/qdb/kernel/lib.cpp).
The generated program exports `agg_dispatch` and `agg_finish_rowset` together.
It is not two separately JIT-compiled update/finalize modules.

```text
agg_dispatch(table, batch, arg, op) -> i64
agg_finish_rowset(table, output) -> i64
```

| op | Operation | arg |
|---:|---|---|
| 0 | Initialize | Power-of-two capacity, at least 8 |
| 1 | Update batch | Unused |
| 2 | Destroy | Unused |
| 3 | InitRows | Groups the row layout's entries are sized for; only for kernels with a row layout |
| 4 | SwitchToRowsAt | Groups at which a growing swiss table moves to rows instead of rehashing |
| 5 | ExpectRowGroups | Groups the move sizes the entries for, when that is more than twice the groups moved |

Ops 3 to 5 exist only in kernels that have a row layout (`spec.AggregateRowLayout`,
set by `AggregateMayUseRowLayout`); any other kernel returns 0 for them and leaves
the table as it is. The row layout is in
[aggregation_rows.oz](https://github.com/QumirLabs/qumirdb/blob/5a4da2b5/qdb/kernel/aggregation/aggregation_rows.oz)
on the shared [row_table.oz](https://github.com/QumirLabs/qumirdb/blob/5a4da2b5/qdb/kernel/row_table.oz).
Its design, bound and settings are in
[Adaptive aggregate hash table](Adaptive-aggregate-hash-table).

`TAggregateProcessor(kernels, plan)` in [aggregate_exec.cpp](https://github.com/resetius/qumirdb/blob/f5e786f35ed95cdaa452eeaf31da5bca18071771/qdb/exec/aggregate_exec.cpp)
defers initialization, feeds selected batches, and invokes output finalization.
Kernel-owned output uses `DestroyKernelOwnedRowSet`. It must not retain pointers
into the destroyed table arena.

## Table layout

The external `HashTable` is 304 bytes (256 on wasm32). It is defined in
[qumirdb.cpp](https://github.com/resetius/qumirdb/blob/f5e786f35ed95cdaa452eeaf31da5bca18071771/qdb/modules/qumirdb.cpp) and mirrored by the processor.

| Field | Storage |
|---|---|
| Keys | Probe keys |
| Ctrl | Control bytes, replacing the former probe-distance array |
| SlotId | Stable dense slot for each probe entry |
| GroupKeys | Dense keys |
| AggBuffers | Reducer-specific state arrays |
| OwnedBlocks / OwnedBlockCount / OwnedBlockCapacity | Arena registry |
| Capacity / Size | Table capacity and group count |
| NumAggs / NumKeys / KeySize | Reducer/key layout metadata |
| RowArena / RowTable / RowScratch | Row layout: the arena of rows, the table of entries and the lookup scratch, all zero while the table is swiss |
| RowSwitchGroups / RowExpectedGroups | Op 4 and op 5 arguments |
| RowRebuilds / RowMovedFromSlots | Instrumentation: the move counts once, then each rebuild of the entries; the slots the table moved from |

[swiss_group.oz](https://github.com/resetius/qumirdb/blob/f5e786f35ed95cdaa452eeaf31da5bca18071771/qdb/kernel/aggregation/swiss_group.oz) selects portable
SWAR, ARM NEON, or SSE2 group matching. SSE2 uses 16 slots; portable/NEON use 8.
Growth happens above the 7/8 occupancy threshold. Historical `rh_` and
`robin_hood_` names remain in helpers even though probing uses control bytes.

## Key and reducer generation

[aggregate_key.cpp](https://github.com/resetius/qumirdb/blob/f5e786f35ed95cdaa452eeaf31da5bca18071771/qdb/kernel/aggregate_key.cpp) describes concrete scalar
or composite keys. [gen.cpp](https://github.com/resetius/qumirdb/blob/f5e786f35ed95cdaa452eeaf31da5bca18071771/qdb/kernel/gen.cpp) emits hashing, equality,
ownership, and typed reducer operations. Fixed-width, f64, string, nullable,
and supported BinInt/decimal values use their concrete representations;
reducers can read different argument columns.

The former fixed-i64-only, no-string, no-NULL limitations are obsolete. The old
field-by-field notes are preserved as historical material in
[the migration archive](Architecture-implementation-archive).

## Parallel selection

Defaults are in [settings.h](https://github.com/resetius/qumirdb/blob/f5e786f35ed95cdaa452eeaf31da5bca18071771/qdb/scheduler/settings.h).
`ShouldUsePartialAggregate` requires ordinary grouping, usable input/group
statistics, at least 1,048,576 input rows, and at least an 8x predicted reduction.
`[aggregate] partial = false` disables that selection. `ShouldCascadeGlobalAggregate`
chooses the separate global partial/gather/combine path: `cascade_global = auto`
(the default) takes it over more than one input lane when the estimated input rows
reach `partial_min_input_rows`, `true` and `false` force it on or off.

### Which aggregate takes which parallel plan

The rules of `LowerAggregate` in `qdb/scheduler/plan_lowerer.cpp` (master after PR #390,
commit `ed0cedc8`). `N` is the number of input lanes (scan splits under the threaded
scheduler, carried through filters and projects; a grouped aggregate below yields its
partition count). Row and NDV estimates are the optimizer's `Stats_` of the aggregate input.

| Aggregate | Condition | Plan |
|---|---|---|
| Any, `N <= 1` (single scheduler, one scan split, single-lane input) | always | one aggregate task; `partial` and `cascade_global` do not apply |
| Grouping sets (`ROLLUP`, `CUBE`, `GROUPING SETS`), `N > 1` | always, no setting | `partial[N] -> hash-shuffle by (__grouping_id__, keys) -> combine[P]`; with only the empty set, `partial[N] -> gather -> combine[1]` |
| Global (no `GROUP BY`; key `__group__`), `N > 1` | `cascade_global = true` | `partial[N] -> gather -> combine[1]` (connections `aggregate-cascade-input`, `aggregate-cascade-gather`) |
| | `cascade_global = false` | `gather(N -> 1) -> aggregate[1]`: one task folds every lane |
| | `cascade_global = auto` (default): estimated input rows `>= partial_min_input_rows` (1,048,576) | cascade |
| | `auto`: below the bound or no estimate | gather |
| Grouped (`GROUP BY`), `N > 1` | `partial = true` (default) **and** input row estimate **and** NDV for every key **and** rows `>= partial_min_input_rows` **and** estimated groups `<= rows / partial_min_reduction_factor` (8x) | `partial[N] -> hash-shuffle by keys (N -> P) -> final[P]` (connections `aggregate-partial-input`, `aggregate-repartition`) |
| | otherwise (`partial = false`, no statistics, small input, little reduction) | `hash-shuffle by keys (N -> P) -> aggregate[P]`: no partial, every partition owns complete groups (`aggregate-shuffle-input`, `aggregate-repartition`) |

Derived shapes follow the same rows:

- `SELECT DISTINCT` is a grouped aggregate without functions: grouped rule.
- `count(distinct x)` is an inner dedup aggregate grouped by `(keys, x)` with no functions
  (grouped rule, groups estimated as the NDV product) and an outer aggregate over its
  output: global rule when there is no `GROUP BY` (the dedup's `P` lanes are its `N`),
  grouped rule otherwise. Mixed `DISTINCT` and plain functions use the same two levels.

`P`, from `ChooseAggregatePartitionCount`: an explicit `[shuffle] partitions` wins; else
`min(N, max(workers / 2, 1))`, widened up to `min(N, workers)` (about 1,048,576 groups per
partition) when every key is fixed-width (integer, float, bool, decimal), statistics exist
and the input has at least `2 * workers * 1,048,576` rows; `[shuffle] max_partitions` caps
it. Grouping sets use the join partition count: `[shuffle] partitions` or `min(N, max(workers / 2, 1))`.

PR #387 (open) adds a run-time partial decision for keys without statistics
(`partial_sample_rows`, `partial_max_groups`); the table above describes master without it.

### Bound sweep for the global cascade (2026-10-29)

Where the global cascade starts to pay off on a warm JIT cache. One Parquet
file of 16,777,216 rows in 128 row groups, written by DuckDB v1.5.6:

```sql
COPY (SELECT (random()*1e9)::BIGINT AS i, random() AS f, random() AS u,
             md5(random()::VARCHAR)[1:16] AS s FROM range(16777216))
TO 'sweep.parquet' (FORMAT PARQUET, ROW_GROUP_SIZE 131072);
```

`WHERE u < X/16777216` leaves X rows for the aggregate, so both arms scan the
same data and differ only in the fold: `--aggregate:cascade_global=false`
(gather into one task) against `true` (partial, gather, combine). Build
`2bb97852` of PR #390, default scheduler (18 workers) and scan split, one JIT
cache per arm, one warm-up run per cell, then seven timed rounds with the arms
alternated; the cells are **medians** of processing time in ms (`--timing`,
compilation excluded). Rows were identical between the arms except the last
digits of the `avg(f)` double, which vary from run to run within one arm too.

| X rows | `count(*)` false / true | `sum(i), avg(f), min(f), max(i)` false / true | `min(s), max(s)` false / true |
|---|---|---|---|
| 65,536 | 18.3 / 11.3 | 27.7 / 25.1 | 35.5 / 32.5 |
| 131,072 | 22.1 / 11.3 | 31.7 / 24.8 | 41.9 / 33.3 |
| 262,144 | 24.6 / 12.0 | 36.3 / 26.4 | 44.2 / 33.2 |
| 524,288 | 15.5 / 11.4 | 25.7 / 25.7 | 35.6 / 33.6 |
| 786,432 | 16.4 / 11.6 | 26.3 / 24.8 | 34.5 / 33.5 |
| 1,048,576 | 17.1 / 11.4 | 26.8 / 25.1 | 34.3 / 33.7 |
| 1,572,864 | 19.5 / 11.9 | 29.4 / 24.9 | 38.6 / 33.7 |
| 2,097,152 | 21.5 / 11.8 | 31.6 / 24.9 | 42.8 / 33.8 |
| 4,194,304 | 31.9 / 12.3 | 45.4 / 26.2 | 64.9 / 35.8 |

Reading: the cascade is never slower; below 1 Mi rows it saves 0–12 ms and the
saving is about the same for the cheap `count(*)` and the string fold, so the
serial tail of the single gather task (consuming the gathered batches after the
lanes finish) dominates over the per-row fold cost. Above 2 Mi rows the saving
grows with the input. The gather arm is slower at 128 Ki–256 Ki rows than at
512 Ki in all three shapes; this was not investigated. A cold cache compiles the
partial and combine programs (about +0.13 s of LLVM time on ClickBench q2 and
TPC-H SF10 Q6), more than any warm saving below several Mi rows, which is why
`auto` keeps the 1 Mi bound shared with the grouped partial aggregate.
