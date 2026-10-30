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
