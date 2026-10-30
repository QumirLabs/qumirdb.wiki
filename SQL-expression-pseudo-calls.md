# SQL expression pseudo-calls

QDB uses call-shaped AST nodes for SQL semantics that do not map one-to-one to
a runtime function. They preserve information through parsing and logical plan
rewrites, then `qdb/kernel/annotate_type.cpp` expands them once operand types and
nullability are known.

Keep this list updated when adding another call name handled specially by
`InferType`, `ExpandNullable`, or kernel generation.

## Expansion-only calls

| Call | Produced by | Expansion |
|---|---|---|
| `qdb_in_list(lhs, item...)` | SQL scalar `IN (...)` | Binds `lhs` once, hoists its nullable guard, and builds equality/OR expressions over its plain value. Per-item three-valued logic remains only for nullable items. The call never reaches Qumir name resolution. |
| `strcat(a, b)` | SQL `a || b` | Becomes `qdb_string_concat(__arena__, a, b)`. `__arena__` is the project kernel's hidden scratch-arena parameter. `strcat` itself is not a runtime symbol. |
| `regexp_replace(str, pattern, replacement)` | SQL function syntax | Constant `pattern` and `replacement` are registered once per query, then the call becomes `qdb_regexp_replace(__arena__, __regexes__[id], str)`. The current three-argument form replaces only the first match; flags are not supported yet. |
| `qdb_string_view_sql_like(str, pattern)` | SQL `str LIKE pattern` | A constant pattern may take a direct matcher; see [the LIKE table](#which-like-pattern-takes-which-matcher). |
| `coalesce(a, ...)` | SQL function syntax | Becomes a typed `if` chain selecting the first valid argument. |

### Which LIKE pattern takes which matcher

`ClassifyLikePattern` in
[annotate_type.cpp](https://github.com/QumirLabs/qumirdb/blob/5c5a48e8e53e07871ef17c9bff2d92a6048cfefe/qdb/kernel/annotate_type.cpp)
(master `5c5a48e8`) looks at the pattern when it is a string literal, under casts
too. The *direct matchers* `qdb_like_equals`, `qdb_like_prefix`, `qdb_like_suffix`
and `qdb_like_contains` run a `memcmp` or `memmem` on the string bytes against the
literal's middle part; the *general matcher* `qdb_string_view_sql_like` walks the
pattern at run time. Runs of `%` at either end count as one.

| SQL | Direct matcher | General matcher | Rule |
|---|---|---|---|
| `s LIKE 'abc'` | `qdb_like_equals` | — | no `%` and no `_` |
| `s LIKE 'abc%'` | `qdb_like_prefix` | — | `%` only at the end |
| `s LIKE '%abc'` | `qdb_like_suffix` | — | `%` only at the start |
| `s LIKE '%abc%'` | `qdb_like_contains` | — | `%` at both ends, none inside |
| `s LIKE 'a%c'`, `'%a%c%'` | — | always | a `%` inside the middle part |
| `s LIKE 'a_c'`, `'%a_c%'` | — | always | any `_` |
| `s LIKE col`, `s LIKE f(x)` | — | always | the pattern is not a literal |

`qdb_in_list` unwraps `Nullable[T]` internally only after testing `Valid`. There
is intentionally no standalone `qdb_unwrap_nullable` call: an unguarded unwrap
would make it easy to discard SQL NULL semantics.

The native executor compiles regular expressions with PCRE2, while the browser
executor uses JavaScript's ECMAScript `RegExp`. The engine does not currently
validate a common regex subset, so engine-specific constructs may compile or
behave differently between native and browser execution. Portable queries must
use constructs with equivalent semantics in both dialects.

## Semantic bridge calls

These names have implementations or overloads in `qdb/modules/qumirdb.oz`, but
QDB typing also recognizes them specially because their SQL null behavior is
not ordinary null propagation.

| Call | Contract |
|---|---|
| `qdb_sql_null()` | Represents a bare, initially untyped SQL `NULL`. Its enclosing expression supplies the eventual `Nullable[T]` value type. |
| `qdb_is_null(x)` | SQL `IS NULL`: `!x.Valid` for `Nullable[T]`, and constant `false` for non-nullable `T`. |
| `qdb_is_true(x)` | Predicate boundary used by `WHERE`, `HAVING`, join residuals, and `CASE WHEN`. It accepts a row only when the SQL value is true; `NULL` is not true. |

## Cast rules

SQL casts that Qumir does not convert itself are rows of one table in
`qdb/kernel/cast_rules.cpp`. `ExpandNullable` asks the table for every `cast` of
a plain value, wraps the operand's nullability around the result (`BuildNullStrict`),
and forces the expansion of a ruled cast even when nothing in the expression is
nullable. The rows with a DECIMAL side are applied by `ExpandDecimal` instead
(`ApplyDecimalCastRule`): the lowered `qdb_decimal_*` call is typed as the scale-less
`BinInt` storage, so the cast is lowered where the scale of its result is still known
to the arithmetic around it. Decimal arithmetic aligns its operands through the same
rows (`DecimalValueAtScale`, `DecimalValueAsDouble`). A cast without a row stays a
plain Qumir `cast` (numeric widening, the `DATE` overloads and the `cast` operators of
`qumirdb.oz`). A cast to VARCHAR that neither a row nor an operator converts (DOUBLE,
DECIMAL; [#393](https://github.com/QumirLabs/qumirdb/issues/393)) is rejected with
`CAST from <type> to VARCHAR is not implemented`: Qumir would report the unresolved
cast only when the kernel is compiled, and with a misleading message
([qumir#163](https://github.com/QumirLabs/qumir/issues/163)).

| Rule | Expansion |
|---|---|
| integer -> VARCHAR | `qdb_string_from_i64(__arena__, cast(x, i64))` for a signed width, `qdb_string_from_u64(__arena__, cast(x, u64))` for an unsigned one (a u64 above 2^63-1 has no i64); both write the digits to the scratch arena like the bytes of `||`. |
| DATE -> VARCHAR | `qdb_string_from_date(__arena__, cast(x, DATE))`: the ISO date `yyyy-mm-dd` of the day count (Hinnant's civil_from_days), in the arena. The row is chosen only where the query spells the DATE: `ExpandNullable` takes the operand type of a cast from an inner `CAST(... AS DATE)` (`NominalCastType`) before `FromQumirType` erases it to `i32`, so `CAST(CAST(d AS DATE) AS VARCHAR)` and `CAST(CAST('2020-01-05' AS DATE) AS VARCHAR)` format a date. A DATE column and a `DATE '...'` literal are plain `i32` to the planner ([#226](https://github.com/QumirLabs/qumirdb/issues/226)) and take the integer row: `CAST(dd AS VARCHAR)` prints the day number until the planner has a DATE type. |
| VARCHAR -> DATE | `cast(qdb_sql_date(x), i32)`: keeps the `qumirdb.oz` parser once the planner has erased `DATE` to `i32`. |
| integer -> DECIMAL | `qdb_decimal_from_i64(cast(x, i64), scale)` (decimal pass). |
| double -> DECIMAL | `qdb_decimal_from_f64(x, scale)`: rounds to the target scale (decimal pass). |
| DECIMAL -> DECIMAL | the same scale is the identity; a larger one is `qdb_decimal_scale_up(x, delta)`; a scale down is rejected (decimal pass). |
| DECIMAL -> double | `qdb_decimal_to_f64(x, scale)` (decimal pass). |
| DECIMAL -> integer, bigint | `qdb_decimal_to_i32/i64(x, scale)`: round half away from zero and saturate; other widths are rejected (decimal pass). |

A cast a one-argument function can express is not a row but a `cast` operator of
`qumirdb.oz` (`(attrs (operator "cast"))`), which Qumir picks over its own
conversion: boolean -> INTEGER / BIGINT / DOUBLE are `qdb_bool_to_i32/i64/f64`
(1 or 0; Qumir's own cast would sign-extend the i1 to -1), boolean -> VARCHAR is
`qdb_string_from_bool` (`true` / `false`), and VARCHAR -> DATE is `qdb_sql_date`. The
planner spells VARCHAR as Qumir's `string`, which no operator produces, so
`ExpandNullable` writes the target of a cast to VARCHAR as `StringView` (`CastTargetQ`)
and expands such a cast even when nothing in the expression is nullable. The rows cover
what an operator cannot: integer -> VARCHAR and DATE -> VARCHAR need the kernel arena, a
DECIMAL conversion needs the scale of the types, and VARCHAR -> DATE loses its target
when the planner erases `DATE` to `i32`.

Adding a cast is therefore first an operator in `qumirdb.oz`, and a row (source kind,
target kind, builder) only when the operator cannot express it, with its function in
`qumirdb.oz` or an extern in `qumirdb_runtime.cpp` with its counterpart in
`browser_runtime.js`.

## Kernel placeholders

`__arena__` and `__regexes__` are identifier placeholders rather than calls.
Filter and project kernel generation declares them as the opaque per-invocation
string scratch arena and the query-local compiled-regex handle table. Computed
sort, grouping, aggregate, and window expressions are materialized by a project
before their key kernels. A regex call left directly in a join or low-level
aggregate kernel is rejected explicitly instead of reaching the linker.
