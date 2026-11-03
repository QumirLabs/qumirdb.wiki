# Qumir VM performance on query kernels

Analysis for [#109](https://github.com/QumirLabs/qumirdb/issues/109) stage 3 follow-up, written against qdb master
[`a599743b`](https://github.com/QumirLabs/qumirdb/commit/a599743b) (after #473 and #474) and Qumir
[`61b73ea`](https://github.com/QumirLabs/qumir/commit/61b73ea). Question: can the VM backend
(`--kernel:backend=vm`) run kernels twice as fast? Answer: yes. Two small changes, measured in a scratch
worktree and not pushed, make TPC-H SF1 execution 1.78 times faster in total (42.5 s to 23.9 s) and q1 2.42 times
faster, with the same results, and the VM regression suite passes as before; a third, minor one brings it to 1.83
and 2.63 times. The remaining profile shows where the next factor of
1.5 to 2 is: the dispatch loop, call arguments, and inlining together with copy coalescing.

Terms. *Interpreter time* is the time under `TInterpreter::InvokePrepared`; it is 99 % of the worker
time on the VM, so parquet decoding and the scheduler do not matter here. *Call* is a VM-to-VM `EVMOp::Call`
(not an extern call, which is `ECall`). *Register file* is the per-frame byte array of VM registers, one 8-byte
slot per IR temporary.

## Method

- Apple M5 Pro (18 cores), macOS 26.6, Apple clang 21, `RelWithDebInfo`; data `~/Projects/tpch/pq1` (TPC-H SF1, Parquet).
- Execution time is the `Returned N rows in X seconds` line (no planning, no kernel preparation); median of
  three runs, one process per query, default threaded scheduler, `--format null` (the first run writes CSV).
  Runs of the variants alternate inside each pass. All runs held the shared heavy-work lock on an idle machine.
- Profiles: `sample` at 1 ms on single-thread runs (`--scheduler:mode=single`), grouped by the `switch` case
  of `DoEvalRawAsync` the sampled source line belongs to.
- Dynamic counts: a scratch build that counts executed opcodes, calls and per-function instructions.
- Results: every variant's CSV output equals the stock VM's; float columns differ by at most 1e-14 relative,
  as stock VM runs differ from each other and from LLVM (the order of merging partial sums varies between runs).

## Where the time goes on the stock VM

| Category (interpreter time) | q1 | q21 |
|---|---:|---:|
| VM-to-VM call and return | 52.3 % | 32.2 % |
| dispatch loop (loop head, `switch`, frame bookkeeping) | 22.1 % | 33.4 % |
| `Load`/`Store` of frame variables | 10.0 % | 16.9 % |
| `Lde`/`Ste`/`Lea` (pointer memory) | 5.8 % | 5.4 % |
| arithmetic and other ops | 4.5 % | 5.0 % |
| call arguments (`ArgTmp`) and extern calls (`ECall`) | 3.2 % | 4.1 % |
| `Jmp`/`Cmp` | 1.4 % | 2.2 % |

At function level on master the same picture: in q1 `memmove` takes 26.6 %, `memset`/`bzero` 18.4 % and
`TTypeTable::SizeInBytes`/`AlignInBytes`/`GetKind`/`IsVector` 7.4 % of the worker; in q21 17.4 %, 7.4 % and 6.3 %.

| Dynamic counts (single thread) | q1 | q21 |
|---|---:|---:|
| executed VM instructions | 5.91 G (985 per lineitem row) | 6.91 G |
| VM-to-VM calls | 184 M (31 per row) | 250 M |
| extern calls | 65 M | 93 M |
| caller register file copied per call | 1.9 KB (`agg_dispatch`: 4192 B) | 354 B |
| `Load` + `Store` of frame variables | 32.7 % of instructions | 38.3 % |
| `ArgTmp` / `Call` + `Ret` / `Jmp` / `Mov` | 7.5 % / 6.2 % / 5.3 % / 4.5 % | 7.4 % / 7.2 % / 8.2 % / 5.4 % |
| kernel entry calls (`Invoke`) | 88 | 453 |

Entry calls are per batch, so the per-`Invoke` overhead (argument checks, coroutine frame, `Regs.Reset`) is
negligible; all the cost is inside kernel loops.

The hottest q1 function is `agg_dispatch` (45 % of instructions; 722 instructions, 4192 bytes of
registers). The rest is per-row helpers it calls: `rh_lookup_or_empty_physical` (105 instructions),
`qdb_string_equal` (two levels), `rh_hash`, `aht_upsert_aggregate`, `qdb_string_hash`, ten `reduce_N`
(6 to 10 instructions each) and the swiss-group helpers; `swiss_backend` returns a constant in 5
instructions and is called 5 times per row.

## Hot bytecode

Start of `rh_lookup_or_empty_physical` (q1, 6 M calls). Every IR temporary has its own register;
every variable access goes through the frame; a constant-returning helper is a `Call`:

```text
stock (105 instructions)                    with IR passes (83 instructions)
0: Load<8x1> reg(0)                         0: Load<8x1> reg(0)
1: Ste reg(0) imm(-1) imm(8)                1: Ste reg(0) imm(-1) imm(8)
2: Call reg(8) imm(35)                      2: Call reg(8) imm(35)
3: Store<8x1> reg(8)                        3: Load<8x1> reg(16)
4: Load<8x1> reg(16)                        4: IShrS reg(24) reg(16) reg(8)
5: Load<8x1> reg(24)                        5: ISub reg(32) reg(24) imm(1)
6: IShrS reg(32) reg(16) reg(24)            6: Load<8x1> reg(40)
7: Store<8x1> reg(32)                       7: IAnd reg(48) reg(40) imm(127)
8: Load<8x1> reg(40)                        8: Load<8x1> reg(56)
9: ISub reg(48) reg(40) imm(1)              9: IShrU reg(64) reg(56) imm(7)
10: Store<8x1> reg(48)                      10: Mov reg(72) reg(64)
11: Load<8x1> reg(56)                       11: IAnd reg(80) reg(72) reg(32)
12: IAnd reg(64) reg(56) imm(127)           12: Cmov reg(88) imm(0)
13: Store<8x1> reg(64)                      13: Mov reg(96) reg(80)
14: Load<8x1> reg(72)                       14: Cmov reg(104) imm(0)
15: IShrU reg(80) reg(72) imm(7)            15: Mov reg(112) reg(88)
16: Mov reg(88) reg(80)                     16: Mov reg(120) reg(96)
17: Load<8x1> reg(96)                       17: Mov reg(128) reg(104)
18: IAnd reg(104) reg(88) reg(96)           18: Jmp @label
19: Store<8x1> reg(104)                     19: ICmpLTS reg(136) reg(112) reg(24)
20: Store<8x1> imm(0)                       20: Cmp reg(136) @label @label
21: Store<8x1> imm(0)                       21: Load<8x1> reg(144)
22: Jmp @label                              22: ArgTmp reg(144)
23: Load<8x1> reg(112)                      23: ArgTmp reg(120)
```

The printer does not show the frame slot of `Load`/`Store`. With the passes, the remaining `Load`s read
parameters (the VM copies arguments into the frame and the IR reads them back), `Mov` chains come from
phi elimination, and `Jmp` often targets the next block.

## Why the VM is slow on kernels

| Cause | Where | Evidence |
|---|---|---|
| A VM call copies the caller's whole register file to the stack, zero-fills that stack area first, clears the callee's register file, and on return clears and copies the caller's file back | `eval.cpp`, `EVMOp::Call` / `Ret` | q1: 184 M calls (31 per row), 1.9 KB copied per call on average (`agg_dispatch` has 4 KB of registers); 52 % of interpreter time |
| Argument copy asks the type table for size and kind of every argument on every call | `copyArgsToFrame` in `eval.cpp` | `TTypeTable::SizeInBytes`, `AlignInBytes`, `GetKind`, `IsVector` take 7 % of q1 |
| qdb's VM path never runs Qumir's IR passes, so every variable read and write is a `Load`/`Store` through the frame | `PrepareVmProgram` lowers with `TAstLowerer` only; `NPasses::Pipeline` (`PromoteLocalsToSSA`, `ConstFold`) runs in Qumir's runners at `OptLevel > 0`, and the LLVM kernel path relies on LLVM's own mem2reg | `Load` + `Store` are 33 % of executed instructions in q1 and 38 % in q21 |
| Functions marked `(attrs inline)` in oz (`swiss_backend`, `swiss_group_shift`, `swiss_match`, ...) are called, not inlined; LLVM honours `TFunction::Inline`, the VM ignores it and has no inliner | `vmcompiler.cpp`; `llvm_codegen.cpp` adds `AlwaysInline` | `swiss_backend` (5 instructions, returns a constant) is called 5 times per row in q1 |
| One register slot per IR temporary, no reuse by liveness | `TVMCompiler::AllocateRegisters` | `agg_dispatch`: 722 instructions, 4192 bytes of registers |
| Generic dispatch: 56-byte instructions, operand kind checked at run time (`ReadOperand` switch), `PC` kept in the frame in `callStack`, the loop is a C++ coroutine | `eval.cpp` | dispatch loop lines take 22 % (q1) and 33 % (q21) |
| `arg` pushes into two `std::vector`s (`Args`, `Args128`) per argument | `EVMOp::ArgTmp` | `ArgTmp` is 7.5 % of executed instructions |

## Experiments

Scratch patches on top of master; nothing is pushed. Each row of the table below adds one change.

1. **Register windows** (Qumir `register_file.h`, `eval.h`, `eval.cpp`, about 70 lines). All frames' registers
   live in one growing buffer. A call opens a zeroed window for the callee right above the caller's and keeps the
   caller's base in the frame; return switches back. The caller's file is no longer copied to the VM stack and
   back, that stack area is no longer zero-filled, and the caller's file is not cleared before the copy back.
   Argument sizes and kinds are computed once in `CompileUltraLow` (`TExecFunc::ArgSizes`, `ArgKinds`), so a call
   no longer asks the type table.
2. **IR passes for kernels** (qdb `vm_program.cpp`, one call): `NQumir::NIR::NPasses::Pipeline(program->Module)`
   after lowering, that is `PromoteLocalsToSSA` and `ConstFold`, which Qumir's own runners run at `OptLevel > 0`.
   The LLVM kernel path never needed them because LLVM promotes allocas itself, so kernels have never had them.
3. **Fixed-width memory ops** (Qumir `eval.cpp`): 8-byte `Load`/`Store` and 1/2/4/8-byte `Lde`/`Ste` use a
   constant-size `memcpy` (one machine load or store) instead of a `memcpy` call with a run-time size. A real
   version would pick the opcode in the compiler.
4. **Inlining** (scratch C++ over the public IR in `vm_program.cpp`, about 200 lines). Before the passes, each call
   to a function that has `Inline` set or at most 120 IR instructions, takes scalar or struct parameters, returns a
   scalar or nothing, is not a coroutine and is not the caller, is replaced by a copy of the callee's blocks.
   Parameters become caller locals filled by `stre`; `ret` becomes `stre` to a result local and `jmp` to the
   split-off rest of the caller's block. The passes then turn these locals into SSA values. A real version belongs
   in Qumir (`passes/transforms/inline.cpp`) with a cost model.

### Results

| q | LLVM, s | VM master, s | + register windows | + IR passes | + fixed-width memory ops | total speedup | VM/LLVM before → after | results vs stock VM; stock VM vs LLVM |
|---:|---:|---:|---:|---:|---:|---:|---:|---|
| q1 | 0.035 | 5.849 | 3.020 | 2.415 | 2.224 | 2.63x | 168x → 64x | same, numeric(2e-16), numeric(2e-16); numeric(2e-16) |
| q2 | 0.019 | 1.052 | 0.821 | 0.586 | 0.582 | 1.81x | 57x → 31x | same; same |
| q3 | 0.041 | 1.504 | 1.257 | 0.936 | 0.921 | 1.63x | 37x → 22x | same; same |
| q4 | 0.026 | 0.658 | 0.534 | 0.388 | 0.380 | 1.73x | 25x → 15x | same; same |
| q5 | 0.034 | 1.432 | 1.146 | 0.874 | 0.848 | 1.69x | 42x → 25x | numeric(6e-16), numeric(3e-16), numeric(1e-15); numeric(4e-15) |
| q6 | 0.016 | 0.500 | 0.431 | 0.293 | 0.298 | 1.68x | 31x → 19x | numeric(1e-14), numeric(9e-16), numeric(2e-15); numeric(8e-15) |
| q7 | 0.025 | 0.937 | 0.761 | 0.581 | 0.580 | 1.62x | 37x → 23x | numeric(4e-16), numeric(1e-15), numeric(7e-16); numeric(1e-15) |
| q8 | 0.040 | 1.408 | 1.162 | 0.914 | 0.877 | 1.60x | 35x → 22x | numeric(2e-15), numeric(2e-15), numeric(2e-15); numeric(5e-16) |
| q9 | 0.055 | 2.803 | 2.207 | 1.653 | 1.589 | 1.76x | 51x → 29x | numeric(4e-15), numeric(4e-15), numeric(5e-15); numeric(5e-15) |
| q10 | 0.043 | 1.738 | 1.409 | 1.015 | 0.984 | 1.77x | 41x → 23x | numeric(2e-16), numeric(5e-16), numeric(4e-16); numeric(5e-16) |
| q11 | 0.011 | 0.593 | 0.487 | 0.368 | 0.367 | 1.62x | 52x → 32x | same; same |
| q12 | 0.043 | 1.873 | 1.348 | 1.072 | 1.021 | 1.83x | 44x → 24x | same; same |
| q13 | 0.088 | 4.521 | 3.510 | 2.549 | 2.524 | 1.79x | 51x → 29x | same; same |
| q14 | 0.017 | 0.333 | 0.275 | 0.193 | 0.189 | 1.76x | 19x → 11x | same, numeric(1e-15), numeric(5e-15); numeric(8e-15) |
| q15 | 0.018 | 0.186 | 0.177 | 0.110 | 0.111 | 1.67x | 11x → 6x | same, same, numeric(3e-16); same |
| q16 | 0.032 | 4.216 | 3.253 | 2.329 | 2.318 | 1.82x | 133x → 73x | same; same |
| q17 | 0.032 | 1.594 | 1.318 | 0.998 | 0.991 | 1.61x | 49x → 31x | numeric(2e-16), numeric(5e-16), numeric(2e-16); numeric(5e-16) |
| q18 | 0.042 | 3.116 | 2.429 | 1.823 | 1.774 | 1.76x | 74x → 42x | same; same |
| q19 | 0.049 | 1.347 | 0.966 | 0.774 | 0.750 | 1.80x | 27x → 15x | numeric(3e-16), numeric(3e-16), numeric(5e-16); numeric(3e-16) |
| q20 | 0.028 | 0.951 | 0.789 | 0.607 | 0.617 | 1.54x | 33x → 22x | same; same |
| q21 | 0.048 | 4.912 | 3.773 | 2.859 | 2.767 | 1.78x | 101x → 57x | same; same |
| q22 | 0.018 | 0.940 | 0.701 | 0.540 | 0.524 | 1.79x | 52x → 29x | same; numeric(2e-15) |
| **sum** | **0.761** | **42.464** | **31.774** | **23.879** | **23.237** | **1.83x** | **56x → 31x** | |

## What is left after changes 1 to 3

| Category (interpreter time) | q1 stock | q1 after | q21 stock | q21 after |
|---|---:|---:|---:|---:|
| dispatch loop | 22.1 % | 53.2 % | 33.4 % | 54.3 % |
| VM-to-VM call and return | 52.3 % | 19.3 % | 32.2 % | 22.5 % |
| `ArgTmp` and `ECall` | 3.2 % | 10.8 % | 4.1 % | 9.1 % |
| arithmetic and other ops | 4.5 % | 7.2 % | 5.0 % | 6.3 % |
| `Lde`/`Ste`/`Lea` | 5.8 % | 5.4 % | 5.4 % | 3.2 % |
| `Load`/`Store` of frame variables | 10.0 % | 1.4 % | 16.9 % | 1.9 % |

The shares are of a 2.6 times (q1) and 1.8 times (q21) smaller total. Inside the dispatch loop, the loop head
(`while (!callStack.empty())`, `callStack.back()`, `frame.PC++`) is 23 % of q1 and the `switch` 13 %: the
program counter and the frame live in `Runtime.CallStack`, so every instruction loads and stores them through
memory, and the loop is a C++ coroutine whose state lives in the coroutine frame. `ArgTmp` is two
`std::vector::push_back` calls (`Args` and `Args128`) per argument.

Instruction mix after the passes (q1 / q21): 4.40 G / 5.21 G instructions (−25 % / −25 %); `Mov` 10.7 % / 16.3 %
(phi copies that nothing coalesces), `ArgTmp` 10.1 % / 9.8 %, `Jmp` 7.2 % / 10.8 % (often to the next block),
`Load` 8.0 % / 10.7 % (parameters read back from the frame), `Call` + `Ret` 8.4 % / 9.5 %.

## Proposals

Gains of rows 1 to 3 are measured (sum of TPC-H SF1 execution, threaded). Rows 4 to 8 are estimates from the
residual profile and the instruction mix; each assumes the rows above it.

| # | Change | Where | Evidence | Gain | Size |
|---:|---|---|---|---|---|
| 1 | Register windows for VM calls; argument layout computed at compile time | Qumir `register_file.h`, `eval.cpp`, `vmcompiler.cpp` | call/return 52 % (q1), 32 % (q21) | measured ×1.34 (q1 ×1.94) | ~90 lines |
| 2 | Run `NPasses::Pipeline` (`PromoteLocalsToSSA`, `ConstFold`) on the kernel module | qdb `kernel/vm_program.cpp` | frame `Load`/`Store` 33 % / 38 % of instructions | measured ×1.33; −25 % instructions | 2 lines |
| 3 | Fixed-width `Load`/`Store`/`Lde`/`Ste` | Qumir `eval.cpp` (opcode choice in `vmcompiler.cpp`) | libc `memcpy` with run-time size per access | measured ×1.03 | small |
| 4 | Hot loop as a plain function: `pc`, register base and frame base in local variables, synced to the frame only on call, return and await; the coroutine wrapper only for `Await`; computed-goto dispatch | Qumir `eval.cpp` | dispatch loop 53 % / 54 % after 1 to 3 | ×1.3 to 1.5 (half of the loop's share) | medium |
| 5 | Calls without `ArgTmp`: `Call` names its argument registers and writes them into the callee's parameter registers; parameters are registers, not frame slots | Qumir `vmcompiler.cpp`, `eval.cpp` | `ArgTmp` 10 % and parameter `Load`s 8 to 11 % of instructions; `ArgTmp` + `ECall` 9 to 11 % and call path 19 to 23 % of time | ×1.15 to 1.25 | medium |
| 6 | Inlining in Qumir IR: `TFunction::Inline` (`(attrs inline)` in oz, which LLVM honours and the VM ignores), then small callees with a cost model | Qumir `passes/transforms` | 31 calls per row in q1; scratch inliner: 64 sites ×1.04 in total, 359 sites q1 ×1.29, but phi copies and jumps grow (q21: `Mov` 25 %, `Jmp` 16 % of instructions) | ×1.2 to 1.4 together with 7 | medium to large |
| 7 | Liveness-based register allocation with copy coalescing; block layout with fall-through and jump threading | Qumir `vmcompiler.cpp` | `Mov` 11 to 16 % and `Jmp` 7 to 11 % of instructions after the passes; `agg_dispatch` has 4 KB of registers | ×1.1 to 1.2 | medium |
| 8 | Compare-and-branch superinstructions, register/immediate operand forms instead of the `ReadOperand` switch, a smaller instruction than 56 bytes | Qumir `vminstr.h`, `vmcompiler.cpp`, `eval.cpp` | `Cmp` 3 to 7 % and `ICmp*` 4 to 5 % of instructions | ×1.05 to 1.1 | medium |

Which combination gives two times: rows 1 to 3 already give ×1.83 in total, ×2.63 on q1 and ×1.78 on q21.
Row 4 alone plausibly brings the total past ×2.3, because after 1 to 3 more than half of the time is
per-instruction overhead that does not depend on what the instruction does. Rows 4 to 7 together plausibly reach
×3 to ×4, that is VM/LLVM from 56× to about 15×.

Scratch inliner details. The first version inlined only into functions whose block labels are in order (64 call
sites in q1) and gave ×1.04 in total. The wider version (359 sites in q1) needs two fixes that a real pass must
have: every inlined callee local starts zeroed, as LLVM codegen and the VM frame do, and phis of the successors of a
split block must name the new continuation block (the frontend already emits phis for short-circuit `&&`). With
those, q1 is correct and 2.22 s → 1.73 s, but q3 crashes and q6 gets slower (zeroing struct locals inside the
hot loop), so it is not measured on the whole suite.

## Execution context and destructors after #473 and #474

The owner's rework ([#473](https://github.com/QumirLabs/qumirdb/pull/473), [#474](https://github.com/QumirLabs/qumirdb/pull/474)) replaced the
explicit context parameter of the closed #469/#470:

- `ExecuteTask` pins the worker's `TExecutionContext` into one thread-local borrowed pointer for a single
  `Execute` (`TTaskExecutionGuard`), restoring the previous value on return or exception. `ITaskNode::Execute`,
  processors, ports and closures take no context. `TKernelSlot::CallVm` reads `TryExecutionContext()`; without one
  it uses a temporary context with its own interpreter. VM instances (`TVmExecutionState`) belong to the worker,
  one per program, created lazily; a migrated task uses the instance of its new worker.
- Each task slot owns a `TKernelHeap` (`TExecutionState` in the graph). `qdb_alloc` from kernels, LLVM and VM
  alike, allocates in the pinned task's heap; block headers carry the owner and intrusive list links. A free by the
  owner unlinks without a lock; a free from another task pushes the block onto the owner's MPSC return list, which
  the owner drains when pinned, when allocating and before unpinning. Published rowsets are detached
  (`AdoptKernelOwnedRowSet`) and can be freed on any thread, even after the query. `Reset` at graph teardown frees
  the rest.
- Therefore no destructor calls a kernel any more: the destroy operations of the aggregate, inner, cross and row
  joins and the instrumentation call in `THashShuffleTask`'s destructor are gone.

| Open point | State | Suggestion |
|---|---|---|
| `AGENTS.md`, principle 3: "do not locate mutable execution state or a VM instance through thread-local or implicit global state" | contradicts the scoped pin that `docs/arch/scheduler_runtime.md` documents | reword: one borrowed pointer, set by the scheduler at the task boundary, owns nothing |
| Peak memory | what a kernel does not free explicitly lives until graph teardown; this was already so for join tables (their destroy ran only in the destructor); aggregates still free at `Finish` | optional: `Reset` a task's heap when the task returns `FINISHED`, after checking that no other task holds undetached blocks (shared build tables, runtime filters, CTE spools) |
| Remote frees to a finished task | wait in its return list until teardown (documented) | rare, because published batches are detached |
| `Detach` is checked only by an assert | an operator that publishes kernel memory without `AdoptKernelOwnedRowSet` would have it freed at teardown while a consumer may still use it | an ASan run of `test_reg` (and of the VM suite) |

## Owner's experiment branches

Two Qumir branches by the owner, measured the same way (TPC-H SF1, median of three, threaded; all outputs equal
to master):
[`experiment/vm-call-frame-register-buffers`](https://github.com/QumirLabs/qumir/compare/master...experiment/vm-call-frame-register-buffers)
keeps one aligned register buffer per call depth, reused by depth, and switches buffers on call and return;
[`experiment/vm-register-allocation`](https://github.com/QumirLabs/qumir/compare/master...experiment/vm-register-allocation)
computes liveness, colours a conflict graph into reusable slots and lowers phis with the placement.

The call-frame buffers and the register windows above solve the same problem: the caller's registers stay in
place, the callee gets zeroed registers, and return copies nothing. The windows patch also computes argument
sizes and kinds at compile time; with that part added, the branch is as fast as the windows patch in the table
below. The design comparison and a later measurement are in "Register windows or per-depth buffers".

| Register file, bytes (prepared functions) | q1: mean / max / `agg_dispatch` | q21: mean / max / `agg_dispatch` |
|---|---|---|
| master | 612 / 6088 / 4144 | 431 / 2608 / 1688 |
| IR passes | 448 / 3568 / 3048 | 365 / 2280 / 1448 |
| register allocation | 30 / 72 / 40 | 35 / 168 / 40 |
| IR passes + register allocation | 50 / 304 / 160 | 51 / 232 / 88 |

| Variant | sum, s | vs master | q1, s | q21, s |
|---|---:|---:|---:|---:|
| master | 42.16 | — | 5.89 | 4.90 |
| IR passes | 33.25 | ×1.27 | 4.62 | 4.08 |
| register allocation | 37.06 | ×1.14 | 3.90 | 4.65 |
| call-frame buffers | 34.48 | ×1.22 | 3.56 | 4.28 |
| call-frame buffers + argument layout | 32.33 | ×1.30 | 3.03 | 3.96 |
| register windows (with argument layout) | 31.90 | ×1.32 | 3.02 | 3.84 |
| IR passes + register allocation | 27.57 | ×1.53 | 3.19 | 3.59 |
| IR passes + call-frame buffers | 26.03 | ×1.62 | 2.77 | 3.24 |
| IR passes + register windows | 23.85 | ×1.77 | 2.30 | 2.91 |
| IR passes + both branches | 24.66 | ×1.71 | 2.68 | 3.05 |
| IR passes + both branches + argument layout | 22.56 | ×1.87 | 2.18 | 2.72 |

The branches merge without conflicts. VM preparation over the 22 queries: 1.38 s on master, 1.49 s with the IR
passes, 1.71 s with the passes and register allocation (at most 0.10 s per query). The last row passes the VM
regression suite like master (1791 of 1805; the 14 failures are the cases the VM suite excludes). 

### Register windows or per-depth buffers

The first version of this page preferred the per-depth buffers because their addresses are stable and they
count toward the stack limit. Both points also hold for windows over one fixed reservation, so windows are the
better fit for a register VM.

| Aspect | Per-depth buffers (`experiment/vm-call-frame-register-buffers`) | Windows over one reservation |
|---|---|---|
| storage | one aligned heap buffer per call depth, reused by depth, with a vector of descriptors | one reserved block (128 MiB virtual, committed as touched); a frame is a window into it |
| call / return | pick or grow the depth's buffer, zero the callee's size / switch back | base += aligned caller size, zero the callee's window / restore the caller's base |
| address stability | stable | stable: the block never moves. Not needed today anyway: no VM instruction keeps the address of a register (`Lea` takes frame or global storage, struct registers point into the frame), and master moved the register file on every call |
| stack limit | suspended callers' registers count toward `MaxStackSize` | `Top()` counts toward the same limit |
| arguments | must be copied from the caller's buffer to the callee's | windows can overlap: the caller's outgoing registers become the callee's parameters with no copy, as in Lua's register stack |
| cache | separate allocation per depth | caller and callee are adjacent; with register allocation a whole call chain fits in a few cache lines |
| memory | each depth keeps its peak capacity | the sum of active windows; the reservation is virtual |
| code | descriptor vector, growth per depth | pointer arithmetic, no reallocation; one base field in `TFrame` |

Measured on top of register allocation, with the argument layout and the IR passes in both (TPC-H SF1 sum,
median of five alternating pairs; outputs equal to master): buffers 21.71 s, windows 21.26 s, so windows are
about 2 % faster, and faster in each of the five pairs. Both are about twice as fast as master.

Overlapping windows need compiler work. Today the VM copies arguments into the callee's frame variables, and the
IR reads them back with `Load`. Parameters would have to become registers at fixed offsets of the callee
window, and register allocation would have to put call arguments into an outgoing area at the end of the
caller's window. After the IR passes this removes `ArgTmp` (about 10 % of executed instructions), the argument
vectors, `copyArgsToFrame` and the parameter `Load`s (about 8 %): estimated ×1.15 to ×1.25. A `Call` that copies
argument registers straight into a callee buffer would remove almost the same work. Overlap saves only the
remaining two or so word copies per call, so the choice rests on design fit and simplicity rather than speed.

Suggested order: the IR passes in qdb; register windows over a fixed reservation with the argument layout,
taking over the branch's tests (nested frames, recursion, reset after an exception, stack limit) and its docs
text; register allocation; the submodule bump; then parameters as registers with overlapping windows.

## Patches

<details><summary>Qumir: register windows and argument layout (86 lines, applies to 61b73ea)</summary>

```diff
diff --git a/qumir/ir/eval.cpp b/qumir/ir/eval.cpp
index 4dd9284..160513d 100644
--- a/qumir/ir/eval.cpp
+++ b/qumir/ir/eval.cpp
@@ -25,6 +25,7 @@ using namespace NLiterals;
 
 namespace {
 
+
 template<typename Dest=int64_t>
 inline Dest ReadOperand(const TRegisterFile& regs, const TVMOperand& op) {
     switch (op.Type) {
@@ -431,6 +432,24 @@ TFuture<std::optional<int64_t>> TInterpreter::DoEvalRawAsync(TFunction& function
         for (int i = 0; i < srcCount; ++i) {
             const int byteOff = (i < (int)exec->ArgByteOffsets.size())
                 ? exec->ArgByteOffsets[i] : i * 8;
+            if (i < (int)exec->ArgKinds.size() && exec->ArgKinds[i] != 2) {
+                switch (exec->ArgKinds[i]) {
+                    case 1:
+                        std::memcpy(frameBase + byteOff, reinterpret_cast<const void*>(srcArgs[i]), exec->ArgSizes[i]);
+                        break;
+                    case 3:
+                        if (i < (int)Runtime.Args128.size()) {
+                            std::memcpy(frameBase + byteOff, &Runtime.Args128[i], 16);
+                        } else {
+                            std::memcpy(frameBase + byteOff, &srcArgs[i], 8);
+                        }
+                        break;
+                    default:
+                        std::memcpy(frameBase + byteOff, &srcArgs[i], 8);
+                        break;
+                }
+                continue;
+            }
             const int typeId = (i < (int)exec->ArgTypeIds.size()) ? exec->ArgTypeIds[i] : -1;
             const int argSize = Module.Types.SizeInBytes(typeId);
             if (typeId >= 0 && Module.Types.GetKind(typeId) == EKind::Struct) {
@@ -519,7 +538,6 @@ TFuture<std::optional<int64_t>> TInterpreter::DoEvalRawAsync(TFunction& function
             if (size == 0 || size > sizeof(int64_t)) {
                 size = sizeof(int64_t);
             }
-            //std::cerr << "ste addr " << std::hex << addr << std::dec << " = " << value << "\n";
             std::memcpy(addr, &value, size);
             break;
         }
@@ -1296,15 +1314,10 @@ TFuture<std::optional<int64_t>> TInterpreter::DoEvalRawAsync(TFunction& function
             assert(argCount <= (int)localArgs.size() && "too many arguments for callee");
 
             const size_t savedRegsBytes = frame.Exec->RegisterFileSize;
-            const size_t oldSize = Runtime.Stack.size();
-            Runtime.Stack.resize(oldSize + savedRegsBytes);
-            if (savedRegsBytes != 0) {
-                std::memcpy(Runtime.Stack.data() + oldSize, Runtime.Regs.Data(), savedRegsBytes);
-            }
             auto base = Runtime.Stack.size();
-
-            Runtime.Regs.Reset(calleeExec->RegisterFileSize, calleeExec->RegisterFileAlignment);
-            Runtime.Stack.resize(Runtime.Stack.size() + calleeExec->NumLocals, 0); // NumLocals is bytes
+            const size_t callerRegBase = Runtime.Regs.PushWindow(
+                savedRegsBytes, calleeExec->RegisterFileSize, calleeExec->RegisterFileAlignment);
+            Runtime.Stack.resize(base + calleeExec->NumLocals, 0); // NumLocals is bytes
             if (Runtime.Stack.size() > MaxStackSize) {
                 throw std::runtime_error("Stack overflow in interpreter");
             }
@@ -1328,6 +1341,7 @@ TFuture<std::optional<int64_t>> TInterpreter::DoEvalRawAsync(TFunction& function
                 .PC = &calleeExec->VMCode[0],
                 .Name = calleeFn->Name,
                 .ReturnLink = link,
+                .CallerRegBase = callerRegBase,
             });
             break;
         }
@@ -1360,6 +1374,7 @@ TFuture<std::optional<int64_t>> TInterpreter::DoEvalRawAsync(TFunction& function
         case EVMOp::RetVoid: {
             auto base = frame.StackBase;
             auto returnLink = callStack.back().ReturnLink;
+            const size_t callerRegBase = callStack.back().CallerRegBase;
             callStack.pop_back();
             if (callStack.empty()) {
                 break;
@@ -1375,13 +1390,7 @@ TFuture<std::optional<int64_t>> TInterpreter::DoEvalRawAsync(TFunction& function
                 }
 
                 Runtime.Stack.resize(base);
-                // restore saved caller regs
-                Runtime.Regs.Reset(callerFrame.Exec->RegisterFileSize, callerFrame.Exec->RegisterFileAlignment);
-                const size_t savedRegsBytes = callerFrame.Exec->RegisterFileSize;
-                const size_t savedRegsStart = base - savedRegsBytes;
-                if (savedRegsBytes != 0) {
-                    std::memcpy(Runtime.Regs.Data(), Runtime.Stack.data() + savedRegsStart, savedRegsBytes);
-                }
+                Runtime.Regs.PopWindow(callerRegBase, callerFrame.Exec->RegisterFileSize);
                 if (link.CallerDst >= 0 && link.CalleeIsCoroutine) {
                     ITypeErasedFuture* completed = nullptr;
                     if (link.CalleeReturnsVoid) {
@@ -1397,7 +1406,6 @@ TFuture<std::optional<int64_t>> TInterpreter::DoEvalRawAsync(TFunction& function
                 } else if (retVal.has_value() && link.CallerDst >= 0) {
                     Runtime.Regs.Get<int64_t>(link.CallerDst) = materializedRet.value_or(*retVal);
                 }
-                Runtime.Stack.resize(savedRegsStart);
                 retVal = std::nullopt;
                 retIs128 = false;
                 retVecSize = 0;
diff --git a/qumir/ir/eval.h b/qumir/ir/eval.h
index a509e17..666e5c5 100644
--- a/qumir/ir/eval.h
+++ b/qumir/ir/eval.h
@@ -29,6 +29,7 @@ struct TFrame {
     TVMInstr* PC{nullptr};
     std::string_view Name;
     std::optional<TReturnLink> ReturnLink;
+    size_t CallerRegBase = 0;
 };
 
 struct TRuntime {
diff --git a/qumir/ir/register_file.h b/qumir/ir/register_file.h
index ecec312..ebb97e4 100644
--- a/qumir/ir/register_file.h
+++ b/qumir/ir/register_file.h
@@ -15,37 +15,69 @@ namespace NIR {
 class TRegisterFile {
 public:
     void Reset(size_t size, size_t alignment) {
-        alignment = std::max(alignment, alignof(std::max_align_t));
-        assert((alignment & (alignment - 1)) == 0);
-        if (size > Capacity_ || alignment > Alignment_) {
-            auto* data = static_cast<uint8_t*>(::operator new(size, std::align_val_t(alignment)));
-            Data_ = {data, TDeleter{alignment}};
-            Capacity_ = size;
-            Alignment_ = alignment;
+        Base_ = 0;
+        Ensure(size, alignment);
+        Size_ = size;
+        Cur_ = Data_.get();
+        if (size != 0) {
+            std::memset(Cur_, 0, size);
         }
+    }
+
+    // Opens a zeroed callee window above the current one; returns the caller's base.
+    size_t PushWindow(size_t callerSize, size_t size, size_t alignment) {
+        alignment = std::max(alignment, alignof(std::max_align_t));
+        const size_t previous = Base_;
+        const size_t base = (Base_ + callerSize + alignment - 1) & ~(alignment - 1);
+        Ensure(base + size, alignment);
+        Base_ = base;
         Size_ = size;
+        Cur_ = Data_.get() + base;
         if (size != 0) {
-            std::memset(Data_.get(), 0, size);
+            std::memset(Cur_, 0, size);
         }
+        return previous;
+    }
+
+    void PopWindow(size_t base, size_t size) {
+        Base_ = base;
+        Size_ = size;
+        Cur_ = Data_.get() + base;
     }
 
     template<typename T>
     T& Get(int32_t byteOffset) {
         CheckAccess<T>(byteOffset);
-        return *reinterpret_cast<T*>(Data_.get() + byteOffset);
+        return *reinterpret_cast<T*>(Cur_ + byteOffset);
     }
 
     template<typename T>
     const T& Get(int32_t byteOffset) const {
         CheckAccess<T>(byteOffset);
-        return *reinterpret_cast<const T*>(Data_.get() + byteOffset);
+        return *reinterpret_cast<const T*>(Cur_ + byteOffset);
     }
 
-    uint8_t* Data() { return Data_.get(); }
-    const uint8_t* Data() const { return Data_.get(); }
+    uint8_t* Data() { return Cur_; }
+    const uint8_t* Data() const { return Cur_; }
     size_t Size() const { return Size_; }
 
 private:
+    void Ensure(size_t end, size_t alignment) {
+        alignment = std::max(alignment, alignof(std::max_align_t));
+        if (end > Capacity_ || alignment > Alignment_) {
+            const size_t capacity = std::max(end, Capacity_ * 2);
+            const size_t newAlignment = std::max(alignment, Alignment_);
+            auto* data = static_cast<uint8_t*>(::operator new(capacity, std::align_val_t(newAlignment)));
+            if (Data_ && Base_ + Size_ != 0) {
+                std::memcpy(data, Data_.get(), std::min(Capacity_, Base_ + Size_));
+            }
+            Data_ = {data, TDeleter{newAlignment}};
+            Capacity_ = capacity;
+            Alignment_ = newAlignment;
+            Cur_ = Data_.get() + Base_;
+        }
+    }
+
     struct TDeleter {
         size_t Alignment = alignof(std::max_align_t);
 
@@ -58,10 +90,12 @@ private:
     void CheckAccess(int32_t byteOffset) const {
         static_assert(std::is_trivially_copyable_v<T>);
         assert(byteOffset >= 0 && static_cast<size_t>(byteOffset) + sizeof(T) <= Size_);
-        assert(reinterpret_cast<uintptr_t>(Data_.get() + byteOffset) % alignof(T) == 0);
+        assert(reinterpret_cast<uintptr_t>(Cur_ + byteOffset) % alignof(T) == 0);
     }
 
     std::unique_ptr<uint8_t, TDeleter> Data_{nullptr, TDeleter{}};
+    uint8_t* Cur_ = nullptr;
+    size_t Base_ = 0;
     size_t Size_ = 0;
     size_t Capacity_ = 0;
     size_t Alignment_ = alignof(std::max_align_t);
diff --git a/qumir/ir/vmcompiler.cpp b/qumir/ir/vmcompiler.cpp
index 89abc6a..0c282c9 100644
--- a/qumir/ir/vmcompiler.cpp
+++ b/qumir/ir/vmcompiler.cpp
@@ -595,6 +595,17 @@ void TVMCompiler::CompileUltraLow(const TFunction& function, TExecFunc& funcOut)
             int typeId = (argLocal.Idx < (int)function.LocalTypes.size())
                 ? function.LocalTypes[argLocal.Idx] : -1;
             funcOut.ArgTypeIds.push_back(typeId);
+            const int size = typeId >= 0 ? Module.Types.SizeInBytes(typeId) : 8;
+            uint8_t kind = 0;
+            if (typeId >= 0 && Module.Types.GetKind(typeId) == EKind::Struct) {
+                kind = 1;
+            } else if (typeId >= 0 && Module.Types.IsVector(typeId)) {
+                kind = 2;
+            } else if (typeId >= 0 && size == 16) {
+                kind = 3;
+            }
+            funcOut.ArgSizes.push_back(size);
+            funcOut.ArgKinds.push_back(kind);
         }
     }
 
diff --git a/qumir/ir/vmcompiler.h b/qumir/ir/vmcompiler.h
index b11b8b4..425e499 100644
--- a/qumir/ir/vmcompiler.h
+++ b/qumir/ir/vmcompiler.h
@@ -21,6 +21,8 @@ struct TExecFunc {
     int32_t NumLocals{0};        // frame size in bytes (not variable count)
     std::vector<int> ArgByteOffsets; // byte offset of each argument local in the frame (for func args only!)
     std::vector<int> ArgTypeIds;     // IR typeId of each argument (eval uses SizeInBytes to handle struct)
+    std::vector<int> ArgSizes;       // per argument, from ArgTypeIds
+    std::vector<uint8_t> ArgKinds;   // 0 word, 1 struct, 2 vector, 3 int128
     std::unordered_map<int, int> TmpByteOffsets; // IR tmp id -> register file byte offset
     struct TStructRegister {
         int FrameOffset;
```
</details>

<details><summary>qdb: IR passes for VM kernels</summary>

```diff
diff --git a/qdb/kernel/vm_program.cpp b/qdb/kernel/vm_program.cpp
index a589d131..06cce90c 100644
--- a/qdb/kernel/vm_program.cpp
+++ b/qdb/kernel/vm_program.cpp
@@ -7,6 +7,7 @@
 #include <qdb/utils/module_path.h>
 
 #include <qumir/ir/eval.h>
+#include <qumir/ir/passes/transforms/pipeline.h>
 
 #include <algorithm>
 #include <sstream>
@@ -111,6 +112,8 @@ std::shared_ptr<TVmProgram> PrepareVmProgram(
     if (!lowered) {
         throw std::runtime_error("VM kernel frontend failed: " + lowered.error());
     }
+    // LLVM promotes locals itself; the VM interprets the IR as lowered.
+    NQumir::NIR::NPasses::Pipeline(program->Module);
     std::vector<NQumir::NIR::TFunction*> roots;
     for (const auto& name : entryNames) {
         auto* function = program->Module.GetFunctionByName(name);
```
</details>

With both patches, `test_reg --kernel:backend=vm` (1805 cases) fails only the 14 cases that the VM suite
already excludes (external modules and the runtime error texts of QumirLabs/qumir#192).
