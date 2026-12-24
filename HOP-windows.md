`HOP(input, time, slide, size [, offset])` repeats every input row once per window that holds it. Window n covers `[offset + n·slide, offset + n·slide + size)`, n ≥ 0. The grid is absolute, so every batch and every lane agree on it. The window columns `$window_start` and `$window_end` have no label: SQL cannot name them, and `*` skips them.

Merged so far: the parser (#1165), the plan operator with typing and column qualification (#1170), the kernel and the scheduler task (#1207).

## Semantics

A *windowed relation* is the output of HOP and anything the supported operators below compute from it. A grouping over a windowed relation groups per window, as in the Dataflow model (Akidau et al., "The Dataflow Model", PVLDB 8(12), 2015, [doi:10.14778/2824032.2824076](https://doi.org/10.14778/2824032.2824076)): the window is part of every key.

Support grows step by step. Constructs not listed as supported are refused with a "not supported" error.

| SQL construct over a windowed relation | Rule now | Later |
|---|---|---|
| Filter, project | Row by row, unchanged. | — |
| Aggregate, with or without `GROUP BY` | `$window_start` becomes the first, most significant group key. Without `GROUP BY` the query gives one row per non-empty window. | — |
| Join with HOP on one side | Unchanged: the other side applies to every window. HOP may be on the probe or the build side. | The window in the build key, to evict closed windows from the hash table (open question). |
| Join with HOP on both sides | Refused ("both sides"). | Window join. |
| Sort, `ORDER BY`, `LIMIT`, top-N | Not supported. | Global `LIMIT` or per window (open question). |
| `DISTINCT`, window functions, `UNION` / `INTERSECT` / `EXCEPT` | Not supported. | The window into the key or into `PARTITION BY`. |
| Subqueries over HOP: scalar, `IN`, `EXISTS`, correlated | Not supported. | — |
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
2. **Task graph.**
   - HOP is lowered into `THopTask` lanes, one per input lane.
   - The SQL regression suite checks it against DuckDB, with references from equivalent `generate_series` queries that carry explicit window keys.
