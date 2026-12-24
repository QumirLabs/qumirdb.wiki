`HOP(input, time, slide, size [, offset])` repeats every input row once per window that holds it. Window n covers `[offset + n·slide, offset + n·slide + size)`, n ≥ 0. The grid is absolute, so every batch and every lane agree on it. The window columns `$window_start` and `$window_end` have no label: SQL cannot name them, and `*` skips them.

Merged so far: the parser (#1165), the plan operator with typing and column qualification (#1170), the kernel and the scheduler task (#1207).

## Semantics

A *windowed relation* is the output of HOP and anything the supported operators below compute from it. A grouping over a windowed relation groups per window, as in the Dataflow model (Akidau et al., "The Dataflow Model", PVLDB 8(12), 2015, [doi:10.14778/2824032.2824076](https://doi.org/10.14778/2824032.2824076)): the window is part of every key.

Support grows step by step. Constructs not listed as supported are refused with a "not supported" error.

| SQL construct over a windowed relation | Rule now | Later |
|---|---|---|
| Filter, project | Row by row, unchanged. | — |
| Aggregate, with or without `GROUP BY` | `$window_start` becomes the first, most significant group key. Without `GROUP BY` the query gives one row per non-empty window. | — |
| Join with HOP on one side | Unchanged: the other side applies to every window. HOP may be on the probe or the build side, and on the preserved side of an outer join. | The window in the build key, to evict closed windows from the hash table (open question). |
| Join with HOP on both sides | Refused ("both sides"). | Window join. |
| Outer join with HOP on the null-supplying side | Not supported: a padded row would belong to no window, a `$window_start = NULL` group. | The window as a join key. |
| Sort, `ORDER BY`, `LIMIT`, top-N | Not supported. | Global `LIMIT` or per window (open question). |
| `DISTINCT`, window functions, `UNION` / `INTERSECT` / `EXCEPT` | Not supported. | The window into the key or into `PARTITION BY`. |
| Subqueries over HOP: scalar, `IN`, `EXISTS`, correlated | Not supported. | — |
| Aggregate over a windowed aggregate; `GROUPING SETS`, `ROLLUP`, `CUBE` | Not supported. | — |
| HOP over a windowed relation | Not supported. | — |
| Naming `$window_start` / `$window_end` in SQL | Not possible: the columns have no label. | Visible names (open question). |

## Steps

1. **Optimizer.**
   - Every pass handles `THopOperator`:
     - column pruning;
     - filters on input columns pushed below HOP;
     - row estimate `input × size / slide`;
     - join order;
     - runtime filters through HOP;
     - HOP keeps the partitioning of its input.
   - Also in this step: the aggregate key rule, and the refusals from the table.
   - Rules and refusals: see "Optimizer step" below.
2. **Task graph.**
   - HOP is lowered into `THopTask` lanes, one per input lane.
   - The SQL regression suite checks it against DuckDB, with references from equivalent `generate_series` queries that carry explicit window keys.

## Optimizer step

Terms: *windowed* — the rows of HOP through filters, projections and joins with HOP on one side (CTE references included); *aggregated* — the groups of an aggregate over windowed rows, through the same operators.

| Part | Where | Rule |
|---|---|---|
| Refusals | `qdb/plan/build.cpp` | Checked when the construct is built: only the builder tells SQL constructs apart (`SELECT DISTINCT` and `GROUP BY` both become a key-only aggregate; a subquery and a user join both become a join; `COUNT(DISTINCT)` has two aggregates on purpose). A subquery is refused when it reads HOP, also through a CTE; a subquery over plain tables inside a windowed query is a join with HOP on one side. |
| Aggregate key | `qdb/plan/passes/hop_windows.cpp`, at the end of `BuildPlan` | Every aggregate over windowed rows gets `$window_start` as its first key; a global aggregate becomes grouped. The projections between HOP and the aggregate, CTE definitions included, pass `$window_start` on. A rewrite of the built plan, because the builder addresses columns by label position and has built those projections before it sees the aggregate. |
| Join refusals | `qdb/plan/passes/hop_windows.cpp`, in the same walk | HOP on both sides, or on the null-supplying side of an outer join. A plan property, so one check covers every route: `JOIN`, comma `FROM`, CTE self-joins and decorrelation. The walk is post-order, so the projections below an aggregate never see such a join. |

| Pass | With HOP |
|---|---|
| Column pruning | HOP asks its input for the needed input columns and the time column. |
| Predicate pushdown (`equijoin`) | Conjuncts over input columns go below HOP; conjuncts over `$window_*` stay above. |
| Statistics | Rows = input rows × size / slide; input column statistics stay; window columns have none. |
| Join order, DPccp, flattening | HOP is a leaf relation. |
| Runtime filters | Pass through HOP to the scan when the probe keys are input columns. |
| Partitioning (lowering) | HOP keeps the hash partitioning of its input. Takes effect once step 2 gives HOP lanes. |
| Limit pushdown, top sort, window top-K, late materialization | Nothing to move: sorts, limits and window functions over HOP are refused, and these passes stop at operators they do not know. |
| CTE reuse | Generic: a windowed CTE has one reader, as a second reader would need a join with HOP on both sides, a set operation or a subquery. |
