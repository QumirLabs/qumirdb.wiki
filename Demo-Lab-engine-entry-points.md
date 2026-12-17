# Demo Lab engine entry points

This page lists what QumirDB master offers today to a demo stand wrapper and to a future SDK. It covers how a query enters the engine (SQL text, SQL AST, plans), where rows come from, how user code joins a query, and how a query runs and fails. It describes master `63ed2ffb` (2026-12-17). It takes no interface decisions. Every row names a file and a function. "Verified" means checked by running `qdb` or `qdbd` built from that commit.

## Terms

- **wrapper**: a demo stand program that fills a SQL template with allowlisted values and runs `qdb` or calls `qdbd`.
- **SQL AST**: the `NSql::TSqlNode` tree (`qdb/sql/ast.h`). Its expressions are Qumir `NAst::TExpr` nodes.
- **logical plan**: the `IOperator` tree (`qdb/plan/ops/`).
- **s-expression plan**: the text form `(rel …)` of a logical plan (`qdb/sexp/`).
- **lowered plan**: the task graph and its generated kernels, `NScheduler::TLoweredPlan` (`qdb/scheduler/lowering/plan_lowerer.h`).
- **bundle**: the JSON that `qdb --plan-export` writes (`format: qdb.runtime.bundle`).
- **graph spec**: a serialized fragment of a lowered plan that qdbd sends to its nodes (`qdb/scheduler/spec/graph_spec.cpp`).
- **table / source**: `ITable` (`qdb/io/table.h`) is one table that opens scans. `ISource` (`qdb/io/io.h`) is the reader of one scan.
- **module**: user code that `CREATE MODULE` registers in `TExternalModuleCatalog` (`qdb/catalog/external_module.cpp`).
- **minimal change**: "none", "wrapper: …" (outside the engine) or "engine: …" (an issue to fix).

## 1. SQL text

| entry | what exists | what is missing | minimal change |
|---|---|---|---|
| Parse | `TQueryCompiler::Parse` (`qdb/compiler/query.cpp`) → `NSql::TParser::ParseAll` (`qdb/sql/parser.cpp`) over `NSql::TTokenStream` (`qdb/sql/lexer.cpp`). One input may hold several statements. `StripExplain` cuts a leading `EXPLAIN`. | Lexer errors are `std::runtime_error`. Their position is only in the message text, and the error itself has `@ Line: 0` (verified). | none |
| Bind + logical plan | `TQueryCompiler::Prepare` → `BuildPlan` (`qdb/plan/build.cpp`: `BuildQuery`, `BuildSelect`, `BuildFrom`). Aggregates and windows are lowered in `qdb/plan/sql_lowering.cpp`. Names are bound while the plan is built. Returns `std::expected<…, TError>`. | — | none |
| Optimize | `ApplyPlanPasses` (`qdb/plan/pipeline.cpp`), called inside `Prepare`. | Returns `void` and throws type errors (positions: #914). | none |
| Lower, compile, run | `NScheduler::LowerPlanToGraph` → `FinalizeKernels` (`qdb/kernel/finalize.cpp`) → `NScheduler::RunPlanIntoSink` (`plan_lowerer.cpp`). Glue code: `RunQuery` and `ExecutePlan` in `bin/cli.cpp`. | Library and headers are not installed: `qdb/CMakeLists.txt` installs only `.oz` files. | none for the demo |
| Query parameters | None: the lexer has no `?`, `$n` or `:name` token. | Verified: `?` and `:id` give `unexpected character`. `$1` gives `unterminated dollar-quoted string`. | wrapper: render literals (notes) |
| Literals | `readSqlString`, `readNumber` (`qdb/sql/lexer.cpp`). `ParseDateLiteral` → `qdb_try_parse_date` (`qdb/plan/types/date.cpp`, `qdb/modules/qumirdb_runtime.cpp`). | — | wrapper: rules in the notes |
| Table names | `ResolveTablePath` (`bin/cli.cpp`, `bin/daemon.cpp`): a name ending in `.parquet` is used as a path; any other name becomes `<data>/<name>.parquet`. | Names are not confined to `--data`. | wrapper: only `[a-z_][a-z0-9_]*` when users type SQL |
| Statement kinds | `statement` (`parser.cpp`): a query, `CREATE [OR REPLACE] MODULE` or `CREATE [OR REPLACE] FUNCTION`. | `CREATE MODULE … LANGUAGE rust` runs `rustc` and links its code into the engine process. | wrapper: pass one query only; reject `CREATE` and `;` |

Notes on literals (the current demo wrapper scheme):

- Strings: `readSqlString` reads `'…'` and turns `''` into one quote. A backslash is an ordinary character, and there are no `E'…'` strings. So `''` escaping matches the lexer. The allowlist `[A-Za-z0-9_. -]` lets no quote through, and `--` inside a literal stays text. Verified: `SELECT 'it''s', 'a\nb', '-- x'` returns `it's`, `a\nb`, `-- x`.
- Integers: digits only, parsed into int64 by `std::from_chars`. A value above 2^63−1 is an error (verified). Minus is a unary operator, so the range is ±(2^63−1).
- `--` starts a line comment (`TTokenStream::Read`). A template `x -{v}` with `v = -5` comments out the rest of the line, so render negative numbers as `(-5)`.
- Do not quote numbers: a quoted literal next to an INTEGER is read as a DATE (#909, #958).
- Dates: write `DATE 'YYYY-MM-DD'`. `qdb_try_parse_date` accepts `Y-M-D` with surrounding spaces and unpadded parts, for years 1…5874897, and checks the calendar.
  - It rejects `20240101` (verified). Python 3.14 `date.fromisoformat` accepts `20240101` and `2024-W01-1` (verified), so the regex must be `^\d{4}-\d{2}-\d{2}$` and run first.
  - `DATE('…')` is rejected (#1071).
  - An unquoted column named `date` does not parse (#542).
- Statements: the CLI runs every statement of its input and prints one result per statement (verified). qdbd takes one SELECT per request (verified: `distributed execution runs one SELECT statement`).
- Non-ASCII bytes are allowed only inside string literals.

## 2. SQL AST

| entry | what exists | what is missing | minimal change |
|---|---|---|---|
| AST → logical plan | `BuildPlan(types, annotation, TSqlNodePtr, sources)` (`qdb/plan/build.h`). The root must be `NSql::TSqlQuery`, otherwise `expected a query`. It binds the AST in place, so a statement is prepared once (`query.h`). | — | none |
| AST without text | Node structs are public and `MakeSql<T>` creates them (`qdb/sql/ast.h`). Master has #931 (children stored in the node) and #939 (integer `Kind`). The unified `TExpr` SQL AST is not on master. | No builder API and no checks before `BuildPlan`. Expressions follow parser conventions: `NULL` is the call `qdb_sql_null()`, and a string literal is a cast to `StringView` (`primary_expr` in `parser.cpp`). | wrapper: generate SQL text |
| AST → text | `NSql::PrintAst` (`qdb/sql/printer.h`). | Prints an S-expression for goldens, "not for re-parsing". There is no SQL printer. | none |

## 3. Physical plan

| entry | what exists | what is missing | minimal change |
|---|---|---|---|
| `qdb --sexpr -i plan.sexpr` | `ParseSexpr` (`qdb/compiler/query.cpp`) with `NSexp::MakeRelParsers` (`qdb/sexp/parser.cpp`). Operators: `source`, `filter`, `project`, `aggregate`, `join`, `window`, `sort`, `top-sort`, `limit`, `union-all`, `one-row`, `cte-ref`, `late-materialize`, `use-filter`. `EXPLAIN` with `--explain-mode sexpr` prints a plan (`NSexp::PrintRelPlan`). Verified round trip. | It is a logical plan: `Prepare` still runs every optimizer pass. A plan with CTE materializations prints only as text (`Explain`). `(rel source "path")` opens the path as written. A non-`rel` operand crashes (verified, SIGSEGV). | engine: issue (crash) |
| `qdb --plan-export --stdin-json --stdout-json [--cache dir]` | `RunPlanExport` → `ParseRequest` → `BuildBundle` (`bin/plan_export.cpp`). Input: `sql` (CREATE statements, then one query), `dataset.tables[]` with `columns[]{name, type}` and optional `stats`, and `options`. Output: a bundle with `plans`, `graphs.logical`, `graphs.physical`, `exec`, `artifacts` (kernel ASTs, plus wasm with `embedWasm`) and `diagnostics`. Verified. | Export only: nothing native loads a bundle. The browser runtime runs it (`service/static/`). The export turns off runtime filters and late materialization. | none |
| Graph spec (qdbd) | `ExtractFragmentSpecs` and `SerializeGraphSpec` (`graph_spec.cpp`), with `CompileKernelImage` (`qdb/kernel/image.cpp`). `SplitGraph` (`qdbd/actors/query.cpp`) sends them to the nodes. | An internal message format, not an entry. | none |

What a load checks:

- **s-expression**:
  - The parser checks the syntax and the shape of each operator.
  - Columns and types are checked when `AnnotateTypes` runs in the passes; errors there are thrown.
  - Operands are not checked: `MakeRelParsers` applies `StaticPointerCast<IOperator>` to any parsed expression.
- **plan export**:
  - `ParseRequest` and `ParseCatalog` check the JSON shape.
  - Column types go through `ParseTypeText` (`qdb/plan/types/type_text.cpp`) as oz type text: `i64`, `f64`, `string`, `<named Nullable [i64]>`, `<named DATE>`. Unknown names are accepted (#1114).
  - Tables must be listed in `dataset.tables`.
  - Bind errors return `{ok: false, error: {stage: "parse"}}` (verified). Lowering errors keep `ok: true` and go to `diagnostics` with an empty physical graph.
  - The graph is sealed: `TTaskGraph::Validate` (`qdb/scheduler/graph.cpp`) checks that the graph is not empty, every node has a task, there is a source leaf, edge endpoints and lanes are valid, and there is no scheduling cycle. `BuildBundle` also requires a single root.
- **graph spec**:
  - The `Invalid(...)` checks in `graph_spec.cpp` cover index ranges (connections, kernels, nodes, CTE spools, runtime filters), morsels covering their row groups, and edges staying inside the subgraph.
  - A scan names its table by path, and the node opens it with `ResolveTable`.

## 4. Sources

| entry | what exists | what is missing | minimal change |
|---|---|---|---|
| `ITable` | `qdb/io/table.h`. Required: `MakeSource(rowGroups, columns, dictionaryColumns)`, `Schema(types)`, `Stats()`, `Path()`, `MakeLookupSource()`, `PruneRowGroups(...)`. Optional: `DictionaryColumns`, `HasOrderedIntegerRanges`, `MayContainIntegers`. | — | none |
| `ISource` | `qdb/io/io.h`: `Schema(types)`, `Stats()`, `Next(TRowSet&)`. `TRowSet` and `TColumn` hold Arrow-like buffers with `RefCount` and `Destroy`. | — | none |
| Parquet | `TParquetFile` and `TParquetSource` (`qdb/io/parquet/source.cpp`). `ArrowTypeToQumir` maps int8…int64, uint8…uint64, float, double, bool, string, large_string, date32, date64 (as BIGINT) and decimal128. | Unsupported: TIMESTAMP (verified error), binary, lists, structs. decimal256 is an error. | engine: issue (TIMESTAMP) |
| Custom table, local | Any `ITable` works through `TTableSourceFactory` (`qdb/plan/build.h`) and `TSourceOperator`. `LowerSource` registers the table by `Path()`; `ResolveTable` (`graph_spec.cpp`) uses it before opening a file. Examples: `TPruningSource` (`test/test_aggregate.cpp`), `TSchemaOnlySource` (`bin/plan_export.cpp`). | The `qdb` and `qdbd` factories always build `TParquetFile` (`RunQuery` in `bin/cli.cpp`, `RunDaemon` in `bin/daemon.cpp`). | demo: write Parquet first; SDK: a C++ program with its own factory |
| Custom table, qdbd | — | Nodes open every scan path with `TTableCache` or `TParquetFile` (`ResolveTable`), so only Parquet works. | none |
| Generator, stream | A finite generator fits `ISource::Next`. | No unbounded input. Scans are split before the run, from the row counts that `PruneRowGroups` returns. | demo: finite batches or Parquet files |

What a source must provide:

- `Path()`: unique per table. It keys the table in the task context.
- `PruneRowGroups`: at least one `TScanRowGroup{RowGroup, RowCount, ByteSize}`. An empty list is an empty scan. Row groups are the unit of scan splits (`ScanSplits` in `plan_lowerer.cpp`).
- `MakeSource`: called once while lowering, only for the schema of the needed columns (`BuildSourceRuntimeType`, `qdb/exec/planner_helpers.cpp`), and once per scan lane (`MakeParquetScanTask`). So it must be cheap and safe to call from several threads. The reader's schema gives the order of its output columns.
- `Next`: fills the `TColumn`s in that order:
  - fixed-width values for every row;
  - an Arrow validity bitmap, or null when there are no NULLs;
  - bool as bits, with `DataBitOffset`;
  - DATE as i32 days;
  - strings as 4- or 8-byte offsets plus bytes.

  A batch lives until `Release` drops `RefCount` to 0 and calls `Destroy`.
- `Stats()`: may return null; the planner then has no estimates.

## 5. Native UDFs

| entry | what exists | what is missing | minimal change |
|---|---|---|---|
| `CREATE MODULE` | `create_module_stmt` (`parser.cpp`) and `TExternalModuleCatalog::Apply`: `CREATE [OR REPLACE] MODULE m LANGUAGE rust\|kumir\|ozlang AS $$…$$`. | — | none |
| `CREATE FUNCTION` | `create_function_stmt`: `CREATE [OR REPLACE] FUNCTION f(a T, …) RETURNS T\|(T1, T2, …) SET MODULE TO m [SET SYMBOL TO s]`. Needed only for Rust; Kumir and oz-lang functions come from their source. Overloads are keyed by argument types (`FunctionKey`). | — | none |
| Function kinds | Scalar only. Usable in SELECT, WHERE and inside aggregates (verified: `SUM(kumir_sq(amount))` matches DuckDB). | No aggregate UDFs. No table functions: `table_factor` takes only table names and subqueries. | none |
| Types | Arguments and results use the SQL types of `type_name`: BOOL, INT, BIGINT, REAL, DOUBLE, TEXT, DATE, TIMESTAMP, DECIMAL. `RETURNS (…)` maps to a `#[repr(C)]` struct and gives one column per field (`test/regtest/cases/external_modules/rust_struct_result.sql`). A NULL argument gives NULL (verified for Rust and Kumir). | TEXT arguments fail at kernel compilation for both Rust and Kumir (verified). | engine: issue |
| Compile and load | Rust: `CompileRust` runs `rustc --emit llvm-bc` (wasm64: `cargo rustc -Z build-std`). The bitcode is cached in memory per module and target (`ModuleBitcode`) and linked before optimization (`ComposeReferenced`). The native Rust std is loaded once (`EnsureRustRuntime`). Kumir and oz-lang modules are parsed into each query (`TExternalCatalogSnapshot`). | rustc must use qdb's LLVM version (`docs/building.md`). Known issues: #1105 (macOS linker warning, seen here), #1020 (relative `--cache`), #721 and #728 (parsed again per query). | none |
| Cost per query | Whole CLI process, warm JIT cache, 3 runs each: 0.06 s without a UDF, 0.07 s with a Kumir UDF, 0.10 s with a Rust UDF. | The CLI catalog lives as long as one process, so a Rust module is compiled on every run. | none |
| Scope | CLI: one process. Plan export: one request. qdbd: one catalog per daemon, shared by all requests (`RunDaemon`). | qdbd cannot run a UDF. Verified: `kernel image compilation failed: undefined identifier kumir_root`. Only `FinalizeKernels` and the plan export call `ComposeReferenced`; `CompileKernelImage` does not. | engine: issue |

## 6. Execution

| entry | what exists | what is missing | minimal change |
|---|---|---|---|
| Local, in process | `RunPlanIntoSink(lowered, ISink&, settings, TWorkerPool&, diagnostics)` (`plan_lowerer.cpp`). `ISink::Write(TRowSet)` and `Flush` (`qdb/io/io.h`). Sinks: `TCsvSink`, `TConsoleSink`, `TNullSink` (`qdb/io/text/sink.h`). | No cancel handle and no deadline. | none |
| `qdb` CLI | `qdb --sql --data <dir> -i q.sql --format '<escape>csv'`. Settings as `--section:key=value`. | — | none |
| Web service | `service/server.cpp`: `/api/run` starts one `qdb` process per request; `/api/explain` starts `qdb --plan-export`; `/api/cancel?runId=` kills the process. | No timeout. | wrapper: one process per query, with its own limits |
| qdbd | `POST /api/run` with SQL as the body and an optional `X-Qdb-Plan-Width` header (`qdbd/http/router.cpp`). The answer is CSV (`TCsvSink` in `qdbd/actors/query.cpp`). Verified on one node. | One SELECT per request. UDFs fail (section 5). A run-time error hangs until the client hangs up (#564; verified: 60 s, then `Query: cancelled`). | none |
| CPU | `scheduler:workers` (default: logical CPU count), `scheduler:mode=single`, `scan:max_tasks`; qdbd also `actors:threads` (`qdb --help`). | — | none |
| Memory | Only `memory:allocator`. | No per-query limit. Known memory peaks: #1013 (keyless join, for example a range join without a key), #808, #334. | wrapper: OS limits on the process |
| Cancel, timeout | `TThreadedScheduler::Cancel` (`qdb/scheduler/impl/threaded_scheduler.cpp`). qdbd cancels when the client hangs up (`CancelOnHangUp` → `TCancelQuery`). | `RunPlanIntoSink` and the CLI offer no cancel or timeout. qdbd has no server-side deadline. Also #707. | wrapper: kill the process or close the connection after a timeout |
| Metrics | CLI stderr: `Returned N rows in X seconds` (`ExecutePlan`). `--timing` adds `Planning`, `KernelBuild`, `JitLLVM` and `Cpu`. `--instrumentation:operators=true` prints `operator-instrumentation schema_version=1` key=value lines per task and stage. qdbd headers: `X-Qdb-Rows`, `X-Qdb-Planning-Seconds`, `X-Qdb-KernelBuild-Seconds`, `X-Qdb-JitLLVM-Seconds`, `X-Qdb-Execute-Seconds` (verified). The service turns the `Returned` line into `rows` and `processingMs` (`ParseRunStats`). | The CLI has no JSON metrics. | none |
| Errors | Library: `Parse`, `Prepare`, `BuildPlan` and `RunPlanIntoSink` return `std::expected<…, NQumir::TError>`; the passes and lowering throw. CLI: message on stderr, exit code 1. Plan export: `{ok: false, error: {stage, message}}` with exit code 0. qdbd: HTTP 400 with the text, or 503 when no compute node is free. | No error codes or stages in the CLI. Run-time errors have no `Error:` prefix and no position. A missing table names the server path (verified). | wrapper: map exit code and stderr; hide paths |

Notes:

- `Returned N rows in X seconds` measures only `RunPlanIntoSink`, sink output included. Planning, kernel build and JIT happen before it, because `ExecutePlan` calls `FinalizeKernels` first. The line is printed also with `--format null`.
- CSV writes a NULL string as an empty field and other NULLs as `NULL` (#711). qdbd and the service use the same `TCsvSink`.
- Verified error texts:
  - `Error: unknown input column: nosuch @ Line: 1, Byte: 40, Column: 40` (bind error).
  - `invalid input syntax for type date: "south"` (run-time error).

## 7. SQL coverage

Method:

- Engine: master `63ed2ffb`, `qdb --sql --format '<escape>csv'` with the default threaded scheduler.
- Reference: the DuckDB 2.0.1 CLI with `-no-agent -csv`.
- Data: synthetic Parquet written with pyarrow 24.
  - `events`: 60 rows in 4 row groups, with NULLs.
  - `dims`: 6 rows, one region/city pair unmatched on purpose.
  - `rates`: 5 validity intervals with gaps.
  - `events_ts`: `events` plus a TIMESTAMP(us) column.
- Comparison: rows in order, numbers to 9 significant digits, `NULL` and an empty field treated alike (#711). Queries use explicit `NULLS LAST` where the default NULL order differs (qdb follows PostgreSQL).
- "Works" means the same rows as DuckDB.
- Beyond `SUM`, window functions are limited to `rank`, `avg` and `max` (`TWindowCollector::Emit`). See #183, #541 and #697.

| construct | status | issue or repro |
|---|---|---|
| `SUM(amount) OVER (PARTITION BY region)` | works | — |
| `SUM(amount) OVER (PARTITION BY region, cat)` | works | — |
| `amount / SUM(amount) OVER (PARTITION BY region)` | works | — |
| `SUM(SUM(amount)) OVER (PARTITION BY region)` with `GROUP BY` | works | — |
| `NULLIF(qty, 0)` | unsupported | #760 (`unknown function: nullif`); `CASE WHEN qty = 0 THEN NULL ELSE qty END` works |
| `COALESCE(region, 'unknown')`, `COALESCE(amount, 0)` | works | DATE literals in COALESCE: #916 |
| searched and simple `CASE` | works | — |
| CTE | works | — |
| CTE used twice (`FROM t a CROSS JOIN (SELECT SUM(s) FROM t) b`) | works | compile time of deep CTE chains: #937 |
| CTE joined with itself | works | — |
| `LEFT JOIN dims d ON e.region = d.region AND e.city = d.city` | works | — |
| `ORDER BY` a computed alias (`SUM(amount) * 2 AS s2 … ORDER BY s2 DESC`) | works | — |
| `ORDER BY amount * qty DESC NULLS LAST, id LIMIT 10` (expression not in SELECT) | works | — |
| `d >= DATE '2024-01-10' AND d < DATE '2024-02-01'` | works | — |
| `ts >= … AND ts < …` on a Parquet TIMESTAMP column | unsupported | `column "ts" has unsupported type TIMESTAMP` |
| TIMESTAMP literal with a time of day | unsupported | #958; `CAST('2024-01-10 12:00:00' AS TIMESTAMP)` → `invalid input syntax for type date` |
| `d >= CAST('2024-01-10' AS TIMESTAMP)` (midnight) | works | TIMESTAMP is typed as a day count (#958) |
| `JOIN rates r ON e.cat = r.cat AND e.d >= r.valid_from AND e.d < r.valid_to` | works | hash join on `cat`, interval as residual |
| the same as `LEFT JOIN` | works | — |
| `JOIN rates r ON e.d >= r.valid_from AND e.d < r.valid_to` (no key) | works | keyless nested-loop join (`LowerCrossJoin`); memory: #1013 |
