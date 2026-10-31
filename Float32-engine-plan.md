# Float32 engine plan

Plan for making FLOAT a first-class 4-byte type of the engine (issue
[#218](https://github.com/resetius/qumirdb/issues/218)), written against master
[`9d589683`](https://github.com/resetius/qumirdb/commit/9d5896839643dcdb93464090412040d7e0866732)
(PR #413). Qumir has `f32` since QumirLabs/qumir #165–#167 (pinned by #410 and #414). The
Parquet reader still widens FLOAT columns to `f64` (`WidenFloatColumns`), so every operator
after the scan sees DOUBLE; see [Column value representation](Column-value-details#float-widths).

Terms. *FLOAT* is the SQL type: `FLOAT` = `REAL` = `FLOAT4`, 32 bits. *DOUBLE* is `DOUBLE`
= `FLOAT8` = `DOUBLE PRECISION`. `f32` and `f64` are the Qumir types (`TFloatType::F32`,
`F64`). *Widening* `f32` -> `f64` is exact and monotonic; *narrowing* `f64` -> `f32` rounds
to nearest. DuckDB is 1.5.6, checked with `typeof` on 2026-10-30.

## Decision

FLOAT is stored and computed as `f32`: 4-byte columns, and `f32` arithmetic and comparisons
in the kernels (Qumir `FAdd32`, `FCmp*32`, LLVM `float`). `f64` stays where SQL gives
DOUBLE: `sum` and `avg` results, aggregate state words, planner statistics, and runtime
externs. The earlier proposal, a logical FLOAT named type over `f64`, is dropped: every FLOAT
operation would need a rounding cast, FLOAT columns would keep 8 bytes, and the planner would
carry two types for one value.

Kernel contract:

- no runtime extern takes or returns `f32`: the Qumir VM FFI passes only `f64`. Oz code widens
  the argument and narrows the result.
- no `i128` <-> `f32` conversion in a kernel: the Qumir VM lacks it. DECIMAL <-> FLOAT goes
  through `f64`.
- float keys are compared and hashed as canonical bits for both widths: `-0.0` becomes `+0.0`,
  and every NaN becomes one quiet NaN.

## Behaviour now and after

`f`, `g` are FLOAT columns, `d` DOUBLE, `n` INTEGER, `x` DECIMAL.

| SQL | Now (`9d589683`) | After | Rule |
|---|---|---|---|
| FLOAT column in a scan or a late lookup | `f64`: the reader widens it, 8 bytes per value | `f32`, 4 bytes, no conversion | the column type is the SQL type |
| `CAST(e AS FLOAT)`, `REAL`, `FLOAT4` | `FLOAT` is `f64`; `REAL`, `FLOAT4` are unknown names | `f32` | `FLOAT`, `REAL`, `FLOAT4` -> `f32`; `DOUBLE`, `FLOAT8`, `DOUBLE PRECISION` -> `f64` |
| `f + g`, `f * 2`, `f - n` | DOUBLE (16777216 + 3 = 16777219) | FLOAT (16777220) | a float with an integer gives the float; two floats give the wider one (Qumir `CommonNumericType`, as in DuckDB) |
| `f + d` | DOUBLE | DOUBLE | the wider float |
| `f / 4`, `f / n` | DOUBLE | FLOAT | `/` keeps the float operand; integer `/` integer stays DOUBLE |
| `f = 0.1`, `f IN (0.1)`, `f = 16777217`, `f + 1.5` | the literal is `f64`: the rows holding `0.1` and `16777216` do not match | the literal is narrowed to `f32`: both match, as in DuckDB | a numeric literal beside FLOAT is FLOAT when it is finite in `f32` (Qumir's literal rule); otherwise the operation is DOUBLE |
| `f = d`, `f = CAST(0.1 AS DOUBLE)` | DOUBLE comparison | DOUBLE comparison | a non-literal DOUBLE operand widens `f`: typing writes `cast(f, f64)` |
| `f = 1e-1` | DOUBLE comparison | FLOAT comparison; DuckDB compares in DOUBLE | known difference: the lexer does not tell `1e-1` from `0.1` (follow-up below) |
| `f + x`, `f < x` | DOUBLE | FLOAT: `x` goes through `qdb_decimal_to_f64`, then is narrowed | DuckDB: FLOAT with DECIMAL gives FLOAT, as DOUBLE with DECIMAL gives DOUBLE today |
| `CASE WHEN c THEN f ELSE 2.5 END`, `coalesce(f, 1)`, `f IN (g, 1)` | DOUBLE | FLOAT | the same common type as arithmetic |
| `UNION`: FLOAT with INTEGER / DOUBLE / DECIMAL | DOUBLE / DOUBLE / `DECIMAL(38,s)` | FLOAT / DOUBLE / `DECIMAL(38,s)` | `UnifyUnionBase` takes the arithmetic rule; a decimal still wins, as for DOUBLE (DuckDB gives the float type) |
| `abs(f)`, `-f`, `round(f)`, `round(f, k)`, `f % 2` | DOUBLE | FLOAT | `f32` overloads in `qumirdb.oz`; `round` and `%` call the `f64` externs and narrow |
| `stddev_samp(f)` | DOUBLE | DOUBLE: the argument is widened before it is squared | DuckDB DOUBLE; `EmitStddevSamp` today casts only non-float arguments |
| `CAST(f AS BIGINT)`, `CAST(f AS INTEGER)` | through `f64`, truncates (#412) | from `f32`, by the DOUBLE rule | DuckDB rounds half to even (2.5 -> 2, 3.5 -> 4); #411 and #412 fix both widths |
| `CAST(f AS DECIMAL(18,10))`, `f` = `0.1` | `0.1000000015` (through `f64`) | `0.1000000000` | `f * 10^s` is rounded in `f32`, then converted exactly (`qdb_decimal_from_f32`); DuckDB gives `0.1000000000`, and `0.09999999980506447872` for `DECIMAL(38,20)` |
| `CAST(x AS FLOAT)` | DOUBLE | through `f64`, then narrowed | a double rounding in the last bit is possible; DuckDB converts directly |
| `CAST(d AS FLOAT)`, `d` out of FLOAT range | DOUBLE value | `inf` | DuckDB raises a conversion error; qdb has no run-time error channel (as in #411) |
| `CAST(f AS VARCHAR)` | error (#393) | error naming FLOAT | #393 |
| `sum(f)` | DOUBLE | DOUBLE: an `f64` state fed with widened values | DuckDB `SUM(FLOAT)` is DOUBLE |
| `avg(f)` | DOUBLE | DOUBLE | `sum / cast(count, f64)` |
| `min(f)`, `max(f)` | DOUBLE | FLOAT: the state is `f64`, the projection above the aggregate narrows it back (exact) | DuckDB gives FLOAT. The aggregate output column is its 8-byte state buffer, as for integer `min`/`max` |
| `GROUP BY f`, `DISTINCT f`, `count(DISTINCT f)` | `f64` key, 8 bytes | `f32` key, 4 bytes, canonical 32-bit bits | `-0.0` and `0.0` form one group, all NaNs one group, as for DOUBLE |
| `JOIN ... ON f = g`, its runtime filters and hash shuffle | `f64` keys | `f32` keys | the key operations of `GROUP BY` |
| `JOIN ... ON f = d` / `ON f = n` / `ON d = n` | `f64` keys / error "join key types incompatible" (#422) / error (#422) | `f` widened / `n` cast to FLOAT / `n` cast to DOUBLE | `CoerceJoinKeys` casts both keys to the common numeric type, not only integers |
| `ORDER BY f`, top-N, window `ORDER BY f` | 64-bit radix key | 32-bit radix key `qumir_radix_key(f32)` | the order of `-0.0`, `0.0` and NaN is the DOUBLE one (#415) |
| `sum(f) OVER (...)`, `avg(f) OVER (...)` | DOUBLE | DOUBLE | DuckDB DOUBLE |
| `max(f) OVER (ORDER BY ...)` | DOUBLE | FLOAT | DuckDB FLOAT |
| printed value: console, CSV, browser | `0.10000000149011612` | `0.1` | the shortest decimal that reads back as the same `f32` (`std::to_chars(float)`; the same in the browser) |
| statistics, histograms, row-group pruning | FLOAT statistics are read as doubles | unchanged; an `f32` literal is widened for the comparison; an interval of an `f32` expression is rounded outward in `f32` | widening is exact; an `f32` result can fall outside the outward-rounded `f64` interval |
| estimated widths, shuffle and sort row sizes | 8 bytes | 4 bytes | one width function |
| runtime externs and UDFs (`qdb_round`, `qdb_sqrt`, external modules) | `f64` | `f64`; an `f32` argument is widened in oz | the Qumir VM FFI has no `f32` |
| functions qdb does not have yet (`floor`, `ceil`, `sqrt`, `ln`, ...) | - | - | when added, they follow DuckDB's result types: `floor`, `ceil` give FLOAT, `sqrt`, `ln` give DOUBLE |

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
| 4 | SQL FLOAT type and typing | type names, result types, literal rule, join-key and union coercion, aggregate and window result types | 2, 3 | L |
| 5 | FLOAT functions and casts | `f32` overloads in `qumirdb.oz`; FLOAT <-> DECIMAL and integer casts as in DuckDB | 4 | M |
| 6 | FLOAT columns stay `f32` | the native and browser readers keep FLOAT as `f32`; `WidenFloatColumns` goes | 4, after 5 | M |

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

### 4. SQL FLOAT type and typing

- Files: `qdb/sql/parser.cpp` (type names), `qdb/kernel/annotate_type.cpp` (`CommonNumeric`,
  `/`, the literal rule, a decimal beside FLOAT), `qdb/plan/passes/typing.cpp`
  (`UnifyUnionBase`; `CoerceJoinKeys` for every numeric pair, fixing #422),
  `qdb/plan/sql_lowering.cpp` (`min`/`max` of FLOAT narrowed back; `stddev_samp` widens an
  `f32` argument), `qdb/plan/ops/window.cpp`,
  `qdb/plan/passes/const_fold.cpp` (a folded `f32` value stays a typed `f32` literal),
  `qdb/plan/passes/estimate_stats.cpp` (an `f32` literal bound). `qdb/plan/build.cpp` does not
  change.
- Tests: a new suite `float_sql` over a DOUBLE fixture through `CAST(d AS FLOAT)`: arithmetic and
  `/`, comparisons with `0.1`, `16777217` and a DOUBLE column, CASE / COALESCE / IN,
  `GROUP BY` / `DISTINCT`, joins FLOAT = FLOAT / DOUBLE / INTEGER, `ORDER BY` with NaN, `+-0`,
  `+-inf` and NULL, `sum` / `avg` / `min` / `max` / `stddev_samp`, windows, `UNION`; schemas and values checked
  against DuckDB; single, threaded and JS variants. One #422 case in an existing join suite.
- Risks: the largest stage. The planner typing must agree with Qumir's typing of the kernel
  (`CommonNumeric` mirrors Qumir's `CommonNumericType`, which already gives FLOAT with an
  integer -> FLOAT). The folder reads a float result back from `Eval` text (`std::fixed`, 15
  decimals), so an `f32` fold should take `EvalRaw` and keep the type. Existing goldens must
  not change, apart from the #422 cases.
- Consistency: after stage 3 `GROUP BY` `min`/`max` of `f32` returns `f64` (`qdb/plan/ops/aggregate.cpp:41`) while window `max` keeps `f32` (`window.cpp:35-45`); DuckDB returns FLOAT for `min`/`max`, so stage 4 must make both surfaces the same (narrow the aggregate result back to `f32`).

### 5. FLOAT functions and casts

- Files: `qdb/modules/qumirdb.oz` (`f32` overloads of `abs`, `round` and `%`;
  `qdb_decimal_from_f32` scaling in `f32`), `qdb/kernel/cast_rules.cpp` (FLOAT ->
  DECIMAL by `qdb_decimal_from_f32`; DECIMAL -> FLOAT by `qdb_decimal_to_f64` and a narrowing
  `cast`; FLOAT -> integer by the DOUBLE rule; `SqlTypeName` says FLOAT),
  `qdb/kernel/annotate_type.cpp` (`NumericPreservingUnaryCall` and function result types),
  `KernelLibVersion`.
- Tests: `float_sql` cases `functions.sql` and `cast.sql` against DuckDB (`0.1` to
  `DECIMAL(18,10)` and `DECIMAL(38,20)`, `round(f, 2)`, `f % 2`, integer casts of `2.5` and
  `3.5` once #412 lands).
- Risk: `round(f, k)` computed in `f64` can differ from DuckDB's float computation in the last
  bit; the PR compares a sweep of values with DuckDB.

### 6. FLOAT columns stay `f32`

- Files: `qdb/io/parquet/source.cpp` (FLOAT -> `TFloatType(F32)`, FLOAT data in
  `RecordBatchToRowSet`; `WidenFloatColumns` and the `arrow/compute` include go),
  `qdb/io/parquet/row_reader.cpp` (late lookup), `qdb/io/parquet/row_group_predicate.cpp` and
  `qdb/modules/row_group_interval.oz` (`f32` operands: exact comparisons, outward `f32` rounding
  for arithmetic), `service/static/browser_parquet.js` (FLOAT -> `f32`). Statistics stay
  doubles. Goldens of `test/regtest/cases/parquet_float` are canonized after a DuckDB check
  (`literal_compare` now matches DuckDB, `f + n` is FLOAT, printing). The "Float widths"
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
| #411, #412 | `CAST(DOUBLE AS BIGINT)`: NaN, rounding | 5 |
| #415 | `ORDER BY` with `-0.0` / `0.0` | 3 |
| #416 | out-of-range DOUBLE literals | 4 (literal narrowing) |
| #417 | `min`/`max` with NaN | 3 |
| #393 | CAST of DOUBLE to VARCHAR | 5 |
| #422 | join on DOUBLE = INTEGER keys | fixed by 4 |

Outside this plan:

- exact-numeric literals: `0.1` as DECIMAL and `1e-1` as DOUBLE, as in DuckDB. This also
  changes DECIMAL typing.
- the type of a UNION of a float with a DECIMAL (DuckDB gives the float type).
- the DuckDB conversion error for an out-of-range `CAST(d AS FLOAT)`, which needs a run-time
  error channel.
