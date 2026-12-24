A Kafka topic read as a table by `qdbd`. The work is in development. It is built only with `QDB_ENABLE_KAFKA`, because the `qdb` CLI has no event loop.

Steps:
- PR 1 (#1210, merged): the table file, `TKafkaTable`, `TRawCodec` and `TKafkaSource` in `qdbd/sources/kafka/`, and the daemon's table resolver.
- PR 2 (#1213, in review): the Kafka actor in `qdbd/actors/kafka/` that owns librdkafka and fills the scans. A query reads each partition up to the end offset it had when the read began, then ends.
- PR 3: unbounded reading (see the last table).
- `HOP` over a Kafka table is the first consumer, built step by step. Rows that arrive out of time order give an imprecise result.

A Kafka table is a stream (`ITable::IsStream`, #1211): the plan refuses aggregates, sort, `LIMIT`, `DISTINCT`, window functions, set operations, subqueries and joins of two streams over it, and a join with a table builds the table and probes the stream.

Terms:
- *Table file*: `<data dir>/<table>.kafka`.
- *Value*: the value of one Kafka message.
- *Codec*: how a value encodes rows.

```ini
[kafka]
brokers = host:9092,host2:9092
topic = events
codec = raw
schema = <struct (ts i64) (user i64) (amount i64)>
```

| Part | Rule now | Later |
|---|---|---|
| Table file | Read with the engine's ini reader (`qdb/utils/config`). All four keys are required. An unknown section, key or codec fails at planning, and the error lists the accepted ones. | — |
| Name resolution | `qdbd` reads `<table>.kafka` when that regular file exists, else `<table>.parquet`. When both exist the query fails with "ambiguous table: both ... exist". A build without Kafka does not look for `.kafka` files. | — |
| Table resolver | `bin/daemon.cpp` builds one `TTableResolver` (path → `ITable`): a `.kafka` path loads a `TKafkaTable`, any other path opens Parquet through the shared `TTableCache`. Planning uses it, and so do the compute nodes, which get it from `TRuntimeResources` for the paths their graphs scan. Nothing else in qdbd knows about Kafka. | — |
| `schema` | qdb type text, as `PrintTypeText` prints it: a struct of columns with distinct names. A date is `<named DATE [i32]>`. | — |
| Codec `raw` | Each value holds whole rows. A row is its columns packed little-endian in schema order, with no padding and no nulls. A column is an integer of 8 to 64 bits, `f32`, `f64` or `<named DATE [i32]>`, which is an i32 of days since 1970-01-01, as in Parquet DATE32. Other types are refused at load, naming the column. | `arrow` next, then `json`, each as one class next to `TRawCodec`. Protobuf and avro later, as plugins. |
| Bad values | A value whose length is not a whole number of rows fails the query. An empty value (a tombstone) has no rows. Keys and headers are ignored. | — |
| `Path()` | The table file's path. Every node has the data directory, so a node can open the table from the path alone. | — |
| Table metadata | `TKafkaTable` holds only the path, brokers, topic, codec and schema. It holds no execution state. | — |
| Statistics, lookup, dictionaries | None: the statistics are unknown, there is no late materialization, and no column is read as dictionary codes. | — |
| Scan units (`PruneRowGroups`) | One unit per partition. The partition count comes from the topic metadata, read on the compile thread with a 10 s timeout. A topic that does not exist fails the query with the broker's error. | — |
| Scan lanes | Lowering gives every unit of a stream a lane of its own and no morsels, so the parallelism is the partition count. Uneven partitions give uneven lanes. | — |
| Scan (`TKafkaSource`) | `MakeSource` only stores its arguments, so lowering can call it for the schema; no broker is contacted. The source asks the node's actor for an inbox when it first reads a partition, takes values until the batch reaches about 2^18 rows and never mixes partitions in one batch. A value is never split. It reads only the restricted columns, and `NextFiltered` decodes the filter's columns first. | — |
| Execution | `EXPLAIN` works, also with `HOP`. A Kafka scan runs only in `qdbd`: its task must be able to wait. | — |

## The Kafka actor

Terms:
- *Read*: one partition of one topic read for one scan, from the earliest offset to the end offset.
- *End offset*: the partition's latest offset (read-committed) when the read began.
- *Inbox*: the bytes of the values a read has fetched and its scan has not taken yet.

| Part | Rule |
|---|---|
| Ownership | One `TKafkaActor` per node, registered on the first read. It owns the librdkafka consumers and their queues; no other code calls librdkafka on the read path. |
| Consumers | Partitions are assigned by hand: no consumer group, no offset commits. One consumer per broker list serves the reads; a second read of a partition that is being read takes another consumer, because librdkafka cannot start a partition twice on one consumer. |
| Event loop | librdkafka wakes the actor through `rd_kafka_queue_cb_event_enable` with a local message; the actor drains its queues without blocking (up to 16 batches of 256 messages, then it yields). No extra threads and no blocking polls on actor threads. |
| End | The read finds the end offset with `ListOffsets`, then fetches from the earliest offset. It ends at the first message at or past the end offset, or at the partition end. An empty partition ends at once. Each finished read logs `Kafka: <topic> partition <p> read offsets [first, end)`. |
| Inbox | Bounded in bytes: 16 MiB per read. A full inbox pauses the partition; the actor resumes it when the scan has taken it down to half. Offsets already delivered are dropped, so a resume neither loses nor repeats values. |
| Wake-up | A scan that finds its inbox empty returns `WAITING`. The inbox wakes it once per empty → non-empty change (or at its end or error) through a generic hook: `ISource::BindWake` / `Waiting`. The compute actor binds every scan to its notification channel: the wake queues the scan's task and claims the actor's one `TNotify`, and the actor schedules the queued scans when it drains the channel, as it does for remote sinks. |
| Errors | A broker or partition error fails the inbox; the scan throws it, and the query fails with the topic, partition and broker list in the text. |
| Cancel | A cancelled or failed query destroys its graph; the source closes its inbox, and the actor stops the read and drops the assignment. The inbox runs a wake under its mutex and drops it on close, and the channel dies after the graph, so a wake that comes late does no harm. |

## PR 3

| Part | Plan |
|---|---|
| Unbounded reading | A query tails the topic past the end offset until the client disconnects or cancels it. |
| Results | Rows go to the client as they come, not after the scan ends, over the chunked `/api/run` answers (#1212). |
| Cancel on disconnect | A tailing query ends when its client disconnects, on every poller: today select and uring do not report a hang-up, and such a query would never end. |
| `start` key | Where a read begins: earliest, latest, an offset or a time. |
