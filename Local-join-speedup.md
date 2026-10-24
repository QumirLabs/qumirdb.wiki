# QumirDB hash join speedup: a DuckDB-style salted pointer table

This page tells how we made the hash join in QumirDB faster. First it shows the
old join and the new one. Then it tells how we tested the change, found two
slow queries and fixed them. At the end it lists what we learned about hash
bits and about inlining in the JIT.

The work was merged as
[#296](https://github.com/QumirLabs/qumirdb/pull/296)
([`53a6834`](https://github.com/resetius/qumirdb/commit/53a6834f)). The branch
commits were:

| Commit | Change |
|---|---|
| [`70cd883`](https://github.com/resetius/qumirdb/commit/70cd883c) | new row join table |
| [`15c7164`](https://github.com/resetius/qumirdb/commit/15c71648) | always inline the Swiss group helpers (fixes TPC-H Q18) |
| [`64f726f`](https://github.com/resetius/qumirdb/commit/64f726ff) | mix the key hash before the row table uses it (fixes TPC-DS q74) |
| [`7573d54`](https://github.com/resetius/qumirdb/commit/7573d542) | move the table build and the probe key pass into `join_rows.oz` |
| [`64f6e82`](https://github.com/resetius/qumirdb/commit/64f6e823) | reformat `join_gen.cpp` and its test to the Qumir code style |
| [`380fef9`](https://github.com/resetius/qumirdb/commit/380fef9b) | review: distinct keys as `groups`, chains in build order, more tests |
| [`779432a`](https://github.com/resetius/qumirdb/commit/779432a2) | review: one shared key reader and join program head |

The reference description of the new table is in
[Join implementation](Join-implementation#row-join-table).

## Before: the old hash join needed 7 random reads per probe

We compared QumirDB with DuckDB on TPC-H SF10, on an Apple M5 with 8 threads.
QumirDB was **1.17 times slower in wall time and 1.21 times slower in CPU
time**. Queries that mostly scan data were faster in QumirDB: Q1, Q6, Q14,
Q15, Q20 and Q22. Queries with joins were slower: Q4 by 1.9 times, Q5 by 1.8,
Q12 by 1.6, Q17 by 1.4 and Q9 by 1.4.

The old join used the hash table of the aggregation operator. To probe one
row, it read memory seven times. Each read needed the result of the read
before it, so the CPU could not do them in parallel:

```mermaid
flowchart LR
  h["probe row hash"] --> c["1 Ctrl[group]"] --> k["2 Keys[slot]"] --> s["3 SlotId[slot]"] --> n["4 bucket length"] --> p["5 bucket pointer"] --> b["6 heap bucket: (batch, row)"] --> r["7 stored batch → column → value"]
```

- **Memory.** The table used about 107 bytes per build row. In TPC-H Q5 that
  was 245 MB for 2.28 million keys.
- **Growth.** The table started with 256 slots and doubled when it was full.
  This meant 12 rehashes per partition.
- **Speed.** We wrote a small benchmark of the probe with 4–16 million keys.
  The QumirDB layout needed **62–73 ns per probe**. The DuckDB layout needed
  **18–20 ns**. DuckDB keeps an 8-byte entry with a salt and a row pointer,
  and the row itself in row format.

We also checked two other ideas, and both were wrong:

- One large shared table was as fast as eight small tables on the M5 (22.4
  ns and 21.0 ns with 1 million keys or more).
- The shuffle costs 10–20 ns per row, but the probe costs 60–90 ns. A
  prototype without the shuffle was only 1.7% faster.

So the table itself had to change.

## After: a row arena and a salted pointer table

PR1 adds a new table for inner equi-joins whose build side is fixed. The query
plan and the shuffle stay the same. A probe now reads memory once or twice:

```mermaid
flowchart LR
  h["probe row hash"] --> m["mix"] --> e["1 entry: salt | row pointer"] --> r["2 row: key and payload"]
```

- **Row arena.** The build side is copied into an arena, one row after
  another.
- **Pointer table.** Each slot of the table is 8 bytes: a 16-bit salt and a
  48-bit pointer to a row. The salt is a few bits of the hash. If the salt does
  not match, the probe skips the row without reading it.
- **Probe in three passes.** For a whole batch, the probe first computes the
  hashes, then finds the table entries, then compares the keys. The rows of a
  batch do not depend on each other, so their cache misses happen at the same
  time.
- **Cost.** A hit reads about two cache lines; a miss reads one. The table
  needs 16–32 bytes per build row, plus the row. It never rehashes.

Outer, semi, anti and mark joins still use the old table. So do joins with an
extra condition and the browser build. The flag `--join-table legacy` turns
the old table back on for all joins.

### A/B results: TPC-H and TPC-DS against master

We tested the final branch head
([`64f6e82`](https://github.com/resetius/qumirdb/commit/64f6e8238286a7a8804b9357430d05d368c0a343))
against master [`f9c6ee4`](https://github.com/resetius/qumirdb/commit/f9c6ee4cf13aa39f2c5043f561027adbadc8ce9a):

- Apple M5, 18 workers, `--scheduler threaded --format null`;
- one warm-up round, then five measured rounds; the two builds change order
  each round;
- each cell shows the median and, in brackets, the minimum and maximum;
- times include query execution only, not compilation.

| Suite | Wall master, s | Wall PR1, s | Wall | CPU | Peak RSS, MiB |
|---|---|---|---|---|---|
| TPC-H SF10 | 4.16 (4.15–4.20) | 3.88 (3.85–3.91) | **−6.7%** | −5.1% | 2904 → 2907 |
| TPC-H SF100 | 45.65 (45.23–46.78) | 40.86 (40.79–42.44) | **−10.5%** | −7.0% | 17151 → 17281 |
| TPC-DS SF10 | 30.84 (30.68–30.99) | 28.94 (28.82–28.97) | **−6.2%** | −6.6% | 11002 → 10816 |

No query is clearly slower than on master in any of the three suites. On
TPC-DS SF10, 54 queries are clearly faster, together by 1.86 s. Q18 and q74,
the two regressions of the first test, are now 1% and 8% faster than master.

The results are the same as on master:

- TPC-H SF100: all 22 queries are equal.
- TPC-DS SF10: q31, q65 and q71 return the same rows in a different order.
- q49 differs between two runs of master too ([#163](https://github.com/QumirLabs/qumirdb/issues/163)).
- q24 fails on both builds.

#### TPC-H SF100, per query

✱ means the min–max ranges of master and PR1 do not overlap.

| Query | Wall master, s | Wall PR1, s | Wall | CPU master, s | CPU PR1, s | Peak RSS master → PR1, GiB |
|---|---|---|---|---|---|---|
| Q1 | 1.95 (1.90–2.10) | 1.94 (1.91–2.02) | −0.3% | 34.0 | 33.9 | 1.9 → 1.9 |
| Q2 | 0.54 (0.53–0.55) | 0.51 (0.50–0.52) | −6.2% ✱ | 6.1 | 5.6 | 2.3 → 2.2 |
| Q3 | 2.24 (2.23–2.39) | 1.81 (1.80–1.85) | −19.4% ✱ | 34.9 | 31.1 | 5.9 → 4.7 |
| Q4 | 2.30 (2.26–2.38) | 2.28 (2.28–2.36) | −0.7% | 31.2 | 31.1 | 16.7 → 16.9 |
| Q5 | 3.91 (3.87–4.11) | 3.14 (3.11–3.25) | −19.6% ✱ | 59.2 | 50.3 | 6.6 → 5.0 |
| Q6 | 0.97 (0.94–0.98) | 0.97 (0.93–1.01) | +0.8% | 12.1 | 12.5 | 4.8 → 4.7 |
| Q7 | 2.44 (2.42–2.56) | 2.15 (2.14–2.22) | −11.9% ✱ | 36.5 | 32.9 | 7.5 → 6.5 |
| Q8 | 1.69 (1.66–1.77) | 1.53 (1.51–1.56) | −9.4% ✱ | 26.6 | 25.5 | 3.3 → 2.9 |
| Q9 | 5.38 (5.25–5.46) | 3.44 (3.43–3.54) | −36.1% ✱ | 80.9 | 57.5 | 10.3 → 8.6 |
| Q10 | 2.80 (2.78–2.96) | 2.61 (2.56–2.66) | −6.9% ✱ | 45.2 | 43.7 | 7.6 → 7.5 |
| Q11 | 0.29 (0.28–0.30) | 0.29 (0.29–0.29) | −0.0% | 4.7 | 4.7 | 2.8 → 2.8 |
| Q12 | 1.69 (1.66–1.72) | 1.62 (1.61–1.71) | −4.1% | 28.0 | 27.8 | 2.1 → 2.0 |
| Q13 | 3.49 (3.41–3.54) | 3.44 (3.41–3.46) | −1.4% | 47.9 | 47.7 | 6.6 → 6.6 |
| Q14 | 1.07 (1.07–1.10) | 0.85 (0.83–0.86) | −20.7% ✱ | 16.5 | 14.5 | 2.6 → 2.2 |
| Q15 | 1.03 (1.02–1.05) | 1.03 (1.02–1.05) | −0.5% | 13.6 | 13.7 | 1.5 → 1.6 |
| Q16 | 0.63 (0.63–0.64) | 0.55 (0.55–0.56) | −12.3% ✱ | 7.9 | 6.9 | 3.8 → 3.8 |
| Q17 | 1.19 (1.17–1.21) | 1.16 (1.16–1.21) | −2.4% | 19.7 | 19.7 | 3.6 → 3.7 |
| Q18 | 3.41 (3.37–3.43) | 3.35 (3.33–3.47) | −1.8% | 53.1 | 52.8 | 12.9 → 12.9 |
| Q19 | 2.52 (2.50–2.57) | 2.53 (2.46–2.66) | +0.6% | 42.6 | 42.5 | 4.4 → 4.4 |
| Q20 | 0.88 (0.88–0.89) | 0.88 (0.88–0.92) | +0.0% | 13.7 | 13.6 | 3.5 → 3.5 |
| Q21 | 4.58 (4.58–4.61) | 4.20 (4.19–4.59) | −8.4% | 73.2 | 69.9 | 7.9 → 8.0 |
| Q22 | 0.65 (0.65–0.66) | 0.66 (0.65–0.72) | +0.6% | 8.5 | 8.5 | 3.2 → 3.2 |
| **total** | 45.65 (45.23–46.78) | 40.86 (40.79–42.44) | −10.5% | 695.5 | 646.7 | |

#### TPC-DS SF10, the largest gains

| Query | Wall master, ms | Wall PR1, ms | Δ, ms | Δ |
|---|---|---|---|---|
| q95 | 2899 (2890–2914) | 2678 (2632–2690) | −221 | −8% |
| q14_2 | 931 (925–960) | 749 (748–754) | −182 | −20% |
| q04 | 905 (894–916) | 760 (757–769) | −145 | −16% |
| q23_2 | 1211 (1197–1234) | 1107 (1094–1121) | −103 | −9% |
| q14_1 | 536 (526–538) | 436 (432–445) | −100 | −19% |
| q23_1 | 1186 (1162–1221) | 1094 (1069–1143) | −92 | −8% |
| q11 | 569 (565–586) | 493 (492–502) | −76 | −13% |
| q78 | 1656 (1649–1662) | 1588 (1582–1593) | −69 | −4% |

## How we found and fixed the problems

### Step 1: compare with DuckDB

A study measured QumirDB and DuckDB query by query. It also measured QumirDB
stage by stage with `--instrumentation`. In Q5, the join kernels, the shuffles
and the runtime filters used 70% of the CPU. The probe benchmark above then
showed that the table layout was the main cost. We split the plan into nine
PRs. PR1 changes only the table, so we can measure it alone.

### Step 2: the first A/B test

The first A/B test compared the new table (`70cd883`) with master `f9c6ee4`,
with 18 threads and five rounds:

| Suite | Wall | CPU |
|---|---|---|
| TPC-H SF10 | −5.9% | −4.4% |
| TPC-H SF100 | −9.5% | −7.1% |
| TPC-DS SF10 | −5.9% | −7.2% |

Queries with many joins gained the most. On SF100, Q9 was 36% faster, Q5 and
Q14 21%, Q3 19%. They also used less memory: Q9 dropped from 10.4 to 8.6 GiB.
The results were the same as on master.

But three queries became slower:

- TPC-H Q18: +8.4% on SF100 and +8.3% on SF10;
- TPC-DS q74: +12%;
- TPC-DS q80: +3%. Later runs showed that this was noise.

### Step 3: TPC-H Q18 regression — a JIT inlining budget

The joins in Q18 are very small: after the runtime filter they build only 75
rows. So why was the query 8% slower? We checked one thing at a time:

1. **CPU per operator** (`--instrumentation`). The joins took the same time.
   The slow part was an aggregate: the subquery `GROUP BY l_orderkey`, which
   turns 60 million rows into 15 million groups. Its CPU grew from 1.37 to
   1.86 s on SF10. All 15 of its tasks were 35% slower.
2. **The same binary with `--join-table legacy`.** The aggregate was fast
   again. So the new join table made an unrelated aggregate slower.
3. **One worker thread.** No difference. With 4, 8, 12 or 18 threads the
   aggregate was always about 0.45 s slower. Memory bandwidth would give a
   difference that grows with the threads, so this was something else.
4. **Task timeline.** A small debug patch recorded when each task started and
   stopped. The tasks ran in the same order in both modes.
5. **JIT cache.** Empty and full caches gave the same result in both modes.
6. **Page faults and system time** (`/usr/bin/time -l`) were the same. But
   the process ran **4 billion more instructions** (+12.6%). So the aggregate
   did more work. The work itself was not slower.
7. **Input batches.** Both modes gave the aggregate 1,856 batches of about
   32,000 rows. The input and the source code (AST) were the same. So the
   difference had to be in the machine code.
8. **Profile.** `sample` showed 27% more time in JIT code. JIT code has no
   symbols, so we read its bytes with `lldb` and searched for them in the
   object files of the JIT cache. This pointed to a rehash function, but both
   modes did the same number of rehashes. It was the wrong track.
9. **Disassembly of the hot loop.** On the branch, the probe loop of the
   aggregate called a function through a register (`blr x28`) at every step.
   It then compared the result with 1 and 2. On master, the same loop had no
   call. The function was `swiss_backend()`, which only returns a constant: 1
   for NEON, 2 for SSE2.

**The cause: one inlining budget for the whole query.**

- **One program per query.** QumirDB joins all kernels of a query into one
  program and compiles it once
  ([finalize.cpp](https://github.com/resetius/qumirdb/blob/f9c6ee4cf13aa39f2c5043f561027adbadc8ce9a/qdb/kernel/finalize.cpp)).
- **Shared helpers live in their own objects.** The qumir JIT compiles shared
  helper functions into separate objects in the cache.
- **Copies are limited.** LLVM can inline a helper only if its body is copied
  into the query module. The function
  [`CollectInlineDefinitions`](https://github.com/QumirLabs/qumir/blob/4e0e5c9277fb4117b6fe4d98a1787ed6830eda3c/qumir/codegen/llvm/llvm_codegen.cpp#L731-L779)
  decides what to copy. It copies small helpers of up to 256 IR instructions
  each, and **4096 instructions for the whole query**. Helpers marked
  `(attrs inline)` are always copied.

The new join added its own helpers to the query. They used up the budget, and
`swiss_backend` in the aggregate stayed a function call.

**The fix:** mark the eight small Swiss group helpers `(attrs inline)`. The
aggregate takes 1.11 s on SF10 again, the same as with the old join table.

### Step 4: TPC-DS q74 regression — weak top bits in a string hash

q74 showed a different picture. With the new table the query used *less* CPU
(8.03 instead of 8.42 s) but took *more* time (0.655 instead of 0.62 s).

1. **Task timeline.** The CTE `year_total` finished earlier with the new table
   (at 473 instead of 504 ms). But the joins after it took 134 ms instead of 64
   ms.
2. **One slow join.** The join `t_w_secyear.customer_id =
   t_s_firstyear.customer_id` used 0.081 s of CPU instead of 0.005 s. It is a
   small join: one task, 65,536 build rows, 14,024 probe rows and a string
   key. Sixteen times more work for so few rows means very long probe chains.
3. **The string hash.** For strings of up to 16 bytes,
   [`qdb_string_hash_bytes`](https://github.com/resetius/qumirdb/blob/f9c6ee4cf13aa39f2c5043f561027adbadc8ce9a/qdb/modules/qumirdb_runtime.cpp#L258-L288)
   returns `n ^ bswap(Mul0·x) ^ bswap(Mul1·y)`. Here x is the last 8 bytes of
   the string and y the first 8 bytes.
   - In a product, the high bits depend on all input bits. The low bits do
     not: bit *k* of the product depends only on bits 0 to *k* of the input.
   - `bswap` moves the weak low bits to the top of the hash. So the top 16 bits
     of the hash depend on only four bytes of the string.
4. **Why only the new table.** All old tables take the low bits of the hash,
   and those are good. The new table takes the top bits. It cannot take the
   low bits: inside one shuffle partition, the low bits are not random,
   because the shuffle chose the partition from them.
5. **Measured on real keys.** TPC-DS SF10 has 500,000 `c_customer_id` values
   like `AAAAAAAABAAAAAAA`:

   | Bits taken from the hash | Different values (of 65,536) |
   |---|---|
   | top 16 (new table index) | **512** |
   | 16 to 31 (salt) | 65,361 |
   | low 16 (old tables) | 65,536 |
   | top 16 after the mix | 65,507 |

   With only 512 different index values, the keys gathered in a few places of
   the table, and the probe had to step through long runs of entries.

**The fix:** `jrt_mix` multiplies the hash by `0x9E3779B97F4A7C15` before the
new table takes the index and the salt. The table does this both when it adds
a build row and when it probes. q74 is now 6% faster than master instead of
12% slower.

### Step 5: the second A/B test

After the two fixes, we also moved the table build and the key pass of the
probe from C++ AST builders into generic oz functions (`jr_build_rows [Key]`,
`jr_probe_candidates [Key]` in `join_rows.oz`). We then tested the final head
(`64f6e82`) against the same master with the same scripts. The results are in
[A/B results](#ab-results-tpc-h-and-tpc-ds-against-master) above. They match
the run before the move within noise: TPC-H SF100 −10.5% against −10.1%.

A note for future tests: a qdb binary reads its oz kernels from the source
tree it was built in. Do not edit that tree while its binary is being
measured. One of our runs broke this way and had to be repeated.

## Lessons

### Hash bit quality by key type

| Key | Hash | Low bits | Top bits |
|---|---|---|---|
| integer | xorshift, then `* 2685821657736338717` | good | good |
| string longer than 16 bytes | XXH3 | good | good |
| string up to 16 bytes | byte-swapped products | good | **weak** |
| several columns | `h ^ (field + C + (h << 6) + (h >> 2))` for each field | like the fields | as weak as the weakest field |

### Fibonacci hashing: what the mix is and when to use it

The mix is one multiplication: `hash * 0x9E3779B97F4A7C15`. The constant is
2^64 divided by the golden ratio. This method is called multiplicative or
"Fibonacci" hashing (Knuth).

- **It makes the top bits good.** Every top bit of the product depends on all
  bits of the hash.
- **It adds no collisions.** The constant is odd, so two different hashes
  always stay different.
- **It is cheap:** one `mul` instruction.
- **It does not help the low bits.** Use only the top bits of a mixed value. If
  you need good bits at both ends, use a full mix function such as splitmix64
  (`rf_mix` in the runtime filter). It costs about three times more.

Use the mix whenever code takes the **top** bits of a key hash:

| Code | Bits it takes | Mix needed |
|---|---|---|
| Swiss and Robin Hood tables (aggregation, old join): `hash & 127`, `(hash >> 7) & mask` | low | no |
| hash shuffle: `hash % partitions` | all | no |
| new join table: index and salt | top | `jrt_mix` |
| runtime filter Bloom | several positions | `rf_mix` |
| future radix partitioning by top bits (later PRs of the plan) | top | yes, the same mixed value as the table |

Two more rules:

- **Mix where the bits are used, not where the hash is made.** Many operators
  share the same hash (`TRowSet::Hash`), and the shuffle must keep using the
  raw value. Build and probe must mix in the same way.
- **Test new code on real keys.** Count how many different values the used
  bits take. Use IDs with a fixed prefix, dense integers and short strings.
  Random test data hides this problem.

Another option is to fix the string hash itself, for example with
`h ^ (h >> 32)`. Then all bits would be good. But this changes every hash
value in every table and shuffle, so it needs its own change.

### Inlining small helpers in the qumir JIT

Mark a helper `(attrs inline)` when all three are true:

- it is **tiny**: it returns a constant, a mask, a shift or a field;
- it is **hot**: it runs for every row or every probe step, or it decides a
  branch there;
- it is **shared through the JIT cache**, so its body is not in the kernel's
  own module.

Without the attribute, other kernels in the same query decide whether the
helper is inlined. The same binary was fast or slow on Q18, depending on the
JIT cache. Do not mark large functions inline: every query module that copies
them compiles them again.

### How to diagnose a JIT performance regression

1. **Find the slow operator.** Compare CPU per operator with
   `--instrumentation`. If the operator is slower but its AST (`--verbose`) is
   the same, look at the machine code.
2. **More work or slower memory?** Compare `instructions retired` and
   `cycles elapsed` from `/usr/bin/time -l`. More instructions mean more work.
   The same instructions in more cycles mean slow memory access.
3. **Look at the JIT code.** `sample <pid>` shows JIT code as
   `??? (in <unknown binary>)` with an address. Disassemble it in the running
   process with `lldb -p <pid> --batch -o "disassemble -s <addr> -c 56"`.
   Look for calls inside hot loops.
4. **Name a JIT function.** Read its bytes (`memory read`) and search for them
   in the `qumir_inc_*.o` files under `QDB_JIT_CACHE_DIR`. The file `meta.v1`
   gives the symbol of each object.
5. **Wall time grows, CPU does not?** Build a task timeline. Find the stage on
   the critical path, then the operator inside it.
