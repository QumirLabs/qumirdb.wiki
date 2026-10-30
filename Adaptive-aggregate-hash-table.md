# An adaptive hash table for GROUP BY

GROUP BY over millions of groups spent most of its CPU time in the aggregate's
hash table. In ClickBench q32, `GROUP BY WatchID, ClientIP` over 100 million
rows, 74% of the CPU went to the aggregate, and its tables took 11 GB. QumirDB
now has two hash tables for the aggregate. One is laid out for tables that fit
in the cache, and the other for tables that do not. Every task starts with the
first one and moves to the second at run time, once its table grows past the
bound; the estimates only size the second table. Under the default `auto`,
**ClickBench (43 queries) went from 14.33 to 12.87 s, a ratio of 0.898 to
master**, and q32 alone to 0.40 and q09 to 0.70 of master. **TPC-H SF100 q18**
runs at 0.74 of master and **TPC-DS SF100 q78** at 0.85. The suites with small
GROUP BYs stayed where they were: TPC-H SF10 at 1.000 and TPC-DS SF10 at 0.991.
DISTINCT queries, which have no aggregate states, keep the old table and run at
master's level. The price is about 85 ms more JIT compile time on a cold cache
for ClickBench q32, because an aggregate that may move also compiles the row
kernels; a warm cache loads them.

The change came in five pull requests, split from the reference
[#361](https://github.com/QumirLabs/qumirdb/pull/361) (issue
[#352](https://github.com/QumirLabs/qumirdb/issues/352)), which stays open:

- [#363](https://github.com/QumirLabs/qumirdb/pull/363): the row table is named
  after rows and moves out of the join;
- [#366](https://github.com/QumirLabs/qumirdb/pull/366): the aggregate generator
  shares the per-row update and the group projection;
- [#369](https://github.com/QumirLabs/qumirdb/pull/369): the row layout in the
  aggregate table and the move from the swiss table (kernel);
- [#373](https://github.com/QumirLabs/qumirdb/pull/373): the planning, the
  `[aggregate] table` setting, the instrumentation and the regression suite;
- [#375](https://github.com/QumirLabs/qumirdb/pull/375): the documentation in
  docs/arch and this wiki.

The prototype and its microbenchmark are
[#353](https://github.com/QumirLabs/qumirdb/pull/353).

## The starting point: one table, two jobs

The aggregate used an open-addressing table with control bytes, probed one
group of slots at a time:

- `Ctrl` holds a 7-bit tag per slot;
- `Keys` holds the keys in slot order;
- `SlotId` maps a slot to a dense group number;
- `AggBuffers` holds one array per aggregate state, indexed by that number.

To update one input row, the table reads `Ctrl`, then `Keys`, then `SlotId`,
and then one buffer per state. Each read depends on the one before it. While
the table fits in the cache, this costs a few nanoseconds per row. Once it does
not, every step is a cache miss, and so is every state.

The join used to run on the same table. It moved to a new one in
[#296](https://github.com/QumirLabs/qumirdb/pull/296) (see
[QumirDB hash join speedup](Local-join-speedup)). That table is an arena of rows
plus a table of 8-byte entries: a 16-bit salt above a 48-bit row pointer. A
probe works on a whole batch in passes, so the misses of different rows overlap.
The probe went from 62–73 ns to 18–20 ns. The owner then asked whether the same
table would work for the aggregate.

## Step 1: would rows help the aggregate?

A group in the row layout is one row of the arena: the hash, the key, and then
every state of the group. One update touches one or two cache lines, against
three plus one per state in the old table. Richter, Alvarez and Dittrich compare
an array of structs with a structure of arrays for linear probing
([PVLDB 9(3), 2015, Section 7](https://doi.org/10.14778/2850583.2850585)). An
array of structs touches fewer cache lines while probe sequences are short,
because a successful probe finds the key and its value in one cache line where
a structure of arrays reads at least two. On a table of 2^27 slots (2 GB), far
larger than the caches, it was faster for insertions (by up to 50% at load 50%,
10% at load 90%) and for lookups at low load factors with few unsuccessful
lookups. The aggregate probes in that regime: its entries stay at most half
full, and every lookup finds its group or inserts it.

The aggregate is not a join, though:

- **Find-or-insert instead of build-then-probe.** Keys are unique, so there are
  no chains. But two rows of one batch can bring the same new key, and a
  multi-pass probe must not insert it twice.
- **Unknown size.** Growth has to be cheap. In the row layout only the 8-byte
  entries are rewritten; rows never move.
- **States of variable size** (string MIN/MAX) cannot live in a fixed row.
- **Partial and final aggregation:** every task keeps its own table, as before.

## Step 2: the prototype gave no single winner

The first microbenchmark ([#353](https://github.com/QumirLabs/qumirdb/pull/353))
ran both layouts on one thread with an `i64` key. The table shows nanoseconds
per input row; `×` is old/row, so above 1 the row layout is faster.

| groups | 1 state: old / row | × | 4 states: old / row | × |
|---|---|---|---|---|
| 1K | 1.72 / 3.23 | 0.53 | 2.62 / 3.71 | 0.71 |
| 64K | 2.47 / 6.63 | 0.37 | 5.32 / 7.33 | 0.73 |
| 1M | 9.57 / 12.56 | 0.76 | 21.93 / 15.28 | 1.44 |
| 4M | 18.98 / 17.79 | 1.07 | 38.30 / 20.01 | 1.91 |
| 16M | 25.69 / 19.43 | 1.32 | 48.32 / 21.64 | 2.23 |

- Outside the cache the cost of the row layout barely depends on the number of
  states: 19.4 ns with one state, 21.6 ns with four. The old table pays one more
  miss per state: 25.7 ns and 48.3 ns.
- Inside the cache the row layout is 1.4–2.7 times slower. Its passes over the
  batch pay off only when there are misses to overlap.

So neither layout is right for every query. Which one wins depends on the size
of the table and the number of states.

## Step 3: where ClickBench spends its time

Before writing the operator, we measured where it would pay off. ClickBench was
run on 100M rows with 18 workers. The column that matters is groups per task,
not groups in total, because every task builds its own table.

| query | groups / per task | states | aggregate share of CPU |
|---|---|---|---|
| q32 `WatchID, ClientIP` | 100M / 5.6M | 3 | 74% |
| q18 `UserID, minute, SearchPhrase` | 56M / 6.3M | 1 | 58% |
| q16 `UserID, SearchPhrase` | 24M / 2.7M | 1 | 44% |
| q33 `URL` | 18M / 2.0M | 1 | 37% |
| q15 `UserID` | 17.6M / 0.98M | 1 | 35% |
| q31 `WatchID, ClientIP`, filtered | 13M / 0.73M | 3 | 24% |
| q30 `SearchEngineID, ClientIP` | 5.7M / 0.32M | 3 | 20% |

From the prototype curve we expected about −0.7…0.9 s on the whole benchmark,
nearly all of it from q32. We also expected that q15 would get slower if it
took the row layout. The owner's answer was to choose the variant adaptively,
from the estimates.

## Step 4: the row layout in the aggregate

The arena, the entries and the lookup passes moved out of the join into a
shared `qdb/kernel/row_table.oz`, so the join and the aggregate load the same
functions. The aggregate adds `aggregation/aggregation_rows.oz`.

- **Row:** the hash, the key, then the state words in the same order as the
  old table's state buffers. Rows are 8-byte aligned; a row with an `i64` key
  and one state word is 24 bytes. A decimal key needs 16 bytes of alignment, so
  with one the key offset, the key stride of the lookup scratch and the row size
  are rounded up to 16.
- **Entries:** 8 bytes each, a 16-bit salt above a 48-bit row pointer. They use
  linear probing from the top bits of the mixed hash and are at most half full,
  which keeps the probe sequences short
  (Knuth, *The Art of Computer Programming*, vol. 3, section 6.4).

### Find-or-insert, per chunk of 2,048 rows

1. **Hash.** Generated code computes the key and the hash of every selected row.
2. **Seek.** Every row walks the entries to its first empty entry or salt match.
   The walks of many rows are independent, so their misses overlap. This is the
   group prefetching of Chen, Ailamaki, Gibbons and Mowry
   ([ICDE 2004](https://doi.org/10.1109/ICDE.2004.1319989)).
3. **Find or insert.** The row reads its entry again, because an earlier row of
   the chunk may have inserted there after the walk. Then:
   - if the salt matches, it compares keys;
   - if the entry is empty, it inserts its group there.

   Rows with equal keys walk the same entries, so the first of them inserts the
   group and the rest find it. A row whose candidate holds another key seeks
   again in the next round.
4. **Apply.** Every row is applied to its group with the same reducer code as
   in the old table, now working on the row's state words. The row that
   inserted a group starts it from zero.

### Growth and finalize

- **Growth.** Only a row at an empty entry can insert, and only one group, so
  the number of possible inserts in a round is known. When they could fill more
  than half of the entries, the entries are rebuilt from a scan of the arena
  (rows keep their hashes) and the pending rows seek again. Rows never move.
- **Finalize** is a scan of the arena.
- **Scope.** The row layout takes fixed-width keys (integers, dates, decimals,
  `f64`, booleans, alone or together, nullable or not) and fixed-width states
  (COUNT, SUM, MIN, MAX over numbers and booleans, and AVG built from them).
  A string key is a fixed-width handle in the row, with its bytes in the arena
  ([#386](https://github.com/QumirLabs/qumirdb/pull/386)); a string MIN/MAX
  state keeps the old table.

## Step 5: choosing, from estimates and at run time

### Which aggregate takes which table

How `AggregateMayUseRowLayout` and `PlanAggregateTable`
([planner_helpers.cpp](https://github.com/QumirLabs/qumirdb/blob/5c5a48e8e53e07871ef17c9bff2d92a6048cfefe/qdb/exec/planner_helpers.cpp))
and `BuildAggRowLayout`
([gen.cpp](https://github.com/QumirLabs/qumirdb/blob/5c5a48e8e53e07871ef17c9bff2d92a6048cfefe/qdb/kernel/gen.cpp))
treat each aggregate, master `5c5a48e8`. Terms:

- *Swiss*: the control-byte table above; *rows*: the row layout. The table is per
  task; every parallel task of one aggregate makes the same choice.
- *State words*: `S`, one 8-byte word per aggregate state buffer; a grouping
  without aggregate functions has none. *Row bytes* `R`: hash, key and `S` words,
  8-byte aligned (16 with a decimal key). A string key is a fixed-width handle in
  the row, with its bytes in the arena (since
  [#386](https://github.com/QumirLabs/qumirdb/pull/386)); a string state
  (`min`/`max` over strings) has no row form.
- *Bound* `G = 8 MiB / S^1.5 / R` (`AggregateRowLayoutMinGroups`): the groups from
  which rows are faster; 92,681 groups for an `i64` key with two state words.
- *Estimated groups*: the optimizer's group estimate of the aggregate divided by
  its partition count, capped by the groups that the 256 MiB byte budget of the
  swiss slots holds (`EstimateAggregateInitialCapacity`), so an overestimate
  ([#342](https://github.com/QumirLabs/qumirdb/issues/342)) cannot allocate more
  than a swiss table would have.
- The setting: `[aggregate] table = auto|swiss|row` (`TAggregateSettings::Table`,
  `EAggregateTableKind`; `--aggregate:table=row` on the command line of `qdb` and
  `test_reg`), described in the [Settings reference](Settings-reference#aggregate).

| SQL | Swiss | Rows | Rule |
|---|---|---|---|
| `SELECT k, sum(x), count(*) FROM t GROUP BY k` (fixed-width or string keys, fixed-width states) | `auto`: starts swiss with at most the slots whose 7/8 load holds `G` groups, and stays while the groups are below `G`; `swiss`: always | `auto`: moves at the growth that would pass `G` groups, with entries for `max(2 * moved groups, estimated groups)`; `row`: starts in rows with entries for the estimated groups | the kernels carry a row layout under `row`, and under `auto` when the aggregate has state words |
| `SELECT k, min(s), max(s) FROM t GROUP BY k` with a string `s` (a string state) | always | never | `BuildAggRowLayout` builds no layout for a string reducer, under every setting |
| `SELECT DISTINCT k1, k2 FROM t`, the dedup of `count(DISTINCT x)` or of an `IN` subquery (no aggregate functions, no state words) | `auto` and `swiss`: always, with master's sizing | `row`: starts in rows | rows save state reads; without states they save nothing, so `auto` keeps swiss |
| `SELECT sum(x) FROM t` (a global aggregate, no `GROUP BY`), and `GROUPING SETS` with the empty set `()` | always | never | the generated init seeds groups over an empty input (`EmptyInputGroups`); such kernels have no row layout |
| browser export | always | never | `plan_export` keeps every aggregate swiss |

Notes:

- The estimate never starts an `auto` task in rows. Its only use is to size the
  entries at the move. This is option B of the design discussion; option A, in the
  reference [#361](https://github.com/QumirLabs/qumirdb/pull/361), started a task
  in rows when its estimated groups were at least `G`, and a tenfold overestimate
  then left a small table in rows, where a table that fits in the cache costs up to
  twice as much per row. With B a wrong estimate costs at most a larger first
  allocation of the row entries, and that is capped.
- The move happens exactly when the swiss table would be rewritten anyway: a table
  that has to grow while it holds at least `G` groups moves its groups, in their
  dense order, into rows, and the rest of the batch continues there
  ([#342](https://github.com/QumirLabs/qumirdb/issues/342): TPC-DS q98 estimates
  141,573 groups and gets 15,070, so the choice is also made at run time). A table
  that is sized right does not rebuild its entries again. There is no way back; a
  small row table loses only 1–4 ns per row.
- Task labels name the table: `aggregate [swiss table, rows from G groups, sized
  for N]`, `aggregate [row table]` and `aggregate [swiss table]`. The scheduler
  diagnostics of `--verbose` print the setting as `aggregate_table=`.

### Where the bound comes from

We measured the bound with the real kernels, 18 tasks side by side, which is
how a parallel aggregate runs. The row layout wins:

| state words | from, `i64` key | table size there |
|---:|---:|---:|
| 1 | ~400K groups | 7–9 MiB |
| 2 | ~90K | ~3 MiB |
| 4 | ~30K | ~1.4 MiB |
| 8 | any size | — |

`8 MiB / S^1.5` gives 8, 2.8, 1.0 and 0.35 MiB.

This was the biggest surprise of the work. A task running alone keeps the old
table ahead until 1–8M groups. With 18 tasks the crossover drops to 0.1–0.35M,
because the tasks share the cache. The single-thread prototype had pointed to a
bound ten times too high.

## Settings and diagnostics

The setting and the table it selects are in
[the table above](#which-aggregate-takes-which-table): `[aggregate] table =
auto|swiss|row`. `AggregateMayUseRowLayout` decides `spec.AggregateRowLayout`, the
gate of the kernels: set under `row`, and under `auto` for an aggregate with state
words; a string state or groups over an empty input leave the kernels without a
row layout under every setting.

**Diagnostics**

- The task labels and `--verbose` output are listed under the table.
- The operator instrumentation (`--instrumentation`) prints
  `hash_row_layout_tasks`, the number of tasks whose table is in rows at the end,
  row joins included. See [Operator instrumentation](Operator-instrumentation).

**Tests and benchmarks**

- The regression suite `aggregate_row_layout` crosses `G` with SQL, including
  `estimated_groups.sql`, where the move is sized from the estimate. See
  [SQL regression tests](SQL-regression-tests#run-options) for running the whole
  suite with `--aggregate:table=row`.
- The microbenchmark behind the bound is `DISABLED_LayoutMicrobenchmark` in
  `test_aggregate_table`, a Release build:

  ```sh
  build/test/test_aggregate_table --gtest_also_run_disabled_tests \
    --gtest_filter='*LayoutMicrobenchmark*' --bench-tasks=18 --bench-max-groups=16777216
  ```

  `--bench-tasks=N` runs N tasks side by side (default 1), and
  `--bench-max-groups=N` stops at N groups per task (default 16 Mi).

## Results

The final comparison is that of [#373](https://github.com/QumirLabs/qumirdb/pull/373):
master and the PR as separate binaries, the PR with `[aggregate] table` set to
`auto`, `swiss` and `row`. The machine was an Apple M5 Pro with 18 workers, a
warm JIT cache for each binary and setting, rounds interleaved after one
warm-up, and the cells are medians. Ratios are to master; the focus queries ran
7 rounds, the full suites and SF100 3.

| | master, s | `auto`, s | ratio |
|---|---:|---:|---:|
| ClickBench, all 43 queries | 14.33 | 12.87 | 0.898 |
| ClickBench q32 | 1.696 | 0.675 | 0.40 |
| ClickBench q09 | 0.461 | 0.323 | 0.70 |
| ClickBench q31 | 0.362 | 0.266 | 0.73 |
| ClickBench q30 | 0.308 | 0.236 | 0.77 |
| TPC-DS SF10 q78 | 0.623 | 0.560 | 0.90 |
| TPC-H SF10, all 22 queries | 3.94 | 3.94 | 1.000 |
| TPC-DS SF10, all 103 queries | 23.86 | 23.65 | 0.991 |
| TPC-H SF100 q18 | 2.955 | 2.201 | 0.74 |
| TPC-DS SF100 q78 | 11.714 | 10.011 | 0.85 |

- **q32** gained 1.0 s. Its CPU fell from 28.4 to 10.8 s and its peak RSS from
  16.1 to 13.9 GiB. Its 18 tasks hold 5.6M groups each.
- **`swiss`** is at master's level (0.995 on ClickBench), and **`row`** equals
  `auto` on the suites, so the move costs nothing measurable.
- **q16, q18 and q33** group by strings, keep the old table and did not move.
- **DISTINCT queries** (ClickBench q04, q05, q08, q10, q11, q13, q14, q22, q23
  and TPC-DS q16, q38, q87, q94, q95) are at master's level, 0.93 to 1.03.
  They have no state words and stay swiss.
- **No query** of the full suites is slower than master by more than 5% and
  10 ms under `auto` or `swiss`.
- **Compile time** on a cold JIT cache: ClickBench q32 takes 0.500 s of LLVM
  against 0.416 s on master, about 85 ms for the row kernels. TPC-DS q74 does not
  change.
- **Results** are equal to master's, apart from row order under a partial
  ORDER BY and ties under LIMIT. TPC-DS q49 differs under `row` only, because
  master computes it wrongly through
  [#163](https://github.com/QumirLabs/qumirdb/issues/163).

## What we learned

- **Measure the bound the way the operator runs.** One thread on an idle
  machine has the whole cache. 18 tasks share it, and the crossover moves by an
  order of magnitude.
- **Choose late as well as early.** An estimate is enough to start well. The
  move at the next rehash fixes underestimates for free, because the table is
  rewritten anyway.
- **JIT code placement can move unrelated code.** A first version split an
  instrumentation helper into two functions. The window stage of TPC-DS q67 got
  30% slower on the same input, although it never calls them. Keeping one
  function brought q67 back.

## Next steps

- Scale the bound with the number of tasks that share the cache.
- A lower load for small row tables: at 8K–64K groups, 3.8 ns per row at load
  1/4 against 5.8 ns at load 1/2.
- String states in rows (string keys came with [#386](https://github.com/QumirLabs/qumirdb/pull/386)).

## References

- D. E. Knuth. The Art of Computer Programming, vol. 3: Sorting and Searching,
  2nd ed., section 6.4. Addison-Wesley, 1998.

- K. Richter, V. Alvarez, J. Dittrich. A seven-dimensional analysis of hashing
  methods and its implications on query processing. PVLDB 9(3), 2015.
  https://doi.org/10.14778/2850583.2850585
- S. Chen, A. Ailamaki, P. B. Gibbons, T. C. Mowry. Improving hash join
  performance through prefetching. ICDE 2004.
  https://doi.org/10.1109/ICDE.2004.1319989
