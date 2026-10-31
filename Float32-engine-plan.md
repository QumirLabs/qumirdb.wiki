# Float32 engine plan

Plan for making REAL (Parquet FLOAT) a first-class 4-byte type of the engine (issue
[#218](https://github.com/resetius/qumirdb/issues/218)), written against master
[`9d589683`](https://github.com/resetius/qumirdb/commit/9d5896839643dcdb93464090412040d7e0866732)
(PR #413). Qumir has `f32` since QumirLabs/qumir #165–#167 (pinned by #410 and #414). The
Parquet reader still widens FLOAT columns to `f64` (`WidenFloatColumns`), so every operator
after the scan sees DOUBLE; see [Column value representation](Column-value-details#float-widths).

Terms. The SQL types follow PostgreSQL (owner's decision of 2026-10-31, stage 4): *REAL* is
`REAL` = `FLOAT4` = `FLOAT(p)` with p <= 24, 32 bits; *DOUBLE* is `DOUBLE PRECISION` =
`FLOAT8` = `FLOAT` = `FLOAT(p)` with 25 <= p <= 53 (qdb also keeps `DOUBLE`). Plain `FLOAT`
is therefore DOUBLE, unlike DuckDB, where it is 4 bytes. `f32` and `f64` are the Qumir types
(`TFloatType::F32`, `F64`). *Widening* `f32` -> `f64` is exact and monotonic; *narrowing*
`f64` -> `f32` rounds to nearest. PostgreSQL is 18.6, checked with `pg_typeof` on
2026-10-31; DuckDB is 1.5.6, checked with `typeof` on 2026-10-30. Where PostgreSQL and DuckDB
differ, qdb follows PostgreSQL.

## Decision

REAL is stored and computed as `f32`: 4-byte columns, and `f32` arithmetic and comparisons
in the kernels (Qumir `FAdd32`, `FCmp*32`, LLVM `float`). `f64` stays where SQL gives
DOUBLE (`avg`, any operation of REAL with another number) and inside the engine: aggregate
state words, planner statistics, and runtime externs. The earlier proposal, a logical REAL
named type over `f64`, is dropped: every REAL operation would need a rounding cast, REAL
columns would keep 8 bytes, and the planner would carry two types for one value.

Kernel contract:

- no runtime extern takes or returns `f32`: the Qumir VM FFI passes only `f64`. Oz code widens
  the argument and narrows the result.
- no `i128` <-> `f32` conversion in a kernel: the Qumir VM lacks it. DECIMAL <-> REAL goes
  through `f64`.
- float keys are compared and hashed as canonical bits for both widths: `-0.0` becomes `+0.0`,
  and every NaN becomes one quiet NaN.

## Behaviour now and after

`f`, `g` are REAL columns, `d` DOUBLE, `n` INTEGER, `x` DECIMAL. "After" is the behaviour
once all stages are in; the rule column is PostgreSQL's, and the last column lists DuckDB
where it differs. Rows marked (4) and (6) are done by stages 4 and 6.

| SQL | Now (`9d589683`) | After | Rule (PostgreSQL 18) | DuckDB 1.5.6 |
|---|---|---|---|---|
| Parquet FLOAT column in a scan or a late lookup (6) | `f64`: the reader widens it, 8 bytes per value | REAL, 4 bytes, no conversion | the column type is the SQL type | |
| `CAST(e AS REAL)`, `FLOAT4`, `FLOAT(1..24)` (4) | `FLOAT` is `f64`; `REAL`, `FLOAT4` are unknown names | `f32` | `FLOAT`, `FLOAT(25..53)`, `FLOAT8`, `DOUBLE PRECISION` are `f64`; `FLOAT(54)` is an error | plain `FLOAT` is 4 bytes |
| `f + g`, `f / g`, `-f` (4) | DOUBLE | REAL | REAL operators exist for two REAL operands only | |
| `f * 2`, `f - n`, `f / 4`, `f / n` (4) | DOUBLE | DOUBLE (16777216 + 3 = 16777219) | beside any other number REAL is widened to DOUBLE PRECISION; typing writes `cast(f, f64)`, since Qumir computes a float with an integer at the float's width | FLOAT (16777220) |
| `f + d`, `f = d` (4) | DOUBLE | DOUBLE | the wider float | |
| `f = 0.1`, `f = 16777217`, `f + 1.5`, `f = 1e-1` (4) | the literal is `f64` | the same: the rows holding REAL `0.1` and `16777216` do not match | a fractional literal is NUMERIC, so the operation is DOUBLE PRECISION; `f = CAST(0.1 AS REAL)` compares as REAL | the literal is narrowed to FLOAT, both rows match; `1e-1` is DOUBLE |
| `f IN (0.1)` / `f IN (0.1, 0.2)` / `f IN (g, 1)` (4) | DOUBLE | DOUBLE / REAL / `f = g` as REAL, `f = 1` as DOUBLE | one constant, and every item that reads a column, is a separate `=`; two or more constants compare in the common type of the list and `f` | always the common type, FLOAT |
| `f + x`, `f < x` (4) | DOUBLE | DOUBLE: `x` goes through `qdb_decimal_to_f64` | NUMERIC beside REAL is DOUBLE PRECISION | FLOAT |
| `CASE WHEN c THEN f ELSE 2.5 END`, `coalesce(f, 1)`, `coalesce(f, x)` (4) | DOUBLE | REAL; with a DOUBLE value DOUBLE | the common type: REAL absorbs integers, NUMERIC and fractional literals, also through a CASE chain (`CASE ... THEN f ... THEN 0.1 ELSE n END` is REAL) | |
| `UNION`: REAL with INTEGER / DOUBLE / DECIMAL (4) | DOUBLE / DOUBLE / `DECIMAL(38,s)` | REAL / DOUBLE / `DECIMAL(38,s)` | the common type; a decimal still wins in qdb, as for DOUBLE (PostgreSQL gives REAL; outside this plan) | REAL with DECIMAL is FLOAT |
| `abs(f)` (5) | DOUBLE | REAL (`f32` overload of `abs`; before stage 5 a kernel compilation error) | `abs(real)` is REAL | |
| `round(f)` (4) | DOUBLE | DOUBLE | PostgreSQL has `round(double precision)` only; it rounds half to even, qdb half away from zero for DOUBLE and so for REAL (#456) | FLOAT |
| `round(f, k)`, `f % 2` (4) | DOUBLE | DOUBLE: REAL is widened as beside any other number | no such REAL function or operator in PostgreSQL (an error); qdb has them for DOUBLE | FLOAT |
| `f % g` (5) | a kernel compilation error | REAL: `f32` overload of `%` (fmod of two REAL values is exact, so narrowing the `f64` result loses nothing) | no such operator in PostgreSQL | FLOAT |
| `stddev_samp(f)` (4) | DOUBLE | DOUBLE: the argument is widened before it is squared | DOUBLE PRECISION | |
| `CAST(f AS BIGINT)`, `CAST(f AS INTEGER)` (5) | truncates (#412) | rounds half to even, for REAL and DOUBLE alike (`qdb_rint` of the widened value, then Qumir's `cast`); NaN and out-of-range values stay #411 | rounds half to even (2.5 -> 2, 3.5 -> 4, -2.5 -> -2) | same |
| `CAST(f AS DECIMAL(p,s))`, `f` = `0.1` (5) | `0.1000000015` for `DECIMAL(18,10)` (through `f64`) | `qdb_decimal_from_f32`: `0.1000000000`, `0.10000000000000000000` for `DECIMAL(38,20)` | the REAL is rounded to six significant digits first (`float4_numeric`, printf `%.6g`, ties to even), then to the scale, half away from zero: 16777217 is `16777200`, 123456.789 is `123457`; infinity is an error, NaN becomes numeric NaN (qdb errors on NaN too, deliberately: its DECIMAL has no NaN) | the exact binary value: `0.09999999980506447872` for `DECIMAL(38,20)`, 16777216 stays |
| `CAST(x AS REAL)` (4) | DOUBLE | through `f64`, then narrowed | PostgreSQL converts directly; a double rounding in the last bit is possible | |
| `CAST(d AS REAL)`, `d` out of REAL range (4) | DOUBLE value | `inf` | a conversion error ("value out of range: overflow"); qdb has no run-time error channel (as in #411) | a conversion error |
| `CAST(f AS VARCHAR)` | error (#393) | error naming REAL | #393 | |
| `sum(f)` (4) | DOUBLE | REAL: an `f64` state fed with widened values, narrowed once by the projection above the aggregate | REAL; PostgreSQL accumulates in REAL, so the last bit can differ (0.1 + 2.5 + 0 + 1.5 - 2 + 0.3 + 2.5: qdb 4.9, PostgreSQL 4.8999996) | DOUBLE |
| `avg(f)` (4) | DOUBLE | DOUBLE | `sum / cast(count, f64)` over the unnarrowed `f64` sum | |
| `min(f)`, `max(f)` (4) | DOUBLE | REAL: the projection above the aggregate narrows the `f64` state back (exact) | REAL | |
| `GROUP BY f`, `DISTINCT f`, `count(DISTINCT f)` | `f64` key, 8 bytes | `f32` key, 4 bytes, canonical 32-bit bits | `-0.0` and `0.0` form one group, all NaNs one group, as for DOUBLE | |
| `JOIN ... ON f = g`, its runtime filters and hash shuffle | `f64` keys | `f32` keys | the key operations of `GROUP BY` | |
| `JOIN ... ON f = d` / `f = n` / `f = x` / `d = n` / `d = x` (4) | `f64` keys / errors "join key types incompatible" (#422) | both keys DOUBLE | as the `=` operator: a float key with any other number compares as DOUBLE PRECISION; `CoerceJoinKeys` casts both keys | `f = n`, `f = x` as FLOAT |
| `ORDER BY f`, top-N, window `ORDER BY f` | 64-bit radix key | 32-bit radix key `qumir_radix_key(f32)` | the order of `-0.0`, `0.0` and NaN is the DOUBLE one (#415, #451) | |
| `sum(f) OVER (...)` (4) | DOUBLE | REAL: the expression above the window narrows its `f64` sum | REAL | DOUBLE |
| `avg(f) OVER (...)` | DOUBLE | DOUBLE | DOUBLE PRECISION | |
| `max(f) OVER (ORDER BY ...)` | DOUBLE | REAL | REAL | |
| `f = g`, `f < g` with NaN | IEEE: `NaN = NaN` is false | the same (#449) | NaN equals NaN and is the largest value | as PostgreSQL |
| printed value: console, CSV, browser | `0.10000000149011612` | `0.1` | the shortest decimal that reads back as the same `f32` (`std::to_chars(float)`; the same in the browser) | |
| statistics, histograms, row-group pruning | FLOAT statistics are read as doubles | unchanged; a folded REAL constant stays a REAL literal with its exact value (4); an interval of an `f32` expression is rounded outward in `f32` | widening is exact; most REAL comparisons are DOUBLE PRECISION anyway | |
| estimated widths, shuffle and sort row sizes | 8 bytes | 4 bytes | one width function | |
| runtime externs and UDFs (`qdb_round`, `qdb_sqrt`, external modules) | `f64` | `f64`; an `f32` argument is widened in oz | the Qumir VM FFI has no `f32` | |
| functions qdb does not have yet (`floor`, `ceil`, `sqrt`, `ln`, ...) | - | - | PostgreSQL has them for DOUBLE PRECISION only: REAL is widened, the result is DOUBLE | `floor`, `ceil` give FLOAT |

## Stages

One PR per stage. Size: S is up to about 300 changed lines with tests (half a day of agent
work), M up to 700 (a day), L above (two to three days).
Before stage 4 no SQL produces an `f32` value, so stages 1-3 change no query result; they
are checked with the focused kernel tests and the full regression suites.

| # | PR | Goal | Depends on | Size |
|---|---|---|---|---|
| 1 | One value width; `f32` in host I/O | host code sizes, copies, compares and prints values through one width function; `f32` is 4 bytes and prints at float precision | - | S |
| 2 | `f32` keys | `GROUP BY`, `DISTINCT`, join, shuffle and runtime-filter keys of 4 bytes with canonical 32-bit bits | 1 | M |
| 3 | `f32` in sort, aggregate and window kernels | 32-bit radix keys; `f32` arguments of `sum`/`min`/`max` and windows feed the `f64` states | 1 | M |
| 4 | SQL REAL type and typing | type names, result types as in PostgreSQL, join-key and union coercion, aggregate and window result types | 2, 3 | L |
| 5 | REAL functions and casts | `f32` overload of `abs` in `qumirdb.oz`; REAL <-> DECIMAL and integer casts as in PostgreSQL | 4 | M |
| 6 | Parquet FLOAT columns stay `f32` | the native and browser readers keep FLOAT as `f32`; `WidenFloatColumns` goes | 4, after 5 | M |

```
1 --> 2 --+
 \--> 3 --+--> 4 --> 5 --> 6
```

2 and 3 can be developed in parallel: they change different functions of `gen.cpp` and
`compiler.cpp`, and only `KernelLibVersion` conflicts. 5 and 6 can be developed in parallel after 4; 5 merges first, so a FLOAT
column never reaches a function without its `f32` overload.

### 1. One value width; `f32` in host I/O

- Files: a `FixedValueWidth(type)` next to column reading (`qdb/kernel/column_value.h`) replaces
  `ProjectColumnWidth` and `RadixKeyWidthBytes` (`qdb/exec/planner_helpers.cpp`),
  `SortColumnFixedWidth` (`qdb/exec/sort_exec.cpp`, plus `Load<float>` in its comparator),
  `ShuffleColumnFixedWidth` (`qdb/scheduler/runtime_adapter.cpp`), the instrumentation widths
  (`qdb/exec/instrumentation/operator.cpp`), `MaterializeFixedWidth` (`qdb/kernel/compiler.cpp`),
  both `classify` in `qdb/kernel/join_gen.cpp`, and `EstimateTypeWidth`
  (`qdb/plan/passes/estimate_stats.cpp`). Printing in `qdb/io/text/sink.cpp`; the `f32` name in
  `bin/plan_export.cpp`; `f32` result columns in `test/regtest_lib.cpp`; `f32` storage
  (`Float32Array`, `getFloat32`/`setFloat32`, width 4) and float-precision formatting in
  `service/static/browser_runtime.js` and `oz_type.js`.
- Tests: the width function; the sink prints `f32` `0.1`, `16777216`, `-0`, `inf`, `nan`; an
  `f32` result column in `test_regtest_lib.cpp`; all `test_reg_*` and `test_reg_js`.
- A/B: none; generated code does not change.
- Risk: low. A width site missed here shows up in the stage 4 suite.

### 2. `f32` keys

- Files: `qdb/kernel/aggregate_key.cpp` (`TypeLayout` 4/4, `PhysicalKeyInnerComponentName`
  `f32`), `qdb/kernel/gen.cpp` (`CanonicalFloatBits` by width: zero -> `0`, NaN ->
  `0x7fc00000`; used by hashing and equality), `KernelLibVersion`. In
  `docs/arch/aggregation.md` the key paragraph covers both float widths; it still names a
  `qdb_f64_bits` that no longer exists.
- Tests: `test_aggregate.cpp` / `test_aggregate_f64.cpp` with `f32` keys (nullable, `-0`/`+0`,
  NaN, a struct key mixing `f32` with `i32` and `i64`), `test_join_kernel.cpp`,
  `test_join_key.cpp`, `test_runtime_filter.cpp`.
- Risk: key struct alignment with mixed widths (the layout contract of #407).

### 3. `f32` in sort, aggregate and window kernels

- Files: `qdb/kernel/sort/radix.oz` (`qumir_radix_key(f32)`: sign flip on `u32`),
  `qdb/kernel/compiler.cpp` (`SortCoreType` and `SortRadixKeyBits` follow the float width: they
  returned f64 and 64 bits for any float while `MaterializeFixedWidth` gives 4 for `f32`),
  `qdb/kernel/gen.h`, `gen.cpp` (an `f32` argument is widened before the `f64` bitcast: the
  value kind stays one float kind, the reducers do not double),
  `qdb/plan/ops/aggregate.cpp` (`AggregateResultType`: a float argument gives `f64`),
  `qdb/exec/planner_helpers.cpp` (window `sum` of `f32` gives `f64`, `max` keeps `f32`),
  `KernelLibVersion`.
- Tests: `test_sort.cpp`, `test_sort_row_id.cpp`, `test_heap.cpp` (top-N),
  `test_aggregate_f64.cpp`, `test_window_exec.cpp` with `f32` input, including NaN, `-0`,
  `+-inf` and NULL.
- Risk: the radix order of `-0.0` and NaN must equal the comparator's (#415); `min`/`max` with
  NaN (#417) use the same comparisons as `f64`.

### 4. SQL REAL type and typing

Done in [#452](https://github.com/resetius/qumirdb/pull/452). The rules follow PostgreSQL 18; the table above marks
them with (4).

- Files: `qdb/sql/parser.cpp` (type names: `REAL`, `FLOAT4`, `FLOAT(p)`, `FLOAT8`,
  `DOUBLE PRECISION`), `qdb/kernel/annotate_type.cpp` (`CommonNumeric` mirrors Qumir's
  `CommonNumericType`; `BinaryValueType`: REAL beside another number is DOUBLE;
  `UnifyBranchTypes`, `CoalesceValueType`: REAL absorbs integers, decimals and fractional
  literals, through CASE chains with the schema; `CoerceRealOperands`, run before the
  nullable and decimal expansions, writes the casts that make Qumir compute the planner's
  types), `qdb/kernel/cast_rules.cpp` (DECIMAL -> REAL narrows the `f64` conversion),
  `qdb/plan/passes/typing.cpp` (`UnifyUnionBase`; `CoerceJoinKeys`: a float key against any
  other number is DOUBLE, fixing #422 and the DECIMAL = DOUBLE error),
  `qdb/plan/sql_lowering.cpp` (`sum`/`min`/`max` of REAL and window `sum` of REAL are narrowed
  by the expression above; `stddev_samp` widens a REAL argument), `qdb/plan/build.cpp` (the
  window collector gets the input schema), `qdb/plan/passes/const_fold.cpp` (a folded REAL
  stays a typed REAL literal, read with `EvalRaw`), `test/regtest_lib.mjs` (`f32` result
  columns in the browser runner). `qdb/plan/ops/window.cpp` and `estimate_stats.cpp` need no
  change: the window and aggregate states stay `f64`, and a REAL bound compares as DOUBLE.
- Tests: suite `float_sql` over a DOUBLE fixture through `CAST(d AS REAL)`: type names,
  arithmetic and `/`, comparisons with `0.1`, `16777217` and DOUBLE / INTEGER / DECIMAL
  columns, IN lists, CASE / COALESCE, `GROUP BY` / `DISTINCT`, joins REAL = REAL / DOUBLE /
  INTEGER / DECIMAL, `ORDER BY` with NaN, `+-0`, `+-inf` and NULL, `sum` / `avg` / `min` /
  `max` / `stddev_samp`, windows, `UNION`; single, threaded and JS. Schemas and values equal
  PostgreSQL 18 (every case was run there over a temporary table of the fixture); DuckDB
  differs where the table says.
  `decimal_result/key_double.sql` is the #422 case (DOUBLE = INTEGER, DOUBLE = DECIMAL).
- Left out of the suite, because of open bugs of both float widths: comparisons with NaN
  (#449), NaN under `ORDER BY ... DESC, id` in the threaded merge (#451), a UNION branch
  column named `i` or `n` (#450).

### 5. REAL functions and casts

- Files: `qdb/modules/qumirdb.oz` (`f32` overloads of `abs` and `%`; `qdb_decimal_from_f32`:
  the REAL widened to `f64`, rounded to six significant digits and then to the scale in
  `f64` and `i128` arithmetic; `qdb_rint`), `qdb/kernel/cast_rules.cpp` (REAL -> DECIMAL by
  `qdb_decimal_from_f32`, a `DECIMAL(p<=18)` target through `qdb_decimal64_narrow_checked`;
  float -> integer by `qdb_rint`; `SqlTypeName` says REAL), `KernelLibVersion`.
  `annotate_type.cpp` needs no change: `NumericPreservingUnaryCall` already keeps `f32`.
  `round(f)`, `round(f, k)` and `f % 2` need nothing: REAL is widened as beside any other number.
- Digits of the DECIMAL cast: the `f64` arithmetic is exact except for a value below 1e-4 or
  above 1e15 that lies within 1e-9 of a rounding tie. A sweep of 70 000 REAL values (log-uniform
  over 1e-9 .. 1e30, and short decimals ending in 5) cast to `DECIMAL(38,0)`, `(38,3)`,
  `(38,6)`, `(38,30)` and `(18,12)` equals PostgreSQL 18 on every value.
- Tests: `float_sql` cases `functions.sql` (`abs`), `cast.sql`, `cast_extreme.sql`,
  `cast_integer.sql`, `cast_bigint_wide.sql` (REAL beyond the INTEGER range to BIGINT) equal PostgreSQL 18; `cast_nan_error.sql` differs from it on purpose (NaN to DECIMAL is an error in qdb); `functions_widened.sql` and
  `round_sweep.sql` (30 values, k from -2 to 8) equal DuckDB on the widened values, because
  PostgreSQL has no such functions. An integer-cast sweep of 30 000 values equals PostgreSQL for
  REAL and DOUBLE.
- Not done: `CAST(f AS VARCHAR)` (#393); NaN and out-of-range float -> integer (#411).
  An error of a DECIMAL cast also hits rows a `WHERE` removes (#293).

### 6. Parquet FLOAT columns stay `f32`

- Files: `qdb/io/parquet/source.cpp` (FLOAT -> `TFloatType(F32)`, FLOAT data in
  `RecordBatchToRowSet`; `WidenFloatColumns` and the `arrow/compute` include go),
  `qdb/io/parquet/row_reader.cpp` (late lookup), `qdb/io/parquet/row_group_predicate.cpp` and
  `qdb/modules/row_group_interval.oz` (`f32` operands: exact comparisons, outward `f32` rounding
  for arithmetic), `service/static/browser_parquet.js` (FLOAT -> `f32`). Statistics stay
  doubles. Goldens of `test/regtest/cases/parquet_float` are canonized after a PostgreSQL
  check (`f + n` of two REAL columns is REAL, `f * 2` and `literal_compare` stay DOUBLE,
  printing). The "Float widths"
  section of [Column value representation](Column-value-details#float-widths) becomes the final
  rule table.
- Tests: `parquet_float` (single, threaded, JS), `test_io.cpp`, `test_late_materialization.cpp`,
  `test_row_group_pushdown_e2e.cpp`, `test_row_group_predicate.cpp` with FLOAT bounds.
- A/B: the stage that changes the data layout. A synthetic FLOAT Parquet table (for example
  100M rows, a key and three FLOAT columns): `sum` / `min` over FLOAT, `GROUP BY` with FLOAT
  payload, `ORDER BY f LIMIT 100`; master against the PR, warm JIT cache, threaded scheduler.
  Results go to the PR.
- Risk: the native and browser readers must switch in one PR, because the exported plan types
  must match the JS reader.

## Related issues

Each fix covers both float widths; whichever lands first, the other stage copies its rule.

| Issue | Topic | Stage that inherits the rule |
|---|---|---|
| #411, #412 | `CAST(DOUBLE AS BIGINT)`: NaN, rounding | 5 (rounding done for both widths; NaN open) |
| #415 | `ORDER BY` with `-0.0` / `0.0` | 3 |
| #416 | out-of-range DOUBLE literals | none: a literal is never narrowed to REAL (PostgreSQL) |
| #417 | `min`/`max` with NaN | 3 |
| #393 | CAST of DOUBLE to VARCHAR | 5 |
| #422 | join on DOUBLE = INTEGER keys | fixed by 4 |
| #449 | comparisons with NaN | both widths |
| #451 | NaN in the threaded `ORDER BY` merge | both widths |

Outside this plan:

- exact-numeric literals: PostgreSQL types `0.1` and `1e-1` as NUMERIC. qdb types them DOUBLE
  and applies the NUMERIC rules where REAL meets them (CASE, COALESCE, IN lists); a projected
  literal in a UNION branch is still DOUBLE, so `SELECT f UNION ALL SELECT 2.5` is DOUBLE
  (PostgreSQL: REAL). This also changes DECIMAL typing.
- the type of a UNION of a float with a DECIMAL (PostgreSQL and DuckDB give the float type).
- the conversion error for an out-of-range `CAST(d AS REAL)`, which needs a run-time error
  channel.

## Measurements

TPC-H SF10 on Parquet `FLOAT`: [TPC-H SF10 on REAL (f32)](TPC-H-SF10-REAL-f32).
