# Kernel compilation details

Implementation reference checked against [`f5e786f`](https://github.com/resetius/qumirdb/commit/f5e786f35ed95cdaa452eeaf31da5bca18071771). Fundamental explanations remain in [docs/arch](https://github.com/resetius/qumirdb/tree/master/docs/arch).

`TGeneratedKernel` and `TKernelSlot` are declared in
[generated.h](https://github.com/resetius/qumirdb/blob/f5e786f35ed95cdaa452eeaf31da5bca18071771/qdb/kernel/generated.h). Generation records the AST, named
entrypoints, referenced payload storage, execution-stage identity, and a slot.
Slot function order matches `Entrypoints`; the slot retains the runner and,
on the cached path, a separate JIT lifetime owner.

`TKernelCompiler::EmitKernel` appends to the configured sink. With `BindNow`
it binds immediately; normal lowering sets it false and finalizes the collected
query programs later. `Stage` is diagnostic, while `ExecStageId` is the identity.
Sort key and aggregate output-layout metadata accompany the generated program.

[JitFinalizeKernels](https://github.com/resetius/qumirdb/blob/f5e786f35ed95cdaa452eeaf31da5bca18071771/qdb/kernel/finalize.cpp) deduplicates AST/entrypoint
specifications, builds a fused program, binds entries, and retains payloads and
external runtime ownership. `QDB_JIT_CACHE_DIR` enables the native object cache.
Referenced external modules currently bypass that cache path. A warm cache
still leaves frontend and query-specific compilation/linking work.

The browser finalizer in [plan_export.cpp](https://github.com/resetius/qumirdb/blob/f5e786f35ed95cdaa452eeaf31da5bca18071771/bin/plan_export.cpp) exports a
query-level wasm64 artifact and stage entrypoint map. It uses Memory64, without
a wasm32 ABI fallback. Export does not execute the native graph.

## Consumers

- Physical graph JSON attaches kernel artifacts to semantic task groups by
  `ExecStageId`. Scheduler-only plumbing has separate monotonically assigned
  `task:<id>` groups; debug strings are display-only.
- `BuildExecPlan` collapses physical lanes and contracts plumbing using stable
  stage/input IDs, producing an exporter-neutral typed DAG.
- The exec JSON codec indexes kernels by `ExecStageId`; stage entrypoints and
  physical graph artifacts therefore refer to kernels emitted by the same
  scheduler lowering. Sort stages take `radixKeys` directly from retained
  kernel metadata. Nothing is lowered or compiled twice.

## TPDE backend

Added by PR #709, not merged yet. Experimental; not in CI or the tests.
`--kernel:backend=tpde` compiles the fused program with the TPDE codegen of
Qumir instead of LLVM: Qumir lowers it, runs its IR passes, emits one ELF object
with `TTpdeBackend` and links it with ORC/JITLink, as the LLVM path links cached
objects (QumirLabs/qumir#293). Kernel JIT is several times faster; the code runs slower.

| Topic | Rule |
|---|---|
| Platforms | Linux AArch64 and x86-64 with LLVM 22.1 or 23.1, which TPDE's encoder generator needs. macOS fails at configure. |
| Build | `git submodule update --init --checkout externals/tpde`, then `git -C externals/tpde submodule update --init deps/fadec deps/disarm`, then configure with `-DQDB_ENABLE_TPDE=ON`. The submodule has `update = none`, so `--recursive` and CI skip it. |
| JIT cache | Off for tpde: the object cache is built on the partitioned LLVM codegen. `--jit:cache_dir` has no effect. |
| Unsupported construct | The query fails with Qumir's `tpde: unsupported ...` error. No LLVM fallback, not even per function. External modules with LLVM bitcode fail the same way. |
| Timing | `--timing` prints `JitTpde:` instead of `JitLLVM:`; the benchmark runners parse only `JitLLVM`. |
| qdbd | The coordinator compiles the kernel image with `TTpdeBackend`, without the JIT cache; the nodes link it with ORC/JITLink like an LLVM image (PR #714 and QumirLabs/qumir#296, not merged yet). `kernel.backend=vm` fails the query: an image holds native code. |
| Not covered | Plan export ignores the setting. |

## Deferred row errors

Introduced in [#615](https://github.com/QumirLabs/qumirdb/pull/615).

A runtime function that fails on a row (integer `abs` of the minimum value,
`qdb_decimal64_overflow`, `qdb_sql_date` on an invalid string with #603) throws unless the
running kernel call defers row errors. The rule is in
[docs/arch/scheduler_runtime.md](https://github.com/resetius/qumirdb/blob/master/docs/arch/scheduler_runtime.md#compiled-kernels).
Terms: *deferred* means the function records the failure and returns a
placeholder; *strict* means it throws.

| SQL construct | Kernel and rows it evaluates | Error of a row the operator does not output |
|---|---|---|
| Select-list expression | project step of a pipeline ([[Pipeline kernel|Pipeline-kernel]], #1085): every row of a window that selects at least half of its rows, else only the selected rows | deferred, then raised by a strict masked pass over the selected rows |
| `CASE WHEN` branch, later `COALESCE` argument | evaluated only when reached | not evaluated |
| `WHERE` predicate | filter, the rows its input selects | raised (strict); a conjunct does not guard another ([#616](https://github.com/QumirLabs/qumirdb/issues/616)) |
| Join residual (`ON` beyond the keys) | join, candidate pairs | raised (strict) |
| Aggregate argument | aggregate update, selected rows | raised (strict) |

- `DeferRowError()` (`qdb/kernel/execution_context.h`) is what a failing runtime
  function calls; it reads the pinned `TExecutionContext`. Without a pinned
  context (raw kernel callers in unit tests) errors stay strict.
- `BeginRowErrorDeferral()` sets `DeferRowErrors` and returns the saved flags;
  `EndRowErrorDeferral(saved)` restores them and reports whether a row failed. The
  project step of the pipeline kernel (`qdb/kernel/state/pipeline.oz`, since #1085;
  `project.oz` is gone) calls them through the `qdb_row_errors_begin` /
  `qdb_row_errors_end` externs around the first entry call.
- The second, strict pass passes the window's (or batch's) selection as the project
  entry's selection argument; null evaluates every row, so input without a selection
  re-runs whole and raises the first failing row. A window that selects fewer than
  half of its rows runs only the masked loop, still with errors deferred first.
- The browser runtime mirrors this in the `qdb_row_errors_begin` / `qdb_row_errors_end`
  imports of `createQdbEnv`: `holder.deferRowErrors`, `holder.rowErrorDeferred` and
  `deferRowError()`.
- A new fallible runtime function follows the same pattern in C++ and JS:
  `if (!DeferRowError()) { throw ...; } return <any value>;`. Its oz callers
  must stay finite and defined when it returns: `qdb_decimal_from_f32` looped
  forever on an infinity until it returned right after the overflow call.
