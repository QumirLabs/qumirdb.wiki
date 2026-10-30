# New decorrelation pipeline (in development)

This page describes the decorrelation pipeline that is being built next to the
current one. It covers what exists now, how to look at its plans, and what comes
next. The pipeline is not finished, so `docs/arch` still describes only the
current, build-time rewrites ([decorrelation.md](https://github.com/QumirLabs/qumirdb/blob/master/docs/arch/decorrelation.md)).

Stage 1 is [#350](https://github.com/QumirLabs/qumirdb/pull/350).

## Why a new pipeline

Today `qdb/plan/build.cpp` removes subqueries while it builds the plan. It
recognizes a few SQL shapes (`EXISTS` and `IN` conjuncts, scalar subqueries
correlated by equalities) and rewrites each into a join. Every new shape needs
a new template, and the templates have given wrong results on shapes they did
not foresee ([#150](https://github.com/QumirLabs/qumirdb/issues/150),
[#158](https://github.com/QumirLabs/qumirdb/issues/158),
[#161](https://github.com/QumirLabs/qumirdb/issues/161)).

The new pipeline splits this into two steps:

1. A new builder in `qdb/plan/build/` only removes SQL semantics. It binds
   names and translates SQL into algebra, and it rewrites nothing.
2. An explicit unnesting pass removes the dependent joins, and after it come
   the usual optimizer passes. The pass is planned on the algorithm of Neumann
   and Kemper; it does not exist yet.

`build.cpp` is frozen except for bug fixes. The two pipelines live side by side
until the new one replaces it.

## Looking at plans

```sh
# current pipeline (the default; the same as without the option)
qdb --sql --data <dir> --optimizer:decorrelation=legacy -i q.sql
# new builder; --explain-mode text|sexpr|both works as usual
qdb --sql --data <dir> --optimizer:decorrelation=new --explain-mode text -i q.sql
```

- **A plan with a dependent join** stops before the optimizer passes. `EXPLAIN`
  prints it as built.
- **Executing such a plan** fails with
  `dependent join is not supported before unnesting`, and the error points at
  the subquery.
- **A plan without subqueries** goes through the usual passes and executes.
  `plan_export` and the web UI stay on the legacy pipeline.

## The builder

The builder follows the canonical translation of Neumann, Leis and Kemper
(BTW 2017, section 3.4). Each query block is translated clause by clause onto
one tree.

- **FROM items** are combined left to right. An item that reads the items
  before it (an implicit LATERAL) is attached by a *dependent join*.
- **An `EXISTS` or `IN` subquery** in WHERE, HAVING or SELECT becomes a
  dependent *mark join* over the current tree. The expression reads its marker
  column.
- **A scalar subquery** becomes a dependent *single join*. The expression reads
  its value.
- **A subquery inside an aggregate argument** attaches below the aggregate,
  others above it.
- **Nothing is decorrelated.** A subquery keeps its aggregates, `ORDER BY` and
  `LIMIT`, and a disjunction or negation over it stays an ordinary expression.
- **Every subquery becomes a dependent join, correlated or not.** One whose
  right side has no outer reference is an ordinary join; turning it into one is
  the first rule of unnesting.

Example:

```
SELECT count(*) FROM nation
WHERE NOT EXISTS (SELECT * FROM supplier WHERE s_nationkey = n_nationkey)
   OR n_regionkey = 0
=>
filter (|| (! __mark_0) (== n_regionkey 0))
└─ dependent-join mark scope=1 marker=__mark_0
   ├─ source nation
   └─ project (s_suppkey, ...)
      └─ filter (== s_nationkey (outer 1 n_nationkey))
         └─ source supplier
```

### Components

The builder lives in `qdb/plan/build/`, namespace `NQdb::NBuild`. Each file
has one job:

| File | Job |
|---|---|
| `build.h` | The entry point, `BuildCanonicalPlan`. |
| `build.cpp` | The translator: a query block clause by clause (FROM, WHERE, GROUP BY, HAVING, SELECT, ORDER BY, LIMIT), FROM items, JOIN / USING / NATURAL, CTEs built at their first use, the final projection. |
| `binder.h/.cpp` | Query blocks and name lookup: own block first, then the enclosing ones, qualified names, outer references with their scope, the columns of tables, derived tables and CTEs, WITH scopes. |
| `relation.h/.cpp` | `TRelation`, a plan with the SQL labels of its columns, and the operations that keep labels and physical columns in step (rename, join, attach a dependent join). |
| `expr.h/.cpp` | `TExprTranslator`: binds names in clause expressions and turns `EXISTS` / `IN` / `NOT IN` / scalar subqueries into dependent mark and single joins, including the placement of subqueries from aggregate arguments below the aggregate. |
| `aggregate.h/.cpp` | The aggregate of a block: aggregate calls become columns, and above it only grouped columns may be read. |
| `context.h` | `TContext`, the state of one translation. |

The translator calls the binder through a small interface:

- `Resolve(block, identifier, inAggregate)` returns a physical column of the
  block, or an outer reference. It records the scope in every block in between.
- From the recorded outer scopes the translator sees which FROM item is
  correlated, and which CTE reads an enclosing query.

## Dependent joins and outer references

A dependent join evaluates its right side once for every left row (Neumann and
Kemper, BTW 2015).

- **Outer references.** The right side reads the current left row through
  outer references: `(outer <scope> <column>)` names a column of the tree of
  query block `scope` and carries its type.
- **Scope.** The join records which block's tree is its left input, so it is
  clear which join binds which reference.
- **Kinds:** inner, left, semi, anti, mark and single.
- **The marker of a mark join is three-valued:**
  - TRUE when the predicate holds for some right row;
  - otherwise NULL when it is NULL for some row;
  - otherwise FALSE.

  `NOT IN` is the negated marker, so it keeps its NULL semantics. It is never
  lowered to an anti join here.
- **A single join** is a left join that fails when a left row has more than one
  right row.

The operator is `TDependentJoinOperator` (`qdb/plan/ops/dependent_join.h`). It
is never executed.

## Name binding

The builder binds names by scope. It does not depend on the SQL-binding stack
of [#131](https://github.com/QumirLabs/qumirdb/pull/131).

- A name resolves against its own block first, then against the enclosing
  blocks, so an inner column shadows an outer one.
- A qualified name whose qualifier is a FROM item of a block must be found in
  that item.
- Derived tables and CTEs expose the columns of their select lists.

## What the builder covers

How the new builder (`qdb/plan/build/`, PR
[#350](https://github.com/QumirLabs/qumirdb/pull/350) at `ec7a0ce2`) treats each
construct. Terms: a *dependent join* (`TDependentJoinOperator`) evaluates its right
side once per left row; its kinds are inner, left, semi, anti, *mark* (a
three-valued marker column) and *single* (a left join that fails on a second right
row). *Rejected* means `BuildCanonicalPlan` returns the error quoted in the last
column; the legacy pipeline (`build.cpp`) is unaffected.

| SQL | Built as | Rejected | Rule (error) |
|---|---|---|---|
| `EXISTS (SELECT ...)` in WHERE, HAVING or SELECT | dependent mark join over the block's tree; the expression reads `__mark_N` | — | the subquery keeps its aggregates, `ORDER BY` and `LIMIT`; `NOT EXISTS` is `!` over the marker |
| `x IN (SELECT y ...)`, `x NOT IN (...)` | dependent mark join with the predicate `x == __in_N`; `NOT IN` is `!` over the marker, so it keeps its NULL semantics | the subquery has several columns | `subquery must return exactly one column` |
| `(SELECT ...)` as a scalar value | dependent single join; the expression reads `__scalar_N` | several columns | `subquery must return exactly one column` |
| a subquery inside an aggregate argument, `sum((SELECT ...))` | the dependent join attaches below the aggregate; other subqueries of the block attach above it | — | `TExprTranslator` attaches while it walks an aggregate call |
| a subquery in a JOIN condition, GROUP BY or ORDER BY | — | always | `subqueries in JOIN conditions / GROUP BY / ORDER BY are not supported yet` |
| a FROM item that reads the items before it (implicit LATERAL): a derived table with outer references | dependent inner, left or semi join, as the right input | a right or full join, or `USING` on it | `a join input that reads the other input must be the right input of an inner, left or semi join`; `USING with a correlated join input is not supported yet` |
| tables, inner and outer joins with `ON`, `USING`, `NATURAL`; derived tables; CTEs; `WHERE`, `GROUP BY`, `HAVING`, `DISTINCT`, `ORDER BY`, `LIMIT` | ordinary operators, clause by clause | `OFFSET` without `LIMIT`; `SELECT` without `FROM` | `OFFSET without LIMIT is not supported yet`; `SELECT without FROM is not supported yet` |
| an aggregate over a column of an enclosing query, `GROUP BY` such a column | — | always | `an aggregate over columns of an enclosing query is not supported yet`; `GROUP BY on a column of an enclosing query is not supported yet` |
| a CTE that reads an enclosing query; `WITH RECURSIVE` | — | always | `CTE <name> reads columns of an enclosing query; this is not supported yet`; `WITH RECURSIVE is not supported yet` |
| `UNION`, `INTERSECT`, `EXCEPT` | — | always | `UNION, INTERSECT and EXCEPT are not supported by the new builder yet` |
| window functions; `ROLLUP`, `CUBE`, `GROUPING SETS`, `GROUPING()` | — | always | `window functions are not supported by the new builder yet`; `ROLLUP, CUBE and GROUPING SETS are not supported by the new builder yet` |

Every subquery becomes a dependent join, correlated or not; one whose right side
has no outer reference is an ordinary join, and turning it into one is the first
rule of unnesting. Nothing is decorrelated: a disjunction or negation over a
subquery stays an ordinary expression.

## Stage 1 comparison with the legacy pipeline

| set | legacy | new |
|---|---|---|
| 6 probe queries over TPC-H (correlated IN with `<>`, `OR` over `NOT EXISTS`, nested `EXISTS`, …) | 0 built: 5 refusals and 1 wrong binding error ([#351](https://github.com/QumirLabs/qumirdb/issues/351)) | 6 built |
| TPC-H, the 10 queries with subqueries | 10 | 10 |
| TPC-DS, the 12 queries with correlated subqueries | 12 | 12 |
| decorrelation regression cases (92) | 74 | 75 |

- **Queries without subqueries.** The new pipeline yields the same optimized
  plans as legacy: all 12 in TPC-H; in TPC-DS 41 of 44, the other 3 differ
  only in physical names. The results match.
- **Where new refuses.** It rejects the TPC-DS queries that use UNION, window
  functions or ROLLUP; these are expected refusals.
- **No crashes** in either mode.

## Next steps

1. **The plan contract.** Make the free variables F(T) and produced columns
   A(T) of a plan explicit, and check before lowering that no dependent join or
   free variable is left.
2. **The trivial rule.** A dependent join whose right side has no outer
   reference becomes an ordinary join. This needs mark and single joins that
   can execute.
3. **General unnesting** by Neumann and Kemper, with the domain D of outer
   values, in the top-down form of Neumann (BTW 2025).
4. **Simplifying mark joins.** A mark join whose marker is only used as a
   filter becomes a semi join. Its negation becomes an anti join only when the
   marker cannot be NULL, as for `EXISTS`; `NOT IN` keeps its NULL semantics.
5. **Wider builder coverage:** set operations and window functions in the
   builder.
6. **Regression cases, then the switch.** Add regression cases, make `new` the
   default, and delete `build.cpp`.

## References

- T. Neumann, A. Kemper. [Unnesting Arbitrary Queries](https://dl.gi.de/handle/20.500.12116/2418). BTW 2015.
- T. Neumann, V. Leis, A. Kemper. [The Complete Story of Joins (in HyPer)](https://dl.gi.de/handle/20.500.12116/657). BTW 2017.
- T. Neumann. Improving Unnesting of Complex Queries. BTW 2025.
