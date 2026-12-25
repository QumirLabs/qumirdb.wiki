# Scan fusion and windowed scans

Merged as [#1206](https://github.com/QumirLabs/qumirdb/pull/1206) (848387fe, 2026-12-25), which closes #1203. Source references are to its head before the rebase, `4b9c4832`, against its base `c6aea912`. The page extends [[Pipeline kernel|Pipeline-kernel]].

**The change in one paragraph.** A Parquet scan lane that a pipeline reads one-to-one now runs inside that pipeline's task. This is scan fusion. Before it, the scan was its own task: it decoded a whole batch of 2^18 rows into memory and queued it, and the pipeline read the batch back later, window by window. Now the scan hands the pipeline a batch without decoded columns, and decodes it one cache-sized window at a time. Each window is decoded right before the pipeline's steps and sink consume it, and into the same blocks the previous window used. A decoded column therefore stays in the core's L2 cache instead of making a round trip to DRAM. The batch is still the unit of scheduling, allocation, dictionaries and morsel accounting. Only decoding and pipeline execution move to windows inside it. On hpz2 at 16 workers, TPC-H SF100 got 12.3% faster, and its DRAM fills fell from 1601 GB to 1146 GB; DuckDB 2.0.1 needs 693 GB.

Fusion here means data-centric execution as in T. Neumann, "Efficiently Compiling Efficient Query Plans for Modern Hardware", PVLDB 4(9), 2011, doi:10.14778/2002938.2002940. [[Pipeline kernel|Pipeline-kernel]] fused the steps and the aggregate of a pipeline. This change adds the scan in front of them.

## Terms

- **Batch**: up to 2^18 rows that a Parquet scan reads in one go (`BatchRows`, qdb/io/parquet/source.cpp). A batch may cross row groups.
- **Window**: at most `W` rows of a batch. `W = PipelineWindowRows(row bytes)`: half of a core's L2 over the row width, a power of two in [1024, 8192].
- **Sink**: what ends a pipeline. Before this change, only an aggregate. Now an aggregate or the new **output** sink.
- **Fused lane**: a scan lane whose `TSourceTask` runs inside the `TKernelTask` of the pipeline that reads it.
- **Windowed batch**: a `TRowSet` with `Columns == nullptr` whose `Private` is a `TParquetBatchWindows`. It promises its rows, and `qdb_batch_window` decodes them window by window (`IBatchWindows`, qdb/io/io.h).

## Why

A scan task decoded every selected column of a batch at once. In TPC-H q6 that is 4 columns × 2^18 rows ≈ 7 MiB per lane. hpz2 (Ryzen AI Max Pro 385, about 60 GB/s of DRAM read) has 1 MiB of L2 per core. By the time the pipeline task, possibly on another worker, read `l_shipdate`, the batch had gone to DRAM. The pipeline already ran in windows ([[Pipeline kernel|Pipeline-kernel]]), but each window was a slice of a batch that was already in memory, so windows saved the steps' buffers and not the input. Over TPC-H SF100, qdb read 2.31× DuckDB's DRAM bytes (#1203).

## Before: q6 at `c6aea912`

q6 is `scan lineitem → filter(l_shipdate, l_discount, l_quantity) → project(rev = l_extendedprice * l_discount) → sum(rev)`. The global aggregate over parallel input lowers to a cascade: a partial on each lane, a gather, a combine.

```
 morsel queue (row groups of lineitem)
      │ Take()
 ┌────▼──────────────┐  one-to-one "pipeline-input"  ┌──────────────────────────────┐
 │ source lane i     │ ───────── lane i ───────────► │ pipeline lane i (TKernelTask)│
 │ TSourceTask       │   (queue of batches)          │ filter → project → partial   │
 │ Next/NextFiltered │                               │ aggregate, in windows        │
 └───────────────────┘                               └──────────────┬───────────────┘
                                                                    │ gather N→1
                                                                    ▼
                                                     combine → project → output sink
```

- `TSourceTask::Execute` called `Next` or `NextFiltered`. `TParquetSource::ReadNext` counted the batch rows, and `ReadBatch` decoded **all** selected columns for the whole batch into arrow buffers.
- With a runtime filter on fixed-width keys, the keys of the whole batch were decoded and probed first, and the other columns were skipped only when no row survived. On 2^18 rows that was rare.
- The decoded batch went into the queue of the one-to-one connection. The pipeline task ran later.
- `qdb_pipeline_execute` had two paths:
  - **Window mode**, when the pipeline had a sink: for each window, `qdb_pipeline_slice` moved the column pointers without a copy, then the steps and the aggregate ran.
  - **Batch mode**, without a sink: the steps ran over the whole batch into buffers of 2^18 rows (`OwnedBuffers`). `qdb_rowset_from_view` handed on a view whose uncomputed columns pointed into the input, and the input batch lived as long as the output (`qdb_rowset_take`). `qdb_pipeline_rebase_strings` fixed string offsets when a batch entered past its start.

```
 one batch of one lane, q6
 TSourceTask (worker A)                         TKernelTask (worker B, later)
 Parquet pages ─decode 2^18 rows─► batch buffers (~7 MiB)
                                       │  ══ evicted to DRAM ══
                                       ▼
                               one-to-one queue ──────────► for start in 0..2^18 step 8192:
                                                              slice (pointers)  ◄═ read from DRAM
                                                              filter, project, partial sum (L2)
```

## After: q6 at `4b9c4832`

```
 morsel queue
      │
 ┌────▼──────────────────────────────────────────────────────────┐
 │ lane i: TKernelTask (the scan lane's node, WrapTask)           │
 │   Scan_ = TSourceTask (no output port)                         │
 │   stages: source (step −1) → filter → project → partial agg    │
 └────┬──────────────────────────────────────────────────────────┘
      │ gather N→1            ("pipeline-input" removed from the graph)
      ▼
   combine → project → output sink
```

### Lowering

`AddPipelineTasks` compiles the kernel and asks `FusableScan` (qdb/scheduler/lowering/plan_lowerer.cpp) whether the scan can be fused. That requires three things: each input lane of the pipeline is one scan lane, all inputs come over the same one-to-one connection, and the lane's record is a `TParquetScanNode` without a pipeline yet. A stream scan, such as a Kafka table in `qdbd`, fuses like any other. It has no windows, so its `NextWindowed` falls back to `Next`, and when it has no rows its `TKernelTask` returns WAITING (`ISource::Waiting`). The compute actor binds the scan's wake through `ScanTask` (qdb/scheduler/spec/graph_spec.h), which finds the `TSourceTask` on its own or inside `TKernelTask::Scan()`. This was added by the rebase onto master, at 72f4f75e.

For each lane, `RunPipelineInScanLane` does four things:
- it turns the scan's node record into a record of the pipeline stage, with the scan as the first entry of `FusedStages`;
- it puts a `TScanPipelineSpec{Kernel, Plan}` into the scan's body;
- it unbinds the scan's output port;
- it wraps the node's task (`TTaskGraph::WrapTask`) into the `TKernelTask` built by `MakeScanPipelineTask`, which owns the `TSourceTask` as `Scan_`.

The node stays the same object, so runtime-filter dependency edges and aux inputs keep working. `WantsInput` and `TryNotifyDependency` delegate to `Scan_`, and filter probes bind through `TKernelTask::Scan()`. Finally `RemoveConnection` drops the now unused `"pipeline-input"` connection and renumbers the ports of the node records after it (`TConnectionRemoval`). In a serialized graph spec, a fused lane is one `TParquetScanNode{…, Pipeline}` record, and `MakeNodeTask` rebuilds the same task from it.

### Running a fused lane

- **Reading a batch.** `TKernelTask::Execute` takes input from `Scan_->ReadWindowed` when the kernel holds no output. That returns NEED_DATA until the scan's runtime filters are ready. After that it goes through `ReadSource(…, windowed = true)` to `TParquetSource::NextWindowed`.
- **One batch per run.** Each run of the task reads at most one batch, as the separate scan task pushed one batch per run, so a lane never holds a worker for its whole scan. While the kernel keeps a batch with windows left, the task reports HAS_OUTPUT and reads no new batch. `NextWindowed` throws if the previous batch is not finished.
- **The windowed batch.** `NextWindowed` counts the batch rows with the helper it shares with `ReadNext`. For the whole batch it reads only the dictionary code columns. It returns a windowed batch, whose `Destroy` is `DestroyBatchWindows`.
- **Other sources.** A source that has no windows answers `NextWindowed` with its plain `Next`/`NextFiltered`, which is the default in io.h.

### The window loop

`qdb_pipeline_windows` (qdb/kernel/state/pipeline.oz) runs over every batch. `qdb_batch_windowed(batch)` tells the two kinds apart. For each window:

1. **Get the window.** A windowed batch calls `qdb_batch_window(batch, start, rows, view)`, which lands in `TParquetSource::Window` and its `ReadWindow`. A plain batch is sliced as before.
2. **Skip empty windows.** A window with 0 rows is skipped.
3. **Run it.** `qdb_observe_step(view, -1)` records the scan, then the steps run, then the sink.

`ReadWindow` does the decoding:
1. It checks that windows come in order.
2. It releases the previous window's reads to the window pool.
3. It runs the runtime filter.
4. It points each code column into the batch buffer at `start`, with the batch's dictionary, and decodes every other column with `Scan->Read(rows, selection, &Pool)`.
5. It fills the row ids and the view, then trims the pool.

In q6 a window of 8192 rows is about 224 KiB of decoded data.

```
 one batch of one lane, q6 (one task, one worker)
 NextWindowed: batch{RowCount = R ≤ 2^18, Private = TParquetBatchWindows}
               [dictionary codes for the whole batch; q6 has none]
 for start in 0..R step 8192:
   qdb_batch_window → ReadWindow:
       previous window's blocks → TWindowPool
       [runtime filter: decode keys → probe → no row left? Skip the rest, return 0]
       Read(8192) × 4 columns → blocks from the pool (same addresses, still in L2)
   filter → project → partial sum   (all in L2)
 end of batch: [emit, if the sink is the output]; release the batch
```

### Dictionary codes stay per batch

A code is an index into the batch's dictionary. When a batch crosses row groups, `ReadCodes` joins their dictionaries with an offset, so two windows of one batch could otherwise see two dictionaries. In addition, the output sink packs the codes of all windows into one column with one `Dictionary`, and the steps' `Prepare` fills their dictionary predicate tables once per batch. So code columns are still read for the whole batch, at 4 bytes per row, and still pass through memory.

### Window pool

`TWindowPool` (qdb/io/parquet/source.cpp) wraps the shared `arrow::MemoryPool`:
- `Free` keeps a block on a free list;
- `Allocate` reuses a free block of the same size and alignment;
- `Trim` returns unused blocks at the end of a window, so the pool holds at most one window.

As a result, window k+1 decodes into the addresses of window k while they are still in L2. The base allocator sees a request only when a size changes, such as in the last window of a batch or for variable-length strings. There is one pool per source, which means one per morsel.

Without the pool, the Mac at 18 workers on SF100 ran 2.6% slower. On hpz2 the pool is neutral, because the extent allocator keeps freed blocks itself.

### The output sink

This is the first commit of the PR, and fusion needs it. A pipeline without an aggregate had no sink, so it ran in batch mode. Now every pipeline is steps plus a sink, and it always runs in windows. The output sink (pipeline.oz, `PipelineOutput`, using `OutputLayouts` from the pipeline plan) works as follows:
- **`qdb_output_begin`** runs at the first window with a selected row. It allocates buffers for the batch's row count.
- **`qdb_output_append`** packs the selected rows of each window.
  - For fixed widths of 2, 4, 8 and 16 bytes the copy loop has no branches.
  - Bits and strings are copied separately; the string buffer grows by realloc.
  - A null mask appears only once a null does.
  - Hashes are kept only when every window brought them.
- **`qdb_output_emit`**, after the last window, hands on a dense `TRowSet` without a selection that owns its buffers.
- **Dictionaries.** When a code column carries a dictionary, the output takes the batch to keep the dictionary alive. For a windowed batch that is only the `TParquetBatchWindows` with its dictionary pointers.

The batch-mode path is gone: `OwnedBuffers`, `qdb_owned_*`, `qdb_rowset_from_view`, `qdb_pipeline_batch`, `qdb_pipeline_alloc` and `qdb_pipeline_rebase_strings`.

Pipelines over materialized input, such as the input after a join or a shuffle, now copy their selected rows once into dense batches and release their input right away. The copy is cheaper than the batch-wide step buffers it replaces: q3, q5, q9 and q18 are 0.8–3.0% faster.

### Runtime filter per window

With fixed-width keys and a ready, unpaused filter (`filter->Begin(rows)`), the probe runs per window:
- `FilterKeys` decodes the window's keys into the pool and probes them.
- **No row survives:** the other columns are skipped (`Skip(rows)`, then `Advance`), and `ReadWindow` returns 0. A window the filter drops is never decoded past its keys.
- **Some rows survive:** the other columns are decoded with the filter's selection, and the view carries the filter's Selection and Hashes.

A whole batch of 2^18 rows was rarely dropped, but a window of 1–8K rows often is. This is where most of q20's −35% comes from. Variable-width keys are still filtered after the window is decoded.

The filter's weak-Bloom pause now counts rows, in units of a 2^18-row scan batch (`PolicyBatchRows`), instead of probes. Otherwise a scan that probes per window would pause for many times fewer rows than one that probes whole batches. A side effect: filters probed after an operator see smaller batches and may no longer collect their sample. At TPC-DS SF10, 7 such filters stopped pausing, and their 12 queries moved by +0.4%.

## Scans that are not fused

`FusableScan` fuses a scan only into a pipeline. A scan that feeds something else still decodes whole batches and still sends them through DRAM: a hash shuffle, a join input, a runtime-filter build, or a sum-runs aggregate. Examples are the large lineitem scans of q9 (into the shuffles of its joins) and of q18 (into a sum-runs aggregate by `l_orderkey`). Over TPC-H SF1, 124 of 203 scan lanes are fused. q9 (−0.6%), q11 (0%) and q18 (−3%) hardly move. Their DRAM bytes are where most of the remaining gap is: q9 198 GB against DuckDB's 109 GB, q18 117 against 65, and q5 69 against 32.

```
 q9 (schematic; lineitem is the same before and after)
 lineitem lane i: TSourceTask ── batch 2^18 × 6 columns ══► DRAM
      │ one-to-one
      ▼
 hash shuffle i ── partitions ══► DRAM ──► join partition p ──► pipeline (now windows + output sink)
```

## Before and after

| Part | Before (`c6aea912`) | After (`4b9c4832`) |
|---|---|---|
| Graph | scan lane → one-to-one → pipeline lane | A fused lane is one `TKernelTask` node, and its connection is removed. Other scans are unchanged |
| Scan task | `TSourceTask` decodes a whole batch and queues it | Inside `TKernelTask::Scan_`, `ReadWindowed` → `NextWindowed`: a windowed batch, codes per batch |
| Pipeline task | Input over a connection; windows only with an aggregate, otherwise batch mode | Always windows into a sink (aggregate or output); one scan batch per run |
| Buffers | ~7 MiB per batch in q6; batch mode had step buffers of 2^18 rows | Window blocks from `TWindowPool`; codes per batch; output buffers of the batch's row count |
| Output of a pipeline | A view with a selection that keeps its input batch | Dense copies; the batch is kept only for a dictionary |
| Runtime filter | Probe per batch; the pause counts probes | Probe per window, and a dropped window is not decoded; the pause counts rows |
| Graph spec | `TParquetScanNode` + `TPipelineNode` | `TParquetScanNode{…, Pipeline: TScanPipelineSpec}`; `TPipelinePlan.OutputLayouts` |
| Browser (wasm) | Scan is its own node | Scan is still its own node (`InPipeline`); all pipelines run in windows of 2048 rows; `qdb_batch_windowed` returns 0 |
| Instrumentation | The scan is its own task, with its own CPU | The scan is step −1 of the pipeline task, and its task rows are the rows it read |
| JIT cache | `KernelLibVersion` 109 | 111 |

## Commits

1. **Run every pipeline in windows into an aggregate or output sink.** Removes batch mode and adds `PipelineOutput` and `OutputLayouts`.
2. **Fuse a Parquet scan lane into the pipeline that reads it one-to-one.** This is the mechanism: `FusableScan`, `RunPipelineInScanLane`, `TScanPipelineSpec`, `TKernelTask::Scan_`, `IBatchWindows`, `NextWindowed`/`ReadWindow`, `TWindowPool`, the per-window filter probe, and step −1.
3. **Correct the arch docs** for fused scan lanes and windowed pipelines.
4. **Say that an output may keep a batch of windows for its dictionaries.**
5. **Read a scan through one helper and drop the input connection of a fused lane.** Adds `ReadSource`, `RemoveConnection` and port renumbering.
6. **Count the runtime filter's pause in rows.**
7. **Count the rows a fused scan lane read** in its stage's task rows.
8. **Drop the browser's forget of a taken batch.** The browser has no dictionary codes.
9. **Prove that a scan does not decode a window its filter drops.** A row group that fails to decode lies behind a dropped window.
10. **Expect no connection to carry the codes of a fused dictionary scan.**
11. **Say with numbers why scan windows reuse their blocks.**

## Measurements

Data: tpch/decimal, SQL mode, `exec` summed over the 22 queries. The runs were in the order B C1 C2 C2 C1 B, plus one B run as an A/A control. Arms:
- B is master 5cdbcee6;
- C1 is commit 1;
- C2 is commit 2.

The spread is the range of B's runs over their mean.

| Arm | hpz2, 1 worker, SF10 | hpz2, 16 workers, SF100 | Mac, 1 worker, SF10 | Mac, 18 workers, SF100 |
|---|---|---|---|---|
| C1 vs B | −3.2% | −2.8% | −2.3% | −3.7% |
| C2 vs B | −4.9% | **−12.3%** | −2.0% | −3.1% |
| A/A spread of B | 0.7% | 0.07% | 1.7% | 6.5% |

Notes:
- **Mac at SF100.** Its spread is 6.5%, so the result there reads only as "not slower".
- **hpz2 per query** (16 workers, C2 vs B): q20 −35%; q4, q6 and q12 −30%; q14 −25%; q19 −20%; q3 −19%; q15 and q21 −18%.
- **DRAM bytes on hpz2.** These are L2 fills from DRAM summed over the 22 queries:
  - 16 workers, SF100: 1601 GB (B) → 1569 GB (C1) → 1146 GB (C2), against DuckDB's 693 GB;
  - 1 worker, SF10: 59 → 50 → 40 GB, the same as DuckDB's 40 GB.
- **The x86 ratio**, (qdb hpz2 / qdb Mac) / (DuckDB hpz2 / DuckDB Mac), at 16/18 workers SF100: 1.38 → 1.24.

## Contracts and caveats

- **A sink consumes or copies a window before it returns.** Window buffers, and the filter's Selection and Hash buffers, are reused for the next window. The aggregate keeps its own copies of strings, and the output copies everything. Any future sink must keep this contract.
- **A windowed batch can outlive its source.** It holds `TParquetSource& Source_`, and the output may keep the batch after the morsel lane resets its source. That is safe today, because the batch's destructor does not touch the source, but it is a reference to keep in mind.
- **Port renumbering.** `TConnectionRemoval` fixes the `TPortSpec`s already stored in the node records, and only inside vector, optional, variant and `Fields` types. A port spec held elsewhere would go stale. Deciding fusion before the scan's connection is created would remove the need for the renumbering.
- **Instrumentation.** CPU is measured per node, so a fused scan's decoding shows up in the pipeline stage's CPU, and the source stage's CPU is 0. A fused task has no inputs, so the pipeline stage's own task rows and skew are counted from its output.
- **Serial scan and pipeline.** Within a lane the scan and the pipeline now run one after the other. Before, batch k+1 could be decoded on another worker while batch k was processed. This matters only when there are fewer lanes than workers, and it is not measured separately.

## Next steps (not in #1206)

- **Make the remaining consumers pipeline sinks**, so that the scans before them fuse too: the hash shuffle (hash and partition per window), the join input and the runtime-filter build, and the sum-runs aggregate. These consumers are host C++ tasks. They need either an extern sink called per window from pipeline.oz, or a window loop on the host side. `FusableScan` already handles a pipeline with no steps.
- **Read dictionary codes per window too**, by building a batch's dictionary up front from the dictionary pages of its row groups.
