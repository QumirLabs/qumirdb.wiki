# Top-sort prototype kernel (history)

[`qdb/kernel/sort/top_sort.oz`](https://github.com/QumirLabs/qumirdb/blob/ee0899e6b044d22d998f8f3856a84c66dfbe2478/qdb/kernel/sort/top_sort.oz) is the first top-N kernel: a merge of the kept rows with a sorted batch for one key column. No product code loaded it: only the test `SortTopSortOz.MergesAndGathersMultipleColumns` in `test/test_sort.cpp` did. It was deleted from the repository in PR [#1005](https://github.com/QumirLabs/qumirdb/pull/1005), so it is kept here. The product runs the same merge from C++-generated code: `BuildTopSortTempBeforeStateAst` and `BuildTopSortMergePicksAst` in `qdb/kernel/compiler.cpp` build `qdb_top_sort_temp_before_state` and `qdb_top_sort_merge_picks`, `BuildTopSortUpdateAst` builds the entry `sort_update`, and `qdb_top_sort_add` in `qdb/kernel/state/sort.oz` calls it (state of [`ee0899e6`](https://github.com/QumirLabs/qumirdb/commit/ee0899e6b044d22d998f8f3856a84c66dfbe2478), PR #990).

## How it works

Terms: the *state* is the sorted rows the top-N keeps so far (at most `limit`). The *batch* is a new input, with its row indices (`temp_indices`) already sorted by the key, stable. A *pick* is one output position: `pick_src` is 0 for a state row and 1 for a batch row, and `pick_idx` is the row index in that source.

- `top_sort_merge_picks` merges the two sorted lists, left to right, until `limit` picks are written. When one list is empty it takes from the other. Otherwise it takes the batch row only if `top_sort_temp_before_state` is true: the batch key is strictly less than the state key (strictly greater with `desc`). On a tie the state row wins, so earlier rows stay before later ones. It returns the number of picks.
- `top_sort_gather_column` copies one column into the new state by the picks. The caller runs it once per column.

Example, ascending, `limit = 4`, state keys `[1, 4, 8, 10]`, batch keys `[6, 3, 12, 0, 4]`. The sorted batch indices are `[3, 1, 4, 0, 2]` (keys 0, 3, 4, 6, 12).

| out | state head | batch head | pick | `pick_src`, `pick_idx` |
|---|---|---|---|---|
| 0 | 1 | 0 | batch (0 < 1) | 1, 3 |
| 1 | 1 | 3 | state (3 < 1 is false) | 0, 0 |
| 2 | 4 | 3 | batch (3 < 4) | 1, 1 |
| 3 | 4 | 4 | state, tie | 0, 1 |

The output keys are `[0, 1, 3, 4]`, `pick_src = [1, 0, 1, 0]`, `pick_idx = [3, 0, 1, 1]`. These are the numbers of the test.

## Timeline

Dates are commit dates. The commits of the first days have no message body; the "why" column is empty where no source gives a reason.

| Date | Commit or PR | What changed | Why |
|---|---|---|---|
| 2026-06-27 | [`28048525`](https://github.com/QumirLabs/qumirdb/commit/28048525), [`1e390acc`](https://github.com/QumirLabs/qumirdb/commit/1e390acc) | A C++ top-sort prototype in `test/test_sort.cpp`: merge of the state and a radix-sorted batch into picks, then a gather; the second commit gathers several columns. | |
| 2026-06-27 | [`cb779b25`](https://github.com/QumirLabs/qumirdb/commit/cb779b25), [`50ef0fa3`](https://github.com/QumirLabs/qumirdb/commit/50ef0fa3) | `top_sort.oz` is added in the second commit (the first one adds its test, which loads the file). The same commit adds the `top-sort` operator and the `ApplyTopSort` pass (`qdb/plan/passes/top_sort.cpp`): `limit(sort(x))` without an offset becomes `top-sort(x)`. | |
| 2026-06-27 | [`7fc4ef2a`](https://github.com/QumirLabs/qumirdb/commit/7fc4ef2a), [`d0250803`](https://github.com/QumirLabs/qumirdb/commit/d0250803) | The physical top-sort in `qdb/exec/sort_exec.cpp`. It sorts each batch with the radix kernel, and the merge and the gather are host C++ (`TTopSortPick`). `top_sort.oz` is not loaded by it. | |
| 2026-07-02 | [`3d9b0420`](https://github.com/QumirLabs/qumirdb/commit/3d9b0420) | "Add partitioned top-sort with merge and final limit" (the scheduler plan lowering). | |
| 2026-07-07 | [`29bc33d7`](https://github.com/QumirLabs/qumirdb/commit/29bc33d7) | Sort and top-sort in the browser runtime (`plan_export.cpp`, `browser_runtime.js`). | |
| 2026-07-08 | [`7b8797fb`](https://github.com/QumirLabs/qumirdb/commit/7b8797fb) | "Remove rowsets dispatching for sort/top-sort kernel inputs": the commit adds `sort_rowids.oz` and `sort_strings.oz` and changes `sort_exec.cpp`, `compiler.cpp` and the browser runtime. | |
| 2026-07-09 | [`16fbcfe6`](https://github.com/QumirLabs/qumirdb/commit/16fbcfe6) | "Move all sort/top-sort logic to kernels". `compiler.cpp` builds the top-sort program per query: entry `qdb_top_sort_update` sorts the batch with the radix cascade, merges it with the state and writes `pick_src` and `pick_idx`. The merge compares the key columns of the row sets, so any key list works; the keys get `Desc` and `NullsFirst`. From here `top_sort.oz` has no user besides its test. | |
| 2026-07-17 | [`bdb07e6b`](https://github.com/QumirLabs/qumirdb/commit/bdb07e6b) | Only the template syntax of `top_sort.oz` changes (`<named Key (template)>` becomes `[Key]`), with a Qumir bump. | |
| 2026-08-30 | [`14365341`](https://github.com/QumirLabs/qumirdb/commit/14365341), [`985f2240`](https://github.com/QumirLabs/qumirdb/commit/985f2240), [`2dc6071a`](https://github.com/QumirLabs/qumirdb/commit/2dc6071a), [`7574fd75`](https://github.com/QumirLabs/qumirdb/commit/7574fd75), [`b53f0672`](https://github.com/QumirLabs/qumirdb/commit/b53f0672) | `qdb/kernel/sort/heap.oz` and its `heap_top_k`, a row-id heap comparator, the Top-K kernel, then "Enable heap Top-K kernel": the top-sort uses the heap when `limit <= 1024` and `limit <= rows / 4`, and skips the batch sort. The last commit fixes the browser path. | The code comment: the heap repairs ten levels or less and discards at least 75% of the batch; "radix remains the safer path for a large K". |
| 2026-10-29 | [#383](https://github.com/QumirLabs/qumirdb/pull/383), [`0725f69e`](https://github.com/QumirLabs/qumirdb/commit/0725f69e) | `limit(sort(x), n, m)` becomes `limit(top-sort(x, n + m), n, m)`, so a query with OFFSET is bounded too. | PR text: ClickBench q39 (`LIMIT 10 OFFSET 1000`) sorted all 426,328 groups; q39 went from 0.194 s to 0.072 s. |
| 2026-11-27 | [#755](https://github.com/QumirLabs/qumirdb/pull/755), [`5dcb7d27`](https://github.com/QumirLabs/qumirdb/commit/5dcb7d27) | The float order: every NaN above `+inf`, `-0` equal to `+0`. The generated top-N comparator (`AppendSortLessBody`) follows it. | PR text: before, `<` alone made a NaN a peer of every value, so top-N lost NaN rows. |
| 2026-11-27 | [#763](https://github.com/QumirLabs/qumirdb/pull/763), [`e91aa528`](https://github.com/QumirLabs/qumirdb/commit/e91aa528) | The radix sort of a batch works on (key, row id) pairs for every fixed-width key; passes that move nothing are skipped. | PR text: `ORDER BY` a BIGINT was 3.6 times slower than a DOUBLE after #755. See [Sort implementation](Sort-implementation). |
| 2026-12-05 | [`732e79c7`](https://github.com/QumirLabs/qumirdb/commit/732e79c7) | The C++ prototype tests are removed from `test/test_sort.cpp`; the test of `top_sort.oz` stays. See [Prototype tests (history)](Prototype-tests-history). | Its title: they "exercised only test-local code". |
| 2026-12-12 | [#990](https://github.com/QumirLabs/qumirdb/pull/990), [`afc5f369`](https://github.com/QumirLabs/qumirdb/commit/afc5f369) | The sort and top-sort stages run on the #298 kernel ABI. `TTopSortProcessor::Add` becomes `qdb_top_sort_add` in `qdb/kernel/state/sort.oz` (the heap or radix choice, the merge, freeing the replaced rows). `CompileTopSort`, `CompileHeapTopK` and the dispatch structs are deleted. | PR text: part of #298; one program per stage replaces three. |
| 2026-12-12 | [#1005](https://github.com/QumirLabs/qumirdb/pull/1005), [`9a5e4e25`](https://github.com/QumirLabs/qumirdb/commit/9a5e4e25) | `top_sort.oz` and its test are deleted. See also [Radix sort kernels (history)](Radix-sort-history). | PR text: only tests used it. |

## What is left of the prototype, what is different

| Topic | Prototype `top_sort.oz` | Today |
|---|---|---|
| Merge | two cursors, strict "batch before state" test, state wins ties, stops at `limit` | the same in `qdb_top_sort_merge_picks` |
| Picks | `pick_src` (u8) and `pick_idx` (u32) | the same arrays |
| Keys | one key column, passed as an array of `Key`; the batch is read through `temp_indices` | any number of key columns; the compare reads the key columns of the state and the batch row sets by row; the batch is a list of packed row ids (`batch << 32 \| row`, the low 32 bits are the row) |
| Types | any `Key` with `<` and `>` (a template) | the types of the query keys, in code generated for the query |
| Direction, NULLS | `desc` flag only; no NULLs | `Desc` and `NullsFirst` per key, nullable keys |
| Floats | plain `<` | NaN and `-0` order of #755 |
| Strings | not handled | the generated comparator reads string keys as `StringView`; the batch is sorted by the string radix sort (`sort_string_rowids`) |
| Gather | `top_sort_gather_column`, one call per column | the picks are written as row ids and `sort_materialize_row_ids` builds the new state from the state and the batch row sets |
| Heap path | none | `heap_top_k` keeps the `limit` first rows of a large batch and the batch is not radix sorted before the merge |

## Last version of the file

[Permalink to the file at `ee0899e6`](https://github.com/QumirLabs/qumirdb/blob/ee0899e6b044d22d998f8f3856a84c66dfbe2478/qdb/kernel/sort/top_sort.oz). It is the same text as in the first commit, except the template syntax.

```lisp
(block
  (pragma language overloads)

  (fun top_sort_temp_before_state [Key]
       ((var state_key Key)
        (var temp_key Key)
        (var desc bool)) -> bool
    (block
      (if desc
        (block
          (return (> temp_key state_key)))
        (block
          (return (< temp_key state_key))))))

  (fun top_sort_merge_picks [Key]
       ((var state_keys <ptr Key>)
        (var state_n i64)
        (var temp_keys <ptr Key>)
        (var temp_indices <ptr u32>)
        (var temp_n i64)
        (var pick_src <ptr u8>)
        (var pick_idx <ptr u32>)
        (var limit i64)
        (var desc bool)) -> i64
    (block
      (var left = (: 0 i64))
      (var right = (: 0 i64))
      (var out = (: 0 i64))
      (while (&& (< out limit) (|| (< left state_n) (< right temp_n)))
        (block
          (if (== right temp_n)
            (block
              (= pick_src [out] (: 0 u8))
              (= pick_idx [out] (cast left u32))
              (= left (+ left (: 1 i64))))
            (block
              (if (== left state_n)
                (block
                  (= pick_src [out] (: 1 u8))
                  (= pick_idx [out] (index temp_indices right))
                  (= right (+ right (: 1 i64))))
                (block
                  (var temp_index = (index temp_indices right))
                  (if (call top_sort_temp_before_state
                        (index state_keys left)
                        (index temp_keys (cast temp_index i64))
                        desc)
                    (block
                      (= pick_src [out] (: 1 u8))
                      (= pick_idx [out] temp_index)
                      (= right (+ right (: 1 i64))))
                    (block
                      (= pick_src [out] (: 0 u8))
                      (= pick_idx [out] (cast left u32))
                      (= left (+ left (: 1 i64)))))))))
          (= out (+ out (: 1 i64)))))
      (return out)))

  (fun top_sort_gather_column [Value]
       ((var state_values <ptr Value>)
        (var temp_values <ptr Value>)
        (var pick_src <ptr u8>)
        (var pick_idx <ptr u32>)
        (var out_values <ptr Value>)
        (var n i64))
    (block
      (var i = (: 0 i64))
      (while (< i n)
        (block
          (var idx = (cast (index pick_idx i) i64))
          (if (== (index pick_src i) (: 0 u8))
            (block
              (= out_values [i] (index state_values idx)))
            (block
              (= out_values [i] (index temp_values idx))))
          (= i (+ i (: 1 i64)))))))
)
```
