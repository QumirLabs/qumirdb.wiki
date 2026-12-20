# Radix sort kernels (history)

Two pieces of radix sort code were deleted in PR [#1005](https://github.com/QumirLabs/qumirdb/pull/1005) (commit [`9a5e4e25`](https://github.com/QumirLabs/qumirdb/commit/9a5e4e251a81096f07f0dc3bcaa6853a9652ef17)). The last state that has them is its parent, [`5d78aa05`](https://github.com/QumirLabs/qumirdb/commit/5d78aa05e3212298353c27e17220062348c345d0). No product code called either of them. The wrappers had no caller at all (PR text), and the string file was loaded only by tests.

| What | Status |
|---|---|
| `qdb/kernel/sort/radix.oz` | **Not deleted.** Only its three wrappers `radix_sort(n, values, desc)`, `radix_sort(n, values)` and `radix_sort_desc` are gone. They sorted an array of values in place and carry the comment "do not use in hot path". Commit [`e4811af0`](https://github.com/QumirLabs/qumirdb/commit/e4811af0) added them; no other commit before #1005 calls them. |
| `qdb/kernel/sort/sort_strings.oz` (509 lines) | **Deleted completely.** It is the string sort: pairs of an 8-byte big-endian prefix and a row, a stable LSD radix sort over the prefix, then a tie-break of runs with equal prefixes by insertion sort and a bottom-up merge sort. It has a nullable form. |

What is left of `radix.oz` is in use today: `qumir_radix_key` and `qumir_radix_digit` are called from `sort_rowids.oz`, and `radix_sort_indices` is called from `rf_keys_sort_unique` in `qdb/kernel/join/runtime_filter.oz`. The product string sort is `sort_string_rowids` and `sort_string_rowids_nullable` in `qdb/kernel/sort/sort_rowids.oz`. How the sorts work today is on [Sort implementation](Sort-implementation). The first top-N merge kernel has its own page, [Top-sort history](Top-sort-history). The test-only C++ prototypes of the same sorts are in [Prototype tests (history)](Prototype-tests-history).

## How it works

Terms: a *digit* is one byte of the key (8 bits), so a 64-bit key has 8 digits. A *bucket* is one of the 256 values of a digit. A *pass* sorts the rows by one digit. LSD (least significant digit first) means the passes go from the lowest digit to the highest. A pass is *stable* when rows with the same digit keep their order.

### Key transformation

The passes compare unsigned bytes, so every value first becomes an unsigned key that orders like the value. This is `qumir_radix_key` in `radix.oz`:

| Type | Key | Why it orders right |
|---|---|---|
| unsigned integers | the value | already ordered |
| signed integers | the bits with the sign bit flipped (`^ 1 << 31` for `i32`) | negative numbers get keys below the keys of positive ones, and inside each half the order is the same |
| `f64`, `f32` (today) | a NaN of any sign or payload gives all ones. `-0` gives the bits of `+0`. Then, if the sign bit is set, all bits are flipped, otherwise only the sign bit | negative floats have bits that order in reverse, so all bits are flipped. Positive ones order as they are, so only the sign bit is set |
| `f64`, `f32` (before #755) | the same flips, without the NaN and `-0` cases | a NaN ordered by its bits, so a NaN with the sign bit set came before `-inf`, and `-0` came before `+0` |

Keys of `f64` (computed with the code above):

| Value | Key |
|---|---|
| `-inf` | `0x000fffffffffffff` |
| `-1.5` | `0x4007ffffffffffff` |
| `-0.0` and `+0.0` | `0x8000000000000000` |
| `1.5` | `0xbff8000000000000` |
| `+inf` | `0xfff0000000000000` |
| NaN, with either sign | `0xffffffffffffffff` |

### One counting pass

`radix_count_sort_indices` sorts an array of row indices by one digit of the key of `values[row]`:

1. Count the rows in each of the 256 buckets. With `desc` the bucket is `255 - digit`.
2. Turn the counts into running sums. Now `counts[b]` is the end of bucket `b` in the output.
3. Walk the rows from the last to the first. Put each row at `--counts[bucket]` in `work`. The last row of a bucket gets the last place, so equal digits keep their order.
4. Copy `work` back to `indices`.

`radix_sort_indices` runs this pass for digit 0, 8, 16 and so on, while `digit < key_bits`. The caller gives `key_bits` (`radix_sort` gave 64 for every type).

LSD needs stable passes. The last pass sorts by the highest digit only. Rows with the same highest digit must come out in the order the earlier passes gave them, and that order is the order by the lower digits. With an unstable pass this order is lost, and the result is not sorted.

### Example: `i32` values

Values `[261, 5, -3, 5, -300]` (rows 0 to 4). Their keys are `0x80000105`, `0x80000005`, `0x7ffffffd`, `0x80000005`, `0x7ffffed4`. The prototype runs all four passes. Each line is the row order after the pass:

| Pass (bits) | Digit of rows 0..4 | Row order after the pass | Values |
|---|---|---|---|
| 0 to 7 | `05 05 fd 05 d4` | 0, 1, 3, 4, 2 | 261, 5, 5, -300, -3 |
| 8 to 15 | `01 00 ff 00 fe` | 1, 3, 0, 4, 2 | 5, 5, 261, -300, -3 |
| 16 to 23 | `00 00 ff 00 ff` | 1, 3, 0, 4, 2 | no change |
| 24 to 31 | `80 80 7f 80 7f` | 4, 2, 1, 3, 0 | -300, -3, 5, 5, 261 |

The two 5s (rows 1 and 3) stay in input order in every pass. The third pass moves nothing, but the prototype still does it. Skipping such passes came later (#763).

### Strings

A string cannot be cut into equal digits, so the sort first orders by a fixed-size prefix and then settles the ties.

1. **Prefix.** For each row, `sv_make_prefix` builds a `u64` from the first 8 bytes of the string, first byte highest (big-endian). A shorter string is padded with zero bytes on the right. The order of two prefixes as numbers is the order of the 8 bytes. The pair `{prefix, row}` takes two `u64` words (16 bytes).
2. **Radix over the prefix.** `sv_pair_count_pass` is the counting pass above, but on the prefix of each pair, and it moves the whole pair. Eight passes (digits 0 to 56) sort the pairs by prefix, stable.
3. **Tie-break.** Rows with the same prefix are still in input order. `sv_pair_tiebreak_runs` finds each run of equal prefixes and sorts it by the full strings with `sv_pair_merge_range`: runs of at most 32 pairs by insertion sort, longer ones by insertion sort of blocks of 32 and then a bottom-up merge sort (the width of the merged blocks doubles). Both are stable, and the compare (`sv_sort_compare`) is a byte compare and then the lengths. A string that is longer than 8 bytes and has the same prefix as another one is decided here. So are `a` and `a\0`, which have the same prefix.
4. The entry copies the rows of the pairs to `indices`.

The nullable form uses 257 buckets, so NULL rows get bucket 0 (NULLS FIRST) or 256 and the radix passes put them at the chosen end. The tie-break then runs only on the part of the pairs that holds valid rows.

**Memory.** The pairs need two arrays of `16 * n` bytes: one for the pairs and one that is the scratch of the radix passes and of the merge sort. So `work` must hold `32 * n` bytes (the comment of the file says it; numeric keys needed `4 * n`). For 20 million rows this is 640 MB (32 bytes times 20 million).

### Example: strings

Strings: row 0 `banana`, 1 `apple`, 2 `applesauce-tart`, 3 `apple`, 4 `` (empty), 5 `applesauce-pie`.

| Row | String | Prefix (hex) |
|---|---|---|
| 0 | `banana` | `62616e616e610000` |
| 1 | `apple` | `6170706c65000000` |
| 2 | `applesauce-tart` | `6170706c65736175` (`applesau`) |
| 3 | `apple` | `6170706c65000000` |
| 4 | empty | `0000000000000000` |
| 5 | `applesauce-pie` | `6170706c65736175` (`applesau`) |

After the 8 radix passes the rows are `4, 1, 3, 2, 5, 0`. Rows 1 and 3 have the same string, and rows 2 and 5 have the same prefix, in input order. The tie-break takes the runs `[1, 3]` and `[2, 5]`. The first stays as it is. The second becomes `[5, 2]`, because `applesauce-pie` is below `applesauce-tart`. The result is `4, 1, 3, 5, 2, 0`. For 6 rows `work` holds 192 bytes.

## Timeline

Dates are commit dates. Many commits of the first days have no message body; the "why" column is empty where no commit message, PR text or code comment gives a reason.

| Date | Commit or PR | What changed | Why |
|---|---|---|---|
| 2026-06-27 | [`2c921ceb`](https://github.com/QumirLabs/qumirdb/commit/2c921ceb) | "Work on sort kernels": `radix.oz` (118 lines: `qumir_radix_key` for the integer types and `f64` with the plain sign flip, `qumir_radix_digit`, `radix_count_sort_indices`, `radix_sort_indices`), `radix_wrappers.oz` (74 lines) and the tests in `test/test_sort.cpp`. | |
| 2026-06-27 | [`475ec7f1`](https://github.com/QumirLabs/qumirdb/commit/475ec7f1), [`ded1de93`](https://github.com/QumirLabs/qumirdb/commit/ded1de93), [`2b59c330`](https://github.com/QumirLabs/qumirdb/commit/2b59c330) | "Sort runtime node compiler", "Sort for composite keys" (`compiler.cpp` builds one program that sorts by several key columns) and "Nullable sort" (adds `radix_nullable.oz` with `radix_sort_indices_nullable`). | |
| 2026-06-27 | [`e4811af0`](https://github.com/QumirLabs/qumirdb/commit/e4811af0) | "Add simple helper for radix sort": the three wrappers `radix_sort`, `radix_sort` with `desc` and `radix_sort_desc` are added to `radix.oz`, marked "do not use in hot path". | |
| 2026-06-30 | [`71cea46c`](https://github.com/QumirLabs/qumirdb/commit/71cea46c), [`99eb6c96`](https://github.com/QumirLabs/qumirdb/commit/99eb6c96) | "Remove radix sort wrapper kernels": `radix_wrappers.oz` (101 lines) is deleted and `test_sort.cpp` changes (89 lines added, 112 removed). The next commit removes the unused single-key radix path from `compiler.cpp`. The three wrappers of `radix.oz` stay. | |
| 2026-07-08 | [`d1a2fd11`](https://github.com/QumirLabs/qumirdb/commit/d1a2fd11), [`2ca82d40`](https://github.com/QumirLabs/qumirdb/commit/2ca82d40) | "Sort strings prototypes" and "Sort strings prototype": the C++ string sort in `test/test_sort.cpp`. The first commit adds `MakePrefix`, the second adds the stable insertion sort and the merge sort (`StableInsertionSort`, `MergeSort`) for the runs of equal prefixes. | |
| 2026-07-08 | [`7b8797fb`](https://github.com/QumirLabs/qumirdb/commit/7b8797fb) | "Remove rowsets dispatching for sort/top-sort kernel inputs": adds `sort_rowids.oz` (855 lines, with `sort_string_rowids`) and `sort_strings.oz` (509 lines, same algorithm on a column descriptor). `compiler.cpp` now loads `radix.oz` and `sort_rowids.oz` and calls `sort_*_rowids` for every key; it does not call `radix_sort_indices` or load `radix_nullable.oz` any more. `sort_strings.oz` is loaded only by `test_sort.cpp` from this commit on. The header of the file says: "Algorithm (see the C++ prototype in test/test_sort.cpp)". | |
| 2026-07-17 | [`bdb07e6b`](https://github.com/QumirLabs/qumirdb/commit/bdb07e6b) | "Bump qumir": the template syntax of `radix.oz`, `radix_nullable.oz` and `sort_rowids.oz` changes (`<named Value (template)>` becomes `[Value]`). `sort_strings.oz` has no template and is not touched. | |
| 2026-07-22, 2026-08-21 | [`d57346fe`](https://github.com/QumirLabs/qumirdb/commit/d57346fe), [`2bc56dfb`](https://github.com/QumirLabs/qumirdb/commit/2bc56dfb) | "Add sort for bigint": `sort_binint_rowids` for 128-bit decimals, radix passes by the low word first, then by the high word. Later "Switch decimal to internal i128 qumir type" changes how its two halves are read. | |
| 2026-10-13 | [#73](https://github.com/QumirLabs/qumirdb/pull/73), [`e0ed6768`](https://github.com/QumirLabs/qumirdb/commit/e0ed6768) | "Move runtime filter content operations into oz kernels": `rf_keys_sort_unique` in `join/runtime_filter.oz` calls `radix_sort_indices` on `u64` keys with 64 key bits, to sort and deduplicate them. A comment there says the program needs `sort/radix.oz`. This is the one product caller of `radix.oz` that is not `sort_rowids.oz`. | |
| 2026-10-31 | [#448](https://github.com/QumirLabs/qumirdb/pull/448), [`eaa0e4b9`](https://github.com/QumirLabs/qumirdb/commit/eaa0e4b9) | `qumir_radix_key(f32)`: sign flip on `u32`, 32 radix bits for 4-byte floats. | PR text: stage 3 of the [Float32 engine plan](Float32-engine-plan). The PR notes that `-0.0` still sorts before `0.0` and a NaN orders by its bits, as for `f64` (#415). |
| 2026-11-27 | [#747](https://github.com/QumirLabs/qumirdb/pull/747), [`4b7a50c0`](https://github.com/QumirLabs/qumirdb/commit/4b7a50c0) | `qumir_radix_total_key` for `f64` and `f32`: the radix key with every NaN as one value above every number and `-0` as `+0`. | PR text: the key ranges of a rank window route by it, so rows that are peers stay in one range. See [Window parallelism](Window-parallelism). |
| 2026-11-27 | [#755](https://github.com/QumirLabs/qumirdb/pull/755), [`5dcb7d27`](https://github.com/QumirLabs/qumirdb/commit/5dcb7d27) | `qumir_radix_key` gets the NaN and `-0` rules, and `qumir_radix_total_key` is removed. Float sorts use `(key, row id)` pairs and the string pair passes (`sr_pair_count_pass`). | PR text: ORDER BY orders floats as PostgreSQL does. The key was computed for each row in both loops of each pass (16 times per DOUBLE row) and read through the row id. The PR calls the string pair passes "the smallest change". `ORDER BY x` on 20M rows, DOUBLE: 2.670 s on master, 0.818 s with the PR (Mac, median of 6 runs). |
| 2026-11-27 | [#763](https://github.com/QumirLabs/qumirdb/pull/763), [`e91aa528`](https://github.com/QumirLabs/qumirdb/commit/e91aa528) | One keyed sort `sort_fixed_rowids` for every fixed-width key: keys computed once into an array, passes that move nothing are skipped, the two buffers alternate. The string passes stop copying the pairs back after each pass: two passes per step. | PR text: before, `ORDER BY` a BIGINT was 3.6 times slower than a DOUBLE after #755. `ORDER BY k` (BIGINT) on 20M rows: 2.399 s before, 0.660 s after. `ORDER BY s` (VARCHAR): 1.333 s before, 1.284 s after (-3.7%). |
| 2026-12-05 | [`732e79c7`](https://github.com/QumirLabs/qumirdb/commit/732e79c7) | The C++ prototype tests are removed from `test/test_sort.cpp`. The tests of `radix.oz`, `sort_strings.oz` and `top_sort.oz` stay. See [Prototype tests (history)](Prototype-tests-history). | Its title: they "exercised only test-local code". |
| 2026-12-05 | [`662f2e1e`](https://github.com/QumirLabs/qumirdb/commit/662f2e1e) | "Remove 20 unreferenced .oz kernels and the stale aggregation README": `radix_nullable.oz` is deleted. Two comments that said "mirrors radix_nullable.oz" are shortened, one of them in `sort_strings.oz`. | The title: the kernels are unreferenced. |
| 2026-12-12 | [#1005](https://github.com/QumirLabs/qumirdb/pull/1005), [`9a5e4e25`](https://github.com/QumirLabs/qumirdb/commit/9a5e4e25) | `sort_strings.oz` and `top_sort.oz` are deleted with their tests and the C++ string-sort prototype that was their oracle. The wrappers `radix_sort_desc` and both forms of `radix_sort` are deleted from `radix.oz`. Coverage of string keys moves to `SortKernelTask.SortsStringKeys` (`test_sort.cpp`, on the kernel of `state/sort.oz`) and `HeapTopK.SortsRandomStringsWithSharedPrefixes`. | PR text: kernel code that only tests used; the wrappers have no caller. |
| 2026-12-20 | [#1179](https://github.com/QumirLabs/qumirdb/pull/1179), [`e3acdc43`](https://github.com/QumirLabs/qumirdb/commit/e3acdc43) | `sort_string_rowids` becomes an MSD radix sort over 7-byte chunks keyed through `sr_keyed_sort`. Deleted: the prefix pair passes (plain and nullable), the pair merge sort and insertion sort, and the run tie-break. `KernelLibVersion` 107 → 108. | #1177: keys with a common 8-byte prefix fell into one run that the merge sort compared from byte 0; window `rank` over 3 such keys went from 30 to 15 ms. |

## What is left of the prototypes, what is different

| Topic | Prototype (`radix.oz` passes, `sort_strings.oz`) | Today (`sort_rowids.oz`, `radix.oz`) |
|---|---|---|
| Digit | 8 bits, 256 buckets, stable counting pass, DESC maps bucket `b` to `255 - b` | the same digit size; DESC walks the buckets downward when the offsets are built |
| Key transformation | `qumir_radix_key` (sign flip, plain float flip) | the same function, with the NaN and `-0` rules of #755; `f32` has its own key |
| Where the key is computed | in both loops of every pass, from `values[row]` | once per row, into a key array that the passes read in order (`u32` keys up to 32 bits, else `u64`) |
| Row identity | `u32` indices into one array of values | packed `i64` row ids (`batch << 32 \| row`) that point into a row set of batches |
| Passes | all passes run; each pass copies `work` back to `indices` | a pass that finds one bucket with all keys is skipped; the two buffers alternate, and one copy at the end if the number of moving passes is odd |
| Strings: pairs | `{prefix, row}` of 16 bytes, 8 passes, each copied back | the same pairs; two passes per step (to `pair_work` and back), then `sr_pairs_to_row_ids` |
| Strings: tie-break | insertion sort up to 32, bottom-up merge sort above, full compare | the same functions under the names `sr_pair_insertion`, `sr_pair_merge_range`, `sr_pair_tiebreak_runs` |
| Strings: input | a descriptor `{data, offsets, offset_width}` of one column, `indices <ptr u32>` | `TRowSet` and a column index; the bytes of each row are found through the batch of the row id |
| Strings: memory | `work` of `32 * n` bytes | the same, `32 * n` bytes |
| NULLs | 257 buckets in `radix_nullable.oz` and in the nullable string sort, validity read by a byte per row | strings: 257 buckets, the validity bit through the row id. Fixed-width keys: NULL rows are put at their end first and only valid rows are sorted, with no pass that checks validity |
| Callers | tests; `radix_sort_indices` also by the runtime filter since #73 | `sort_rowids.oz` calls `qumir_radix_key` and `qumir_radix_digit`; `rf_keys_sort_unique` calls `radix_sort_indices` |

## Last versions of the deleted code

### The three wrappers of `radix.oz`

`radix_sort` makes the array `0 .. n-1` of row indices, sorts it with `radix_sort_indices` over 64 key bits, then builds the sorted values in `work` and copies them back. It uses four arrays. [Permalink to `radix.oz` at `5d78aa05`](https://github.com/QumirLabs/qumirdb/blob/5d78aa05e3212298353c27e17220062348c345d0/qdb/kernel/sort/radix.oz).

```lisp
;; do not use in hot path
(fun radix_sort [Value]
  ((var n i64)
   (var values <array Value 1>)
   (var desc bool)) -> void

  (block
    (var key_bits = (: 64 i64))
    (var counts <array u32 1> [0 255])
    (var work <array Value 1> [0 n])
    (var indices <array u32 1> [0 n])
    (var index_work <array u32 1> [0 n])

    (var i i64)
    (= i (: 0 i64))
    (while (< i n)
      (block
        (= indices [i] (cast i u32))
        (= i (+ i (: 1 i64)))))

    (call radix_sort_indices
      (cast values <ptr Value>)
      (cast indices <ptr u32>)
      (cast index_work <ptr u32>)
      (cast counts <ptr u32>)
      n
      key_bits
      desc)

    (= i (: 0 i64))
    (while (< i n)
      (block
        (var source = (cast (index indices i) i64))
        (var item = (index values source))
        (= work [i] item)
        (= i (+ i (: 1 i64)))))

    (= i (: 0 i64))
    (while (< i n)
      (block
        (= values [i] (index work i))
        (= i (+ i (: 1 i64)))))
  )
)

(fun radix_sort [Value]
  ((var n i64)
   (var values <array Value 1>)) -> void
   (block
    (call radix_sort n values #f))
)

(fun radix_sort_desc [Value]
  ((var n i64)
   (var values <array Value 1>)) -> void
   (block
    (call radix_sort n values #t))
)
```

### `sort_strings.oz`

[Permalink to the file at `5d78aa05`](https://github.com/QumirLabs/qumirdb/blob/5d78aa05e3212298353c27e17220062348c345d0/qdb/kernel/sort/sort_strings.oz) (509 lines). It is the same text as in the first commit [`7b8797fb`](https://github.com/QumirLabs/qumirdb/blob/7b8797fbd4966ab426f7e8d2c4ad4c84f76fdf70/qdb/kernel/sort/sort_strings.oz), except for one comment. The file also has the column helpers `sv_col_offset`, `sv_col_begin` and `sv_col_size`, the compare `sv_sort_compare`, the stable insertion sort `sv_pair_insertion` and the merge sort `sv_pair_merge_range` (lines 221 to 295), and the nullable pass and entry (lines 368 to 508). Below are the parts that carry the idea.

The prefix:

```lisp
  ;; First 8 bytes as a big-endian u64; short strings are zero-padded.
  (fun sv_make_prefix
       ((var data <ptr u8>)
        (var offsets <ptr u8>)
        (var offset_width i64)
        (var row i64)) -> u64
    (block
      (var begin = (call sv_col_begin offsets offset_width row))
      (var size = (call sv_col_size offsets offset_width row))
      (var limit = size)
      (if (> limit (: 8 i64))
        (block (= limit (: 8 i64))))
      (var prefix = (: 0 u64))
      (var i i64)
      (= i (: 0 i64))
      (while (< i limit)
        (block
          (= prefix (| (<< prefix (: 8 u64))
                       (cast (index data (+ begin i)) u64)))
          (= i (+ i (: 1 i64)))))
      (= prefix (<< prefix (cast (* (: 8 i64) (- (: 8 i64) limit)) u64)))
      (return prefix)))
```

The counting pass over one digit of the prefix. It moves whole pairs, sorts into `work` and copies back:

```lisp
  ;; One stable counting pass over prefix byte `digit` (bits) of the pairs;
  ;; sorts into `work` and copies back (prototype CountSort).
  (fun sv_pair_count_pass
       ((var pairs <ptr u64>)
        (var work <ptr u64>)
        (var counts <ptr u32>)
        (var n i64)
        (var digit i64)
        (var desc bool))
    (block
      (var i i64)
      (= i (: 0 i64))
      (while (< i (: 256 i64))
        (block
          (= counts [i] (: 0 u32))
          (= i (+ i (: 1 i64)))))

      (= i (: 0 i64))
      (while (< i n)
        (block
          (var bucket = (cast (& (>> (index pairs (* i (: 2 i64)))
                                     (cast digit u64))
                                 (: 255 u64)) i64))
          (if desc
            (block (= bucket (- (: 255 i64) bucket))))
          (= counts [bucket] (+ (index counts bucket) (: 1 u32)))
          (= i (+ i (: 1 i64)))))

      (= i (: 1 i64))
      (while (< i (: 256 i64))
        (block
          (= counts [i] (+ (index counts i) (index counts (- i (: 1 i64)))))
          (= i (+ i (: 1 i64)))))

      (= i n)
      (while (> i (: 0 i64))
        (block
          (= i (- i (: 1 i64)))
          (var bucket = (cast (& (>> (index pairs (* i (: 2 i64)))
                                     (cast digit u64))
                                 (: 255 u64)) i64))
          (if desc
            (block (= bucket (- (: 255 i64) bucket))))
          (var place = (cast (- (index counts bucket) (: 1 u32)) i64))
          (= work [(* place (: 2 i64))] (index pairs (* i (: 2 i64))))
          (= work [(+ (* place (: 2 i64)) (: 1 i64))]
             (index pairs (+ (* i (: 2 i64)) (: 1 i64))))
          (= counts [bucket] (cast place u32))))

      (= i (: 0 i64))
      (while (< i (* n (: 2 i64)))
        (block
          (= pairs [i] (index work i))
          (= i (+ i (: 1 i64)))))))
```

The tie-break of the runs of equal prefixes:

```lisp
  ;; Tie-break every run of equal prefixes in pairs[lo, hi).
  (fun sv_pair_tiebreak_runs
       ((var data <ptr u8>)
        (var offsets <ptr u8>)
        (var offset_width i64)
        (var pairs <ptr u64>)
        (var work <ptr u64>)
        (var lo i64)
        (var hi i64)
        (var desc bool))
    (block
      (var run_start = lo)
      (var i = (+ lo (: 1 i64)))
      (while (<= i hi)
        (block
          (var boundary = (== i hi))
          (if (! boundary)
            (block
              (= boundary (!= (index pairs (* run_start (: 2 i64)))
                              (index pairs (* i (: 2 i64)))))))
          (if boundary
            (block
              (if (> (- i run_start) (: 1 i64))
                (block
                  (call sv_pair_merge_range data offsets offset_width
                    pairs work run_start i desc)))
              (= run_start i)))
          (= i (+ i (: 1 i64)))))))
```

The entry. It shows the layout of `work`: `pairs` at the start, `pair_work` after `n * 16` bytes.

```lisp
  ;; Entry: stable sort of indices[0, n) by the string column described by
  ;; `view_col` = { data ptr, offsets ptr, offset_width } (three i64 words).
  ;; `work` must hold two pair arrays: 32 * n bytes.
  (fun sort_strings_indices
       ((var view_col <ptr i64>)
        (var indices <ptr u32>)
        (var work <ptr u32>)
        (var counts <ptr u32>)
        (var n i64)
        (var desc bool))
    (block
      (var data = (cast (index view_col (: 0 i64)) <ptr u8>))
      (var offsets = (cast (index view_col (: 1 i64)) <ptr u8>))
      (var offset_width = (index view_col (: 2 i64)))
      (var pairs = (cast work <ptr u64>))
      (var pair_work = (cast (+ (cast pairs i64) (* n (: 16 i64))) <ptr u64>))

      (var i i64)
      (= i (: 0 i64))
      (while (< i n)
        (block
          (var row = (cast (index indices i) i64))
          (= pairs [(* i (: 2 i64))]
             (call sv_make_prefix data offsets offset_width row))
          (= pairs [(+ (* i (: 2 i64)) (: 1 i64))] (cast row u64))
          (= i (+ i (: 1 i64)))))

      (var digit = (: 0 i64))
      (while (< digit (: 64 i64))
        (block
          (call sv_pair_count_pass pairs pair_work counts n digit desc)
          (= digit (+ digit (: 8 i64)))))

      (call sv_pair_tiebreak_runs data offsets offset_width
        pairs pair_work (: 0 i64) n desc)

      (= i (: 0 i64))
      (while (< i n)
        (block
          (= indices [i] (cast (index pairs (+ (* i (: 2 i64)) (: 1 i64))) u32))
          (= i (+ i (: 1 i64)))))))
```
