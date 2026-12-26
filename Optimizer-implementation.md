# Optimizer implementation

Implementation reference checked against [`f5e786f`](https://github.com/resetius/qumirdb/commit/f5e786f35ed95cdaa452eeaf31da5bca18071771); the join order rules against [`5c5a48e8`](https://github.com/QumirLabs/qumirdb/commit/5c5a48e8e53e07871ef17c9bff2d92a6048cfefe). Fundamental explanations remain in [docs/arch](https://github.com/resetius/qumirdb/tree/master/docs/arch).

## Entry points and diagnostics

- Plan construction and subquery lowering: [build.cpp](https://github.com/resetius/qumirdb/blob/f5e786f35ed95cdaa452eeaf31da5bca18071771/qdb/plan/build.cpp).
- Pass ordering and CTE phases: [pipeline.cpp](https://github.com/resetius/qumirdb/blob/f5e786f35ed95cdaa452eeaf31da5bca18071771/qdb/plan/pipeline.cpp).
- Greedy/CBO selection and diagnostics: [join_order.cpp](https://github.com/resetius/qumirdb/blob/f5e786f35ed95cdaa452eeaf31da5bca18071771/qdb/plan/passes/join_order.cpp).
- Bounded connected-subset search: [dpccp.cpp](https://github.com/resetius/qumirdb/blob/f5e786f35ed95cdaa452eeaf31da5bca18071771/qdb/plan/passes/cbo/dpccp.cpp).
- Predicate movement, equality extraction, outer-to-anti rewrite: [equijoin.cpp](https://github.com/resetius/qumirdb/blob/f5e786f35ed95cdaa452eeaf31da5bca18071771/qdb/plan/passes/equijoin.cpp).
- Estimates: [estimate_stats.cpp](https://github.com/resetius/qumirdb/blob/f5e786f35ed95cdaa452eeaf31da5bca18071771/qdb/plan/passes/estimate_stats.cpp).
- Shared definition/reuse: [cte_reuse.cpp](https://github.com/resetius/qumirdb/blob/f5e786f35ed95cdaa452eeaf31da5bca18071771/qdb/plan/passes/cte_reuse.cpp).

`--optimizer:dump_passes=true` prints intermediate plans. `--optimizer:cbo=false` selects the heuristic
ordering path; `--verbose` also prints physical/runtime diagnostics.

```sh
./build/bin/qdb --sql --data /path/to/parquet -i query.sql --optimizer:dump_passes=true
./build/bin/qdb --sql --verbose --data /path/to/parquet -i query.sql
```

## Which join region takes which order

How `ReorderJoins` (`BuildChain` in
[join_order.cpp](https://github.com/QumirLabs/qumirdb/blob/5c5a48e8e53e07871ef17c9bff2d92a6048cfefe/qdb/plan/passes/join_order.cpp),
master `5c5a48e8`) orders each join region. Terms:

- *Region*: a maximal tree of reorderable joins, inner joins with no keys and no
  residual of their own (`IsReorderableJoin`); its *leaves* are the inputs that are
  not such joins. The builder emits comma joins (`FROM a, b, c WHERE ...`) in this
  shape; `FlattenInnerJoins` normalizes `JOIN ... ON` and `USING` chains to it
  when CBO is on. `SimplifyOuterJoins` runs first, so an outer join narrowed to
  inner joins its region.
- *Edges*: equality predicates `x = y` between columns of two different leaves,
  collected from the filters above the region (`CollectJoinPredicates`); other
  predicates are *residuals*. *Component*: a connected set of leaves under the edges.
- *Heuristic order* (`HeuristicChain`): a left-deep chain in greedy connected
  order; a leaf without an edge to the placed ones seeds a new component, a
  deliberate cross join.
- *DPccp*: the optimal bushy tree per component
  ([dpccp.cpp](https://github.com/QumirLabs/qumirdb/blob/5c5a48e8e53e07871ef17c9bff2d92a6048cfefe/qdb/plan/passes/cbo/dpccp.cpp),
  Moerkotte and Neumann, VLDB 2006), costed from the leaf statistics; bound
  `NCbo::MaxRelations = 12` leaves per component.
- The setting: `[optimizer] cbo` (`--optimizer:cbo`, default true).
  `TPlanDiagnostics::JoinReorder` records `strategy` and `reason` for every region.

| Join region | Heuristic order | DPccp (CBO) | Rule (`reason`) |
|---|---|---|---|
| `FROM a, b, c WHERE a.k = b.k AND b.j = c.j` (one component, every leaf has a row estimate, every edge column a positive NDV, at most 12 leaves) | `cbo = false` | `cbo = true` (default) | `cbo disabled` |
| the same, a leaf without row statistics | always | never | `missing row stats` |
| the same, an edge column without a positive NDV | always | never | `missing column NDV stats` |
| `FROM a, b WHERE a.x < b.y` (no equality edges) | always: the written order, one cross join under the filter | never | `no equi-join edges` |
| a component of more than 12 leaves | always, for the whole region | never | `too many relations for cbo` |
| `FROM a, b, c WHERE a.k = b.k` (several components) | `cbo = false`: `a, b` in greedy order, then `c` as a cross join | each component by DPccp, components cross-joined smallest-first | the leaf count of the component orders the cross joins |
| `a JOIN b ON a.k = b.k JOIN c ON ...` with `cbo = false` | the written order: the keyed or residual joins are not flattened, so each is a region of its own leaves | never | `FlattenInnerJoins` runs only under CBO |
| `a LEFT JOIN b ...`, `EXISTS`/`IN` (semi, anti), FULL | the outer, semi or anti join is a leaf of the region above it; its inputs are regions of their own | as heuristic: the boundary is the same | `SimplifyOuterJoins` turns a LEFT join under a null-rejecting filter into an inner join before this pass; `PushDownSemiJoins` sinks semi joins afterwards |

Notes:

- The region's edges and residuals become join keys and residual predicates in
  `ExtractEquiJoins`, after this pass; `CoerceJoinKeys` adds casts under the keys.
- `DPccp` returning no tree falls back to the heuristic order for the whole region
  (`cbo returned no plan`, defensive).
- `--optimizer:dump_passes=true` prints the plan after `ReorderJoins` and every
  other pass.

## Which ranking filter takes a partial top-K

How `ApplyWindowTopK`
([window_top_k.cpp](https://github.com/QumirLabs/qumirdb/blob/79455b3a/qdb/plan/passes/window_top_k.cpp),
PR #749) rewrites a filter over a ranking window. It runs in `OptimizeOne` after
`ApplyTopSort`, so `PushDownPredicates` has already moved the filter onto the window and the
conjuncts over PARTITION BY columns below it. Terms:

- *Ranking function*: `rank`, `dense_rank`, `row_number` (`IsRankingWindowFunction`). SQL
  accepts only `rank()`; `row_number` comes from a correlated `LIMIT`, which the builder
  plans as `row_number() <= offset + limit AND row_number() > offset`. `dense_rank` has no
  kernel yet.
- *Rank bound*: a top-level conjunct `r <= K`, `r < K`, `K >= r`, `K > r` or `r = K` of
  the filter directly above the window, where `r` is a `rank` or `row_number` output of that
  window and `K` folds to a number (`TConstFolder::FoldNumber`: `100`, `2 + 4`); `K` is the
  greatest rank that passes (`r = K` keeps the ranks `<= K`). A NaN bound gives none: how NaN
  compares is still open (#449).
- *Window bound* (PR #1185; before it a separate `window partial` node): `window
  <function> top=K` (sexpr `(top rank K)`, `TWindowOperator::TopK`) on the ranking window
  itself, with the smallest `K` of all rank bounds. The window keeps only the rows that the
  function ranks at most `K` and computes its functions over them (the slot `top` in
  `kernel/state/window.oz` -> `window_keep_top`, see
  [Window parallelism](Window-parallelism#partial-top-k-below-a-bounded-ranking-window-pr-902-not-merged-yet)).
  The original filter stays unchanged above it.
- *Partial phase*: when an exchange separates the window from its input lanes (the hash
  shuffle by the partition keys, the gather of a window without PARTITION BY, or the route of
  the range scheme), `LowerExchangedWindowInput` puts one window task per input lane before
  it: an exec stage with an owned copy of the window without functions, which keeps the top
  `K` of its lane's rows and keeps the lane count. Without an exchange (one input lane, or
  input lanes that hold whole partitions, `KeepsInputPartitions`) there is none: it would
  sort the rows the window sorts again (#1181).

Why the result is exact: the bounded window keeps the rows ranked at most `K`, which lead
their partitions in sorted order, so they rank the same as over all rows. In the partial
phase the rows of one lane are a subset of their partition, so a row's local rank is at most
its global rank. Every row with global rank `<= K` is kept by the partial phase, and so are
all rows ordered before it and its peers, so the window behind the exchange computes the same
rank for it. A row with global rank `> K` still has at least `K` kept rows strictly before it
and the window drops it. For `row_number` the partial phase keeps `K` rows per lane and
partition; a dropped row has `K` kept rows not after it, so the `K` rows the window picks are
a valid first `K` of the whole partition, ties broken one of the ways the unrewritten plan
may break them. A `dense_rank` bound would need every row whose local dense rank is `<= K`,
more than the rank rule keeps, so it gets no bound (`BuildWindowProgramAst` throws for a
top-K function other than `rank` and `row_number`).

| SQL construct | Variants | Rule |
|---|---|---|
| `SELECT * FROM (SELECT ..., rank() OVER (PARTITION BY p ORDER BY o) AS r FROM t) x WHERE r <= K` | `r < K`, `K >= r`, `K > r`; K a constant expression; `K <= 0` (nothing survives) or above the partition size (everything survives); several PARTITION BY keys, NULL partition or order keys | bound on `rank` |
| `WHERE r = K` (top row per group with `K = 1`) | `K = r` | bound `top=K`; the original filter keeps `r = K` |
| the same with further conjuncts | `WHERE r <= K AND r > M AND x = 1`, `r <= 100 AND r < 6` | bound from the smallest rank bound (`top=5`); all conjuncts stay in the original filter |
| `rank() OVER (ORDER BY o)` without PARTITION BY | as above | bound; with several input lanes a partial phase per lane before the gather into the single window task |
| correlated `(SELECT x FROM v WHERE v.a = t.a ORDER BY e LIMIT n OFFSET m)` | ties on `e`, `LIMIT 0`, no ORDER BY | bound on `row_number` |
| `rank()` or `dense_rank()` without ORDER BY | | not applied: every row is a peer with rank 1, nothing would be dropped |
| `dense_rank() ... WHERE r <= K` | | not applied: the window keeps only `rank` or `row_number` bounds |
| a NaN bound | `r <= (1e308 * 10) - (1e308 * 10)` | not applied: the result depends on how NaN compares (#449) |
| the same window computes another function | `sum(x) OVER w, rank() OVER w AS r ... WHERE r <= K` (one window node for one spec) | not applied: `sum`, `avg`, `max` read rows the bound drops |
| the filter's window computes other functions, the ranking window is below it | `rank() OVER w1 AS r, sum(x) OVER w2 ... WHERE r <= K` | not applied: the rule looks only at the window directly under the filter |
| the ranking window is above another window | `sum(x) OVER w2, rank() OVER w1 AS r ... WHERE r <= K` | bound on the ranking window; the lower window still sees every row |
| a bound that is not a constant | `r <= x`, `r <= p` (even a partition key) | not applied |
| a filter on a non-ranking column | `WHERE x <= 3` | not applied |
| only a lower bound | `r >= K`, `r > K` | not applied |
| a disjunction | `r <= K OR x = 1` | not applied: no top-level conjunct bounds `r` |
| a list or a negation | `r IN (1, 2)` (planned as `qdb_in_list`), `NOT (r > K)` | not applied yet (follow-up): the existing normalization keeps them as a call and a negation |
| a bound over a CTE | `WITH c AS (SELECT ..., rank() OVER (...) AS r FROM t) SELECT * FROM c WHERE r <= K` | not applied yet (follow-up): the definition is optimized before the consumer's filter reaches it (`ApplyCteReuse`, `PushConsumerPredicatesIntoDefinitions` run after `OptimizeOne`) |
| a frame clause | `rank() OVER (ORDER BY o ROWS ...)` | ignored: ranking functions ignore the frame, the partial phase has none |

Notes:

- The rule does not consult estimates. When the lanes before an exchange hold few rows per
  partition, the partial phase drops little and the plan pays one extra lane-parallel sort:
  4M rows, 5 partitions, 4 workers, a K that drops nothing took 0.30 s wall and 0.82 s CPU
  against 0.34 s and 0.60 s without the rule (review of PR #749).
- A sexpr plan from EXPLAIN carries the bound as `(top rank K)` and runs again; a second
  optimization keeps it. The bound does not depend on the lane split: the partial phase is
  added by the lowering, never by the plan.
- With one input lane (`--scheduler:mode=single`, a single scan split) the bounded window
  ranks the whole input once; before PR #1185 a partial window sorted it first and the
  window sorted the survivors again, twice the work when few rows dropped (#1181).
- `--optimizer:dump_passes=true` prints the plan after `ApplyWindowTopK`.
- A window without such a filter is parallel only across its partitions;
  [Window parallelism](Window-parallelism) (issue #324) splits large partitions.

## Which CTE reference is inlined

How `ChooseCteReuse`
([cte_reuse.cpp](https://github.com/QumirLabs/qumirdb/blob/21fdf9c1/qdb/plan/passes/cte_reuse.cpp), PR #904)
decides between inlining every reference to a shared definition and materializing it once. It runs in
the CTE phase after `PropagateCteDemands`, before `ApplyCteReuse` and `AttachRuntimeFilters`. Terms:

- *Definition cost*: `Stats_->Cost` of the definition's root.
- *Spool cost*: the output bytes of the demanded columns × (`SpoolWriteCostPerByte` + n × `SpoolReadCostPerByte`),
  both 1.0, for n references.
- *Filter in a reference*: a runtime filter that `ChooseRuntimeFilter` places inside the reference, as
  `AttachRuntimeFilters` will after inlining. Before `ApplyCteReuse`, `PlacementCandidates` enters a `cte-ref`
  into its definition's plan, one level deep (a reference inside that plan stays a target), and the reference adds
  no work, so the scoring (`BestScoredPlacement`) picks the placement it will pick in the inlined copy.
  `InlinedReferenceRuntimeFilters` walks each plan root (main and every definition) once, one decision per join,
  and keeps the targets that lie inside a reference with the NDV pass fraction. The filtered-build fallback has no
  pass fraction and gives none.
- *Chained filter*: Attach decides the copy's own joins after it places the outer filter. The walk attaches the
  placement as temporary uses (id 0, never published), asks `ChooseRuntimeFilter` about each copy join with
  exactly one filtered input, adds the targets of a filter published from that input with the same pass fraction,
  and removes the uses. A chained target inside a nested definition counts at its reference.
- *Copy cost*: the definition cost times the lowest share over the reference's filters, where the share is the
  definition's cost with the scans weighted 3 (`ScanWeight`) in which the work at and below the targets stays full
  and each operator above them does its own work for the share of its rows left, over the weighted definition
  cost. In both, the work below a join counts only for the rows that the join's own filter lets through
  (`OwnFilterPassFraction`), the scans in full. A join is re-costed by `EstimateJoinCost` with its inputs' filtered rows; its output keeps the share of its
  larger input (the smaller share on equal row estimates). The scans of a definition read once count (it is
  inlined into every copy); a shared one's reference counts as it is.

| SQL construct | Variants | Rule |
|---|---|---|
| a definition referenced once | | inlined |
| a shared definition without statistics | | materialized |
| a shared definition, no filter in any reference | | materialized when definition cost + spool cost < n × definition cost |
| a shared definition, a reference under a semi or inner join whose other input has few distinct keys | `WHERE k IN (SELECT k FROM c)` over a filtered outer table (TPC-DS q95), `JOIN c ON c.k = d.k` with a filtered dimension `d` (q02, q59) | inlined when the sum of the copy costs (n × definition cost for references without filters) < definition cost + spool cost |
| the filter stays above the copy's join | a fact ⋈ dimension definition whose dimension filter already drops most fact rows (one month of dates), filtered on another fact key | the rows that the join's own filter drops earn no credit, so the outer filter tests the join's output; the scan and the join run in full and the definition stays materialized |
| the filter goes below the copy's join to the fact scan | the same with a weak dimension filter (three years of dates) | inlined when the copies are cheaper than the spool: since [#1259](https://github.com/QumirLabs/qumirdb/pull/1259) (in development) this shape runs 9% (SF10) and 17% (SF100) faster than the spool |
| the same, and the copy's join has a selective filter of its own | `(store_sales LEFT JOIN store_returns) JOIN item` with one category of items (10%), filtered twice on `customer_address` | the rows that the join's own filter drops at the scan are saved in the definition too, so both sides of the comparison are costed without them; materialized (1.08 s, two copies 1.53 s at SF100) |
| the filter reaches only the build input of the copy's join | fact ⋈ dimension grouped by the dimension key or a dimension attribute, filtered on it (the second review's k4 and k) | no credit above the join: the fact input is still read, shuffled and probed in full, and the costs rate that work low next to the join's output and aggregate; materialized |
| the copy's join publishes a filter from the filtered input into the other | a statically filtered dimension; with #903 also a runtime-filtered one (q02, q59) | the chained targets get the same pass fraction, so the join's output and the work above it are credited |
| the filter reaches the scan under an aggregate | per-customer aggregate over `store_sales` filtered on the group key (the third review's n2-n4) | every copy reads the whole scan; with scans weighted 3 the copy costs 0.54-0.72 of the definition, so it stays materialized |
| the filter's keys stop at the definition's root | a computed key, an aggregate over other keys, a window | no credit: the copy costs the full definition |
| runtime filters off | `--join:runtime_filters=false` | no credit; `--join:force_runtime_filters=true` still prices by the NDV estimates |

Notes:

- The spool gets no runtime filter of its references: no reference reads before the whole definition is written,
  and the filter exists only after the reference's outer side has run. A filter on a materialized reference
  (`use-filter` on the consumer's project) only drops rows the spool has already computed.
- The first version of #904 (9cf63fcc) credited a reference reached by any placement candidate and costed the copy
  at the deepest one. The review found the fact ⋈ dimension shape above: `store_sales ⋈ date_dim` referenced twice
  under selective `customer` filters was inlined and ran 1.80x master at SF10, 1.89x at SF100 (1.74x and 1.91x
  with `item`); the filter sat on the join's output. Costing at the chosen placement keeps it materialized (1.00x).
- The placement score credits a join above a target since [#1259](https://github.com/QumirLabs/qumirdb/pull/1259) (in development), so both steps see the same work.
- The second review of #904 (903032ed) found the build-side shape: `store_sales ⋈ date_dim` grouped by
  `d_date_sk` (k4) or `d_week_seq` (k), referenced twice under two month or week filters. The filter landed on
  `date_dim`, the copy was costed at 31% of the definition, and each copy scanned and probed `store_sales` in full:
  1.60-1.67x master at SF10/SF100. With the build-side rule (1d1622c5) both keep master's plan (0.98-1.00x), and
  q02 and q59 too; with #903 the chain inlines q02 (0.52-0.58x), q59 (0.74-0.75x), k4 (0.93-0.98x) and k
  (1.11-1.12x). k's estimated share is 0.98% of `store_sales`, the real one 19.9%: `x.w` keeps `date_dim`'s NDV of
  `d_week_seq` while `store_sales` covers about 261 weeks (#113). Even at the real share the copy costs 36% of the
  definition (measured: 56% of master's query each); the costs underrate the full fact scan and filter test against
  the aggregate. Dropping the chain credit keeps k materialized but loses q02 and q59.
- The third review of #904 (1d1622c5, on master with #903) found the scan-under-aggregate shape: n2-n4 were
  inlined and ran 1.11-1.54x master at SF10/SF100. Per-operator CPU at SF10 (`--instrumentation:operators=true`)
  per unit of these costs: a scan that tests a runtime filter 1.5-2.0 ns, an aggregate with its shuffle 0.26-0.68
  ns (ratio 2.7-7.4: n4, n3, q59, k, k4), a join with its shuffle 0.7-1.6 ns, a projection about 0.5 ns. Weighting
  scans 3 inside the copy share keeps n2-n4 materialized (0.99-1.00x) and q02 (0.51-0.57x), q59 (0.73-0.75x), q95
  (0.18-0.21x) and n1 (0.84x) inlined; k4 and k stay inlined. Weight 4 would also materialize k (by 1%) and k4.
- Entering references at every level walked a definition chain once per path: a 20-deep `UNION ALL` doubling chain
  took 14.2 s to EXPLAIN (0.04 s on master). One level keeps it at 0.04 s.
- TPC-DS q95 at SF100 on the Mac: master materializes `ws_wh` and computes 776M self-join rows into 759K rowsets
  of 1024 rows: 10.2M task executions, 1.78M empty ready-queue polls, 60.7 s CPU, 3.86 s; 42% of busy CPU in the
  scheduler, 31% spin. Inlined (#904): 7.1M tasks, 45 s CPU, 2.69 s; the second copy still runs in full
  because its join with `web_returns` publishes no filter. With #903 that join's runtime-filtered build counts
  as a filtered build: 121K tasks, 1,371 empty polls, 9.6 s CPU, 0.65 s; the scheduler takes 0.6% of busy CPU.
- Open: the symmetric join emits 1024-row output batches (`JoinOutputBatchRows`), the row join 16,384
  (`RowJoinOutputBatchRows`). On master q95, 16,384 alone took 3.79 s to 2.20 s and 10.2M tasks to 0.98M. With
  both PRs the q95 joins emit little; the constant also sets the sort's default batch.
- `--verbose --queue:debug_counters=true` prints the task counters (`scheduled=... empty_ready_polls=`).

Source-file navigation is maintained in the repository's AGENTS.md. Detailed
examples formerly used to reproduce optimizer plans are retained below.

## Reproducing the plans

```sh
./build/bin/qdb --sql --data <dir> -i q.sql --optimizer:dump_passes=true   # plan after every pass
./build/bin/qdb --sql --verbose --data <dir> -i q.sql           # logical + runtime plan + scheduler graph
```

All examples below use four tiny Parquet tables:

| table | columns | rows |
|---|---|---|
| `t` | `a int64, b string, c int64` | 6 |
| `u` | `a int64, d string` | 4 |
| `v` | `a int64, e int64` | 3 |
| `big` | `a int64, c int64` | 40 rows in 4 row groups |

Plans are printed by `PrintPlanTree` (`qdb/plan/plan_print.cpp`); source paths
are shortened here. `rows≈`/`cost≈` annotations appear once `EstimateStats` has
run, and are elided below where they are not the point.
