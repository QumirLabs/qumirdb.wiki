# Kernel runner: LLVM and Qumir VM backends (plan)

Plan for issue [#109](https://github.com/QumirLabs/qumirdb/issues/109), written against qdb master
[`b29542d4`](https://github.com/QumirLabs/qumirdb/commit/b29542d4) and Qumir
[`42d03382`](https://github.com/QumirLabs/qumir/commit/42d033820f96c1e687477b305e7b954add7ed178)
(the submodule pin). Owner's constraint (2026-10-31): change Qumir minimally and non-invasively,
split the work into separate PRs. The detailed plan in the issue comments stays the reference
for the end state; this page is the smallest path to it and says where it differs.

Terms. *Program* is the compiled code of one query: Qumir `TModule` plus the bytecode in the
`TVMCompiler` code cache (`TFunction::Exec`). *Instance* is the mutable VM state of one
`TInterpreter`: its `TRuntime` (globals, stack, registers, argument words). *Entry* is a kernel
function that the host calls (`agg_dispatch`, `<kernel>`, ...). *Kernel ABI* is today's entry
signatures: every argument is a pointer, `i64` or `bool`; every result is `void`, `i64` or `bool`.

## What exists and what blocks the VM

| Area | Now | Gap for kernels on the VM |
|---|---|---|
| Kernel preparation (qdb) | `JitFinalizeKernels`: dedup, `BuildFusedProgram`, then `TLLVMRunner::CompileKernelAst` or `CompileFusedKernelsCached`; native pointers go to `TKernelSlot::Fns` | no VM path; slot owns an LLVM runner |
| Kernel calls (qdb) | 21 `reinterpret_cast<TFn>(slot->Fns[i])(...)` in `kernel/compiler.cpp`, `exec/runtime_filter.cpp`, `exec/instrumentation/operator.cpp`; processors call `std::function` wrappers | calls assume a native pointer |
| VM use in qdb today | `TVmFunction` (constant folding, row-group predicates): compose, resolve, transform and lower with public Qumir API, then `TInterpreter::EvalRaw` | single-threaded helper, one entry |
| Browser | LLVM compiles kernels to wasm; JS runs the plan | not the VM; not affected |
| Qumir program/instance split | program = `TModule` + `TVMCompiler`; instance = `TRuntime` inside `TInterpreter`. Execution reads only `Module.Functions`, `Exec` and the const type table | the split exists, three things break it (rows below) |
| Lazy compilation | `DoEvalRaw` and `EVMOp::Call` compile a callee on first use and write `TFunction::Exec` and the code cache | two instances on one program race |
| Per-call wrapper | `Eval`/`EvalRaw` run the module constructor and destructor around every call | no "initialize once, call many" |
| Async event pump | `DoEvalRaw` calls `robot/turtle/drawer/painter/io_process_events`, which `std::move` global queues | instances on two threads race on globals |
| Errors | a missing extern symbol throws `std::runtime_error` from `Compile`, in the middle of a run | no check before execution |
| Externs | `dlsym(RTLD_DEFAULT, name)` or `Packed` builtins; qdb exports runtime symbols (`-rdynamic` comes from `qumir_codegen_llvm`) | none: no new extern registration |

Known VM limits that kernels already avoid: the FFI passes floats only as `f64`, and the VM has no
`i128` <-> `f32` conversion (see [Float32 engine plan](Float32-engine-plan)). The `.oz` kernel
libraries declare no module-level variables, so the module constructor should be absent
(`ModuleConstructorFunctionId == -1`); stage 3 checks this for generated programs.

## Design

| Concern | LLVM backend | VM backend | Rule |
|---|---|---|---|
| Preparation | as now | lower the same fused AST with the kernel frontend options of `KernelRunnerOptions` (`qumirdb.oz`, overloads, no definite assignment, `use qumirdb`), then `TVMCompiler::Prepare(entries)` | once per query; same dedup and fusion; no compilation after preparation |
| Ownership | slot holds runner + JIT lifetime | slot holds `TModule` + `TVMCompiler` + fused AST storage + external catalog | the program lives while any slot lives |
| Entry handle | native pointer | `TFunction*` | one handle per `Fns` index |
| Call | typed native call | `Invoke` on the worker thread's `TInterpreter` (created and `Initialize`d on first use) | one branch per batch call, not per row |
| Mutable state | native stack | one `TInterpreter` per worker thread, reused for all calls | thread-local instance, no shared interpreter, no lock |
| Threads and task migration | nothing to pass | nothing to pass: kernels keep no state between calls, so any task can use the instance of the thread it runs on | schedulers and tasks do not change |
| Cleanup (destroy kernels in processor destructors) | as now | as now | no context needed |
| Errors | compile errors at finalization | `Prepare` errors at finalization | no silent fallback to LLVM |
| Selection | `--kernel:backend=llvm` (default) | `--kernel:backend=vm` | one engine setting; plan export (wasm) ignores it |
| Persistent cache | `--jit:cache_dir` | none | VM bytecode cache is out of scope |
| External modules with LLVM bitcode or native code | supported | rejected at finalization | explicit error |

Why a per-thread instance and not the explicit thread context of the issue plan (stages QDB A and
QDB B). Owner (2026-10-31): VMs are called per thread, not per task. An entry call keeps no VM state
after it returns: kernels have no module globals, and task progress lives in host-owned state passed
as arguments. So a task may run on any worker's instance, and no task or scheduler change is needed.
Memory: `DoEvalRawAsync` does `Runtime.Stack.reserve(128 MiB)` on a `std::vector<char>`, a plain
heap allocation done once per instance (later calls find the capacity). The system allocator serves
such a size with a fresh mapping, so pages are committed on first touch only; measured on macOS:
18 instances with one call each added about 0.5 MiB of resident memory. N workers reserve N x 128 MiB
of address space (18 workers about 2.3 GiB virtual). There is no guard page: overflow is a size check
on call (`Stack overflow in interpreter` exception), and the stack never reallocates. The check is
not in the `Invoke` result path as an error code, it is an exception that `Invoke` converts to `TError`.

## Qumir change (one PR)

Additive API; `Eval`, `EvalRaw`, `TIRRunner`, the LLVM runner and the browser build do not change.

- `TVMCompiler::Prepare(roots)`: compiles the roots, every function they can call and the module
  constructor/destructor, resolves their extern thunks, and returns `std::expected<void, TError>`
  with the first unresolved symbol or unsupported instruction.
- `TInterpreter::Invoke(function, args)`: a synchronous call of prepared bytecode. It never
  compiles, does not run the module constructor/destructor and does not pump the async queues.
  It returns the raw result word or an error (function not prepared, suspension, exception).
- `TInterpreter::Initialize()` / `Finalize()`: run the module constructor/destructor once per
  instance; `Finalize` is idempotent.

The interpreter loop stays as it is: after `Prepare` its lazy-compilation branches are never taken.

## Stages

| # | Stage | Repository | Size | Depends on |
|---|---|---|---|---|
| 1 | Prepared VM program and synchronous `Invoke` | QumirLabs/qumir | S | — |
| 2 | Typed entry calls through `TKernelSlot` (no behaviour change) | QumirLabs/qumirdb | S–M | — |
| 3 | VM kernel backend and `--kernel:backend` | QumirLabs/qumirdb | M–L | 1 (merged, submodule bump), 2 |
| 4 | Regression tests: `execute` as a backend list | QumirLabs/qumirdb | M | 3 |
| 5 | Stage timings, VM/LLVM measurements, docs | QumirLabs/qumirdb | S | 4 |
| 6 | Explicit execution context (only if stage 5 shows a need; per-thread instances already give reuse, so this may shrink to nothing) | QumirLabs/qumirdb | M | 5, owner's decision |

Missing VM instructions or FFI cases found while running suites in stage 3 become separate
QumirLabs/qumir issues; the affected cases stay `["llvm"]` until they are fixed.

## Regression manifests (stage 4)

`execute` replaces the boolean, as the issue specifies.

| Manifest value | Registered tests | Rule |
|---|---|---|
| omitted | `["llvm"]` × suite variants | today's default |
| `[]` | one plan-only test | no lowering, preparation or execution (TPC-H and TPC-DS stay here) |
| `["llvm"]`, `["vm"]`, `["vm", "llvm"]` | each backend × each native variant (`single`, `threaded`) | a case value replaces the suite value |
| `true` / `false` | rejected | migrated to `["llvm"]` / `[]` in one PR |

`test_reg --kernel-backends=llvm,vm` overrides the list for cases with a non-empty list. Fixtures are
prepared once per suite for all backends; canonization requires all selected runs to agree. The JS
runner keeps its `js` variant and treats a non-empty list as "execute".

## Open questions

- Per-thread instances are decided (owner, 2026-10-31); stage 6 stays conditional on measurements.
- Test names: keep the LLVM names (`case_single`) and add `case_vm_single`, or rename all to `case_llvm_single`?
- Setting name: a new section `--kernel:backend`, or `--jit:backend` next to `--jit:cache_dir`?
- External `.oz` modules without LLVM bitcode: enable them on the VM in stage 3, or reject every external module at first?
