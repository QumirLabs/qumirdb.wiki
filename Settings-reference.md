# Settings reference

Engine settings are not command-line flags of their own. `qdb` and `test_reg` read them from one ini config and check every value against a single table of known sections and keys (`qdb/scheduler/engine_settings.cpp`). An unknown section or key, a malformed line, a duplicate key, a value of the wrong type or outside its range is an error that names the line or the key and lists what is accepted.

## Sources

Later sources override earlier ones:

1. the built-in defaults;
2. `$XDG_CONFIG_HOME/qdb/qdb.ini`, else `~/.config/qdb/qdb.ini`, if the file exists (`qdb` only);
3. `--config <path>`;
4. `--section:key=value` arguments, in the order given.

```ini
# comment ; also a comment
[scheduler]
mode = threaded
workers = 8

[join]
table = row
```

A comment is a line starting with `#` or `;`, or text after a blank and `#`/`;` at the end of a value. A key may appear once per source. `qdb --verbose` prints the effective settings as ini text, so a log records what ran. `qdb --help` prints the same table.

`test_reg` takes `--config` and `--section:key=value` too, applied on top of what each case variant sets and only for the keys given. It does not read the default file. Its own options are `--canonize`, `--print`, `--timing` and `--trace-fixtures`.

Command-line flags that were engine settings before are gone: `--scheduler` is `--scheduler:mode`, `--scheduler-workers` is `--scheduler:workers`, `--queue-depth` is `--queue:depth`, `--scheduler-counters` is `--queue:debug_counters=true`, `--scan-tasks` is `--scan:max_tasks`, `--shuffle-partitions` is `--shuffle:partitions` (and `max_partitions`), `--shuffle-queue`, `--shuffle-target-rows`, `--shuffle-max-rows` and `--shuffle-target-bytes` are `--shuffle:queue`, `target_rows`, `max_rows` and `target_bytes`, `--join-table` is `--join:table`, `--row-join-probe-hold-bytes` is `--join:row_probe_hold_bytes`, `--no-runtime-filters` is `--join:runtime_filters=false`, `--force-runtime-filters` is `--join:force_runtime_filters=true`, `--cascade-aggregates` is `--aggregate:cascade_global=true`, `--no-partial-aggregates` is `--aggregate:partial=false`, `--late-materialization=off` is `--late_materialization:enabled=false`, `--late-materialization-max-rows` and `--late-materialization-min-savings` are `--late_materialization:max_rows` and `min_savings`, `--nocbo` is `--optimizer:cbo=false`, `--dump-passes` is `--optimizer:dump_passes=true`, `--instrumentation operators,group_predicate` is `--instrumentation:operators=true` and `--instrumentation:row_group_predicate=true`, `--jit-cache-dir` is `--jit:cache_dir`.

Values are plain: `true` or `false` for booleans, decimal integers (no suffixes), plain numbers, and the listed names for enums. Sizes are in rows or bytes as the description says.

## Keys

The tables are generated from the schema (`qdb --help`); `scheduler:workers` defaults to the logical CPU count of the machine.

### [scheduler]

| Key | Type | Default | Meaning |
|---|---|---|---|
| `mode` | `single\|threaded` | `threaded` | Execution mode. |
| `workers` | `int, min 1` | logical CPU count | Worker threads. |
| `ready_queue_capacity` | `int, min 1` | `1024` | Capacity of the queue of ready tasks. |
| `status_period_ms` | `int, min 1` | `1000` | Period in milliseconds of a compute actor's status message to its query actor; a query actor on another node that answers none of 10 in a row is lost, and the compute actor stops its graph. |

### [queue]

| Key | Type | Default | Meaning |
|---|---|---|---|
| `depth` | `int, min 1` | `4` | Rowset slots per connection lane. |
| `debug_counters` | `true\|false` | `false` | Collect scheduler and connection counters; --verbose prints them. |

### [scan]

| Key | Type | Default | Meaning |
|---|---|---|---|
| `strategy` | `auto\|serial_read` | `auto` | How a parquet scan is split into tasks. |
| `max_tasks` | `int, min 0` | `0` | Cap on scan tasks per source; 0 chooses from the scan size, workers and consumers. |
| `target_rows_per_task` | `int, min 1` | `1048576` | Rows a scan task aims to read. |
| `target_bytes_per_task` | `int, min 1` | `67108864` | Bytes a scan task aims to read. |
| `tiny_input_rows` | `int, min 0` | `0` | Scans of at most this many rows are not split; 0 splits every scan. |
| `morsel_rows` | `int, min 0` | `262144` | Least rows of a morsel that the lanes of a split scan take in turn; 0 keeps static ranges. Added by PR #772. |
| `staged_filter` | `true\|false` | `true` | Read the columns of a filter over a Parquet scan in stages, each only for the rows the earlier ones keep. Added by PR #468, not merged yet. |
| `dictionary_strings` | `true\|false` | `false` | Read dictionary-encoded Parquet string columns as dictionary codes and decode them in a stage right after the scan; plan export always reads them dense. See [Dictionary strings](Dictionary-strings). Added by PR #862. |

### [join]

| Key | Type | Default | Meaning |
|---|---|---|---|
| `table` | `row\|symmetric` | `row` | Hash table of equi-joins with a fixed build side: `row` serves inner, outer, SEMI and ANTI joins. |
| `row_probe_hold_bytes` | `int, min 0` | `16777216` | Probe bytes a row join task holds while its build runs; 0 disables the hold. |
| `shared_max_aggregate_groups` | `int, min 0` | `65536` | Largest estimated group count of a partial aggregate above a shared build table whose groups the join key splits; more groups keep the partitioned join. |
| `runtime_filters` | `true\|false` | `true` | Push join runtime filters to the probe side scans. |
| `force_runtime_filters` | `true\|false` | `false` | Emit a runtime filter wherever a build side exists, ignoring selectivity estimates. |

### [shuffle]

| Key | Type | Default | Meaning |
|---|---|---|---|
| `partitions` | `int, min 0` | `0` | Partition count of a hash shuffle; 0 chooses from the input lanes and workers. |
| `max_partitions` | `int, min 0` | `0` | Upper bound of the partition count; 0 means no bound beyond partitions. |
| `queue` | `int, min 1` | `1` | Rowset queue capacity per shuffle lane. |
| `target_rows` | `int, min 1` | `16384` | Target rows per materialized shuffle batch. |
| `max_rows` | `int, min 1` | `65536` | Maximum rows per materialized shuffle batch. |
| `target_bytes` | `int, min 1` | `1048576` | Byte target for one shuffle output rowset. |

### [aggregate]

| Key | Type | Default | Meaning |
|---|---|---|---|
| `cascade_global` | `auto\|true\|false` | `auto` | Parallelize global aggregates as partial, gather, combine: `auto` cascades when the estimated input reaches `partial_min_input_rows` and gathers below it or without an estimate; `true` and `false` force one shape. |
| `partial` | `true\|false` | `true` | Insert a partition-local partial aggregate before a repartition unless statistics predict too little reduction. |
| `partial_min_input_rows` | `int, min 0` | `1048576` | Estimated input rows from which a partial aggregate is considered. |
| `partial_min_reduction_factor` | `int, min 1` | `8` | Row reduction a partial aggregate must reach, estimated by the planner, and observed by each lane at run time. |
| `partial_sample_rows` | `int, min 1` | `1048576` | Rows each lane of a partial aggregate hashes before it judges its observed reduction and may switch to pass-through. |
| `partial_max_groups` | `int, min 1` | `1048576` | Groups at which a partial aggregate emits its table and restarts it empty. |
| `table` | `auto\|swiss\|row` | `auto` | Hash table of a grouped aggregate task: `auto` starts swiss and moves to the row layout when the table grows past the bound, `swiss` never uses rows, `row` starts in rows. See [Adaptive aggregate hash table](Adaptive-aggregate-hash-table#settings-and-diagnostics). |

### [window]

| Key | Type | Default | Meaning |
|---|---|---|---|
| `range_partition` | `auto\|true\|false` | `auto` | Partition a window by key ranges of its sort key instead of hashing its `PARTITION BY` keys ([Window-parallelism](Window-parallelism)): `auto` does for a window over several lanes with at least `range_min_rows` estimated input rows and either no `PARTITION BY` or fewer than 16 estimated partitions per window task; `true` and `false` force one scheme. Only windows whose functions all have a carry take key ranges. Added by PR #747. |
| `range_min_rows` | `int, min 0` | `1048576` | Estimated input rows from which `auto` partitions a window by key ranges. Added by PR #747. |

### [instrumentation]

| Key | Type | Default | Meaning |
|---|---|---|---|
| `operators` | `true\|false` | `false` | Report per-operator statistics to stderr. |
| `row_group_predicate` | `true\|false` | `false` | Report row group predicate decisions to stderr. |
| `actor_handlers` | `true\|false` | `false` | qdbd only: every 5 s, report to stderr how long the handlers of each kind of actor have run, by message: count, longest run, and counts up to 0.1, 1, 10, 50, 100 and 1000 ms and above. The teardown on `TPoison` counts as the `TPoison` handler (message id 1). Added by PR #803. |

### [late_materialization]

| Key | Type | Default | Meaning |
|---|---|---|---|
| `enabled` | `true\|false` | `true` | Fetch wide columns after the rows are chosen when the cost model says it pays. |
| `max_rows` | `int, min 1` | `100` | Maximum statically known output rows. |
| `min_savings` | `number, min 1` | `2` | Factor by which the fetched bytes must shrink. |

### [optimizer]

| Key | Type | Default | Meaning |
|---|---|---|---|
| `cbo` | `true\|false` | `true` | Reorder joins by cost. |
| `dump_passes` | `true\|false` | `false` | Dump the plan to stderr after each optimizer pass. |
| `decorrelation` | `legacy\|new` | `legacy` | How SQL subqueries are decorrelated: `legacy` rewrites them while building the plan; `new` attaches them with dependent joins (such plans are explain-only for now; see [Decorrelation-pipeline](Decorrelation-pipeline)). |

### [jit]

| Key | Type | Default | Meaning |
|---|---|---|---|
| `cache_dir` | `string` | (empty) | Persistent cache of compiled kernel dependencies; empty disables it. |
| `perf` | `bool` | `false` | Write perf jitdump records of the linked kernels (Linux only) to `$JITDUMPDIR/.debug/jit`, else `~/.debug/jit`, for `perf inject --jit`. qdbd reads it at start for its compute actors. Until QumirLabs/qumir#323 is pinned, every JIT opens its own jitdump and qdbd can crash with it on (#779). Added by PR #781. |

### [kernel]

| Key | Type | Default | Meaning |
|---|---|---|---|
| `backend` | `llvm\|vm\|tpde` | `llvm` | Where generated kernels run: `llvm` (native code from the JIT), `vm` (the Qumir interpreter, one instance per worker) or `tpde` (native code from the TPDE backend of Qumir, no JIT cache; only in `QDB_ENABLE_TPDE` builds, see [TPDE backend](Kernel-compilation-details#tpde-backend)). Plan export ignores it; qdbd compiles its kernel image with it and fails the query on `vm` (PR #714). Experimental: `vm` may crash the process on queries hitting known Qumir VM gaps (QumirLabs/qumir#180-#182, fixes in qumir#184, #185, #188). See [Kernel runner VM plan](Kernel-runner-VM-plan). |

### [memory]

| Key | Type | Default | Meaning |
|---|---|---|---|
| `allocator` | `system\|extent\|arrow` | `system` | Memory of the kernel heap and of parquet reads (including the I/O and decompression buffers), for the whole process; `qdb` and `qdbd` both apply it. `system`: malloc and Arrow's system pool. `extent`: blocks of 64 KiB and more from a process-wide extent arena, smaller ones as `system`; Linux only, `system` elsewhere. `arrow`: Arrow's default pool (mimalloc/jemalloc) for both. Replaced `[io] arrow_memory_pool`. |

### [net]

Read by qdbd only.

| Key | Type | Default | Meaning |
|---|---|---|---|
| `poller` | `auto\|epoll\|uring\|kqueue\|poll\|select` | `auto` | Network poller of qdbd; `auto` is the platform default. qdbd rejects a backend this platform lacks. Only `epoll`, `kqueue` and `poll` on Linux report that an HTTP client hung up, which cancels its query; with `uring`, `select` and `poll` outside Linux such a query runs to its end. A client that half-closes its socket after the request counts as hung up: it gets 400 `query cancelled` with `epoll`, `kqueue` and `poll` on Linux, and the answer (200) with the others (PR #782). |

### [actors]

Read by qdbd only.

| Key | Type | Default | Meaning |
|---|---|---|---|
| `threads` | `int, 1..64` | `3` | Loops of the thread pool (`TPoolActorSystem`) that runs the actors of qdbd, their sockets and the HTTP server. A data chunk is written on the loop of its node's socket and parsed on the loop of its inbound connection. The default is the thread budget of the former `net:io_threads=2`: one actor thread and two I/O threads. PR #837 made the pool the only engine of qdbd and removed `net:io_threads`. |

### [http]

Read by qdbd only.

| Key | Type | Default | Meaning |
|---|---|---|---|
| `write_timeout_ms` | `int, 0–86400000` | `60000` | How long a chunk of an answer (at most 64 KiB of a part) may wait for its client to read it. Then the query is cancelled as on a hang-up, and the connection is closed without the last chunk ([Chunked results](Chunked-results)). The clock runs only while a write waits, not while the query computes. `0` means no limit; at most one day, since a longer deadline would overflow the clock. Added by PR #1218. |
