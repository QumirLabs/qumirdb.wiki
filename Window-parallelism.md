# Window functions: parallelism inside a partition (in development)

Issue #324. This page is the design and the stage plan; it changes as the PRs land.
Source references are for master `c145b302`.

## Terms

- `N`: input lanes of the window operator (the lanes of its child).
- `P`: window tasks. Both schemes use the join partition count: `[shuffle] partitions`, else
  `min(N, max(workers / 2, 1))`.
  PR #897 (open) sizes `P` by the window input rows; see
  [Scan parallelism details](Scan-parallelism-details#partition-count-from-estimated-rows-pr-897-not-merged-yet).
- `G`: estimated number of window partitions. It is the product of the NDVs of the
  `PARTITION BY` keys in the statistics of the window input (`Stats_`), capped by the row
  estimate. It is 1 without `PARTITION BY` and unknown when a key has no NDV.
- Sort key: the `PARTITION BY` keys (ascending) followed by the `ORDER BY` keys. Peers are rows
  with an equal sort key.
- Hash scheme (master): `hash-shuffle by PARTITION BY keys, N->P -> window[P]`. Each task sorts
  its rows by the sort key and evaluates every function in one kernel call (the slot `run` of `qdb/kernel/state/window.oz`).
- Range scheme (new): the input is range-partitioned by the whole sort key into `P` key
  ranges. Each range task sorts and evaluates its own range. Anything a function needs from
  rows outside its range reaches the task as a carry.
- Splitters `s_1 < ... < s_{P-1}`: the sort keys of sampled input rows. Range `j` holds the
  rows with `s_j <= key < s_{j+1}`, with `s_0 = -inf` and `s_P = +inf`. Every splitter is
  the key of a real row, so a non-empty range `j >= 1` starts exactly at `s_j`. Rows with
  equal keys always go to the same range: peers never cross a range boundary.
- The leading partition of range `j` is the partition of `s_j`.
- Preceding carry of range `j`: the state of a function over the rows of its leading
  partition that lie in ranges `< j`. The following carry is the same for the trailing
  partition and ranges `> j`.

## When the hash scheme is enough

The hash scheme is balanced when there are many partitions and none of them is large. With
`G` groups hashed into `P` tasks, the largest task gets about
`G/P + sqrt(2 (G/P) ln P)` groups, which is close to the mean only when `G` is much larger
than `P`. The hash scheme fails in four cases:

- `G < P`: only `G` tasks get rows. In q67, `i_category` has 11 values (with NULL), and one
  task sorts a whole category (about 20 s at SF100 on the Mac cluster, with 1 to 4 busy
  cores out of 16).
- `G` is a small multiple of `P`: some tasks get two or three times the mean.
- Skew: one partition holds more than `1/P` of the rows. That partition alone is the
  critical path, whatever `P` is.
- No `PARTITION BY`: the input is gathered into one task (`LowerBlocking`).

## Which window takes which scheme

| SQL | Hash scheme | Range scheme | Rule (`[window] range_partition = auto`) |
|---|---|---|---|
| `f() OVER (PARTITION BY k ORDER BY o)`, where `f` has a carry | `hash-shuffle by k, N->P -> window[P]` | `window-sample[N] -> sort[1] -> window-route[N] -> window[P]` | Range when `N > 1`, the estimated input has at least `range_min_rows` rows (1,048,576), and `G` is known and `< 16 * P`. Otherwise hash. |
| `f() OVER (ORDER BY o)` (one partition) | `gather N->1 -> window[1]` | as above | Range when `N > 1` and the input has at least `range_min_rows` rows. Otherwise one task. |
| `f() OVER (PARTITION BY k)` without `ORDER BY` | hash | as above, with a tiebreak key (stage 3) | Hash until stage 3. |
| `f` without a carry yet | hash | none | Hash. |
| `N = 1` | one task | none | One task. |

`range_partition = true` forces the range scheme for every window whose functions all have
a carry. `range_partition = false` keeps the hash scheme. Planned refinement (stage 4): a
single key whose histogram repeats a value as a bucket boundary has a value with a frequency
above `1/P`, which takes the range scheme even when `G` is large.

## The range scheme

```
child[N] --1:1--> window-sample[N] --rows 1:1--> window-route[N] --rows, gather per range--> window[P]
                         |                           ^       \--carries, gather per range--/
                         +--sample gather--> sort[1] +--sorted sample, broadcast--
```

### Sampling and splitters

- Each `window-sample` lane buffers its input. The window is a pipeline breaker anyway. The
  lane takes every k-th selected row, so that all lanes together take about `64 * P` rows.
  It materializes them, sends them to the sample sort and finishes that output. Only then
  does it forward its rows, so the sample sort never waits on a blocked lane.
- The sample sort is an ordinary `sort` task over the window's sort key. It broadcasts the
  sorted sample to every `window-route` lane. Every lane picks the same splitters: rows
  `floor(i * S / P)`, `i = 1..P-1`, of the `S` sampled rows.
- Sample sort (Blelloch, Leiserson, Maggs, Plaxton, Smith, Zagha, "A Comparison of Sorting
  Algorithms for the Connection Machine CM-2", SPAA 1991, doi:10.1145/113379.113380)
  oversamples so that the largest bucket stays within `(1 + eps)` of the mean with high
  probability. DeWitt, Naughton and Schneider, "Parallel Sorting on a Shared-Nothing
  Architecture Using Probabilistic Splitting" (PDIS 1991, pp. 280-291; we found no DOI), use
  the same idea in a shared-nothing database.
- Limit: equal splitters leave a range empty, and a run of equal sort keys never splits. A
  peer group larger than `rows / P` stays a long task.
- The router orders floats as the radix sort does: NaN above every number, `-0` equal to `+0`
  (PR #755, [Sort implementation](Sort-implementation)).

### Routing and the preceding carry

- A `window-route` lane reads the splitters and then its rows. A binary search over the
  splitters gives each row its range. The comparator follows the window's sort order: the
  partition keys ascending, then the order keys with their direction and NULL placement,
  exactly as the radix sort of the slot `run` orders them. Rows are materialized per range
  and sent to that range's task.
- The same pass counts `tail[j]`: the rows of range `j` whose partition key equals the
  partition key of `s_{j+1}`. After the last row a scan over the splitters turns these counts
  into the lane's partial carries:
  `carry[j+1] = tail[j] + (pkey(s_j) = pkey(s_{j+1}) ? carry[j] : 0)`.
  When two consecutive splitters share a partition, the range between them belongs entirely
  to that partition.
- Every lane sends range `j` its partial carry once it has sent all its rows. The task of
  range `j` reads its rows first and then the `N` partials. Their sum is the number of rows
  of its leading partition in ranges `< j`.
- Leis, Kundhikanjana, Kemper, Neumann, "Efficient Processing of Window Functions in
  Analytical SQL Queries", PVLDB 8(10), 2015, doi:10.14778/2794367.2794375. The paper
  pre-partitions into hash groups and gives a large group intra-partition parallelism: a
  parallel sort of the group, then threads that evaluate subranges of it (sections 3.3 and
  4.1). A thread finds the partition start and the first peer of its subrange by binary
  search in the shared sorted array (section 4.4, Figure 6). A task-graph plan, which can
  span processes, has no shared array. Instead, the router computes the same offsets while
  it routes, and the ranges replace the subranges.

### What crosses a range boundary, by function

| Function | Needs from outside its range | Carry | Stage |
|---|---|---|---|
| `row_number()` | rows of the leading partition before the range | preceding count | 1 |
| `rank()` | the same, because peers never cross a boundary | preceding count | 1 |
| `dense_rank()` | distinct order keys of the leading partition before the range | Distinct counts do not add across lanes. Options: each range counts its distinct keys, then a second exchange scans the range summaries; or a segment tree of distinct counts (Leis et al., section 4.3.4) | later |
| `percent_rank()`, `cume_dist()`, `ntile(n)` | the partition size | preceding and following counts | later |
| `sum`, `count`, `avg`, `max`, `min` over `ROWS` or `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` | aggregate of the leading partition before the range | aggregate state: sum and valid count, or max and valid count | 2 |
| aggregate over `CURRENT ROW AND UNBOUNDED FOLLOWING` | aggregate of the trailing partition after the range | following state | later |
| aggregate over the whole partition (no `ORDER BY`, or unbounded on both sides) | both sides | preceding and following states. Without `ORDER BY` all rows of a partition are peers, so the splitters need a tiebreak (input lane, row) to split one partition. | 3 |
| aggregate over `ROWS BETWEEN a PRECEDING AND b FOLLOWING` | `a` rows before the range, `b` rows after it | Halo rows: each router also sends range `j` its last `a` rows below `s_j` and its first `b` rows from `s_{j+1}`. The task keeps the `a` (or `b`) nearest across all lanes. It evaluates halo rows but does not output them, because their key is `< s_j` or `>= s_{j+1}`. Inside the range: prefix sums for invertible aggregates, a segment tree for `min`/`max` (Leis et al., 4.3.4). | later |
| `RANGE BETWEEN x PRECEDING AND y FOLLOWING` | rows within a value distance | halo rows chosen by key value (binary search in the router) | later |
| `lag(e, k)`, `lead(e, k)` | `k` rows before or after the range | halo rows | later |
| `first_value(e)` | first row of the partition | carry of the row with the minimum key | later |

Exec supports only `rank`, `row_number`, running `sum`/`max`, and whole-partition
`sum`/`avg` today (`BuildWindowPlanData`); SQL binding does not accept `row_number` yet. The
rows marked "later" become relevant when the hash scheme gains those functions.

## Lowering and execution

- `LowerWindow` (`qdb/scheduler/lowering/plan_lowerer.cpp`) chooses the scheme by the rule
  above. The hash branch is unchanged. The range branch builds these connections:
  `child -1:1-> window-sample`; `window-sample -rows 1:1-> window-route`;
  `window-sample -sample gather-> sort[1]`; `sort -broadcast-> window-route`;
  `window-route -gather per range-> window` for the rows; and another gather per range for
  the carries.
- One kernel program per window (`CompileWindow`; the stage is `qdb/kernel/state/window.oz`,
  see [Kernel ABI: migrating an operator](Kernel-ABI-migrating-an-operator)). Its entries are
  `create` and `execute`; the slots `run` (sorts, folds the carries of a key range and
  materializes the rows) and `top` (bounded windows only) hold the compiled functions. In the
  range scheme it gains slots 2..4: `qdb_window_range_route` (range ids and `tail` counts of
  one batch), `qdb_window_range_carries` (the scan) and `qdb_window_range_gather`
  (materializes chosen rows: the sample and the per-range batches).
- Graph nodes: `TWindowSampleNode` (one input; outputs: rows, sample), `TWindowRouteNode`
  (inputs: splitters, rows; outputs: `P` row outputs, then `P` carry outputs) and
  `TWindowRangeNode` (inputs: carries, rows). The sample and route tasks are fan-out tasks:
  they finish their outputs one at a time. The window range task is a binary blocking task.
- qdbd: the new nodes are plain-data records. The partitioner cuts their edges like any other
  gather, broadcast or one-to-one edge. Route outputs do not use the hash-shuffle relay yet,
  so every cut route edge is its own remote stream.

## Stages (one PR each)

1. PR #747. Range scheme for `rank()` and `row_number()`, with and without `PARTITION BY`. This
   covers q67. It adds the sample, route and range tasks, the kernel entries, the
   `[window] range_partition` and `range_min_rows` settings, and the rule. Tests: the
   window regression cases run again with `--window:range_partition=true` (new ctest
   `test_reg_window_range`), plus new cases in the existing suites: few and many
   partitions, one huge partition, skew, ties and NULLs at range boundaries.
2. PR #748. Running aggregates (`sum`, `max` over `UNBOUNDED PRECEDING .. CURRENT ROW`, in
   `ROWS` and `RANGE` mode): typed preceding carries. A carry is a row of states (the row
   count, then the value and count of each running aggregate). A route lane keeps a tails
   table and a carries table with one row per range (`window_carry.oz`).
3. Whole-partition aggregates (`sum`, `avg` without `ORDER BY`): preceding and following
   carries, and a tiebreak key that splits one partition.
4. Later: the histogram skew rule, relays for route outputs across qdbd nodes, and the
   "later" rows of the function table as those functions reach exec.

## Partial top-K below a bounded ranking window (PR #902, not merged yet)

`ApplyWindowTopK` (PR #749, `docs/arch/optimizations.md` 2.10) bounds a ranking window when
a filter bounds the rank. Since PR #1185 (in review) the bound sits on the window itself
(`TWindowOperator::TopK`: the function and `K`; plan text `window rank top=K`, sexpr
`(top rank K)`): the window keeps only the rows it ranks at most `K` and computes its
functions over them. Only when an exchange separates the window from its input lanes does
the lowering add a partial phase per lane, a copy of the window without functions (before
it, PR #902 put that copy into the plan as `window partial rank top=K` even with one lane,
where the window then sorted its rows a second time, #1181). Terms: `K` is the greatest
rank that passes the conjunct, the smallest one over all conjuncts; a *compaction* sorts the
rows collected so far with the window's radix sort and keeps the first `K` ranks of every
partition (the slot `top` -> `window_keep_top`).

| Conjunct | `K` | Bound |
|---|---|---|
| `rank <= b`, `b >= rank` | `floor(b)` | `top=K`, `rank` |
| `rank < b`, `b > rank` | `ceil(b) - 1` | `top=K`, `rank` |
| `rank = b` | `floor(b)` | `top=K`, `rank` |
| `row_number` in any of the above | as above | `top=K`, `row_number` (any `K` of tied rows) |
| `b <= 0`, `rank < 1` | `0` | keeps no rows |
| `b` NaN | none | none (#449) |
| `dense_rank` in any of the above | none | none: `window_keep_top` has no `dense_rank` rule |
| `b` not an integer or float constant (a column, a decimal) | none | none |

- **When it compacts.** `window_add` (kernel/state/window.oz) compacts when the rows added
  since the last compaction reach both 16384 and the rows the last one kept. A
  compaction that keeps more than half of its rows (many partitions with fewer than `K`
  rows) turns compaction off; the output call then sorts and cuts its rows once.
  It materializes only the kept rows (the slot `run`, `do_sort = false`), with the
  window's functions over them; the partial phase has none.
- **Memory.** The kernel keeps the input batches (`qdb_kernel_keep`) and compacts only the
  row ids. Right after it fills its output it gives the batches back
  (`qdb_kernel_release`), because the output owns its data.
- **Browser runtime.** The window runs like any other kernel stage.
- **Entries.** `CompileWindow` throws when a bounded window would also get the range
  entries. A key range continues the ranks of the ranges before it, so `BuildWindowPlanData`
  leaves its bound out; there only the partial phase before the route keeps a top `K`.
- **Measurements (Mac M5 Pro, 18 cores, master 2681c42a vs f47e5ad2; full A/B in the
  [PR comment](https://github.com/QumirLabs/qumirdb/pull/902#issuecomment-7557253850)).**
  q67 SF100: partial window 65.2 (+ 0.5 filter) -> 7.65 core-s, output 48.8M -> 19.8K rows,
  wall 14.52 -> 11.06 s; SF10: 4.43 -> 0.86 core-s, wall 1.04 -> 0.83 s. Materializing only
  the kept rows alone gave 2.1 core-s on SF10; the rest of the gain is sorting 16K-row runs
  instead of whole lanes. q44 and q70 rank a few thousand rows and do not change. With #899
  (grouping sets, a table per set) applied too, q67 SF100 takes 4.88 s (master 13.93 s); in
  the paired run with DuckDB 2.0.1 on the same machine 5.06 s vs DuckDB's 5.26 s.

## Measurements

Details are in the PRs (alternating runs, master `c145b302`, Mac M5 Pro shared with other
agents).

| Query | Master, s | Range scheme, s | PR |
|---|---|---|---|
| q67 SF100, 4 qdbd x 4 workers (median of 4) | 38.2 | 30.5 (window tail 17.9 -> 9.8) | #747 |
| SF10 `rank()` over 11 `i_category` partitions, 28.8M rows | 8.09 | 4.95 | #747 |
| SF10 `rank()` without `PARTITION BY` | 2.06 | 0.35 | #747 |
| SF10 running `sum` over 11 partitions | 7.82 | 4.65 | #748 |
| SF10 running `max` without `PARTITION BY` | 1.70 | 0.31 | #748 |
| SF10 `rank()` over many partitions (auto keeps hash) | 0.348 | 0.346 | #747 |

TPC-DS window queries at SF1 stay within +-4%: their inputs are below `range_min_rows`.
