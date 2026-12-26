A Kafka topic read as a table by `qdbd`. The work is in development. It is built only with `QDB_ENABLE_KAFKA`, because the `qdb` CLI has no event loop.

Steps:
- PR 1 (#1210, merged): the table file, `TKafkaTable`, `TRawCodec` and `TKafkaSource` in `qdbd/sources/kafka/`, and the daemon's table resolver.
- PR 2 (#1213, merged): the Kafka actor in `qdbd/actors/kafka/` that owns librdkafka and fills the scans.
- PR 3 (#1220, in review): reads without an end, and the `start` and `end` keys. Later work is in the last table.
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
start = earliest
end = none
```

| Part | Rule now | Later |
|---|---|---|
| Table file | Read with the engine's ini reader (`qdb/utils/config`). `brokers`, `topic`, `codec` and `schema` are required; `start` and `end` have defaults. An unknown section, key or codec fails at planning, and the error lists the accepted ones. | — |
| Name resolution | `qdbd` reads `<table>.kafka` when that regular file exists, else `<table>.parquet`. When both exist the query fails with "ambiguous table: both ... exist". A build without Kafka does not look for `.kafka` files. | — |
| Table resolver | `bin/daemon.cpp` builds one `TTableResolver` (path → `ITable`): a `.kafka` path loads a `TKafkaTable`, any other path opens Parquet through the shared `TTableCache`. Planning uses it, and so do the compute nodes, which get it from `TRuntimeResources` for the paths their graphs scan. Nothing else in qdbd knows about Kafka. | — |
| `schema` | qdb type text, as `PrintTypeText` prints it: a struct of columns with distinct names. A date is `<named DATE [i32]>`. | — |
| Codec `raw` | Each value holds whole rows. A row is its columns packed little-endian in schema order, with no padding and no nulls. A column is an integer of 8 to 64 bits, `f32`, `f64` or `<named DATE [i32]>`, which is an i32 of days since 1970-01-01, as in Parquet DATE32. Other types are refused at load, naming the column. | `arrow` next, then `json`, each as one class next to `TRawCodec`. Protobuf and avro later, as plugins. |
| `start`, `end` | Where a read of a partition begins and whether it ends. `start = earliest` (the default) begins at the earliest offset; `start = latest` begins at the end offset when the read starts, so the query sees only new messages. `end = none` (the default) reads until the query ends; `end = latest` stops at the end offset when the read starts, as every read did before PR 3. They are two keys, not one mode, because the choices are independent: tailing only new rows needs `start`, and a finite read needs `end`. `start = latest` with `end = latest` is refused at load, since such a read would always be empty. | `start` at an offset or a time. |
| Bad values | A value whose length is not a whole number of rows fails the query. An empty value (a tombstone) has no rows. Keys and headers are ignored. | — |
| `Path()` | The table file's path. Every node has the data directory, so a node can open the table from the path alone. | — |
| Table metadata | `TKafkaTable` holds only the path, brokers, topic, codec, schema and where its reads start and end. It holds no execution state. | — |
| Statistics, lookup, dictionaries | None: the statistics are unknown, there is no late materialization, and no column is read as dictionary codes. | — |
| Scan units (`PruneRowGroups`) | One unit per partition. The partition count comes from the topic metadata, fetched before lowering through the generic `ITable::Prepare` hook (#1214): the reader's metadata thread (one per node, with a request queue) calls `rd_kafka_metadata`, which any live broker answers, and sends the answer to the Kafka actor; the requests for one brokers and topic that wait meanwhile share one call, so cancelled queries do not pile up during an outage; the actor's answer queues the lowering on the compile thread again, so no compile job waits and other queries compile meanwhile. With no answer in 10 s the query fails with an error that names the topic and the brokers. The node stops the thread after its actor pool, and the requests not yet answered are dropped. A topic that does not exist fails the query with the broker's error. | — |
| Scan lanes | Lowering gives every unit of a stream a lane of its own and no morsels, so the parallelism is the partition count. Uneven partitions give uneven lanes. | — |
| Scan (`TKafkaSource`) | `MakeSource` only stores its arguments, so lowering can call it for the schema; no broker is contacted. The source asks the node's actor for an inbox when it first reads a partition, takes values until the batch reaches about 2^18 rows and never mixes partitions in one batch. A value is never split. It reads only the restricted columns, and `NextFiltered` decodes the filter's columns first. | — |
| Execution | `EXPLAIN` works, also with `HOP`. A Kafka scan runs only in `qdbd`: its task must be able to wait. | — |

## The Kafka actor

Terms:
- *Read*: one partition of one topic read for one scan.
- *End offset*: the partition's latest offset (read-committed) when the read began.
- *Inbox*: the bytes of the values a read has fetched and its scan has not taken yet.

| Part | Rule |
|---|---|
| Ownership | One `TKafkaActor` per node, registered on the first read. It owns the librdkafka consumers and their queues; no other code calls librdkafka on the read path. |
| Consumers | Partitions are assigned by hand: no consumer group, no offset commits. One consumer per broker list serves the reads; a second read of a partition that is being read takes another consumer, because librdkafka cannot start a partition twice on one consumer. Consumers live until the node stops, so their count per broker list is the peak number of concurrent reads of one partition. |
| Event loop | librdkafka wakes the actor through `rd_kafka_queue_cb_event_enable` with a local message; the actor drains its queues with the event API without blocking (up to 16 batches of 256 events, then it yields), so partition errors reach it as events. No blocking polls on actor threads; the only extra thread is the reader's metadata thread (see Scan units). Pause, resume and `consume_stop` still wait for librdkafka's main thread (2.13 has no asynchronous form of them); this is left as it is on purpose (#1214). |
| End | A read without an end (`end = none`) asks for no offset: it starts fetching at once, at the earliest offset or at the partition end (`RD_KAFKA_OFFSET_END`), and takes new messages until its scan closes the inbox: on a cancel, a client hang-up, the answer's write timeout (PR #1218) or the query's failure. A bounded read (`end = latest`) finds the end offset with `ListOffsets`, then fetches from the earliest offset. It ends at the first message at or past the end offset, or at the partition end, so an empty partition ends at once. A finished read logs `Kafka: <topic> partition <p> read offsets [first, end)` through the node's logger, a closed one `... read offsets [first, next) until its scan closed`, or `... read no message until its scan closed`. |
| Inbox | Bounded in bytes: 16 MiB per read. No lock, as in `TRemoteSourceState`: a `TMPSCQueue` of message batches (a read's messages of one drain batch, each an offset and a value, #1254), an atomic byte count, and end and error flags set once. A full inbox pauses the partition; the actor resumes it when the scan has taken it down to half, and a store-then-load pair on the count and a full flag decides who sends the resume. A batch costs at least 1/1024 of the limit, so below the limit the queue has room. Offsets already delivered are dropped, so a resume neither loses nor repeats values. |
| Wake-up | A scan that finds its inbox empty returns `WAITING`, through a generic hook: `ISource::BindWake` / `Waiting`. The scan sets the inbox's waiting flag and looks again; the actor changes the inbox and takes the flag. Seq_cst fences on both sides make one see the other, and only the side that takes the flag acts, so no wake is lost. The channel keeps a flag per scan while the scan is queued, so a scan is queued at most once, even when a one-off scheduler wake (a runtime-filter dependency) runs it meanwhile. The compute actor binds every scan to its notification channel: the wake queues the scan's task and claims the actor's one `TNotify`, and the actor schedules the queued scans when it drains the channel, as it does for remote sinks. |
| Errors | A broker or partition error fails the inbox; the scan throws it, and the query fails with the topic, partition and broker list in the text. An end offset librdkafka could not get (a `ListOffsets` request lost to a disconnect still succeeds, with offset -1001) fails the read with "the end offset is unknown"; only an end offset of 0 is an empty partition. A topic deleted during a read fails it within about a second (`topic.metadata.propagation.max.ms` = 1000, librdkafka's default is 30 s). A task that throws on a compute node stops its scheduler, and the compute actor's status check fails the query. An error of the consumer itself, with no partition, such as all brokers down, fails no read: librdkafka reconnects, and the reads wait. So a read without an end waits through an outage of any length, until the client cancels the query; a long silence is not an error, and the answer's write timeout counts only a write that waits. A bounded read behaves as before PR 3: it waits too, and fails only when the outage loses its `ListOffsets` request. |
| Cancel | Once a query's scheduler stops, the compute actor binds every scan an empty wake: the source closes its inbox while the node's actors run, and the actor stops the read and drops the assignment. A scan's wake holds the notification channel, so a wake that comes after the graph is gone queues into a channel nobody drains; while the graph lives, the scheduler drops wakes of finished tasks. |

## Results

Rows go to the client as they come, over the chunked `/api/run` answers (#1212). The scan passes on what its inbox has without waiting for a full batch, and the result sink sends every row set it gets (`FullChunks` is off for results), so a filter over a stream adds little to the delay from the producer to the client.

A join with a table streams too. A hash shuffle whose input is a stream (`THashShuffleNode::StreamInput`, set from the plan's stream side) passes on its open batches whenever its input has no data. Shuffles of tables still wait for 16 Ki rows, 1 MiB or the end of their input (#1221, PR #1222).

The mock brokers of the tests answer a fetch that waits for data only when `fetch.wait.max.ms` (500 ms) runs out, so there a row takes up to half a second; real brokers answer as soon as a message comes.

## Later

| Part | Plan |
|---|---|
| Cancel on disconnect | A query without an end ends when its client disconnects, on every poller. The hang-up wait (`CancelOnHangUp`) works on kqueue and epoll; on select and uring only a failed write notices the hang-up, so a query that sends nothing keeps running. |
| `start` | An offset or a time. |
