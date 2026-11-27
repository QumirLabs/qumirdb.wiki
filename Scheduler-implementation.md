# Scheduler implementation

Implementation reference checked against [`f5e786f`](https://github.com/resetius/qumirdb/commit/f5e786f35ed95cdaa452eeaf31da5bca18071771). Fundamental explanations remain in [docs/arch](https://github.com/resetius/qumirdb/tree/master/docs/arch).

The current runtime is a scheduled graph, not a recursive runtime-node tree.
[plan_lowerer.cpp](https://github.com/resetius/qumirdb/blob/f5e786f35ed95cdaa452eeaf31da5bca18071771/qdb/scheduler/plan_lowerer.cpp) builds tasks and
connections; [state.h](https://github.com/resetius/qumirdb/blob/f5e786f35ed95cdaa452eeaf31da5bca18071771/qdb/scheduler/state.h) defines `ITaskNode::Execute`
and the task results; [connection.h](https://github.com/resetius/qumirdb/blob/f5e786f35ed95cdaa452eeaf31da5bca18071771/qdb/scheduler/connection.h) defines
one-to-one, gather, hash-shuffle, and broadcast transports.

`ETaskResult` is `OK`, `NEED_DATA`, `BLOCKED_OUTPUT`, or `FINISHED`. The worker
state is Idle/Queued/Running/Reschedule/Finished. A wakeup during execution must
be recorded, and the same task cannot execute concurrently on two workers.

Task implementations and operator adapters are in
[runtime_adapter.cpp](https://github.com/resetius/qumirdb/blob/f5e786f35ed95cdaa452eeaf31da5bca18071771/qdb/scheduler/runtime_adapter.cpp). The threaded
policy is in [threaded_scheduler.cpp](https://github.com/resetius/qumirdb/blob/f5e786f35ed95cdaa452eeaf31da5bca18071771/qdb/scheduler/threaded_scheduler.cpp).
`WantsInput` supports selective producer wakeup for build-first joins;
`TryNotifyDependency` handles publication dependencies.

Current defaults include 4 rowset slots per ordinary connection lane, a 1024
ready-queue capacity, and the scan/shuffle/aggregate settings in
[settings.h](https://github.com/resetius/qumirdb/blob/f5e786f35ed95cdaa452eeaf31da5bca18071771/qdb/scheduler/settings.h). Use `--queue:debug_counters=true` to inspect
rescheduling, input waits, output blocking, and ready-queue work.

The detailed task/processor tables and earlier JS dispatcher proposals removed
from architecture prose are preserved in
[the migration archive](Architecture-implementation-archive). Those proposals
include old pull-shell types and are not current runtime APIs.

## Worker pool

`TThreadedScheduler` runs a graph on N threads of a `TWorkerPool` (`qdb/scheduler/impl/worker_pool.h`) instead of creating and joining N threads per query ([PR #774](https://github.com/QumirLabs/qumirdb/pull/774)).

| Owner | Pool | Joined |
|---|---|---|
| `qdb` CLI | a local of `main`, shared by every statement of the process | when `main` returns, before LLVM shuts down |
| `qdbd` | `TRuntimeResources::Workers`, shared by the node's compute actors | at exit, after the actor system and the graph cleaner |
| unit tests | `TestWorkerPool()` (`test/test_worker_pool.h`), one per test binary | at exit |

- `Start(count, job, run)` gives `job` to idle threads first and starts a new thread for each job left. It never waits for threads that another run holds, so two queries that wait for each other across nodes cannot deadlock on a full pool.
- `Wait(run)` returns once every job of the run has returned. A thread counts down its run in the same critical section in which it becomes idle again, so the next `Start` after `Wait` finds it idle: back-to-back queries create no threads.
- A thread that becomes idle while `maxIdle` threads are idle already exits. The default `maxIdle` is two per hardware thread, two runs at full width. The next thread to exit joins it (or the pool's destructor does), so `Start`, which runs on the actor thread in qdbd, never joins.
- An idle thread sleeps on a condition variable: an idle node uses no CPU.
- The compute actor calls `Start()` when its graph arrives. When it stops, it calls `Cancel()` and `Wait()` before it retires the graph to the `TGraphCleaner`: the workers of a finished graph are back in the pool already, the others leave after their current task. Until then they may use the actor's notification channel, whose notifier belongs to the actor thread.
- A worker holds nothing of the graph after its run: the job only captures the scheduler, and its `std::function` is cleared before the count-down.
