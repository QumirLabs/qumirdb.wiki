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

Since #991 every aggregate stage is a kernel on the stage ABI of #298. Its state and its loop are in
[state/aggregate.oz](https://github.com/QumirLabs/qumirdb/blob/master/qdb/kernel/state/aggregate.oz),
and `TKernelTask` runs it natively, `KernelTask` in the browser. The kernel creates
the table at its first call with input (or at the end of an empty one), adds each batch through `aggregate_dispatch` and
writes the output through `aggregate_finalize`. An output batch owns its memory
through an owner record and must not point into the table arena, which is freed.

## Table layout

The external `HashTable` is 304 bytes (256 on wasm32). It is defined in
[qumirdb.cpp](https://github.com/resetius/qumirdb/blob/f5e786f35ed95cdaa452eeaf31da5bca18071771/qdb/modules/qumirdb.cpp).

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

A key struct (`AggKey_*`, shared with the join key descriptor in
`join_key.cpp`) follows the C ABI, which is the layout qumir's type table and
LLVM share: each field is aligned to its size, `BinInt` (`struct (V i128)`) and
`i128` to 16, and the struct is as aligned as its widest field. So a nullable
decimal key is `valid_0` at 0, `key_0` at 16, 32 bytes; `(i32, decimal)` is
also 32 bytes with the decimal at 16. The host offsets and `key.Size` drive the
`Keys`/`GroupKeys` strides, the row layout's `KeyStride` and the join probe
scratch, so they must not deviate from the kernel's view
([#163](https://github.com/QumirLabs/qumirdb/issues/163) was a host layout of
`{16, 8}` for `BinInt`, fixed in
[#407](https://github.com/QumirLabs/qumirdb/pull/407)).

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

How `LowerAggregate` (`qdb/scheduler/plan_lowerer.cpp`, master after PR #390, commit
`ed0cedc8`) expands each SQL shape. *One stage*: a single aggregate program over the whole
input, gathered or hash-shuffled to it. *Two stages*: a parallel pre-aggregate (`partial`) on
every input lane, then the aggregate over its output. `N` is the number of input lanes (scan
splits under the threaded scheduler, carried through filters and projects); `P` is the
partition count chosen below. Row and NDV estimates are the optimizer's `Stats_` of the
aggregate input.

With `N <= 1` (single scheduler, one scan split, single-lane input) every shape is one
aggregate task without gather or shuffle; no setting applies. The rules below are for `N > 1`.

| SQL | One stage | Two stages | Rule |
|---|---|---|---|
| `SELECT agg(x) FROM t` (no `GROUP BY`) | `gather N->1 -> aggregate[1]` | `partial[N] -> gather -> combine[1]` | `[aggregate] cascade_global`: `true` two stages, `false` one; `auto` (default) two stages when the estimated input rows are `>= partial_min_input_rows` (1,048,576), else one (also when there is no estimate) |
| `SELECT k, agg(x) FROM t GROUP BY k` | `hash-shuffle by k, N->P -> aggregate[P]` (every partition owns complete groups) | `partial[N] -> hash-shuffle by k, N->P -> final[P]` | two stages when `[aggregate] partial = true` (default) **and** the input has a row estimate **and** an NDV estimate for every key **and** rows `>= partial_min_input_rows` **and** estimated groups `<= rows / partial_min_reduction_factor` (8); otherwise one stage |
| `SELECT DISTINCT k1, k2 FROM t` | as `GROUP BY k1, k2` | as `GROUP BY k1, k2` | an aggregate without functions: the grouped rule |
| `GROUP BY ROLLUP / CUBE / GROUPING SETS` | never | `partial[N] -> hash-shuffle by (__grouping_id__, keys), N->P -> combine[P]`; with only the empty set `()`: `partial[N] -> gather -> combine[1]` | always two stages, no setting |

Two-level shapes are two aggregates in the plan, and each level takes its own row:

- `SELECT count(DISTINCT x) FROM t`: an inner dedup `GROUP BY x` (grouped rule, groups
  estimated as `NDV(x)`), then an outer global aggregate over its `P` output lanes (global
  rule with `N = P`). Two to four stages in total.
- `SELECT k, count(DISTINCT x) FROM t GROUP BY k`: inner dedup `GROUP BY k, x` (grouped rule,
  groups estimated as `NDV(k) * NDV(x)`), outer `GROUP BY k` over `P` lanes (grouped rule).
- `count(DISTINCT x)` mixed with plain functions such as `sum(y)`: the same two levels; the
  inner computes the plain functions per `(k, x)`, the outer combines them.

Connection labels in plan dumps: global cascade `aggregate-cascade-input` /
`aggregate-cascade-gather`; grouped two stages `aggregate-partial-input` /
`aggregate-repartition`; grouped one stage `aggregate-shuffle-input` / `aggregate-repartition`.

`P`, from `ChooseAggregatePartitionCount`: an explicit `[shuffle] partitions` wins; else
`min(N, max(workers / 2, 1))`, widened up to `min(N, workers)` (about 1,048,576 groups per
partition) when every key is fixed-width (integer, float, bool, decimal), statistics exist
and the input has at least `2 * workers * 1,048,576` rows; `[shuffle] max_partitions` caps
it. Grouping sets use the join partition count: `[shuffle] partitions` or `min(N, max(workers / 2, 1))`.
PR #897 (open) sizes the grouping-sets combine by its input rows times the sets and keeps the plain
aggregate rule; see
[Scan parallelism details](Scan-parallelism-details#partition-count-from-estimated-rows-pr-897-not-merged-yet).

PR #387 (open) adds a run-time partial decision for keys without statistics
(`partial_sample_rows`, `partial_max_groups`); the table above describes master without it.

### Grouping sets: a table per set (PR #899, not merged yet)

The rule and its sources (Agarwal et al., VLDB 1996; Gray et al., DMKD 1997) are in
the "Grouping sets" section that the PR adds to
[docs/arch/aggregation.md](https://github.com/QumirLabs/qumirdb/blob/master/docs/arch/aggregation.md#grouping-sets).
The grouping-sets kernel of `state/aggregate.oz` serves both the partial aggregate of the
parallel cascade and the single-lane aggregate. Terms: the sets are ordered by
key count, finest first (stable, so equal counts keep their SQL order); a set's
*parent* is the earlier set with the fewest keys that contains all of its keys;
a *root* set has no parent and reads the input rows.

| SQL | Tables (child ← parent) | Rule |
|---|---|---|
| `ROLLUP(a, b, c)` | `(a,b,c)` ← input, `(a,b)` ← `(a,b,c)`, `(a)` ← `(a,b)`, `()` ← `(a)` | a chain: every input row is hashed once instead of four times |
| `CUBE(a, b)` | `(a,b)` ← input, `(a)` ← `(a,b)`, `(b)` ← `(a,b)`, `()` ← `(a)` | the smallest superset; on a tie the first one in order |
| `GROUPING SETS ((a), (b))` | `(a)` ← input, `(b)` ← input | no superset: both are roots |
| `GROUPING SETS ((a), (a))` | first `(a)` ← input, second `(a)` ← first | a repeated set folds its twin and gives its own rows |
| `GROUPING SETS (ROLLUP(a), ROLLUP(b))` | `(a)`, `(b)` ← input, first `()` ← `(a)`, second `()` ← first `()` | every empty set seeds only its own grand-total group |

- **Kernels.** A root table uses the stage's update kernel. A child folds partial
  states, so it uses a second kernel compiled in the same stage: the combine
  aggregate of `BuildGroupingSetsCombineAggregate` (`count` merges with `sum`,
  `EmptyIsZero`). The node is `TGroupingSetsAggregateNode{Meta, Table, Merge,
  MergeTable, Sets, NumKeys}`.
- **Seeding.** Two `agg_dispatch` ops: `6` InitUnseeded (op 0 without the
  empty-input groups) and `7` SeedGroup (`arg` is the set id that the group's
  leading `__grouping_id__` key holds). A table calls op 6, and op 7 when its set is
  empty. Op 0 still seeds all empty sets; the browser runtime and global aggregates use it.
- **Layouts.** Kernels with empty-input groups now get a row layout (q67's
  string keys are 2× slower in swiss). The table of an empty set holds one group
  and starts swiss (`TAggregateTablePlan{}`, SeedGroup inserts into the swiss
  table). A global aggregate stays swiss: `AggregateMayUseRowLayout` returns false
  for `IsGlobal()`.
- **Emission.** `Finish` emits one set per call in the order above. After a set
  is emitted, its rows go to its children as a masked view: the leading set-id
  column is replaced with the child's id and the keys outside the child are masked
  NULL. The blocking task calls `Finish` until it returns false.
- **Instrumentation.** The hash counters of `TOperatorInstrumentation` are
  indexed by table (`side` = set index), and a table releases its memory counter
  when it finishes, so `hash_memory_peak_bytes` is the peak of the live tables.
- **Browser runtime.** `browser_runtime.js` keeps its own one-table loop (each
  batch replayed once per set, op 0); it runs one lane and is unchanged.
- **Open point.** The sets have no group estimates, so every table starts at the
  default capacity and grows (q67 SF100: 594 growth events over 18 partial tasks,
  master's single table 342).
- **Measurements (Mac M5 Pro, 18 cores, master 2681c42a vs 6817c21f, one hot run
  with `--instrumentation:operators=true`; full A/B in the
  [PR comment](https://github.com/QumirLabs/qumirdb/pull/899#issuecomment-7556973579)).**

  | Query | Partial grouping sets, core-s | Hash memory peak | Wall, best hot |
  |---|---|---|---|
  | q67 SF100 | 124.1 -> 25.4 | 25.1 -> 11.5 GB | 14.21 -> 8.27 s |
  | q67 SF10 | 8.90 -> 2.67 | 3.10 -> 1.24 GB | 1.03 -> 0.66 s |
  | q22 SF100 | 30.3 -> 6.7 | 0.14 -> 0.04 GB | 2.02 -> 0.75 s |
  | q22 SF10 | 6.78 -> 1.75 | 0.07 -> 0.02 GB | 0.48 -> 0.21 s |

  Against DuckDB 2.0.1 on the same machine (best hot): q67 SF100 2.67x -> 1.60x,
  q22 SF100 4.36x -> 1.46x. The other grouping-sets queries of TPC-DS stay within
  noise or gain (q18 0.87, q86 0.90, q70 0.92 at SF100).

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
