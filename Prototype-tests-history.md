# Prototype tests (history)

Four test files in `test/` exercised C++ prototypes that lived inside the test file itself. They included no `qdb/` header, so a regression in the product could not fail them. The owner decided to move them to history: the code was deleted from `test/` in the PR that adds this page, and each file stays one click away at its last commit, `ae5cc9ec` on `master`. None of them recorded measured numbers in code or comments.

| Prototype | Explored | Product today | Code |
|---|---|---|---|
| Join and aggregate tables | two hash tables as plain C++, each following its kernel step by step | `qdb/kernel/join/join_table.oz`, `join_rows.oz`, `qdb/kernel/row_table.oz`, `qdb/kernel/aggregation/robin_hood_dual_key.oz`, `swiss_group.oz`, `aggregation_hashtable_generic.oz`; `qdb/exec/join_exec.cpp`, `row_join_exec.cpp`, `aggregate_exec.cpp` | [test_join.cpp](https://github.com/QumirLabs/qumirdb/blob/ae5cc9ece3b49b8ac11cbd10920215904771c65d/test/test_join.cpp) (2094 lines) |
| Window frame | a sliding sum over a sorted frame | `qdb/kernel/sort/window.oz`, `window_range.oz`, `window_carry.oz`; `qdb/exec/window_exec.cpp` | [test_window.cpp](https://github.com/QumirLabs/qumirdb/blob/ae5cc9ece3b49b8ac11cbd10920215904771c65d/test/test_window.cpp) (163 lines) |
| Scheduler | a task graph with queue connections and a threaded scheduler | `qdb/scheduler/graph.cpp`, `impl/single_threaded_scheduler.cpp`, `impl/threaded_scheduler.cpp`, `utils/spsc.h`, `utils/mpmc.h`, `connections/local.cpp` | [test_scheduler.cpp](https://github.com/QumirLabs/qumirdb/blob/ae5cc9ece3b49b8ac11cbd10920215904771c65d/test/test_scheduler.cpp) (1169 lines) |
| Radix sort | LSD radix sort of row ids by 8-bit digits, and a top-N merge | `qdb/kernel/sort/radix.oz`, `top_sort.oz`, `sort_strings.oz` | [test_sort.cpp](https://github.com/QumirLabs/qumirdb/blob/ae5cc9ece3b49b8ac11cbd10920215904771c65d/test/test_sort.cpp), `SortTest.*` and local helpers (about 300 lines) |

## Join and aggregate tables

The file begins with a nested-loop oracle and a symmetric join over `std::unordered_map`, the first shape of the join. The later part, written once the kernels existed, holds four C++ tables:

- `TSwissJoinTable`: the table of the symmetric join, a swiss table of distinct keys (control bytes, groups of 8 slots matched by SWAR, triangular probe, load 7/8) with a growing bucket of row ids per key.
- `TRowJoinTable`: the row join table of a fixed build side. One 8-byte entry per slot holds a 16-bit salt above a 48-bit row pointer; the table is at most half full, and a probe costs about two cache lines for a hit and one for a miss. The hash is mixed by a Fibonacci multiply because the shuffle routes rows by the low bits. Probing runs in three passes so that the cache misses of different rows overlap.
- `TSwissAggregateTable` and `TRowAggregateTable`: the same two layouts for GROUP BY, with the aggregate states at the probe slot or inside the group row. This is the study behind [Adaptive aggregate hash table](Adaptive-aggregate-hash-table).

Tests compared each table with the oracle on random, hot, distinct and salt-colliding keys. `DISABLED_Microbenchmark` and `DISABLED_AggregateMicrobenchmark` printed build, probe and update cost per row; they never ran under ctest and the file keeps no results. The salted pointer table is described in [Local-join-speedup](Local-join-speedup), the join kernels in [Join-implementation](Join-implementation), the aggregate layouts in [Aggregation-implementation](Aggregation-implementation).

## Window frame

Three tests (`Window.Basic`, `Sorted`, `Partitioned`) applied a windowed sum with a frame `[i-5, i+5]` to random int32 columns, optionally sorted and partitioned, and printed the rows to `std::cerr`. They had no assertions. The product tests are `test_window_plan`, `test_window_exec` and the regression suites; see [Window-parallelism](Window-parallelism).

## Scheduler

An early design sketch of the dataflow engine, with a comment that its `IRuntimeNode` "is not IRuntimeNode from qdb":

- connections between output and input ports: `TOneToOne`, `TGather`, `TMerge` (inputs are sorted) and `THashShuffle`;
- `TSPSC` and `TMPMCQueue` as the queues, `TGraph` for edges and node readiness;
- `TScheduler` (one thread) and `TThreadedScheduler`, with scan, filter and printer nodes and three tests (`Basic`, `Async`, `AsyncThreads`).

The product replaced each piece: ports and connections in `qdb/scheduler/port.h`, `connection.h` and `connections/`, the graph in `graph.h`, the schedulers in `impl/`. See [Scheduler-implementation](Scheduler-implementation).

## Radix sort

`SortTest.*` kept a C++ LSD radix sort (`CountSort`, `RadixSort`, `RadixSortIndices`): 8-bit digits, a counting pass per digit, and an order-preserving key for signed and floating-point values. The \`RowSet\` test sorts three columns by sorting the indices one column at a time, from the last column to the first, which relies on the sort being stable. `TopSort` tests merged a sorted state with a radix-sorted batch by a pick list (source, index), the idea of `top_sort.oz`.

The product-driving tests `SortRadixOz`, `SortStringsOz` and `SortTopSortOz` stay in `test/test_sort.cpp`, with the small key helpers they compare against. See [Sort-implementation](Sort-implementation).
