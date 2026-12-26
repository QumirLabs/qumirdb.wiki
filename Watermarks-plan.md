Implementation plan for event-time watermarks (HOP-windows, step 4). **Approved by the owner** (2026-12-25). Status: stage 1a (the row set ABI header `qdb/io/rowset.h`, the `TRowSet` field order, raw `TSPSC` slots with a fixed line size of 128 on Apple Silicon and 64 elsewhere) merged as #1238 (b80456aa, 2026-12-25); stage 1b (watermarks in lanes: the `TSlot` lane item, `EFetchResult::WATERMARK`, the gather minimum, and the source, unary, runtime filter, HOP and hash shuffle passing W on) merged as #1245 (02aec53c, 2026-12-26); the slot lives in `qdb/scheduler/slot.h`. Stage 1 is complete. Stage 2 (the kernel flush entry, entry 2 of every stage kernel; the range-window entries move to 3-5) merged as #1248 (1f57106c, 2026-12-26); `qdb/kernel/abi.h` (the stage kernel ABI, moved out of generated.h by #1249) draws the host loop and the four answers next to the entries. Stage 3 (W across nodes) merged as #1250 (f600000e, 2026-12-26): `TWatermarkMessage` (MessageId 208) takes the next Seq of its stream; the sink's outbox, the compute actor's early arrivals and the source's inbox each keep chunks and W in one order, and a W is a chunk of 0 bytes in the window. The sink to the query actor has no watermark hook, so a W there fails loudly, and a W that goes down fails. Stage 4 (the windowed aggregate sink) merged as #1252 (7f4971b8, 2026-12-26): `TPipelineSink::Window` (column and width of the window start; no Signed, as a start is never negative), `qdb_windowed_aggregate_*` in `kernel/state/aggregate.oz` (an `AggregateState` per open window, closing the windows that start before the bound), and op 1 of `aggregate_dispatch` folding rows from its arg on. Stage 5 (event time at Kafka scans) merged as #1254 (f575cf4d, 2026-12-26): `ISource::TrackEventTime`/`Watermark`, `TParquetScanNode::EventTimeColumn`, a Kafka lane of one partition (any other is refused at setup) fails on a smaller time naming topic, partition, offset and both times; a NULL time does not move W. A read-only check of the hpz2 topic `book` (6.3 h, 3.6M messages, 6 partitions) found no decrease of the payload time within a partition, so no lateness slack is needed for it. Stage 6 (plan and end to end) merged as #1258 (6d65cc94, 2026-12-26): `TraceEventTime`, `EWindowing::AggregatedStream`, the windowed final sink with tables from 8 slots, the scan's `EventTimeColumn`, the windowed aggregate's tables in the instrumentation, and the KafkaQuery tests. It deviates from the stage-6 row below in one point: the trace refuses every join between the stream and HOP, not only build-side times, because the row join table reorders probe rows within a batch (`jr_probe_candidates` defers rows of a salt collision; an outer join emits NULL-key rows first) and HOP needs sorted batches; the error suggests joining HOP's windows instead. Every outer stream join takes the row join table, because the symmetric one builds only the preserved side of an outer join. A stream scan of a fused lane now sets a watermark, but the early take of #1251 stays latent: a Kafka table has no statistics, so no runtime filter reaches a stream scan, and a scan's W is 0 until its first row, whose read waits for the filters (#1258 review). The plan was read against master dc2668fb. Each stage is one PR, merged before the next stage starts (no stacked PRs). In-development docs stay on this wiki and in HOP-windows; docs/arch changes only when the feature ships.

Terms:
- *W*: a uint64 on HOP's time order. W > 0 means every later row on the lane has an event time ≥ W; W = 0 means −∞.
- At a scan, W = max(0, last time read).
- HOP maps W to *W′*, a bound on the window grid: every later row belongs to windows that start at or after W′ (and, since window_start ≤ time, has time ≥ W′). It is not a bound on an output column: HOP may output neither `$window_start` nor the time column (#1243). `W′ = offset + FirstWindowOf(W)·slide`, or 0 when W < offset. The aggregate closes the windows whose start < W′, which is the rule end ≤ W of HOP-windows without needing the size. W′ only rises and commutes with min. HOP sends at most one W′ per slide per lane.

## Lane items and messages (sketch)

**Owner decision (2026-12-25), replacing the variant sketch below.**

| Part | Decision |
|---|---|
| Row set ABI header | `TColumn`, `TStringDictionary`, `TRowSet` and `Retain`/`Release` move out of `qdb/io/io.h` into a header of their own. |
| `TRowSet` field order | `ColumnCount`, `RowCount` first, then `Columns` and the rest. This is an ABI change: the oz type in `qumirdb.oz` and a `KernelLibVersion` bump. Designated initializers must follow the new order. |
| Lane slot | `union TSlot { TRowSet RowSet{}; TWatermark Watermark; }` with `struct TWatermark { int64_t Tag = -1; uint64_t Time = 0; }`. A watermark is `ColumnCount < 0`, read through the common initial sequence, which the standard allows. The slot is 64 bytes. The lane slot is a union in the scheduler (`qdb/scheduler/slot.h`), not in the ABI header. `connection.h` keeps `io_fwd.h`, and only the files that use the slot include `slot.h`. |
| `TSPSC` | Stores the slot raw, without `std::optional`. |
| Check | `TInputPort::Fetch(TRowSet&)` throws on a watermark; `Fetch(TRowSet&, uint64_t&)` returns `WATERMARK`. |
| Before stage 1 | Push/pop timing on x86 (hpz2). |

Push/pop timing on the rpi5 (Cortex-A76, 64-byte lines), one thread, ns per item:

| Slot | ns |
|---|---|
| `optional<TRowSet>`, 72 B (today) | 26.7–29.0 |
| `optional<variant>`, 80 B | 30.5–33.5 |
| raw `union TSlot`, 64 B | 20.9–22.6 |

With two threads the runs are bimodal (85–124 ns) and decide nothing.

The same harness on hpz2 (Ryzen AI Max Pro 385, Zen 5, g++ 15 -O2, 2026-12-25), ns per item:

| Slot | one thread | two threads (cores 12, 14) |
|---|---|---|
| `optional<TRowSet>`, 72 B (today) | 4.7–5.0 | 40.0 |
| `optional<variant>`, 80 B | 8.8–9.5 | 49.6–51.9 |
| raw `union TSlot`, 64 B | 4.6–4.8 | 38.5–39.6 |

On x86 the variant costs about twice as much per push/pop on one thread and +25–30% across cores, while the union slot is free or slightly faster.

Queue layout on hpz2, two threads, capacity 4, three process runs, median ns per item:

| Layout | ns |
|---|---|
| today: `vector<optional<TRowSet>>`, `Head_` and `Tail_` adjacent | 46.5–47.1 |
| raw 64 B, `Head_` and `Tail_` on separate lines, buffer at a line start | 40.4–41.2 (−13%) |
| the same, buffer at +16 (as malloc gives) | 43.0–44.0 (−7%) |

On x86 the buffer must be line-aligned too. On the rpi5 the runs are bimodal per process for every layout.

Inside a node a lane queue holds row sets and watermarks in one order (stage 1):

```cpp
// qdb/scheduler/connections/local.cpp
struct TWatermark { uint64_t Time; };
using TLaneItem = std::variant<TRowSet, TWatermark>;   // 72 bytes; TSPSC slot (std::optional) 80, today 72

struct TConnectionLane {
    TSPSC<TLaneItem> Queue;            // was TSPSC<TRowSet>
    std::atomic<bool> Finished = false;
    std::atomic<bool> Closed = false;
};

enum class EFetchResult { OK, NO_DATA, FINISHED, WATERMARK };
```

Example: two partition lanes into a gather.

```
lane 0 (partition 0): RowSet{ts 100..180}  W{180}  RowSet{ts 181..240}  W{240}
lane 1 (partition 1): RowSet{ts  90..150}  W{150}
gather: row sets as they come; W{150} = min(240, 150), sent once, only when the minimum rises
```

A task that never takes W keeps `Fetch(TRowSet&)`, which throws if a W reaches it (only stream paths carry W). A task that takes W calls `Fetch(TRowSet&, uint64_t& watermark)` and gets `WATERMARK`.

Layout study (Fable, 2026-12-25; worklog in the orchestrator's scratch):
- **Cost.** The variant costs +0.6 ns per lane item with one thread (M5 Pro, the real `TSPSC`); with two threads the difference is in the noise. That is about 2·10⁻⁶ of the work on a 2^18-row batch.
- **Overlay alternative.** A 64-byte `TLaneItem` wrapper in connection.h, not kernel ABI. It is tagged by `ColumnCount == -1`, which no row set has. The time sits in `Private`, and a trap `Destroy` throws if a watermark is ever released as a row set. Fields are not reordered.
- **Rejected:**
  - a raw `TSPSC<TRowSet>` with a tag, because rewrapping paths such as the runtime-filter build, broadcast and spool silently lose the time;
  - `RowCount == 0` as the tag, because `TRowSet{}` and empty batches are everywhere;
  - the time over `Columns`;
  - W through the execute entry, because the status space is full; flush stays entry 2.
- **One central check.** `TInputPort::Fetch(TRowSet&)` throws on a watermark. Every task fetches through the port.

Across nodes (stage 3), W is a message of its own that shares the chunk numbering, so the gap check and `TDataConfirm` work unchanged:

```cpp
// qdbd/messages.h
struct TWatermarkMessage {
    static constexpr NNet::NActors::TMessageId MessageId = 208;
    uint64_t DstTaskId = 0;
    uint64_t Seq = 0;    // the same numbering as TDataChunk::Seq of this DstTaskId
    uint64_t Time = 0;
};
```

```
sender → receiver:  TDataChunk{Seq 7, 3 row sets}  TWatermarkMessage{Seq 8, Time 180}  TDataChunk{Seq 9, ...}
receiver inbox:     TMPSCQueue<std::variant<TDataChunk, TWatermarkMessage>>, popped in Seq order
```

## Stages

| Stage | Goal | Main parts | Kernel ABI | Lean model |
|---|---|---|---|---|
| 1. W on in-node lanes | A lane item is `std::variant<TRowSet, TWatermark>` in the same SPSC queue, so W keeps its order with the row sets. | `EFetchResult::WATERMARK`; `Fetch(TRowSet&)` throws on a W for tasks that never take one; `Fetch(TRowSet&, uint64_t&)` and `Push(TWatermark)`. Gather keeps the minimum over unfinished lanes and emits only when it rises; broadcast copies. A producer keeps one pending W (the latest wins) and pushes it before reading more; never drop, never overtake. Source, unary, runtime-filter, HOP (W′), shuffle (after `EmitOpenOutputs`, once per distinct connection and lane), relay. `TSourceCode::Watermark` stays null for every current source. TPC-H timing before and after. | No | Lanes, `Readable`, the `Execute`/`WantsInput` of the tasks; R in Bounds counts W items. |
| 2. Kernel flush entry | W passes through pipelines and join probes. | Entry 2 `<op>_flush(state, port, bound, output)` → `EKernelFlush {Output, Passed, Taken, Held}`. A pipeline without a sink passes W. A join passes a W on its probe port once the build has ended, holds it during the symmetric phase or while the row join holds probe batches, and fails on a build port. `TKernelTask` fetches W only on the port the kernel asked for, resumes a blocked flush, and retries a held bound after each need-input. In a fused scan lane it flushes after the last window of a batch. | Bump | `TKernelTask`, the fused scan lane (`AddPipelineTasks`, `NextWindowed`). |
| 3. W across nodes | `TWatermark {DstTaskId, Seq, Time}`, MessageId 208, shares the Seq space with `TDataChunk`. | Remote sink outbox and remote source inbox hold chunk-or-W; the window counts a W as a chunk of 0 bytes. `EarlyChunks` keeps one ordered list. CTE remote variants throw. The query actor is unchanged. | No | Not modelled. |
| 4. Windowed aggregate sink | One `AggregateState` per open window, so a closed window is freed whole. | `TPipelineSink::Window {Column, Width}` (no Signed: a window start is never negative); `WindowedAggregateState` in aggregate.oz: a sorted array of (start, state); runs of equal start, one compare per row; flush(bound) finalizes the windows with start < bound in order and frees them, then returns `Taken`. A late row is `qdb_kernel_fail`. The end of input emits the rest. The plain sink stays for tables. | Bump | Kernels are abstract. |
| 5. Event time at Kafka scans | The scan reports W and checks the owner's assumption. | Generic hooks `ISource::TrackEventTime(column)` and `ISource::Watermark()`; `TParquetScanNode::EventTimeColumn` in the spec. `TKafkaSource` tracks only with one partition per lane, decodes the time column before the filter, and compares every row with the last one, across batches too. A smaller time fails the query (`TError`: topic, partition, offset, both times). The inbox carries one offset per value. `TMockSource` implements both hooks. Can move before stage 2. | No | Sources are not modelled. |
| 6. Plan and end to end | Aggregates over a windowed stream are allowed when the time traces to a stream column. | `TraceEventTime(hop)` is an iterative walk through filters, plain renames and the probe side of joins to a stream source. `GroupByHopWindows` lifts the refusal only on a successful trace and otherwise says why. `EWindowing::AggregatedStream` allows only filters, projections and the sink above. The lowering sets `EventTimeColumn` and picks the windowed final sink; no partial phase. KafkaQuery tests: windows close while tailing; a silent partition holds them; a decreasing time fails; a bounded read emits all; a join with Parquet. An outer, SEMI or ANTI join streams its probe only with a declared build side (join.oz), otherwise it holds every probe W until the probe ends and windows never close: the lowering declares the table as the build side (#1248 review). The windowed sink's per-window tables start at the plan's `InitialCapacity`, which the planner caps at 256 MB per table (`planner_helpers.cpp`): the lowering must give the windowed sink a small initial capacity, and report its tables to the instrumentation (#1252 review). | No | No new shapes. |
| 7. Partial phase (optional) | A windowed partial sink whose flush emits closed windows and passes W. | `LowerAggregateCascade` for windowed streams. Only if profiles show the shuffle volume matters. | Bump | TwoPhaseAggregation. |

Proposed choices (each needs the owner's OK):
- **The final aggregate takes W** (`Taken`): W never reaches the result sink, so the query actor and the client protocol do not change.
- **Windows reach the client** as row sets through the final gather and chunked HTTP (#1212). Each partition emits its windows in the order they close. There is no global order and no completeness marker. A bounded read emits everything at its end.
- **A cancel, disconnect or write timeout drops open windows.** An error after some windows were sent ends the answer the way #1212 ends any failure.
- **Silent partitions wait** (decided). EXPLAIN ANALYZE shows each lane's W, so a stuck query shows which partition holds it.
- **Invariants are `std::logic_error`:** a decreasing lane W, and a late row at the aggregate. User data errors are `NQumir::TError`.

## How a watermark passes a kernel

A W on port p promises that every later row of p has an event time at or after `bound`. It says nothing about the rows the kernel already holds. So a kernel's flush answers one question: can a row with an earlier time still come out of it?

| Answer | Meaning | What `TKernelTask` does |
|---|---|---|
| `Output` | The kernel emits rows that come before the bound. | Pushes them, then calls flush again with the same bound. |
| `Passed` | The bound holds for the output too. | Sends W after the output that was pending before it (`TPendingWatermark`), so W never overtakes a batch. |
| `Held` | Rows the kernel holds may still come out with earlier times. | Keeps the bound of that port and retries flush after each execute that asks for input. Drops the bound when the port ends. |
| `Taken` | The kernel keeps the bound for itself (the windowed sink of stage 4). | Nothing. |

### The four answers in pictures

Lanes move right, like a conveyor: on a lane, the item farthest right went first. `b{7,9}` is a batch with rows at event times 7 and 9, and `W10` is a watermark of 10: every later row of its lane has a time of 10 or more. `w0` and `w5` are the HOP windows that start at 0 and 5.

**Passed.** The filter keeps no rows between batches, so no row older than 10 can still come out. The host sends the same W10 on, after `b{9}`, which was pending before it.

```
                                 ┌────────────────┐
── b{11,14} ── W10 ── b{7,9} ──► │ filter         │ ── b{11,14} ── W10 ── b{9} ──►
                                 │ flush(0, 10)   │
                                 │   => Passed    │
                                 └────────────────┘
```

**Held.** Until the table ends, the stored probe rows 7 and 9 can still pair with a new table row, and a pair carries the probe's time, so W10 waits. Once the table has ended, every pair to come reads a new probe row with a time of 10 or more, and the next flush passes W10. A W of the table side is never passed on: the pair's time is the probe's, so the table's clock says nothing about the output.

```
probe ── b{11} ── W10 ── b{7,9} ────╗
                                    ║    ┌───────────┐
                                    ╠──► │ hash join │ ──► pairs
                                    ║    └───────────┘
table ── end ── t2 ── t1 ───────────╝

step  arrives       kernel                           goes out
────  ────────────  ───────────────────────────────  ────────────────────────────
1     table t1      stores t1                        -
2     probe b{7,9}  stores 7, 9, pairs them with t1  pairs at 7, 9
3     probe W10     flush(probe, 10) => Held         nothing: the host keeps W10
4     table t2      pairs the stored 7, 9 with t2    pairs at 7, 9, older than 10
5     table end     flush again => Passed            W10
6     probe b{11}   pairs 11 with the table          pairs at 11
```

**Output** (a windowed aggregate). Each flush call fills one output batch. The host pushes it, waiting if the lane is full, and calls flush again with the same bound until the answer is `Passed`, `Held` or `Taken`.

```
                       ┌────────────────────────┐
── W10 ── b{w0,w5} ──► │ windowed aggregate     │ ── rows of w5 ── rows of w0 ──►
                       │ flush(0, 10) => Output │ ◄ the rows of w0
                       │ flush(0, 10) => Output │ ◄ the rows of w5
                       │ flush(0, 10) => Taken  │ ◄ frees w0 and w5; W10 stops
                       └────────────────────────┘
```

**Taken** (a windowed aggregate). The final windowed aggregate is the last stage that needs W, so W stops there. Here no window starts before 10, so nothing closes yet.

```
                               ┌────────────────────────┐
── b{w15} ── W10 ── b{w10} ──► │ windowed aggregate     │ ──► nothing yet
                               │ flush(0, 10) => Taken  │ ◄ no window starts before 10
                               └────────────────────────┘
```

`Passed` and `Held` come from the pipeline and join kernels; `Output` and `Taken` come from the windowed aggregate sink (#1252).

| Stage | W arrives on | Answer | Why |
|---|---|---|---|
| Pipeline without a sink | its input | `Passed` | Flush runs only between batches, and the steps keep no rows. |
| Pipeline with a sink | its input | the sink's flush | The plain and partial aggregate sinks fail. The windowed sink comes in stage 4. |
| Hash join | the probe, after the build ended | `Passed` | Every pair to come reads a new probe row, whose time is at or after the bound. |
| Hash join | either side, in the symmetric phase | `Held` | A stored row may still pair with any row to come. When one side ends, its held W is dropped, and the other side's W passes at the next need-input. |
| Hash join | the declared build side | fails | A stream on the build side never ends, so the join would never probe. |
| Row join | the probe | `Held` while probe batches wait for the table, then `Passed` | Those batches still make pairs with earlier times. |
| Row join | `BuildPort` | fails | As in the hash join. |
| Cross join | the streamed input | `Passed` | The buffered input has ended before the streamed one is read. |
| Cross join | the buffered input | fails | As in the hash join. |
| Sort, window, sum_runs, grouping sets | any | fails | They are blocking stages, and a stream plan must not contain them. |
| Fused scan lane | the source | the pipeline's answer | The task takes the source's W before it reads the next batch, that is after the last window of the previous one. It also takes it while the source waits. |

A build-side W is never passed on, because the output's event time comes from the probe row of each pair. A W of the build side bounds the table's times, not the output's, and passing it would close windows by the wrong clock. Once the build has ended, none of its rows will ever come again, which says more than any W.

### Not supported

| Case | What happens | Where it is handled |
|---|---|---|
| A join of two streams | The symmetric phase holds both sides' W forever. Windows above the join never close, and there is no error. | The planner refuses it (#1211, `Windowing`). |
| Event time from the build side of a join | The kernel does not know which column HOP reads, and it passes the probe's W. That W is wrong for a build-side time. | Stage 6 (#1258) refuses every join between the stream and HOP; joins of HOP's windows with a table are allowed. |
| OUTER, SEMI or ANTI join without a declared build side | It never streams the probe, and it holds every W until the probe ends. | A stream join declares the table as the build side (#1211); an outer stream join takes the row join table (#1258), as the symmetric one builds only its preserved side. |
| RIGHT and FULL join | Unmatched build rows come out at the probe's end, after the W has passed, with a NULL time. | Does not happen: a stream is only the preserved side of LEFT or RIGHT (#1211), so the table's unmatched rows never come out. |
| Sort, window functions, sum_runs, grouping sets, and the plain and partial aggregates | They fail on a W. | The planner refuses them over a stream and above its windowed aggregate; an aggregate over HOP of a stream takes the windowed sink, with no sum_runs or partial phase (#1258). The partial phase in stage 7 (optional). |
| W across nodes | Only in-node lanes carry a W. | Stage 3. |
| The browser runtime | It exports the flush entries but never calls them. | No browser source has watermarks. |
| Production sources | The Kafka scan reports W since #1254. | Every aggregate over HOP of a Kafka stream sets `EventTimeColumn` on the traced scan (#1258). |
