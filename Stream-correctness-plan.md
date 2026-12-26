Plan for streams that are not perfectly ordered: event-time disorder, quiet partitions, duplicate events and visible progress. It follows the [Watermarks plan](Watermarks-plan), whose stages 1–6 are merged (master 6d65cc94): an aggregate over HOP of a Kafka stream closes its windows when the minimum watermark of the partitions passes their end. **Status: proposed (2026-12-26), waiting for the owner's decisions below.** Each stage is one PR, merged before the next one starts. In-development docs stay on this wiki.

What master does today, and what this plan changes:

| Case | Master 6d65cc94 | After this plan |
|---|---|---|
| A time below the last time of its partition | Fails the query (#1254) | Allowed within a bound B; a row below its partition's W is late |
| A late row | Cannot reach a window: the scan fails first | Dropped and counted (or fails, by option) |
| A quiet partition | Holds every window open: W is the minimum over partitions | Left out of the minimum after T without rows, once it has read everything |
| A duplicate event | Counted twice | Dropped by key within a TTL, and counted |
| Progress | Rows only; the row count and execute time as trailers | W, late and duplicate counts, and the delay of each closed window |
| Unsorted rows within a batch | HOP assumes sorted batches (`hop.h`) | HOP sorts an unsorted batch |

Terms:
- *B*: the disorder bound of a stream table, in units of its time column.
- *W_p*: the watermark of partition p, `max(0, max time read − B)`. With B = 0 it is the last time read, as today.
- *Late row*: a row whose time is below a watermark already sent for it. At the scan that is W_p. At the windowed aggregate it is the start of a window that has closed.
- *Idle partition*: a partition that has read up to its end and has had no row for T of wall-clock time.

The bound B and the dropping of late rows follow the heuristic watermarks of the Dataflow model (Akidau et al., "The Dataflow Model", PVLDB 8(12), 2015, [doi:10.14778/2824032.2824076](https://doi.org/10.14778/2824032.2824076)). Idle inputs follow Akidau et al., "Watermarks in Stream Processing Systems", PVLDB 14(12), 2021, [doi:10.14778/3476311.3476389](https://doi.org/10.14778/3476311.3476389).

## Decisions for the owner

| Question | Options | Proposal |
|---|---|---|
| Where B is set | (a) a table option in the `.kafka` file; (b) a SQL clause on the time column | (a) now; (b) later, if needed |
| What a late row does | (a) fail, as today; (b) drop and count; (c) a side output | (b) by default when B > 0; (a) stays as an option; (c) later |
| When a partition is idle | (a) no row for T; (b) no row for T and read up to the end of the partition | (b), a table option, off by default |
| All partitions idle | (a) W stays; (b) W follows the wall clock | (a): no rows means nothing new to close |
| HOP on an unsorted batch | (a) sort a permutation of the batch by time, only when unsorted; (b) assign windows row by row with selections | (a): a sorted batch keeps today's path, and the check is one pass. This reverses the "no sort" decision of HOP-windows for unsorted batches only |
| Duplicates | (a) a table option: a key column and a TTL in event time, per partition; (b) SQL | (a); duplicates must share a partition (the Kafka key) |
| Progress | (a) trailers; (b) server-sent events; (c) both | (c): events while the query runs, trailers at its end |
| Too many open groups | (a) fail with a clear error; (b) throttle the scan | (a) now |

## Stages

| Stage | Goal | Design | ABI | Lean |
|---|---|---|---|---|
| 0. Synthetic stream source | Reproducible streams for the tests of every later stage | `qdbd/sources/synthetic`: a seeded generator with a virtual clock. Options: partitions, rows per second, columns from a small spec, time jitter, the share of out-of-order rows, the share of duplicate keys, a stalled-partition schedule, and a step change in a column. The same seed gives the same rows, so a bounded run is its own replay reference. | No | Sources are not modelled. |
| 1. Disorder bound at the scan | W_p = max(0, max time − B), and late rows by policy | `ISource::TrackEventTime(column, bound, policy)`. The Kafka scan keeps the maximum time per partition. A row below W_p is late: by policy it fails, with the #1254 error, or it leaves the selection and is counted. B = 0 with policy fail is today's behaviour. | No | Prose only. |
| 2. HOP on unsorted batches | HOP stays correct when B > 0; fixes #1271 (HOP over unsorted rows drops rows and misplaces them today) | One pass checks the order. A sorted batch takes today's ranges. An unsorted one gets a stable permutation by time, and its windows are views through it. | Maybe (HOP kernels) | No |
| 3. Late rows at the windowed aggregate | A row of a closed window is dropped and counted, by policy | Today `qdb_kernel_fail`. After stage 4 an idle partition that comes back can bring such rows. The policy word of the sink selects fail or drop; the count goes to the progress stage. | Bump | No (the sink is not modelled) |
| 4. Idle partitions | A quiet partition stops holding the windows | The scan lane of an idle partition sends an idle mark instead of W. The merges (gather, shuffle receivers, remote sources) leave idle senders out of the minimum, and their output W never goes down. A partition that gets a row again is active with its W_p. Rows below the merge's W are late at the sink (stage 3). The idle mark is a watermark tag in the lane slot and a flag in `TWatermarkMessage`. | Bump (lane slot tag) | Model: the gather minimum and W monotonicity |
| 5. Duplicates by key | A repeated key within a TTL is dropped and counted | A table option names the key column and the TTL. The scan lane keeps the keys seen with their times. A repeat is dropped. Keys with time < W_p − TTL are evicted, so the state is bounded by the rate × (TTL + B). Exactly-once and durable state are not promised. | No | No |
| 6. Progress in the answer | The client sees the query's W, the late and duplicate counts, and the close delay of each window | `/api/run` with `Accept: text/event-stream` sends `rows` and `progress` events. The plain answer gets the totals as trailers. W is the output of the last merge before the sink. The close delay is the wall time from W passing a window's end to its rows leaving the sink. | No | No |
| 7. Memory guard | Open windows cannot grow without bound | A setting caps the open groups of a windowed aggregate task; past it the query fails with a clear error. With idle partitions (stage 4) and the bound (stage 1), a stalled active partition is the remaining case, and the cap covers it. | No | No |
| 8. Time of day (optional) | `TIMESTAMP` time columns and `INTERVAL` sizes for HOP | #1228, in two PRs. PR 1, #1264 (merged, eec0f264): TIMESTAMP is an i64 of microseconds since 1970-01-01T00:00:00Z, INTERVAL an exact duration in microseconds, with checked arithmetic, exact epoch conversions and Parquet ms/us/ns. PR 2, next: HOP over a TIMESTAMP with INTERVAL slide, size and offset (window numbers stay n ≥ 0, so a row before the offset gets no window), and a `timestamp` type in the Kafka raw codec. Until then the HOP time is an integer in the column's unit, or a DATE with day INTERVALs. | No | No |

Order: 0 first, because the later stages test with it, then 1 → 2 → 3 → 4 → 5 → 6 → 7. Stage 2 must merge before any table sets B > 0.

## Not in this plan

| Item | Why |
|---|---|
| Side outputs of late rows | Counting is enough for now; it is a later option of stage 3 |
| A SQL clause for the bound | The table option comes first |
| Exactly-once delivery, durable state, replay after a restart | Out of scope; stage 5 dedups within a TTL only |
| Stream–stream joins | Unchanged from HOP-windows |
| A partial aggregate phase over windows | Stage 7 of the Watermarks plan, only if profiles show the shuffle volume matters |
