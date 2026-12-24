A Kafka topic read as a table by `qdbd`. The work is in development. It is built only with `QDB_ENABLE_KAFKA`, because the `qdb` CLI has no event loop.

Steps:
- PR 1 (#1210, in review): the table file, `TKafkaTable`, `TRawCodec` and `TKafkaSource` in `qdbd/sources/kafka/`, and the daemon's table resolver.
- PR 2: the Kafka actor that owns librdkafka and fills the scan.
- `HOP` over a Kafka table is the first consumer, built step by step. Rows that arrive out of time order give an imprecise result.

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
| Scan units (`PruneRowGroups`) | The topic is one unit, so the scan has one lane. | One unit per partition, counted from the broker metadata by the actor. |
| Scan (`TKafkaSource`) | Each source owns its input, a `TKafkaMessages` queue, so two scans or two queries never share one. The source takes queued values until the batch reaches about 2^18 rows; a value is never split, so a batch can exceed that by one value. It reads only the restricted columns. `NextFiltered` decodes the filter's columns first, so a batch the filter drops whole decodes nothing else. The scan ends when the queue is empty. | The actor fills each scan's input, and the scan waits for more values instead of ending. |
| Execution | `EXPLAIN` works, also with `HOP`. `TKafkaTable::MakeSource` fails with `cannot scan Kafka table '<path>': nothing reads topic '<topic>' yet`. Lowering already calls it for the narrowed schema of the scan, so the query fails there with HTTP 400 and the node keeps running. | PR 2: `MakeSource` builds a source whose input the actor fills. It must stay cheap, because lowering calls it only for the schema. |
