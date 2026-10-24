# Speeding up the local hash join

This is the story of the first step of the local join plan. It starts with a
join that lost to DuckDB because of its hash table. It ends with a new table
that is 6–10% faster than master on TPC-H and TPC-DS. Along the way, two
regressions taught us something about hash bits and about inlining in the JIT.

The work is on branch
[`local-join-pr1`](https://github.com/resetius/qumirdb/tree/local-join-pr1)
and is not merged:

| Commit | Change |
|---|---|
| [`70cd883`](https://github.com/resetius/qumirdb/commit/70cd883c) | the row join table |
| [`15c7164`](https://github.com/resetius/qumirdb/commit/15c71648) | always inline the Swiss group helpers (Q18) |
| [`64f726f`](https://github.com/resetius/qumirdb/commit/64f726ff) | mix the key hash before indexing the row table (q74) |

The reference description of the table is in
[Join implementation](Join-implementation#row-join-table).

## Where we started

On an M5 with 8 threads, qdb lost to DuckDB on TPC-H SF10 by **1.17× in wall
time and 1.21× in CPU**. Scan queries were faster in qdb (Q1, Q6, Q14, Q15,
Q20, Q22). The loss sat in join queries: Q4 1.9×, Q5 1.8×, Q12 1.6×, Q17 1.4×,
Q9 1.4×.

The symmetric join table was built on the aggregation hash table. A probe of
one row walked a chain of dependent random reads:

```mermaid
flowchart LR
  h["probe row hash"] --> c["1 Ctrl[group]"] --> k["2 Keys[slot]"] --> s["3 SlotId[slot]"] --> n["4 bucket length"] --> p["5 bucket pointer"] --> b["6 heap bucket: (batch, row)"] --> r["7 retained batch → column → value, per output column"]
```

- **Memory.** About 107 bytes per build row before the retained batches: in
  TPC-H Q5, 245 MB for 2.28M keys.
- **Growth.** The table started at 256 slots and doubled, 12 rehashes per
  partition.
- **Speed.** In a probe microbenchmark on 4–16M keys, the qdb layout took
  **62–73 ns per probe**. DuckDB's layout took **18–20 ns**: an 8-byte entry with
  a salt and a row pointer, then one row in row format.

Some suspects turned out innocent. One large shared table probes as fast as
eight partitioned ones on the M5 (22.4 against 21.0 ns at ≥1M keys).
Shuffling costs 10–20 ns per row against 60–90 ns for the probe. A prototype
that removed the shuffle saved only 1.7%. The table itself had to change.

## Where we arrived

PR1 replaces the table for inner equi-joins with a fixed build side, inside
the existing hash-shuffle graph:

```mermaid
flowchart LR
  h["probe row hash"] --> m["mix"] --> e["1 entry: salt | row pointer"] --> r["2 row: key and payload"]
```

- **Arena.** The build side is copied into an arena in row format.
- **Pointer table.** Each slot of a pointer table holds a 16-bit salt above a
  48-bit row pointer.
- **Three-pass probe.** The probe runs three passes over a batch: hashes,
  salted entries, then key compare. The cache misses of independent rows
  therefore overlap.
- **Cost.** A hit costs about two cache lines and a miss one. The table takes
  16–32 bytes per build row plus the row, and never rehashes.

Outer, semi, anti and mark joins, residual predicates and the browser stay on
the symmetric table. `--join-table legacy` brings it back for every join.

### Results

A/B of the branch with both fixes ([`64f726f`](https://github.com/resetius/qumirdb/commit/64f726ff)) against master [`f9c6ee4`](https://github.com/resetius/qumirdb/commit/f9c6ee4cf13aa39f2c5043f561027adbadc8ce9a). Setup:

- an M5, 18 workers, `--scheduler threaded --format null`;
- round 0 warms up; five measured rounds follow, alternating the order of the two builds;
- each cell is the median, with the min–max range in brackets;
- totals cover processing only, compilation excluded.

| Suite | Wall master, s | Wall PR1, s | Wall | CPU | Peak RSS, MiB |
|---|---|---|---|---|---|
| TPC-H SF10 | 4.25 (4.19–4.26) | 3.91 (3.86–3.98) | **−7.8%** | −5.9% | 2905 → 2906 |
| TPC-H SF100 | | | | | |
| TPC-DS SF10 | | | | | |

TPC-H SF10 has no query that is clearly slower than master; Q18 is no longer one.
The TPC-H SF100 and TPC-DS SF10 runs are in progress; their tables follow here.

## How we got there

### The study

A study ticket asked how to make the local join reliably no worse than
DuckDB. It measured qdb against DuckDB per query and per stage with
`--instrumentation`. In Q5, join kernels, shuffles and runtime filters made up
70% of the CPU. The microbenchmark above then separated the layout from
everything else. The plan split into nine PRs. PR1 is the table alone, so it
can be measured directly with nothing else changing.

### The first A/B

The first A/B of `70cd883` against master `f9c6ee4` used 18 threads and five
rounds with alternating order:

| Suite | Wall | CPU |
|---|---|---|
| TPC-H SF10 | −5.9% | −4.4% |
| TPC-H SF100 | −9.5% | −7.1% |
| TPC-DS SF10 | −5.9% | −7.2% |

The join-heavy queries gained the most: Q9 −36%, Q5 −21%, Q14 −21%, Q3 −19%
on SF100. Their memory dropped too: Q9 went from 10.4 to 8.6 GiB. Results
matched master. Three queries got slower, all with ranges that did not
overlap master's:

- TPC-H Q18: +8.4% on SF100 and +8.3% on SF10;
- TPC-DS q74: +12%;
- TPC-DS q80: +3%. This later turned out to be noise; it measures equal now.

### Q18: a slower aggregate in a query whose joins are tiny

Q18's joins see 75 build rows after its runtime filter. So where did 8% go?
The investigation went step by step:

1. **Per-operator CPU** (`--instrumentation`). The joins were unchanged. The
   `GROUP BY l_orderkey` subquery aggregate, 60M rows into 15M groups, went from
   1.37 to 1.86 s at SF10. All 15 of its tasks were slower by the same 35%.
2. **The same binary with `--join-table legacy`.** The aggregate was fast
   again. So putting the final join on the row table slowed an aggregate that
   does not touch that join.
3. **One worker.** No difference. With 4, 8, 12 and 18 workers, a nearly
   constant +0.45 s. That does not look like memory-bandwidth contention.
4. **Task timeline.** We added a local debug patch that records task start and
   stop. The stages ran in the same order with the same overlaps in both modes.
5. **JIT cache and code placement.** Fresh and warm caches, in both modes,
   gave the same split. Neither was the cause.
6. **Page faults and system time** (`/usr/bin/time -l`). Equal.
   **Instructions retired** were not: +4G, +12.6%. So the aggregate did more
   work, not the same work slower.
7. **Input batches.** We counted batches per operator input: 1,856 batches of
   about 32K rows in both modes. Same input, same AST. The extra instructions
   had to come from code generation.
8. **Profile.** `sample` showed +27% of samples in JIT code. Its frames have
   no symbols. We read the code bytes at the hot addresses with `lldb` and
   matched them against the objects in the JIT cache. That pointed at
   `aht_rehash_dual_impl`, but the rehash counts were equal. It was a red
   herring.
9. **Disassembly of the hot probe loop, live.** On the branch, the loop
   called through a register (`blr x28`) on every group step and compared the
   result with 1 and 2. On master the same loop used NEON directly. The callee
   was `swiss_backend()`, which returns a target constant.

**Cause.** qdb fuses every kernel of a query into one program
([finalize.cpp](https://github.com/resetius/qumirdb/blob/f9c6ee4cf13aa39f2c5043f561027adbadc8ce9a/qdb/kernel/finalize.cpp)).
With the object cache, qumir compiles shared helpers into their own objects.
It copies a helper's body into the query module, so LLVM can inline it, only
within a budget
([`CollectInlineDefinitions`](https://github.com/QumirLabs/qumir/blob/4e0e5c9277fb4117b6fe4d98a1787ed6830eda3c/qumir/codegen/llvm/llvm_codegen.cpp#L731-L779)):

- at most 256 IR instructions per function;
- at most **4096 for the whole module**;
- functions marked `(attrs inline)` are exempt from both limits.

One query shares one budget. The row join kernel's helpers spent it first, and
the aggregate's `swiss_backend` was left as a call.

**Fix.** Mark the eight Swiss group helpers `(attrs inline)`. The aggregate is
back to 1.11 s at SF10, equal to the legacy table.

### q74: less CPU, more wall time

q74 behaved the other way round. With the row table, the query used less CPU
(8.03 against 8.42 s) but took longer (0.655 against 0.62 s).

1. **Task timeline.** The `year_total` CTE finished earlier on the row table
   (473 against 504 ms). The tail after it took 134 ms against 64 ms.
2. **The tail's joins.** One join, `t_w_secyear.customer_id =
   t_s_firstyear.customer_id`, took 0.081 s of CPU against 0.005 s. It is a
   single task: 65,536 build rows, 14,024 probe rows and a string key. That is
   16 times more work for a tiny join, which suggests long probe sequences.
3. **The hash.** For strings of up to 16 bytes,
   [`qdb_string_hash_bytes`](https://github.com/resetius/qumirdb/blob/f9c6ee4cf13aa39f2c5043f561027adbadc8ce9a/qdb/modules/qumirdb_runtime.cpp#L258-L288)
   returns `n ^ bswap(Mul0·x) ^ bswap(Mul1·y)`, where x and y are the last and
   first 8 bytes.
   - A product is strong in its high bits and weak in its low bits: bit *k*
     depends only on bits 0..*k* of the input.
   - The byte swap moves the weak bits to the top. The top 16 bits of the hash
     depend on just four bytes of the string.
   - Every existing table indexes by the low bits. The row table indexes by the
     top bits, because inside a shuffle partition the low bits are correlated
     with the partition.
4. **Measured on real keys.** Over the 500,000 TPC-DS SF10 `c_customer_id`
   values, which look like `AAAAAAAABAAAAAAA`:

   | Bits taken from the hash | Distinct values (of 65,536) |
   |---|---|
   | top 16 (row table index) | **512** |
   | 16..31 (salt) | 65,361 |
   | low 16 (Swiss tables) | 65,536 |
   | top 16 after the mix | 65,507 |

**Fix.** `jrt_mix` multiplies the hash by `0x9E3779B97F4A7C15` before the row
table takes its index and salt, both when it links a build row and when it
seeks a probe row. q74 went from 12% slower than master to 6% faster.

### The second A/B

The branch with both fixes (`64f726f`) was measured against the same master
with the same harness. The tables are in [Results](#results) above.

## Lessons

### Which hash bits are good

| Key | Hash | Low bits | Top bits |
|---|---|---|---|
| integer | xorshift, then `* 2685821657736338717` | good | good |
| string > 16 bytes | XXH3 | good | good |
| string ≤ 16 bytes | byte-swapped products | good | **weak** |
| several columns | `h ^ (field + C + (h << 6) + (h >> 2))` per field | inherits | inherits the weakest field |

### The mix and when to apply it

The mix is Knuth's multiplicative ("Fibonacci") hashing: `hash ·
0x9E3779B97F4A7C15`, which is 2^64 divided by the golden ratio.

- **It strengthens the top bits.** Each top bit of the product depends on every
  bit of the hash.
- **It is a bijection on 64-bit values,** because the multiplier is odd, so it
  adds no collisions.
- **It costs one `mul`.**
- **It does nothing for low bits.** Take the top bits of a mixed value, never
  the low ones. For both ends, use a full finalizer (splitmix64 / `fmix64`), as
  the runtime filter's `rf_mix` does, at about three times the cost.

Mix wherever a consumer takes **top** bits of a key hash:

| Consumer | Bits | Mix |
|---|---|---|
| Swiss/Robin Hood tables (aggregation, symmetric join): `hash & 127`, `(hash >> 7) & mask` | low | no |
| hash shuffle: `hash % partitions` | all | no |
| row join table index and salt | top | `jrt_mix` |
| runtime filter Bloom | several positions | `rf_mix` |
| future radix partitioning by top bits (later PRs of the plan) | top | yes, the same mixed value as the table |

Two more rules:

- **Mix where the bits are taken, not where the hash is made.** `TRowSet::Hash`
  is shared by every consumer of a batch, and the shuffle must keep routing by
  the raw value. Build and probe must mix the same way.
- **Check a new consumer on real keys.** Count the distinct values of exactly
  the bits it takes. Use constant-prefix ids, dense integers and short strings,
  not random data.

Fixing the string hash itself, for example with `h ^ (h >> 32)`, would make
every bit strong. But it changes every hash value that tables and shuffles see,
so it is a separate change.

### Inlining in the fused JIT module

Mark a helper `(attrs inline)` when all three hold:

- it is **tiny**: a constant, a mask, a shift or a field access;
- it is **hot**: called per row or per probe step, or it decides a branch there;
- it is **shared through the object cache**, so it is not defined in the
  kernel's own module.

Otherwise, whether it is inlined depends on the other kernels of the query.
The same binary was fast or slow on Q18 depending on its JIT cache. Keep large
loops out of `inline`: each import is optimized again in every query module.

### Diagnosis toolkit

1. **Find the operator.** Compare per-operator CPU with `--instrumentation`. A
   slower operator with an unchanged AST (`--verbose`) points at code
   generation.
2. **Tell extra work from slow memory.** Compare `instructions retired` and
   `cycles elapsed` from `/usr/bin/time -l`. More instructions means extra
   work. The same instructions in more cycles means memory.
3. **Profile the JIT code.** `sample <pid>` shows JIT frames as
   `??? (in <unknown binary>)`. Disassemble them live with
   `lldb -p <pid> --batch -o "disassemble -s <addr> -c 56"` and look for calls
   inside hot loops.
4. **Name a JIT function.** Read its bytes (`memory read`) and search for them
   in the `qumir_inc_*.o` files under `QDB_JIT_CACHE_DIR`. `meta.v1` maps each
   object to its symbol.
5. **Check wall against CPU.** If wall grows while CPU shrinks, use a task
   timeline: find the critical-path stage, then the operator inside it.
