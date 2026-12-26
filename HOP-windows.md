`HOP(input, time, slide, size [, offset])` repeats every input row once per window that holds it. Window n covers `[offset + n·slide, offset + n·slide + size)`, n ≥ 0. The grid is absolute, so every batch and every lane agree on it. The window columns are `window_start` and `window_end = window_start + size` of the HOP relation (step 3); `*` gives them after the input columns.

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
| Naming the window in SQL | `window_start` / `window_end` of the HOP relation, see step 3 (#1233). | — |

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
   - Merged as #1229 (dc2668fb, 2026-12-25); see "Task graph step" below.
3. **Window names** (owner, 2026-12-25; merged as #1233, c7c54330). The window columns belong to the HOP relation, as a table function in FROM does in PostgreSQL:

| Case | Rule |
|---|---|
| `HOP(...) AS h` | `h.window_start`, `h.window_end`; the input columns are `h.<col>` already (#1170). |
| `HOP(...)` without an alias | The relation is named `hop`: `hop.window_start`; the input columns keep their qualifiers. |
| Unqualified `window_start` | Resolves when it is unambiguous, by the usual SQL rules. |
| An input column named `window_start` or `window_end` | Refused: it would clash with the window column. |
| Two HOPs without aliases | Refused, "HOP on both sides of a join is not supported", as two HOPs with aliases are. qdb accepts duplicate relation names in general (`FROM e JOIN d AS e`), so a table named `hop` next to an unaliased HOP is accepted. |
| HOP over HOP | The inner window columns are input columns of the outer HOP; rename them in a subquery. |
| `window_end` | `window_start + size`: a projection over HOP that column pruning drops when nothing reads it (#1243); above an aggregate, computed from the window start key. |
| Aggregate over a subquery or CTE that selects the window columns | Needs `GROUP BY s.window_start` for now (#1235). |
| Internal window column `$window_start` | Its name starts with the byte U+0001, which SQL cannot write (#1237, fixes #1234): a user column named `$window_start` is a different column. EXPLAIN prints the byte as `$`. Every other internal column follows the same scheme (`qdb/plan/internal_names.h`). |

4. **Watermarks** (design, discussed with the owner on 2026-12-25; after step 3). Aggregates over a windowed stream close their windows by event time; see "Watermarks" below.

   The aggregate still groups by the window start first (#1208); `GROUP BY window_start` names the same key. The table-function form, not `GROUP BY HOP(...)`, follows Begoli et al., "One SQL to Rule Them All", SIGMOD 2019, [doi:10.1145/3299869.3314040](https://doi.org/10.1145/3299869.3314040).

## Optimizer step

Terms: *windowed* — the rows of HOP through filters, projections and joins with HOP on one side (CTE references included); *aggregated* — the groups of an aggregate over windowed rows, through the same operators.

| Part | Where | Rule |
|---|---|---|
| Refusals | `qdb/plan/build.cpp` | Checked when the construct is built: only the builder tells SQL constructs apart (`SELECT DISTINCT` and `GROUP BY` both become a key-only aggregate; a subquery and a user join both become a join; `COUNT(DISTINCT)` has two aggregates on purpose). A subquery is refused when it reads HOP, also through a CTE; a subquery over plain tables inside a windowed query is a join with HOP on one side. |
| Aggregate key | `qdb/plan/build.cpp` and `qdb/plan/passes/hop_windows.cpp`, at the end of `BuildPlan` | The builder makes a window start its input shows the first key, so `GROUP BY window_start` names it. The rewrite gives every other aggregate over windowed rows `$window_start` as its first key; a global aggregate becomes grouped. The projections between HOP and the aggregate, CTE definitions included, pass `$window_start` on. A rewrite of the built plan, because the builder addresses columns by label position and has built those projections before it sees the aggregate. |
| Join refusals | `qdb/plan/passes/hop_windows.cpp`, in the same walk | HOP on both sides, or on the null-supplying side of an outer join. A plan property, so one check covers every route: `JOIN`, comma `FROM`, CTE self-joins and decorrelation. The walk is post-order, so the projections below an aggregate never see such a join. |

| Pass | With HOP |
|---|---|
| Column pruning | HOP asks its input for the needed input columns and the time column. |
| Predicate pushdown (`equijoin`) | Conjuncts over input columns go below HOP; conjuncts over `$window_*` stay above. |
| Statistics | Rows = input rows × size / slide; input column statistics stay; window columns have none. |
| Join order, DPccp, flattening | HOP is a leaf relation. |
| Runtime filters | Pass through HOP to the scan when the probe keys are input columns. |
| Partitioning (lowering) | HOP keeps the hash partitioning of its input. Takes effect with the HOP lanes of step 2. |
| Limit pushdown, top sort, window top-K, late materialization | Nothing to move: sorts, limits and window functions over HOP are refused, and these passes stop at operators they do not know. |
| CTE reuse | Generic: a windowed CTE has one reader, as a second reader would need a join with HOP on both sides, a set operation or a subquery. |

## Task graph step

| Part | Where | Rule |
|---|---|---|
| Lanes | `LowerHop`, `qdb/scheduler/lowering/plan_lowerer.cpp` | One `THopTask` per input lane over a one-to-one connection. The grid is absolute, so the lanes need no exchange and keep the hash partitioning of their input: an aggregate by the window and the input's keys reads them lane to lane. |
| Time order | `THopTask` | Each batch is windowed on its own and must be sorted by time; nothing checks it. No sort is inserted (owner decision): rows out of order within a batch give an imprecise result. Scans of time-sorted files give sorted batches. A shuffle output batch holds rows of one sender, possibly from several of its input batches, so it is sorted when that sender's lane is sorted across batches. |
| Task rows | `THopOperator::TaskRowType` | The input columns HOP outputs (`THopPlanData::Outputs`), then `$window_start` if read. Column pruning narrows HOP to what is read above; with nothing read it keeps the time column (#1243). |
| Columns | lowering | DictString inputs are decoded below HOP (fused with the scan, Scan-fusion); bool columns are refused. A scan that feeds HOP directly stays a plain scan lane: HOP is a host task, not a pipeline step. |
| Graph spec | `THopNode` (`qdb/scheduler/spec/graph_spec.h`) with `THopPlanData` (`qdb/exec/plan_data.h`) | Time column, time type, layouts, slide, size, offset and the kernel index travel with the spec, so `qdbd` places HOP lanes on any node. |
| Streams | — | HOP over a stream, with filters and projections only, lowers: a task keeps nothing across batches, so each batch's windows pass on at once. An aggregate over it lowers to the windowed sink (#1258, Watermarks below). |
| Browser | `bin/plan_export.cpp` | Refused: "HOP is only supported by the native runtime". |

## Streams

A *stream* is an unbounded source: a table whose `ITable::IsStream()` is true, such as a Kafka topic in `qdbd` (Kafka-tables). Its rows never end, so nothing may wait for its end. Plan rules: PR #1211; HOP over a stream lowers with step 2 (filters and projections only).

`Windowing()` in `qdb/plan/passes/hop_windows.cpp` is the one bottom-up property for tables, streams and HOP windows. Terms: *table* — `None`, `Windowed` or `Aggregated` from above; *stream* — the rows of a stream through filters, projections and joins with a table (`Stream`); *windowed stream* — HOP over a stream, through the same operators (`WindowedStream`); *aggregated stream* — an aggregate over a windowed stream, through filters and projections (`AggregatedStream`, #1258). Only HOP over it tells a windowed stream from a stream: HOP over a stream is allowed, HOP over HOP is not.

| SQL construct | Over a table | Over a stream | Over a windowed stream |
|---|---|---|---|
| Filter, project | Unchanged. | A stream. | A windowed stream. |
| Inner join with a table | Unchanged. | Allowed, no HOP needed: the table is the build side, the stream the probe side. | The same; the window is unchanged. |
| Outer join with a table | Unchanged. | Only with the stream on the preserved side; without an equality key, only as the left input of `LEFT JOIN`. | The same. |
| Join of two streams, any windowing | — | Not supported. | Not supported. |
| Join with HOP over a table | HOP on both sides: not supported. | Not supported: the windows would follow the table's time. | HOP on both sides: not supported. |
| Aggregate | Unchanged. | Not supported: it never finishes. | Allowed when HOP's time traces to a stream column (#1258, Watermarks below): the windowed sink sends each window that the watermark closes. Only filters and projections may read its output; `ORDER BY`, `LIMIT`, a join, a subquery or another aggregate above it are refused. `COUNT(DISTINCT)` and grouping sets are refused. |
| Sort, `ORDER BY`, `LIMIT`, `DISTINCT`, window functions, set operations, subqueries over it | Unchanged. | Not supported ("… over a stream"). | Not supported ("… over HOP"). |

| Part | Where | Rule |
|---|---|---|
| Refusals of SQL constructs | `qdb/plan/build.cpp` | As for HOP; the error names the stream when no HOP is below. |
| Join and aggregate refusals | `GroupByHopWindows`, the walk above | A plan property, so one check covers every route: `JOIN`, comma `FROM`, CTEs, decorrelation, `GROUP BY`, `COUNT(DISTINCT)`. "an aggregate over a stream is not supported" without HOP, or with HOP whose time does not trace, followed by where the trace stopped (#1258). A SEMI or ANTI join outputs the rows of its kept input only, so with HOP over a stream on the other input its rows are a stream. |
| Build side | `StreamJoinBuildSide`, asked by `ChooseJoinBuildSide` (`qdb/exec/planner_helpers.cpp`) and `CanPublishRuntimeFilter` (`qdb/plan/passes/runtime_filters.cpp`) | A stream is never the build side of a hash join or a runtime filter producer, whatever the estimates. Join order and DPccp do not pick build sides, so the tables still reorder freely around the stream. Runtime filters from table builds reach the stream scan. |
| Keyless joins | `KeylessJoinPlan` (`qdb/scheduler/lowering/plan_lowerer.cpp`), asking `StreamJoinBuildSide` | An inner keyless join streams the stream and broadcasts the other input, whatever the estimates. The other keyless joins store their right input until it ends, so a stream there is refused when lowering: "a stream on the right of an outer, SEMI or ANTI join without equality keys is not supported" (in practice `t RIGHT JOIN s` without an equality key). |
| Join table | `UsesRowJoinTable` (`plan_lowerer.cpp`) | Every outer stream join, and a SEMI or ANTI stream join with a residual, runs on the row join table whatever `join:table` says. The symmetric table builds only the preserved side of an outer join and decides such a residual only with that side built, and there that side is the stream: the join would hold every watermark until the stream ends (#1258). The symmetric table itself is unchanged; the browser export, symmetric only, reads no streams. |

Open for stream lowering:
- Mark joins keep the automatic build side.
- `Windowing()` sees through `TCteRef` but not `TCteConsumer`. No query needs it yet: a CTE is materialized only with two references, and two references to a stream always meet in a refused join, set operation or subquery.

## Watermarks (step 4, design)

Implementation stages: [Watermarks plan](Watermarks-plan). Stage 1, watermarks in the scheduler lanes, merged as #1238 and #1245; stage 2, the kernel flush entry, as #1248; stage 3, W across nodes, as #1250; stage 4, the windowed aggregate sink, as #1252; stage 5, the event time of Kafka scans, as #1254. Stage 6, plans that set the event-time column and take the windowed sink, is in review as #1258.

An aggregate over a stream never finishes, so it must know when a window is complete: then it sends the window's rows and frees its groups. A watermark says this, as in the Dataflow model (above) and Akidau et al., "Watermarks in Stream Processing Systems", PVLDB 14(12), 2021, [doi:10.14778/3476311.3476389](https://doi.org/10.14778/3476311.3476389).

Terms:
- *Event time*: the time argument of HOP, traced down to a column of a stream source.
- *W of a lane*: a lower bound on the event time of the rows the lane has not yet sent; −∞ before its first row.
- A window `[s, s + size)` is *closed* on a lane when `s + size ≤ W`.

Assumption (owner): event time does not decrease within a Kafka partition. A stream scan has one lane per partition and never mixes partitions in a batch (Kafka-tables), so the last time a lane read is its W. With FIFO connections no row is ever late: a sender's W is at most its later rows, and a merge takes the minimum.

| Plan part | W of its output | Rule |
|---|---|---|
| Time column | — | `TraceEventTime` (#1258) follows HOP's time argument down through filters, plain renames and CTE references to a column of a stream scan, which becomes the scan's event-time column. It stops at an expression and at any join between the stream and HOP: the row join table reorders the probe rows of a batch (`jr_probe_candidates` defers rows of a salt collision; an outer join emits its NULL-key rows first), and HOP needs sorted batches. Then the aggregate stays refused, and the error says where the trace stopped; a join of HOP's windows with a table is allowed. |
| Stream scan lane (one partition) | The event time of the last row read. | One compare per row checks the assumption. A smaller time fails the query with the topic, partition, offset and both times (owner). |
| Filter, projection, HOP, join probe (pipeline steps) | The W of the input, unchanged. | A filter that drops every row of a batch still passes W on. |
| Join build side | — | A table: it ends, and has no W. |
| Hash shuffle receiver, gather, merge of lanes | The minimum over the senders' latest W. | A sender that has sent nothing holds the minimum at −∞. |
| Partial aggregate (before a shuffle) | — | Not used: an aggregate over HOP of a stream has no partial phase or sum_runs (#1258); a partial phase may come in stage 7. |
| Final aggregate | — | It sends the groups of every window that W closes and frees them; the answer streams them to the client (chunked HTTP, #1212). The window start is the first key, so one hash table per open window lets it free a window whole, without deletes (the hash tables do not delete). The flush entry (#1248) gives the closed windows (#1252); each window's tables start at 8 slots whatever the estimates, and the instrumentation counts them as tables of their own (#1258). |

Decided (owner, 2026-12-25):
- **W travels as a message of its own** on every connection, in order with the batches; across nodes too. Batches do not carry it.
- **A row that breaks the assumption fails the query** (see the scan lane above).

Open questions:
1. **A partition that is silent** holds every merge behind it. The options:
   - wait, which is exact and the first step; stage 6 does this (#1258 tests that a silent partition holds the windows);
   - an idle timeout that leaves it out of the minimum until its next row;
   - a bound from the wall clock, `W = now − lag`, which needs times close to the wall clock.
2. **Time order within HOP's batches** is a separate issue. For streams, stage 6 (#1258) keeps it on every path it allows: a Kafka partition lane, checked by #1254, then filters, projections and fused pipeline steps, which keep the order; it refuses joins and has no shuffle between the stream and HOP. Partition lanes give sorted batches. HOP above a shuffle sees whole batches of one sender each, interleaved between senders; a batch may join several input batches of its sender, so it is sorted only when the sender's lane is sorted across batches (a Kafka partition lane with event time is, and #1254 checks it; a morsel scan of a table is not). Watermarks do not fix an unsorted lane (#1254 review).
