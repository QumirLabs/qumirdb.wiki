A Kafka topic read as a table by `qdbd`. The work is in development. It is built only with `QDB_ENABLE_KAFKA`, because the `qdb` CLI has no event loop.

Steps:
- PR 1 (#1210, in review): the table file, `TKafkaTable` and `TKafkaSource` in `qdbd/sources/kafka/`.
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
| Name resolution | `qdbd` opens `<table>.kafka` before `<table>.parquet`. A build without Kafka does not look for `.kafka` files. | — |
| `schema` | qdb type text, as `PrintTypeText` prints it: a struct of columns. A date is `<named DATE [i32]>`. | — |
| Codec `raw` | Each value holds whole rows. A row is its columns packed little-endian in schema order, with no padding and no nulls. A column is an integer of 8 to 64 bits, `f32`, `f64` or `<named DATE [i32]>`. Other types are refused at load, naming the column. | Other codecs, such as json, arrow or protobuf, each as one class next to `TRawCodec`. |
| Bad values | A value whose length is not a whole number of rows fails the query. An empty value (a tombstone) has no rows. Keys and headers are ignored. | — |
| `Path()` | The table file's path. Every node has the data directory, so a node can open the table from the path alone. | — |
| Statistics, lookup, dictionaries | None: the statistics are unknown, there is no late materialization, and no column is read as dictionary codes. | — |
| Scan units (`PruneRowGroups`) | The topic is one unit, so the scan has one lane. | One unit per partition, counted from the broker metadata by the actor. |
| Scan (`TKafkaSource`) | Pops values from `TKafkaMessages` and decodes up to 2^18 rows into one batch. It reads only the restricted columns. `NextFiltered` decodes the filter's columns first, so a batch the filter drops whole decodes nothing else. The scan ends when the queue is empty. | The actor fills the queue, and the scan waits for more values instead of ending. |
| Execution | `EXPLAIN` works, also with `HOP`. The leader refuses a plan that scans a Kafka table: `scans of Kafka table '<path>' are not supported yet`. A compute node would otherwise open the path as Parquet. | PR 2. |
