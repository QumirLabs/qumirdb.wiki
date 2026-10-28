# Join implementation

Implementation reference checked against [`f5e786f`](https://github.com/resetius/qumirdb/commit/f5e786f35ed95cdaa452eeaf31da5bca18071771). Fundamental explanations remain in [docs/arch](https://github.com/resetius/qumirdb/tree/master/docs/arch).

## Generated entrypoints

[compiler.cpp](https://github.com/resetius/qumirdb/blob/f5e786f35ed95cdaa452eeaf31da5bca18071771/qdb/kernel/compiler.cpp) composes a join program with
`jt_dispatch` and `jt_materialize`. Init, process, stream probe, semi/anti and
outer finalization, and destruction are operations dispatched through it;
they are not a public table of independently bound function pointers.
`CompileJoinHash` exports `jt_hash_left` and `jt_hash_right` for repartitioning.

[gen.cpp](https://github.com/resetius/qumirdb/blob/f5e786f35ed95cdaa452eeaf31da5bca18071771/qdb/kernel/gen.cpp) and
[join_gen.cpp](https://github.com/resetius/qumirdb/blob/f5e786f35ed95cdaa452eeaf31da5bca18071771/qdb/kernel/join_gen.cpp) provide key/residual/materialization
code; generic kernels are under [qdb/kernel/join](https://github.com/resetius/qumirdb/blob/f5e786f35ed95cdaa452eeaf31da5bca18071771/qdb/kernel/join).
`TInnerJoinProcessor` and `TCrossJoinProcessor` live in
[join_exec.cpp](https://github.com/resetius/qumirdb/blob/f5e786f35ed95cdaa452eeaf31da5bca18071771/qdb/exec/join_exec.cpp).

## Row references and pair buffers

Retained rows use packed `(batch_index << 32) | row_index` identifiers.
`kNullRowId = -1` represents the absent side. A transient stream batch uses a
batch-index sentinel only while its residual and output are being processed.

`PairBuffer.Data[2*i]` and `[2*i+1]` hold the left/right row identifiers. Kernel
code owns capacity growth; the processor drains pending pairs before reusing
it. Row-store bases are refreshed on calls because growing their backing
vectors can invalidate a previous base pointer.

The shared hash-table ABI uses dense buffers for bucket row count, capacity,
and row-id storage. This is distinct from aggregation's typed reducer states.
String keys own their persistent bytes through the common arena lifecycle.

## Scheduling and support

`EJoinStreamMode` records symmetric, left-against-right, or right-against-left
streaming. Estimates can select build-first inner execution at the current
10:1 asymmetry threshold. Outer joins retain both sides and finalize unmatched
rows; residual rejection does not mark a row matched.

Runtime kernels accept Inner, Left, Right, Full, LeftSemi, and LeftAnti.
RightSemi/RightAnti enum values are not directly accepted by `CompileJoin`.
String and nullable keys and outer residuals are supported; the old exclusions
are obsolete. Join lifecycle and dispatch signatures from earlier revisions
are retained only as historical notes in
[the migration archive](Architecture-implementation-archive).

## Row join table

In master since [`53a6834`](https://github.com/resetius/qumirdb/commit/53a6834f) (#296); the references below
are checked against [`779432a`](https://github.com/resetius/qumirdb/commit/779432a23f6d5ee2518c5f0ee85677851a628fb5), the merged head.
It is the first step of the local join plan: a faster inner join table inside the
current hash-shuffle graph, with no change to the task graph.

### When it is used

`UsesRowJoinTable` in
[plan_lowerer.cpp](https://github.com/resetius/qumirdb/blob/779432a23f6d5ee2518c5f0ee85677851a628fb5/qdb/scheduler/plan_lowerer.cpp)
selects it for an inner equi-join with no residual whose build side lowering
fixed (the 10:1 asymmetry rule or a runtime filter). Outer, semi, anti and mark
joins, residual predicates and joins with an adaptive build side stay on the
symmetric table. `[join] table = legacy` (`TJoinSettings::Table`) selects the
symmetric table for every join. The browser runtime drives only the symmetric
protocol, so `plan_export` forces `Legacy`.

### Layout

The arena, the table of entries and the lookup passes are the shared row table,
[qdb/kernel/row_table.oz](https://github.com/QumirLabs/qumirdb/blob/master/qdb/kernel/row_table.oz)
(`RowArena`, `RowTable`, `RowScratch`, `ra_*`, `rt_*`), which the aggregate's row
layout also uses; see [Adaptive aggregate hash table](Adaptive-aggregate-hash-table).
The join's build and the key pass of the probe are oz code in
[join_rows.oz](https://github.com/resetius/qumirdb/blob/779432a23f6d5ee2518c5f0ee85677851a628fb5/qdb/kernel/join/join_rows.oz),
generic over the join's key struct (`jr_build_rows [Key]`, `jr_probe_candidates [Key]`).
[join_gen.cpp](https://github.com/resetius/qumirdb/blob/779432a23f6d5ee2518c5f0ee85677851a628fb5/qdb/kernel/join_gen.cpp)
generates only what depends on the schema: the row layout, reading and hashing
the key from the batch columns, the payload stores, the output gathers and the
dispatch.

- **Arena** (`RowArena`): build rows in fixed-size blocks; a row is
  `[hash, later next pointer][LookupKey struct][one validity byte per nullable payload column][payload values]`.
  Fixed-width values are copied. A string payload is a `StringView` into the
  input batch, which the processor retains for that reason, so string bytes are
  copied once, into the output.
- **Table** (`RowTable`): one `u64` entry per slot, a 16-bit salt (hash bits
  16..31) above a 48-bit row pointer; 0 is empty. Capacity is the next power of
  two at least twice the row count, fixed after the build, so there is no
  rehash. Index and salt come from the top bits of the hash after `rt_mix`
  (one Fibonacci multiply), because the hash shuffle partitions a join by the
  low bits and a short-string hash is weak in its top bits; see
  [QumirDB hash join speedup](Local-join-speedup#fibonacci-hashing-what-the-mix-is-and-when-to-use-it).
- **Duplicates**: rows with equal keys chain through their first word. The
  build links the arena from its last row to its first, so a chain lists its
  rows in build order, like the symmetric table's buckets.

A probe touches one entry and, when the salt matches, one row: about two cache
lines for a hit and one for a miss. The table costs 16–32 bytes per build row
plus the row itself.

### Build and probe

`jr_dispatch` runs the operations of `ERowJoinKernelOp`
([compiler.h](https://github.com/resetius/qumirdb/blob/779432a23f6d5ee2518c5f0ee85677851a628fb5/qdb/kernel/compiler.h)):
`Init`, `Append` (`jr_append_batch`: copy the selected build rows into the
arena), `Build` (`jr_build_rows`: size the table and link every row),
`Probe` (`jr_probe_batch`) and `Destroy`.

`jr_probe_batch` runs three passes over a probe batch:

1. generated: the key and hash of every selected row with a valid key. The hash
   comes from `TRowSet::Hash` when the shuffle computed it. The key is saved in
   `RowScratch.Keys`, so this is the only pass that reads the batch.
2. `jr_seek_all`: the salted entry of every row, by linear probing until an
   empty entry or a salt match.
3. `jr_probe_candidates`: the key comparison of the candidates. A match emits
   the whole chain; a salt collision probes on.

Pairs are `(probe row id, build row pointer)`. `jr_materialize` gathers the
probe side's columns from the live probe batch with the same `jt_materialize_*`
workers as the symmetric join, and the build side's columns from the rows.

### Processor

`TRowJoinProcessor`
([row_join_exec.cpp](https://github.com/resetius/qumirdb/blob/779432a23f6d5ee2518c5f0ee85677851a628fb5/qdb/exec/row_join_exec.cpp))
pulls the build side to EOF, builds the table, then streams the probe side;
`RequiredInputSide` reports the build side until the table exists. Output
batches hold up to 16384 rows. `ObserveBuildTable` reports the distinct build
keys (as `groups`), the capacity and the bytes of the table to
[operator instrumentation](Operator-instrumentation); the table never grows,
so rehash counters stay zero. The browser export still uses the symmetric
table ([#297](https://github.com/QumirLabs/qumirdb/issues/297)).

### Before and after

```mermaid
flowchart LR
  subgraph OLD["symmetric table: 6–7 dependent reads per probe row"]
    direction LR
    o1["Ctrl[group]"] --> o2["Keys[slot]"] --> o3["SlotId[slot]"] --> o4["bucket length"] --> o5["bucket pointer"] --> o6["heap bucket: (batch, row)"] --> o7["retained batch → column → value"]
  end
  subgraph NEW["row table: 1–2 reads per probe row"]
    direction LR
    n1["entry: salt | pointer"] --> n2["row: key and payload"]
  end
```

The symmetric table needs about 107 bytes per build row (TPC-H Q5: 4.2M
slots for 2.28M keys, 245 MB) before the retained batches. In a probe
microbenchmark on an M5 it costs 62–73 ns per probe against 18–20 ns for
DuckDB.

### Measured effect

See [QumirDB hash join speedup](Local-join-speedup#ab-results-tpc-h-and-tpc-ds-against-master) for the A/B
against master and for the two regressions (TPC-H Q18, TPC-DS q74) found and
fixed on the way.
