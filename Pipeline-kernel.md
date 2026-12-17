# Pipeline kernel (in development)

PR [#1085](https://github.com/QumirLabs/qumirdb/pull/1085), branch `pipeline-fusion`, not merged yet.
Source references are for its head `3d2709b7` on master `ded5ac73`. This page replaces the draft
[[Kernel fusion pipeline state|Kernel-fusion-pipeline-state]]. The analysis made before the work is
[[Pipeline fusion estimate|Pipeline-fusion-estimate]].

## Terms

- **Pipeline**: the filters, projects and dict-decodes that one task runs one after another, and
  optionally an aggregate after them, compiled into one kernel (`qdb/kernel/state/pipeline.oz`).
- **Step**: a filter or a project of a pipeline. A dict-decode is a project step.
- **Sink**: the aggregate that ends a pipeline. It folds rows into its table and hands no batch on
  until it emits.
- **Tail**: the steps a sink hands rows through once it stops aggregating. Only the partial phase of
  a grouped cascade has one: its pass-through project.
- **Window**: a slice of a batch, at most `W` rows, that passes every step and the sink before the
  next slice starts. It is not a SQL window function, which [[Window parallelism|Window-parallelism]]
  is about.
- **Batch mode** and **window mode**: a pipeline without a sink runs its steps once over a whole
  batch; a pipeline with a sink runs them once per window.
- **Selected rows**: the rows whose `Selection` byte is not 0, or all rows when `Selection` is null.
  A **dense** window selects at least half of its rows, a **sparse** one fewer.

## What a pipeline is

Before #1085 every filter, project and aggregate was its own task, and each one handed a
materialized batch to the next over a one-to-one connection. Now the plan lowerer collects the
filters and projects that sit on top of each other, and the aggregate above them, into one pipeline.
A pipeline runs as one task per input, so its rows go from the pipeline's input to its breaker
without leaving the task. This is the idea of data-centric code generation (Neumann 2011).

Unlike that paper, the steps are not merged into one row loop. Each step keeps its own compiled loop
over a window and writes its columns to buffers. The windows keep these buffers small enough to stay
in the L2 cache. A small materialized buffer that stays in cache between operators is the staging
point of relaxed operator fusion (Menon et al. 2017). Kersten et al. (2018) compare the two styles:
compiled code needs fewer instructions, and loops over vectors hide cache misses better.

```
 one input batch, e.g. 262144 rows of a Parquet scan
 +-----------+-----------+-----------+-- ... --+-----------+
 | window 0  | window 1  | window 2  |         | window k  |    W rows each, the last one shorter
 +-----------+-----------+-----------+-- ... --+-----------+
       |
       |  qdb_pipeline_slice: the column pointers move to the window, nothing is copied
       v
 +-------------+     +----------------+     +---------------------+
 | filter step | --> | project step   | --> | sink: aggregate     |
 | selection   |     | computed cols  |     | update of its hash  |
 | (W bytes)   |     | (W rows each)  |     | table               |
 +-------------+     +----------------+     +---------------------+
       \_____ buffers for W rows, about L2/2, reused by the next window _____/

 Without a sink the same steps run once over the whole batch,
 and the last step's batch leaves the task over a connection.
```

| Plan operator | Variants | In a pipeline |
|---|---|---|
| Filter | `WHERE`, `HAVING`, the residual of a cross join | a step |
| Project | select list, computed aggregate arguments and keys | a step |
| Dict-decode | DictString columns before a consumer that reads strings | a project step |
| Aggregate | the plain one (over one lane, over input already partitioned by its keys, or after a hash shuffle or a gather); the partial phase of a global or grouped cascade; the final or combine phase after the exchange | the sink |
| Grouping-sets aggregate | its partial phase, or the whole aggregate over one lane | a separate stage; its combine after the shuffle is a sink without steps |
| `sum_runs` aggregate | its partial phase (adjacent keys) | a separate stage; its final phase is a sink without steps |
| Any other operator | source, joins, hash shuffle, gather, runtime filter probe and build, sort, top-sort, window function, limit, late materialization, CTE, `UNION ALL` | a separate stage: a pipeline starts at its output or ends at its input |

- A filter or a project whose output a runtime filter probes ends its pipeline there. The
  runtime-filter tasks follow it, and the consumer's pipeline starts after them.
- A sink ends its pipeline. When the keys an aggregate emits are DictString codes and its consumer
  reads strings, a second pipeline with one dict-decode step follows.
- A pipeline without a sink ends where its consumer starts. So the filters and projects below a
  hash shuffle or a gather (a one-stage grouped or global aggregate), and below a grouping-sets or
  `sum_runs` partial, run in a pipeline without a sink.

## How the lowerer builds pipeline tasks

`OpenPipeline` (`qdb/scheduler/lowering/plan_lowerer.cpp`) walks down from a consumer. A filter or a
project without runtime-filter uses becomes a step (`OpenSteps`), and the walk goes on below it. Any
other operator is lowered on its own, and the pipeline reads its output lanes over a one-to-one
`pipeline-input` connection. `AddPipelineTasks` then compiles one kernel for the pipeline and adds
one `TPipelineNode` task per input. An aggregate passes its sink (`AggregateSink`). Filters and
projects that no aggregate consumes pass none.

`TKernelCompiler::CompilePipeline` fuses into one module the entry points of the steps
(`filter_entry` from `GenFilterKernelAst`, `project_entry` from `GenProjectKernelAst`), the
aggregate's `aggregate_dispatch` and `aggregate_finalize`, the pass-through project, and
`pipeline.oz`. The generated `pipeline_create` registers each step's entry as a function pointer
(`qdb_pipeline_filter`, `qdb_pipeline_project`), then the sink (`qdb_pipeline_sink`), then the
tail. `pipeline_execute` forwards to `qdb_pipeline_execute`.

| Pipeline input | Variants | Tasks |
|---|---|---|
| Output lanes of another stage | source, join, runtime filter, any stage read lane to lane | one per lane (`N`; for a scan, its splits) |
| Partitions of a hash shuffle | final phase of a grouped cascade, one-stage grouped aggregate, combine of grouping sets | one per partition (`P`) |
| Gather | combine of a global cascade, global aggregate in one stage | one |

- All tasks of a pipeline share its kernel and its words (`TPipelinePlan`, `PipelineStageWords` in
  `qdb/exec/plan_data.h`): the window rows, the input column layouts, then the words of each step,
  of the sink and of the tail.
- The tasks carry the exec stage id of the sink, or of the last step when there is no sink. Every
  other step keeps its own stage id (see Instrumentation).
- Example: a scan with 8 splits under `filter -> project -> partial aggregate` was 8 filter,
  8 project and 8 aggregate tasks. It is now 8 pipeline tasks.

#1085 removes:

- `qdb/kernel/state/filter.oz` and `project.oz`. Their status loops are now the steps of
  `pipeline.oz`. The generated entry points stay, and the filter entry now returns the rows it keeps.
- The task specs `TFilterNode`, `TProjectNode`, `TAggregateNode` and `TPartialAggregateNode`. All of
  them are `TPipelineNode` now.
- The pass-through project stage inside the partial aggregate. `aggregate.oz` keeps only a
  `PassThrough` flag, and `qdb_partial_aggregate_passing` tells the pipeline when to run its tail.
- The `__group__ = 1` key column of a global aggregate and the project that made it.

## Batch mode and window mode

A pipeline without a sink hands each batch on to another task. That task reads the batch later,
maybe on another worker, so the batch must own its buffers. The steps therefore run once over the
whole batch, into new buffers that the output batch owns (`OwnedBuffers`, `qdb_rowset_from_view`).
The output also takes the input batch, so the columns a step passes through stay alive. Here only
the task hop and the queue between the steps go away.

A sink uses each window at once: it folds the rows into its table and keeps nothing of the window.
So the steps can reuse the same buffers for the next window, and the rows a step writes are still in
the cache when the next step and the sink read them. This is what the windows are for.

| Construct | Variants | Rule |
|---|---|---|
| Batch mode | no sink; a partial aggregate that passes rows through | `qdb_pipeline_batch`: the steps run over the whole batch. A filter allocates its selection and a project its columns for `n` rows, and the output batch owns them. A passing sink adds the tail. One input batch gives one output batch. |
| Window mode | a sink that aggregates | `qdb_pipeline_windows`: `qdb_pipeline_slice` points a view at rows `[start, start + W)`, the steps run over the view, and the sink folds it. The step buffers are allocated once for `W` rows and reused. When the text of a computed string does not fit, its buffer grows to twice what the window needs. |
| Sink output in the middle of a batch | a partial aggregate emits its table at `MaxGroups` | the pipeline keeps the batch (`qdb_kernel_keep`) and returns the output. When the scheduler calls it without input, it goes on with the next window of the kept batch. |
| Switch to pass-through in the middle of a batch | the partial aggregate's reduction falls below `MinReduction` | the rest of the batch, from the next window on, runs in batch mode with the tail and leaves as one batch (see String offsets). Later batches run in batch mode from row 0. |
| End of input | a null input | with an aggregating sink, the sink emits what it holds; otherwise the pipeline finishes |
| Empty batch | 0 rows | the pipeline asks for the next input |

- A pipeline in batch mode has `WindowRows = 0`. A pipeline with a sink must have a positive
  window: `BindPipelineCode` rejects 0.
- A filter step can narrow the view to the columns that later steps read (its kept-column words). A
  project step replaces the view's columns with its output columns.
- A project without computed columns only moves column pointers: no loop runs.

## Window length

Terms: **L2** is the L2 cache of one core, or the share of one core in an L2 that several cores
share. **Row bytes** is what one row of a window takes (`PipelineRowBytes` in `plan_lowerer.cpp`).

| Construct | Variants | Rule |
|---|---|---|
| L2 | Linux | sysfs of `cpu0`: the first level-2 cache that is not an instruction cache, its `size` divided by the CPUs in its `shared_cpu_list`. Not `sysconf`, because glibc reports 0 for the L2 of some AArch64 cores. |
| | macOS | `hw.perflevel0.l2cachesize / hw.perflevel0.cpusperl2` (the performance cores), else `hw.l2cachesize` |
| | other systems, or no answer | unknown |
| Row bytes | input columns and steps | 1 for the selection; each input column's width (1/8 for a bitmap, 24 for a string: an 8-byte offset and 16 bytes of text); 1 per filter step; each computed column's width, plus 24 for a string and 1/8 for a null mask |
| Window rows `W` | L2 known | `L2 / 2 / row bytes`, clamped to [1024, 8192] and rounded down to a power of two (`PipelineWindowRows`, `qdb/scheduler/lowering/pipeline_window.cpp`) |
| | L2 unknown | 2048 (`FallbackPipelineWindowRows`) |
| | browser | 2048: plan export sets it, because the browser does not know its L2 |
| | qdbd | the query actor lowers the plan, so the L2 of its host decides the windows on every compute node |
| Setting | | none: no ini key and no environment variable |

Why the window follows the L2:

- The Parquet scan reads batches of 262144 rows. One 8-byte computed column of such a batch takes
  2 MB, four times the 512 KB L2 of a Cortex-A76. In batch mode the next step reads it back from L3
  or memory.
- A window keeps its input slices, the step buffers and the selection in half of the L2. The other
  half is left to the sink's hash table.
- Windows above 8192 rows were no faster on the A76. Below 1024 rows the calls made per window
  start to show: one call through a function pointer per step, and one to the sink.

Examples:

- Cortex-A76, 512 KB per core: a 60-byte row gives 262144 / 60 = 4369, so `W` = 4096. A 200-byte
  row gives 1024, and a 20-byte row is clamped to 8192.
- The Apple M5 of the PR measurements (L2 16 MB): every window has 8192 rows.

Measured on a Raspberry Pi 5 (Cortex-A76) with TPC-H SF10 (INT64 decimals), 1 worker, medians of
A B B A runs:

- Fixed windows of 1024, 2048, 4096 and 8192 rows gave 18.72, 18.82, 18.75 and 18.71 s for the sum
  of q1, q6, q12, q14 and q19. The L2 rule gave 18.58 s. The curve is flat, so there is no setting.
- q6 per lineitem row, master against #1085: backend stall cycles 43.8 → 31.9 and LLC misses
  1.14 → 0.85 at the same instruction count. This is the cache effect the rule is for.

## Project loops and errors of dropped rows

Terms: the **masked loop** is a project entry called with the view's selection; it evaluates only
the selected rows. The **loop over all rows** is the same entry called with a null selection. LLVM
moves the `selection == null` test out of that loop (loop unswitching), so the loop tests no
selection per row and can vectorize. A **deferred** row error is recorded and does not throw; a
**strict** one throws.

| Construct | Variants | Rule |
|---|---|---|
| Filter step | any predicate | evaluates only the rows its input selects, writes 0 for the others, and returns the rows it keeps. Its errors are strict. |
| Project step | sparse window | the masked loop |
| | dense window, or no selection | the loop over all rows |
| Count of selected rows | after a filter in the same pipeline | the filter's return value, so the choice costs nothing |
| | no filter before the project | the project counts the selection once per window (once per batch in batch mode); a null selection counts as all rows |
| Row errors | both loops | the loop runs with row errors deferred (`qdb_row_errors_begin`, `qdb_row_errors_end`). If a row failed, the masked loop runs again with strict errors, and the first selected row that fails raises its error. |
| Error of a dropped row | project | never raised, as in PostgreSQL, which computes the select list only for the rows that `WHERE` keeps |
| | filter | the row is not evaluated when an earlier step dropped it. One conjunct of the same predicate does not guard another ([#616](https://github.com/QumirLabs/qumirdb/issues/616)). |

- Before #1085 a computed project evaluated every row of its batch, also the dropped ones
  ([#1063](https://github.com/QumirLabs/qumirdb/issues/1063)), and re-ran over the selected rows
  after a failure ([#615](https://github.com/QumirLabs/qumirdb/pull/615)). Dict-decode had its own
  selected-only flag; that rule is now general, and the flag is gone.
- A dense window in which a dropped row fails runs the project twice.
- The loop over all rows can read the undefined bits of a dropped row (next section). A runtime
  function that fails on them must return a placeholder and stay finite
  ([Kernel compilation details](Kernel-compilation-details#deferred-row-errors)).
- Regression cases: `runtime_errors/masked_filtered_out` and `masked_output_row` for the masked
  loop; the `deferred_*` cases for the loop over all rows.

## Slots of unselected rows

Terms: a **slot** is the bytes of one row in a fixed-width column; the **mask bit** is its bit in
the null mask.

| Construct | Variants | Rule |
|---|---|---|
| Fixed-width slot | a computed column, a dropped row | undefined bits, but readable: the buffer covers every row of the window or the batch |
| Mask bit | a nullable computed column, a dropped row | undefined: the row may look NULL or not |
| String | a computed string, a dropped row | empty: its two offsets are equal, and no bytes are copied |
| | an input string passed through | keeps its bytes |
| Hash | `TRowSet::Hash` of a dropped row | holds no hash; the hash shuffle no longer zeroes it |
| Buffers | project data, masks and offsets; filter selection | allocated with `qdb_alloc`, not zeroed ([#996](https://github.com/QumirLabs/qumirdb/issues/996)) |
| Readers | hashes, key comparisons, outputs | read selected rows only |

- The rule is written at `TRowSet::Selection` in `qdb/io/io.h`.
- Audited consumers, which already read only selected rows: aggregates, joins, the hash shuffle,
  the runtime filter, sort, window functions, late materialization, the text sink and the browser
  export.
- "Readable" matters: a loop over all rows in a later step reads these slots. Its errors on them are
  deferred and never raised.
- A project in batch mode still allocates new buffers for each output batch, because the batch owns
  them. This part of #996 stays open.

## Global aggregate without a `__group__` key

Terms: a **global aggregate** has no `GROUP BY` keys.

| Construct | Variants | Rule |
|---|---|---|
| Key | `SELECT agg(x) FROM t`, in one stage or as a cascade | empty: the kernel has no key columns |
| Init | | seeds the one group with the reducers' identities (COUNT 0, the others NULL), so an empty input still gives one row |
| Update | each sink call (one window) | finds the group's slot once (`aht_upsert_*` with the empty key), then applies only the reducers to each selected row: no hash and no probe per row |
| Table | | swiss only: `AggregateMayUseRowLayout` is false without keys |
| Arguments | a column, a computed expression | no `__group__ = 1` column. A project below the aggregate stays only to compute arguments, and it is a step of the pipeline. |
| Combine of a global cascade | after the gather | keyless too |
| NULL facts of `x IN (subquery)` | rows and non-NULL values of the list | a keyless count aggregate over the list itself, without the projects that were around it |

- Fixes [#812](https://github.com/QumirLabs/qumirdb/issues/812). 153 regtest `.plan` goldens lose
  the `__group__` column and its project; no result changes.

## String offsets across tasks and windows

Terms: `Offsets[0]` is the first offset of a string column. The string of row `r` starts at
`Data + Offsets[r] - Offsets[0]` and is `Offsets[r + 1] - Offsets[r]` bytes long.

| Construct | Variants | Rule |
|---|---|---|
| Batch that crosses a task boundary | every output batch of a task | `Offsets[0] == 0` (stated at `TColumn` in `qdb/io/io.h`). Host code reads `Data + Offsets[r]`: the hash shuffle (`AppendRows`), sort (`StringAt` and its gather), qdbd serialization (`WriteStrings`). |
| Window inside a task | `qdb_pipeline_slice` | `Offsets` moves by `start` entries and `Data` by `Offsets[start] - Offsets[0]`, so `Offsets[0] != 0`. Kernels subtract `Offsets[0]`; the text sink and the Parquet source do too. |
| Pass-through from the middle of a batch | a partial aggregate that switches mid-batch | the only slice that leaves its task. `qdb_pipeline_rebase_strings` gives each string column (4- or 8-byte offsets) new offsets that start at 0, owned by the output; `Data` stays. |
| Other columns of a slice | fixed width, bitmap, null mask, selection, hash | data moves by `start × width`; bitmaps and masks move by whole bytes plus a bit offset (`DataBitOffset`, `MaskBitOffset`); the selection and hash pointers move by `start` |

- The rebase fixes a bug found in the review of the PR. Without it, the shuffle copied wrong bytes or
  crashed: `count(DISTINCT l_comment)` was wrong at TPC-H SF1. The test
  `AggregateE2E.PartialAggregateModesAgree` uses batches of 20000 rows, longer than any window, so
  its pass-through starts in the middle of a batch.

## Instrumentation

EXPLAIN ANALYZE output comes from `--instrumentation:operators=true`
([[Operator instrumentation|Operator-instrumentation]]). It still prints one `operator-stage` line
per step.

| Construct | Variants | Rule |
|---|---|---|
| Exec stage of a step | filter, project, dict-decode | keeps its own id. `FusedInto` names the pipeline's stage and `FusedInput` the step before it. `BuildExecPlan` maps the step to the pipeline's tasks and marks its node `Fused`. |
| Task | a pipeline task | has the stage id of the sink, or of the last step without a sink. `FusedStages` lists the other steps, with the widths of the rows they hand on. |
| Row counters | step `k`, both modes | `qdb_observe_step(view, k)` after the step counts the rows and bytes it hands on. The tail is not counted. |
| `operator-stage` line | a fused step | its own line: the input is what the step before it handed on (the task's input for the first step), the output is its counters |
| | the pipeline's own stage | the input is what the last fused step handed on |
| CPU | | measured per task; all of it goes to the pipeline's own stage, and fused step lines show `execution_cpu_seconds=0` |
| Browser | `qdb_observe_step` | a no-op: the browser shows a pipeline as one stage |
| Plan export | exec goldens | one kernel node per pipeline, with a label like `filter <predicate> -> project -> aggregate ...` |

- In review the rows per step matched the rows of the old separate stages, single and threaded.

## Known limits

- The steps are separate loops, called through function pointers once per window. The compiler does
  not merge one step into the next, and each step still writes its columns, now to small buffers.
- Only aggregates are sinks. The runtime filter probe and build, the hash shuffle, sort, window
  functions and joins stay separate stages, and their inputs arrive as whole batches.
- The scan is not a step. A pipeline reads the batches of its scan lane over a one-to-one
  connection.
- A window is not a morsel (Leis et al. 2014): it never moves to another worker. A task still takes
  whole batches from its input, and the scheduler sees only tasks.
- Batch mode gains no cache locality: its buffers cover the whole batch. Only the task hop goes.
- Fused steps get rows and bytes but no CPU time. The browser shows a pipeline as one stage.
- `W` is fixed when the plan is lowered: by the host of the qdbd query actor, and at 2048 in the
  browser.
- [#1088](https://github.com/QumirLabs/qumirdb/pull/1088) adds a prologue to the filter and project
  entries that fills one byte table per dictionary entry. In a pipeline it would run once per window.
  Whichever PR lands second moves it to once per input batch, before the window loop.
  `perf-single-core` already does this.

## What comes next

- **In-scan runtime-filter probe** ([#1094](https://github.com/QumirLabs/qumirdb/pull/1094), branch
  `perf-single-core`): the Parquet scan probes its runtime filters while it decodes their keys and
  decodes the other columns only for the rows it keeps, so no runtime-filter stage stands between a
  scan and its pipeline.
- **Join probe into its consumer**: the probe of a hash join starts the pipeline of its consumer, so
  joined rows go to the consumer's steps and sink in the same task.
- **Project loop unswitching** ([#1103](https://github.com/QumirLabs/qumirdb/issues/1103)): with 10
  or more computed columns LLVM no longer moves the `selection == null` test out of the loop, so the
  loop over all rows stays scalar and is 1.9× slower than with 9.
- **Short-circuit filter** ([#1064](https://github.com/QumirLabs/qumirdb/issues/1064)): a conjunctive
  range predicate (TPC-H q6) compiles to a scalar loop, because the short-circuit `AND` puts its loads
  behind branches.

## References

- T. Neumann, "Efficiently Compiling Efficient Query Plans for Modern Hardware", PVLDB 4(9), 2011,
  doi:[10.14778/2002938.2002940](https://doi.org/10.14778/2002938.2002940).
- P. Menon, T. C. Mowry, A. Pavlo, "Relaxed Operator Fusion for In-Memory Databases: Making
  Compilation, Vectorization, and Prefetching Work Together At Last", PVLDB 11(1), 2017,
  doi:[10.14778/3151113.3151114](https://doi.org/10.14778/3151113.3151114).
- T. Kersten, V. Leis, A. Kemper, T. Neumann, A. Pavlo, P. Boncz, "Everything You Always Wanted to
  Know About Compiled and Vectorized Queries But Were Afraid to Ask", PVLDB 11(13), 2018,
  doi:[10.14778/3275366.3275370](https://doi.org/10.14778/3275366.3275370).
- V. Leis, P. Boncz, A. Kemper, T. Neumann, "Morsel-Driven Parallelism: A NUMA-Aware Query Evaluation
  Framework for the Many-Core Age", SIGMOD 2014,
  doi:[10.1145/2588555.2610507](https://doi.org/10.1145/2588555.2610507).
