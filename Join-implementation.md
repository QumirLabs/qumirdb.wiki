# Join implementation

Implementation reference checked against [`f5e786f`](https://github.com/resetius/qumirdb/commit/f5e786f35ed95cdaa452eeaf31da5bca18071771); the join table and build-side rules against [`5c5a48e8`](https://github.com/QumirLabs/qumirdb/commit/5c5a48e8e53e07871ef17c9bff2d92a6048cfefe), the residual rules against [`aa64a0fa`](https://github.com/QumirLabs/qumirdb/commit/aa64a0fa) (#930). Fundamental explanations remain in [docs/arch](https://github.com/resetius/qumirdb/tree/master/docs/arch).

## Generated entrypoints

[compiler.cpp](https://github.com/resetius/qumirdb/blob/f5e786f35ed95cdaa452eeaf31da5bca18071771/qdb/kernel/compiler.cpp) composes a join program with
`jt_dispatch` and `jt_materialize`. Init, process, stream probe, semi/anti and
outer finalization, and destruction are operations dispatched through it;
they are not a public table of independently bound function pointers.
`CompileJoinHash` exports `jt_hash_left` and `jt_hash_right` for repartitioning.

[gen.cpp](https://github.com/resetius/qumirdb/blob/f5e786f35ed95cdaa452eeaf31da5bca18071771/qdb/kernel/gen.cpp) and
[join_gen.cpp](https://github.com/resetius/qumirdb/blob/f5e786f35ed95cdaa452eeaf31da5bca18071771/qdb/kernel/join_gen.cpp) provide key/residual/materialization
code; generic kernels are under [qdb/kernel/join](https://github.com/resetius/qumirdb/blob/f5e786f35ed95cdaa452eeaf31da5bca18071771/qdb/kernel/join).
Every join is a stage on the kernel ABI of
[#298](https://github.com/QumirLabs/qumirdb/issues/298): the state and the loop that
used to be C++ processors (`TInnerJoinProcessor`, `TCrossJoinProcessor`,
`TRowJoinProcessor`) are kernels, and one C++ task, `TKernelTask`, drives them all.

| Join | Kernel | Moved in |
|---|---|---|
| equi-join on the row table (default) | [state/row_join.oz](https://github.com/QumirLabs/qumirdb/blob/master/qdb/kernel/state/row_join.oz) | [#1010](https://github.com/QumirLabs/qumirdb/pull/1010) |
| equi-join on the symmetric table, browser included | [state/join.oz](https://github.com/QumirLabs/qumirdb/blob/master/qdb/kernel/state/join.oz) | [#993](https://github.com/QumirLabs/qumirdb/pull/993) |
| nested loop, no equi-keys | [state/cross_join.oz](https://github.com/QumirLabs/qumirdb/blob/master/qdb/kernel/state/cross_join.oz) | [#1008](https://github.com/QumirLabs/qumirdb/pull/1008) |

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

Runtime kernels accept Inner, Left, Right, Full, LeftSemi, and LeftAnti.
RightSemi/RightAnti enum values are not directly accepted by `CompileJoin`;
`LeftMark` exists in the plan enum, but plans do not produce it and lowering
rejects it ("left_mark join is not supported by execution yet"). String and
nullable keys and outer residuals are supported; the old exclusions are
obsolete. Join lifecycle and dispatch signatures from earlier revisions are
retained only as historical notes in
[the migration archive](Architecture-implementation-archive).

### Which join takes which table and stream mode

How `ChooseJoinBuildSide` and `RowJoinTableServes`
([planner_helpers.cpp](https://github.com/QumirLabs/qumirdb/blob/5c5a48e8e53e07871ef17c9bff2d92a6048cfefe/qdb/exec/planner_helpers.cpp),
called from `LowerJoin` in
[plan_lowerer.cpp](https://github.com/QumirLabs/qumirdb/blob/5c5a48e8e53e07871ef17c9bff2d92a6048cfefe/qdb/scheduler/plan_lowerer.cpp),
master `5c5a48e8`) expand each join. Terms:

- *Equi-join*: `join.Keys()` is not empty. *Residual*: `join.Filter()`, a condition
  checked per pair after the key match. *Match*: a pair with equal keys whose residual,
  if any, is TRUE.
- *Build side* (`EJoinBuildSide`): `Left` or `Right` stores that input in the hash
  table first and streams the other input against it (`EJoinStreamMode::StreamRightAgainstLeft`
  / `StreamLeftAgainstRight`). `Auto` is the *symmetric mode*: both inputs are inserted
  and probed as their batches arrive; when one input ends, the other is streamed
  against it (`Symmetric` until then).
- *Row table* (`[join] table = row`, the default): the arena of build rows behind a
  salted pointer table ([join_rows.oz](https://github.com/QumirLabs/qumirdb/blob/5c5a48e8e53e07871ef17c9bff2d92a6048cfefe/qdb/kernel/join/join_rows.oz)),
  driven by `state/row_join.oz`; it has no adaptive mode, so it needs a fixed build side; it checks
  a residual on either build side. *Symmetric table* (`[join] table = symmetric`): the Robin Hood table with per-key
  row-id buckets, driven by `state/join.oz`; it serves every mode.
- `L`, `R`: the optimizer's row estimates (`Stats_->RowCount`) of the left and right
  input. *Smaller*: fewer estimated rows. `JoinAsymmetryRatio = 10`
  ([join_exec.h](https://github.com/QumirLabs/qumirdb/blob/5c5a48e8e53e07871ef17c9bff2d92a6048cfefe/qdb/exec/join_exec.h)):
  "10x smaller" below means `rows(build) * 10 <= rows(other)`.
- *Runtime filter*: with `[join] runtime_filters = true` (the default) the optimizer may
  attach a Bloom filter published by one input of the join
  ([runtime_filters.cpp](https://github.com/QumirLabs/qumirdb/blob/5c5a48e8e53e07871ef17c9bff2d92a6048cfefe/qdb/plan/passes/runtime_filters.cpp));
  that input becomes the build side, before any estimate rule. The selection rule
  is below the table.

| SQL | Symmetric table, symmetric mode | Symmetric table, fixed build side | Row table (fixed build side) | Rule |
|---|---|---|---|---|
| `a JOIN b ON a.k = b.k`, also with a residual `AND a.x < b.y` (inner equi-join) | an input without an estimate (or estimated empty); with `symmetric`, also when neither input is 10x smaller | `symmetric` and one input 10x smaller: build it; `symmetric` and a runtime filter: build its side | both inputs estimated: build the smaller (tie: right); a runtime filter: build its side | margin 1 with the row table, `JoinAsymmetryRatio` with `symmetric`; a residual does not change the rule |
| `a LEFT JOIN b ON a.k = b.k` | no estimates and no residual | `L <= R`: build left (preserved), mark the rows the right stream matches, emit the unmarked ones at its end; a runtime filter, or a residual with `symmetric` or without estimates: build left | `R < L`: build right (null-supplying), pad each left row without a match at once | outer joins build the smaller input at any ratio; the preserved side wins a tie; on the symmetric table a residual needs the preserved build side, since its general outer path decides by key alone |
| `a RIGHT JOIN b ON a.k = b.k` | no estimates and no residual | `R <= L`, a runtime filter, or a residual with `symmetric` or without estimates: build right (preserved) | `L < R`: build left (null-supplying) | mirror of LEFT |
| `a FULL JOIN b ON a.k = b.k` | always | never | never | FULL preserves both inputs, so neither can be dropped while streaming |
| `WHERE EXISTS (SELECT ... WHERE b.k = a.k)`, `a.k IN (SELECT b.k ...)` (LeftSemi); `NOT EXISTS` (LeftAnti) | no estimates and no residual; with `symmetric` and no residual, neither input 10x smaller: the left rows and the distinct right keys are stored | `symmetric` and no residual: right 10x smaller, or a runtime filter: build the key-only right table; left 10x smaller: build left; `symmetric` and a residual: build left | a runtime filter: build the side that publishes it, before any size rule. Otherwise both inputs estimated: build the smaller (tie: right); no estimates and a residual: build left. A right build emits the probe rows that have a match (SEMI) or none (ANTI) at once; a left build marks the rows that have a match and emits the marked (SEMI) or unmarked (ANTI) ones at the end | margin 1 with the row table, `JoinAsymmetryRatio` otherwise; the key-only right table of the symmetric table cannot check a residual; a NULL key never matches (`NOT IN` is still a plain anti join, [#154](https://github.com/QumirLabs/qumirdb/issues/154)); `INTERSECT`/`EXCEPT` compare NULL keys as a value |
| `a CROSS JOIN b`, `a JOIN b ON a.x < b.y` (no equi keys) | — | — | — | nested loop, no hash table; which input is broadcast is chosen by cost, see [Joins without equi-keys](#joins-without-equi-keys-placement) below |

Notes:

- `plan_export` forces `symmetric`: the browser runtime drives only the symmetric
  protocol ([#297](https://github.com/QumirLabs/qumirdb/issues/297)).
- With `symmetric`, an outer, SEMI or ANTI join with a residual builds its preserved
  side (`ChooseJoinBuildSide`, planner_helpers.cpp): only the marks of those rows know
  that the residual rejected every key match.
- Both inputs on one lane, one join partition and no runtime filter: one
  `TKernelTask` without hash shuffle; otherwise both inputs are
  hash-shuffled to `JoinPartitions` lanes (see
  [Scan parallelism](Scan-parallelism-details#scan-lanes-and-join-partitions)).
- `--verbose` prints `join [hash build left|right, JIT stream probe]` or
  `join [symmetric hash, JIT probe+insert]` for each join.
- `[join] row_probe_hold_bytes` (16 MiB): probe bytes one row join task may hold
  while its table is built; 0 disables the hold.

### Joins without equi-keys: placement

`LowerCrossJoin` runs a nested loop (`state/cross_join.oz`) on a *streamed* input
and a *broadcast* input. The broadcast input is gathered to one lane, buffered
whole and replicated to every lane of the streamed input; each streamed lane joins
its rows with all of it. Terms:

- `L`, `R`: estimated rows (`Stats_->RowCount`) of the left and right input; `cL`,
  `cR`: their column counts plus one (a row costs at least one cell, so an input
  without columns, as under `count(*)`, still has work); `nL`, `nR`: their lane
  counts (`OutputLanes`). A cell is one value of one row (strings count as one cell).
- `P = L * R * (cL + cR)`: cells the kernel materializes. Every pair is emitted
  before a residual filters it, so a residual does not change `P`, and the output
  is the same for every placement: it enters only through the lanes that
  materialize it.
- `w = KeylessBroadcastCellCost = 2`: cost of replicating one cell to one receiving
  lane, in units of one materialized cell.
- `g = KeylessMaxCostRatio = 0.8`: a placement replaces the default only when its
  cost is below `g` times the default's, so a tie or a close call keeps today's plan;
  estimates are rough.
- The model counts lanes, not workers or nodes: `P / n` treats every lane as
  parallel, and the replication term charges every receiving lane, although inside
  one node `TBroadcastConnection` shares one rowset between local lanes and only
  remote lanes get a copy.

Costs (`ChooseKeylessInnerJoin`, `planner_helpers.cpp`):

| Placement | Streamed lanes | Cost |
|---|---|---|
| broadcast right (the default) | left, `nL` | `P / nL + w * cR * R * nL` |
| broadcast left | right, `nR` | `P / nR + w * cL * L * nR` |

| SQL | Variants | Rule |
|---|---|---|
| `a JOIN b ON a.k = b.k` and every other join with equi-keys | all types | no broadcast: a hash shuffle of both inputs on the keys (one task when both inputs are on one lane); a broadcast hash join for a tiny side is not implemented |
| `a CROSS JOIN b`, `a JOIN b ON a.x < b.y` | inner, both estimates above zero | broadcast left if its cost is below `g` times that of "broadcast right"; otherwise broadcast right |
| the same | inner, an estimate missing or zero | broadcast right, the left input keeps its lanes |
| `a LEFT JOIN b ON a.x < b.y`, `WHERE EXISTS (... non-equality ...)`, `NOT EXISTS` | left, left semi, left anti | broadcast right, left lanes; not swappable: whether a left row matches (is padded, kept, dropped) needs the whole right input |
| `a RIGHT JOIN b ON a.x < b.y`, `a FULL JOIN b ON ...` | right, full | the left input is gathered to one lane and the right one broadcast to it: a right row is unmatched only if no row of the whole left input matches it. Right could mirror Left (stream right, broadcast left); not implemented |

Notes:

- The output columns stay left then right whatever is broadcast; the kernel emits
  `(left_id, right_id)` pairs in both modes (`xj_emit` streams the left input,
  `xj_emit_right`, dispatch op 3, the right one; the node field is `StreamRight`).
- The browser runtime always streams the left input.
- There is no round-robin connection, so a streamed input with few lanes (the
  scan has few row groups) is not repartitioned; the cost counts its lanes as they are.
- Example: q08 (TPC-DS SF100) joined a 19-row input on 2 lanes with an 8M-row one
  on 128 lanes; "broadcast right" costs `P / 2` and "broadcast left" `P / 128`, so
  the left input is broadcast (2.7 s to 1.1 s on four local `qdbd`).

Runtime filter selection (`ChooseRuntimeFilter`): only inner, LeftSemi without a
residual, and LEFT outer joins (a LEFT join publishes from its left input only, a
SEMI from its right input only); both inputs need a row estimate above zero. The
*NDV path* admits a build input of at most 2,000,000 rows that is not larger than
the probe input; the pass fraction is `min(1, NDV(build keys) / NDV(probe keys))`,
doubled when an NDV is approximate; the benefit is `probe rows * (1 - pass) * 2`
minus `build rows * 1`, minus `build rows * 2` more unless the probe is already
10x larger, minus `0.75` per row at the consumer, plus the filter/project/aggregate/join
work saved above it ([placement across joins](#runtime-filter-placement-across-joins)); the best placement with a positive benefit wins. The
*filtered-build fallback* admits a build input that has a filter, a row-group
predicate or a runtime filter use below it when the probe has at least 1,000,000 rows
and the build at most `0.6 * probe` rows. The search goes through a join into the inputs whose lost rows
shrink its output: the preserved ones and the right input of a semi join. `Attach` decides joins top-down, so the
uses of an enclosing join's filter are already placed: in TPC-DS q95 the outer semi
join filters `web_returns`, and the join of `ws_wh` with `web_returns` then publishes
a filter into the `ws_wh` copy (PR #903). `[join] force_runtime_filters = true` bypasses the estimates
(for measurements).

### Runtime filters across qdbd fragments

When the partitioner puts a filter's build lanes and its probes in different
fragments, the split cuts the dependency edges between colors into explicit
tasks ([#560](https://github.com/QumirLabs/qumirdb/pull/560), [#561](https://github.com/QumirLabs/qumirdb/pull/561); in development). Terms: *build
lane* = a hash shuffle that publishes a partial of filter F; *probe* = a
`TRuntimeFilterTask` of F; *b*, *p* = fragments (colors).

| Case | Graph after the split | Rule |
|---|---|---|
| F has lanes in b and probes in p, b != p | one `runtime-filter-sink` in b (dependency edges from b's lanes of F), one `runtime-filter-source` in p (dependency edges to p's probes of F), one `TFilterPartial` message | one sink/source pair per (F, b, p) |
| b also probes F | b's lanes deliver into a `TRuntimeFilterExport`, which forwards each partial to b's filter and keeps their merge | the sink sends the merge (`Producers` = b's lanes) once all of b's lanes finished |
| b does not probe F | the export only merges | b's own filter receives nothing |
| p has lanes of F too | p's probes wait for p's lanes and for p's sources | p's filter publishes when the `Producers` of its partials reach `ProducerCount` |
| a dependency edge into a task that is not a runtime filter task | not planned | `Apply` rejects it between colors |

`ProducerCount` stays the join's build-lane count in every fragment: a merged
partial stands for all lanes it merges. The merge concatenates the distinct hashes
and, when b's last lane finishes, copies the Bloom words that b's lanes share
(before that lane's forward, so b's own publication cannot be writing them), so
a probe fragment publishes the same filter as one process. A lane with no build rows still publishes an empty
partial, so the sink still sends. The sink is a root of b and keeps b's lanes
alive; the source is a root of p. Messages that arrive before the fragment's
graph wait in the compute actor like early chunks; there is no confirm.

`--join:runtime_filters` works in qdbd (default on); before this change the
daemon turned filters off.

### Runtime filter publication and the probe wait

A probe of filter F reads no rows until F is published, so the time from the build's input end
to the publication sits on the critical path of every query with a filter. Terms: *lane* = a
build-side hash shuffle of F that adds the join-key hash of each build row to its own partial
(`rf_build`); *probe* = a consumer of F: a Parquet scan lane that probes F itself (below), else a `TRuntimeFilterTask` above the input; *cap* =
`MaxKeys`, 16,384 distinct hashes, the most that get a filter of their own (below); *Bloom bytes* = the size
`ChooseRuntimeBloomBytes` fixes at lowering, 12 bits (`RuntimeBloomBitsPerRow`) per estimated build row,
rounded up to a power of two, within [2 MiB, 64 MiB] (`MaxRuntimeBloomBytes`); *shared Bloom* = the one
`TRuntimeFilterBloom` of that size that all lanes of F in a process fill. Before [#855](https://github.com/QumirLabs/qumirdb/pull/855) every lane kept a
fragment of its own, so the size was capped at `bit_floor(128 MiB / (lanes + 1))`, 1 MiB at 119 lanes
([#232](https://github.com/QumirLabs/qumirdb/issues/232)).

What a lane's partial holds at its input end:

| Lane's selected rows | Partial | Rule |
|---|---|---|
| fewer than 2 x cap | every hash, repeats included | no compaction before 2 x cap rows |
| 2 x cap or more, at most cap distinct | the distinct hashes | one radix sort-unique at 2 x cap rows, a swiss set after it |
| more than cap distinct | the shared Bloom | the distinct hashes, then the later rows, go to the shared Bloom through the lane's queues (below) |
| more than cap distinct, Bloom bytes 0 | an overflow flag, no Bloom | the published filter passes every key |

How a lane fills the shared Bloom without atomics, which oz-lang lacks. Terms: *stripe* = one of
`min(128, words)` equal ranges of the 64-bit Bloom words; *queue* = 128 hashes per stripe in the lane, 128 KiB.

| Step | Who | Rule |
|---|---|---|
| a hash arrives | `rf_build` | appended to the queue of the stripe of its block |
| a queue is full | `rf_build` stops with `Want` 3; the builder takes the stripe's mutex and calls `rf_insert` | the insert touches one stripe only |
| the lane's input ends | `TakePartial` | inserts every non-empty queue, then hands the partial over |

On an M5 Pro (16 threads, 61 lanes) this costs 26-28 ns per key at 8 and 64 MiB. Relaxed atomic ORs
into the shared words cost 40-64 ns (57-72 as a call from the kernel); the old lane-local
fragments 14-20 ns at the capped 2 MiB, and they saturate.

Publication (`rf_publish`), run by the producer that delivers the last partial: a build lane, or
the `runtime-filter-source` of the last remote fragment:

| Partials | Filter of the distinct hashes | Shared Bloom | Rule |
|---|---|---|---|
| hashes only, at most cap distinct in total | a Bloom filter of one word per two keys, at least 8 words (at most 0.04% false positives, 64 KiB at the cap) | - | distinct hashes are counted in a swiss set of `2 x (cap + 1)` slots at most |
| hashes only, more than cap distinct | - | every hash of every partial | the count stops at the first distinct hash over the cap; every hash then goes to the Bloom |
| a lane overflowed, or Bloom words of another fragment | - | the shared Bloom (else one fragment's words) is the storage, other fragments' words are OR-ed in, then every hash is added | no count |
| an overflow flag without a Bloom, words of another size, or another filter's shared Bloom | pass all | pass all | a contribution is missing |
| 90% of the shared Bloom's bits or more set | - | pass all (`BloomDisabled`) | the false-positive rate nears 50% |

Every published filter is a register-blocked Bloom filter (Lang, Neumann, Kemper, Boncz,
"Performance-Optimal Filtering: Bloom Overtakes Cuckoo at High Throughput", PVLDB 12(5), 2019,
[doi:10.14778/3303753.3303757](https://doi.org/10.14778/3303753.3303757)): a key sets six bits of one
64-bit word, chosen by the top bits of its mixed hash, so a probe is one load and one compare per
key with no data-dependent branch. `Publish` checks that the word count is a power of two of at
least 8, which keeps the load of an unselected row in bounds.

Publication then folds the shared Bloom ([#272](https://github.com/QumirLabs/qumirdb/pull/272)). Its size comes
from the build estimate, at least 2 MiB, and it may hold far fewer keys. While it is larger than a
core's share of L2 (`L2CacheBytesPerCore()`, 2.67 MiB on an M5 Pro, 512 KiB on a Cortex-A76; 2 MiB,
`DefaultBloomBytes`, where the size is unknown) and the half would have at most 3/8 of its bits set,
about 12 bits a key, words 2j and 2j + 1 are OR-ed into word j, down to at least 8 words. A key's word
is the top bits of its hash, so at half the size it is j: the result is bit for bit the filter the
same keys build at that size, with no false negatives. Halving a Bloom filter by OR is from Broder,
Mitzenmacher, "Network Applications of Bloom Filters: A Survey", Internet Mathematics 1(4), 2004,
[doi:10.1080/15427951.2004.10129096](https://doi.org/10.1080/15427951.2004.10129096). The survey ORs the
two halves of the array; folding adjacent words is the variant top-bit indexing needs. A filter that
fits L2 folds no further: a smaller one probes little faster, and every halving lets more rows through.
At merge: M5 Pro TPC-H SF100 Q5 -1.5% (the one filter above the bound there); Cortex-A76 TPC-H SF10
-1.9% at 4 workers and -4.6% at 1 worker on the 13 queries that fold, Q20 -11%.

A Parquet scan probes its filters itself ([#1148](https://github.com/QumirLabs/qumirdb/pull/1148)). Its lane waits until every filter it probes is published. For each batch (up to 2^18 rows, across row groups) it decodes the key columns, probes the filters in plan order, each over the rows the earlier ones kept, then decodes the other columns. A batch with no surviving row is dropped, and the run reads on until it moves a batch or reaches the end. Any other input goes through a `TRuntimeFilterTask`, a one-stage `TScanFilter` of the same code. A weak filter pauses per consumer: after at least 6 batches and 32,768 rows, if it kept half of them or more, it passes the next 4k batches unprobed (k grows by one per weak sample up to 16, and a strong sample resets it). At merge (M5 Pro, TPC-H, ABBA with an A/A control): SF10 at 18 workers +2.0-2.4% exec at -0.4-0.6% CPU. This comes from short queries whose scans have fewer lanes than workers, which lose the overlap of decode and probe on two workers. At 1 worker and at SF100 it is neutral. Decoding before the filter publishes was tried and moved to [#1153](https://github.com/QumirLabs/qumirdb/issues/1153).

The scan decodes the other columns only for the rows its filters keep ([#1154](https://github.com/QumirLabs/qumirdb/pull/1154)). For a batch the filters drop whole, it skips those columns: a page the skip covers whole is not decoded, and the skip crosses row groups. A kept batch reads a number, date or decimal column from a chunk whose data pages are all dictionary-encoded as indices. It decodes the dictionary once per chunk and stores a zero for a rejected row, with no dictionary load. So a column value of a row outside `TRowSet::Selection` is not that row's value. The index read serves every fixed-width scan, not only probing ones. At merge (M5 Pro, TPC-H, ABBA with an A/A control, against #1148): SF10 at 18 workers -4.4% exec and -4.6% CPU, SF10 at 1 worker -9.3%, SF100 at 18 workers -4.2%. That more than recovers the +2% of #1148 (q2 -8%, q11 -9%). Queries without a probe gain from the index read (q6 -9%, at 1 worker -15%).

The merge is one pass over the hashes, in memory bounded by the cap. Before [#773](https://github.com/QumirLabs/qumirdb/pull/773) it radix-sorted all hashes (eight
scatter passes, 24 bytes per hash) to count the distinct ones. A plan of width 128 has lanes below 2 x cap rows, so on 4 local `qdbd` x 4 TPC-H q12
SF100 merged 3.1M raw hashes in 0.26-0.34 s per node, and the `orders` scan started 0.14-0.49 s
after the `lineitem` scan ended. With the capped count the merge takes 8-12 ms and the `orders` scan
starts 0.03-0.05 s after it (q20: 36-43 ms to 2-7 ms).
In that q12 plan the filter does not pay off anyway: 3.1M keys saturate its 1 MiB Bloom and it
is disabled ([#232](https://github.com/QumirLabs/qumirdb/issues/232)).

The probe and the scan below it while F is not published:

| State of F | Probe | Scan below the probe | Rule |
|---|---|---|---|
| not published | NEED_DATA; it wakes F's lanes over its dependency edges | not scheduled: nothing asks for its rows | the rows wait for the complete filter |
| published | probes each batch and drops the rejected rows | runs | - |
| published as pass all | passes the batches unchanged | runs | - |
| a lane is abandoned before its partial | the fragment's sink sends pass all | runs | passing every key is always correct |

Why the probe waits for the complete filter (idle-phase study 2026-11-27, item 3):

| Option | Effect | Verdict |
|---|---|---|
| start the probe without F and apply F from its publication on | the rows read early cross the shuffle unfiltered; before its build ends a join task takes at most `[join] row_probe_hold_bytes` (16 MiB) of probe rows with the row table and none with the vector table, then the scan blocks on full queues; on a busy node the early scan takes workers from the build, and a selective filter is lost on every early row | not taken |
| probe with the partials that arrived so far, or with the local lanes' merge | rejects keys of lanes not merged yet: wrong results, since a filter may prune only when it holds every build key | incorrect |
| make the merge cheap | the wait is the build's input end, the transfer of the partials and a one-pass merge | taken |

### Probe row groups outside the key range of a runtime filter

A runtime filter also skips whole Parquet row groups of its probe side ([#898](https://github.com/QumirLabs/qumirdb/pull/898), in development), as small
materialized aggregates skip buckets (G. Moerkotte, "Small Materialized Aggregates: A Light Weight Index
Structure for Data Warehousing", VLDB 1998, pp. 476-487, [pdf](https://www.vldb.org/conf/1998/p476.pdf)). Terms: *F* = a runtime filter;
*key range* = the smallest and largest value of one join key over F's selected build rows, two `i64`;
*unbounded* = the range `[INT64_MIN, INT64_MAX]`, which skips nothing; *scan* = a morsel scan, a Parquet
scan split into two or more lanes that take row groups from a shared queue; *placement* = the deepest
consumer placement of F (`PlacementCandidates(...).back()`).

| Construct | Variants | Rule |
|---|---|---|
| build key type | `i8`-`i64`, `u8`-`u32`, `date` | the kernel entry `jt_key_range` of the join hash widens the range per batch (`join/key_range.oz`) |
| | DECIMAL(p ≤ 18), an `i64` | the range of its unscaled values |
| | `u64`, `i128` (DECIMAL p > 18 included), float, string | unbounded |
| | a NULL key with `NullsEqual` (`IS NOT DISTINCT FROM`) | unbounded: a NULL probe row may match |
| | a NULL key otherwise | ignored: it matches nothing |
| probe column (Parquet type) | `INT8`-`INT64`, `UINT8`-`UINT32`, `DATE32`, and DECIMAL whose unscaled bounds fit `i64`, with min/max statistics | the row group is skipped when its `[min, max]` misses the key range (`TParquetFile::MayContainIntegers`); `LoadRowGroupRanges` marks these bounds `I64Bounds`, the values the scan reads (DECIMAL unscaled) |
| | other types, no statistics, NULLs only | kept |
| which scans | the scans lowered below F's consumer at the placement whose source column is the probe key (`RuntimeFilterScanKeys`) | through filters, projections, group keys, UNION ALL, inner joins and the preserved input of outer, semi and anti joins, like the placement ([below](#runtime-filter-placement-across-joins)) |
| | in a null-extended input, below a FULL join | not reached: the placement stops there |
| | a scan of one lane (no morsels) | not pruned |
| when | a morsel taken after F is published | its row groups outside the range are dropped before the reader opens them; an empty morsel is skipped |
| | a morsel taken before | read whole: a scan never waits for F, no dependency edge is added |
| partials | lanes of one process | min/max of the delivered partials at publication |
| | qdbd fragments | `TFilterPartial` carries the ranges, the export merges them; relays drop them |
| | a partial without ranges (an abandoned lane's pass all) | F has no ranges |
| compile cost | some consumer of F lowered before the join has a scan | the join hash kernel gets the `jt_key_range` entry and F's build lanes call it |
| | otherwise | nothing is compiled or called |

`--verbose --queue:debug_counters=true` prints `skipped_row_groups=` on each `runtime-filter` line.

The scan below a probe of F is not scheduled until F is published (above), so a scan right below the probe
checks every morsel against the range. The win needs the probe column to be clustered across row groups: in
the TPC-DS Parquet files the fact tables follow their date key, so a filter on a date range skips most row
groups of `catalog_sales` and `inventory`.

Row groups skipped on TPC-DS SF100 (M5 Pro, 18 threads; best hot of 2 rounds x 3 hot runs, master ba9a6085):

| Query | Probe table (row groups) | Skipped | master, s | #898, s |
|---|---|---|---|---|
| q61 | `store_sales` (407), two filters with an empty build | 407 + 407 | 1.170 | 0.014 |
| q21 | `inventory` (386) | 371 | 0.264 | 0.070 |
| q37 | `inventory` (386) | 373 | 0.327 | 0.092 |
| q82 | `inventory` (386) | 371 | 0.381 | 0.164 |
| q39_1, q39_2 | `inventory` (386) | 372 | 0.394, 0.384 | 0.180, 0.168 |
| q26 | `catalog_sales` (231) | 186 | 0.389 | 0.121 |
| q15 | `catalog_sales` (231) | 224 | 0.237 | 0.104 |
| q32 | `catalog_sales` (231) | 198 | 0.353 | 0.203 |
| q16 | `catalog_sales` (231), by `cs_ship_date_sk` | 208 | 0.599 | 0.507 |
| q99 | `catalog_sales` (231), by `cs_ship_date_sk` | 164 | 0.603 | 0.485 |
| q54 | `catalog_sales` and `web_sales` (346) | 227 | 0.713 | 0.561 |
| q40 | `catalog_sales` (231) | 0: the placement stopped at the LEFT join, reached by [#900](https://github.com/QumirLabs/qumirdb/pull/900) | 0.794 | 0.770 |

Whole suites, sum of best hot: TPC-DS SF1 / SF10 / SF100 -1.6% / -5.4% / -5.8% (geomean -3.6% / -10.6% /
-18.0%); TPC-H SF1 / SF10 / SF100 within +-0.2%.


### Runtime filter placement across joins

A runtime filter's consumer may move below a join of its probe side into one input ([#900](https://github.com/QumirLabs/qumirdb/pull/900), in
development). Terms: *F* = a runtime filter; *key input* = the join input whose columns hold every probe key
of F; *preserved input* = an input whose rows reach the join output without NULL extension. A runtime filter
is a predicate on its probe keys, so it goes where a WHERE predicate on those columns goes: a selection on the
columns of the preserved input commutes with an outer join, `σ(A ⟕ B) = σ(A) ⟕ B`, and with a semi or anti
join, while one on the null-extended input does not (C. Galindo-Legaria and A. Rosenthal, "Outerjoin
Simplification and Reordering for Query Optimization", ACM TODS 22(1), 1997,
[doi:10.1145/244810.244812](https://doi.org/10.1145/244810.244812)).

| Construct | Variants | Rule |
|---|---|---|
| `a JOIN b` | the keys are columns of `a` (or of `b`) | F may move into that input |
| | keys of both inputs | F stays above the join |
| `a LEFT JOIN b` (`RIGHT` mirrored) | keys of `a`, the preserved input | F may move into `a`, whatever the join above F's producer rejects: the output rows of an `a` row depend only on that row and `b` |
| | keys of `b`, the null-extended input | F stays above: dropping `b` rows turns matched `a` rows into NULL-extended ones, which a NULL-equal key (`INTERSECT`) can match. A parent that rejects the NULLs has already made the join inner (`SimplifyOuterJoins`), and F then enters `b` as through an inner join |
| `a FULL JOIN b` | any keys | F stays above: both inputs are null-extended |
| semi and anti joins (`IN`, `EXISTS`, `NOT EXISTS`, `INTERSECT`, `EXCEPT`) | keys of the left input, the only output columns | F may move into the left input |
| which placement | the candidates from the join down | `0.75` per row at the consumer, minus the work the rejected rows skip above it: `0.5` per row of a filter or projection, `1` of an aggregate, `8` of a crossed join; on equal cost the deeper candidate wins |
| the work of a crossed join | the join can publish a filter of its own into the same input (inner, semi) | only the rows that filter lets through count (its estimated pass fraction): the others skip the join's work anyway. In TPC-DS q52 the join with `item` filters the scan itself and drops 98% of the rows, so the filter on dates stays on that join's output. In q33 and q60 the join with `date_dim` filters the scan, and the filter on `customer_address` stays on that join's output |
| | two joins crossed, the upper one with a selective filter of its own | each join counts its own filter only, so the lower join counts for all rows. In `(sales LEFT JOIN returns) JOIN item JOIN customer` with 0.1% of the items, the filter on `customer` goes to the scan, 0.62 -> 0.71 s at SF100. Counting the upper filter for the lower join too mends this query, but q80 loses 0.10 s and q54 0.014 s; not done |
| | it cannot (the preserved input of a LEFT or anti join, a build over 2,000,000 rows) | all rows of the input count: F goes below (q78, q64) |
| row groups (above) | the scans below F's deepest placement (`RuntimeFilterScanKeys`) | the same walk: a consumer kept above a join by the cost still skips row groups of a scan below the preserved input |

`JoinKeyInput` in `runtime_filters.cpp` holds the rule; `PlacementCandidates` calls it for every join.

Queries whose consumers or skipped row groups change (TPC-H: none). Row groups from `--verbose
--queue:debug_counters=true`; times from the #900 Mac A/B (Apple M5 Pro, Release, master 2681c42a, best hot of 2
rounds x 3 hot runs in alternating order):

| Query | What moves | Row groups skipped SF1 / SF10 / SF100, master -> #900 | SF10, s | SF100, s |
|---|---|---|---|---|
| q40 | the `date_dim` filter, from the `catalog_sales ⟕ catalog_returns` join to the `catalog_sales` scan | 0 -> 1 of 2 / 0 -> 13 of 14 / 0 -> 226 of 231 | 0.082 -> 0.027 | 0.757 -> 0.089 |
| q80 | the three `date_dim` filters, from the LEFT joins with the returns tables to the sales scans | 0 -> 1 / 0 -> 12 / 0 -> 224, all in `catalog_sales` (the other files are not clustered by date) | 0.387 -> 0.147 | 4.440 -> 1.401 |
| q78 | nothing: the cost keeps the filter above the anti join; its scan walk now reaches `catalog_sales` | 0 -> 1 / 0 -> 10 / 0 -> 184 | 0.408 -> 0.364 | 5.195 -> 4.632 |
| q05 | the `wr_returned_date_sk` filter, from the LEFT join to `web_returns` | unchanged | 0.152 -> 0.135 | 1.744 -> 1.435 |
| q38 (SF1, SF10) | the `INTERSECT` filter, across a semi join and two aggregates to the `customer ⋈ store_sales` join; new at SF1 | unchanged | 0.121 -> 0.103 | plan unchanged |
| q14_1, q14_2 (SF1) | the `INTERSECT` filter, from a semi join to the `item AS iss` scan; it rejects nothing in either place | unchanged | plan unchanged | plan unchanged |

q38 at SF1 is 6 ms slower (0.020 -> 0.027 s): the `store_sales` branch now waits for the `web_sales` branch that builds
the new filter, a wait the cost does not price (inner-join crossings have the same gap).

The work of a crossed join is credited since [#1259](https://github.com/QumirLabs/qumirdb/pull/1259) (in development); before it a join earned nothing, and q78's
filter stayed above the anti join. The weight `8` against `0.75` is on the safe side of the measured ratio: on TPC-DS SF100 (hpz2, 16
threads) a scan spends about 3 ns of CPU on one more filter per row, and a row that goes through a join about 100 ns.
A scan computes every filter for all its rows, also for those an earlier filter dropped
([#1097](https://github.com/QumirLabs/qumirdb/issues/1097)), so a second filter costs the whole table even when the first one leaves 2% of it.

Open: a filter could reach the null-extended input through the ON equalities, as `TransferThroughEqualities` does for inner joins.


## Row join table

In master since [`53a6834`](https://github.com/resetius/qumirdb/commit/53a6834f) (#296); the references below
are checked against [`779432a`](https://github.com/resetius/qumirdb/commit/779432a23f6d5ee2518c5f0ee85677851a628fb5), the merged head.
It is the first step of the local join plan: a faster inner join table inside the
current hash-shuffle graph, with no change to the task graph.

### When it is used

The table above: an equi-join whose build side is fixed by estimates or a runtime
filter, when the join type allows a row-only build side (inner; LEFT/RIGHT building
the null-supplying input; SEMI/ANTI building either input), with or without a residual
(since #930). Still on the symmetric path: FULL,
LeftMark, joins without estimates in symmetric mode, `[join] table = symmetric`
(`TJoinSettings::Table`, selects the symmetric table for every join) and the browser
plan export.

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

The stage calls the query's functions through slots (`qdb_row_join_create`):
`Init`, `Append` (`jr_append_batch`: copy the selected build rows into the
arena), `Build` (`jr_build_rows`: size the table and link every row), `Probe`
(`jr_probe_batch`), `Materialize` and `Measure` (the bytes of a held probe batch).
`AppendNullKeys` and `EmitByMark` are there only for a SEMI or ANTI join that
builds its left side. No slot frees memory: it belongs to the query's heap.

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

### Stage

[state/row_join.oz](https://github.com/QumirLabs/qumirdb/blob/master/qdb/kernel/state/row_join.oz)
reads the build side to its end, builds the table, then streams the probe side.
Until the table exists it prefers the build input, but while that has no batch it
takes probe batches and holds them, up to `row_probe_hold_bytes`; with the budget
spent it asks for the build input only. Output batches hold up to 16384 rows. The
stage reports the distinct build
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
