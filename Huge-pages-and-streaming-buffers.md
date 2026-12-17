# Huge pages and streaming buffers (Cortex-A76)

Huge pages are usually a win: one 2 MiB TLB entry replaces 512 small ones, so TLB misses and page walks drop (Navarro et al. 2002, [doi:10.1145/844128.844138](https://doi.org/10.1145/844128.844138)). On a Raspberry Pi 5 the opposite showed up. When the system allocator backed qdb's per-batch buffers with transparent huge pages (THP), TPC-H q6 ran slower:
- 8% against the same allocator without huge pages (R58: 3.13–3.24 s vs 2.89–3.06 s);
- 19–30% against extent (R55/R56: 3.15–3.51 s vs 2.62–2.87 s). This page records what was measured, what explains it, and what is still a hypothesis.

## Terms

| Term | Meaning |
|---|---|
| THP | Transparent huge pages: the kernel maps anonymous memory with 2 MiB pages when an `madvise(MADV_HUGEPAGE)` region (or, with `enabled=always`, any region) is faulted in. |
| `hugetlb=1` | The glibc tunable `glibc.malloc.hugetlb=1`: malloc calls `madvise(MADV_HUGEPAGE)` on its heaps and large chunks. `0` turns that off. |
| system / extent | `--memory:allocator=system` (glibc malloc) and `--memory:allocator=extent` (qdb's own allocator, the default since #1059). |
| Column | One materialized batch column: 262144 rows × 8 B = exactly 2 MiB. |
| [measured] / [hypothesis] | A number from a run listed below / an explanation that no run has tested yet. |

Machine: Raspberry Pi 5, 4× Cortex-A76, 512 KiB L2 per core (8-way, physically indexed), 2 MiB shared L3. Ubuntu 26.10 with glibc 2.44, THP `enabled=madvise`, `defrag=madvise`.

Workload:
- qdb 0.6.0-57 on TPC-H SF10 Parquet with INT64 decimals.
- 1 worker pinned to core 3, warm JIT cache, exec time only.
- Run order palindromic.

## What was measured

### 1. The default glibc allocator puts batch buffers on huge pages [measured]

R57 traced q6 with `strace -f` and sampled `smaps_rollup` 2 s into the run:

| Allocator | `MADV_HUGEPAGE` calls | Heap traffic | AnonHugePages |
|---|---:|---|---:|
| system, default | 108 | 16 × 128 MiB heaps mapped, 26 × 64 MiB unmapped | 76 MiB |
| extent | 9 | no heap churn | 14 MiB |

On this system the default glibc behaves as `hugetlb=1`, with no environment variable set.

### 2. With huge pages, the same work stalls more per miss [measured]

R58 ran q6 under the system allocator with and without `GLIBC_TUNABLES=glibc.malloc.hugetlb=0`. The order was default, hugetlb0, hugetlb0, default, then one extent run. The counter values are from perf stat:

| | default (`hugetlb=1`) | `hugetlb=0` | extent |
|---|---|---|---|
| exec, s | 3.13–3.24 | 2.89–3.06 | 2.69–2.89 |
| user stall_backend, G cycles | 3.17–3.25 | 2.56–2.79 | 2.70 |
| kernel cycles, G | 0.89 | 0.93–1.02 | 0.69 |
| dTLB walks, M | 0.42 | 2.86 | 2.67 |
| LLC read misses, M | 68–69 | 71–72 | 70 |
| bus reads / writes, M | 353–356 / 557–558 | 370 / 563–565 | 357 / 549 |
| page faults, K | 14 | 89 | 18.5 |

The huge-page run has 7× fewer dTLB walks, no more LLC misses and no more bus traffic. Yet it spends about 0.5 G more cycles stalled in user code.

The extra samples sit in code that streams writes into fresh buffers:

| Code | default | `hugetlb=0` | change |
|---|---:|---:|---:|
| `memset` (DC ZVA) | 921 | 678 | +36% |
| `memcpy` | 477 | 378 | +26% |
| Parquet decode | 1257 | 1041 | +21% |
| kernel `copy_to_user` (page cache → buffer) | 651 | 496 | +31% |
| zstd | 2975 | 3010 | −1% |
| JIT kernels | 2692 | 2607 | +3% |

Compute-bound code does not change.

### 3. The usual suspects are ruled out [measured]

| Suspect | Evidence | Verdict |
|---|---|---|
| Synchronous compaction | `compact_stall`, every `compact_*_scanned` and `thp_fault_fallback` are 0 in all runs; no compaction or migration symbol in the kernel profile | no |
| Zeroing 2 MiB at fault time | `clear_page` 110 samples with huge pages vs 131 with 4 KiB pages; kernel cycles lower with huge pages; write traffic equal | no |
| Heap churn (mmap, munmap, madvise) | about 36 samples (~12 ms) per run | negligible |

### 4. Same-offset buffers on 2 MiB pages conflict in the cache [measured]

R59 is a microbenchmark that mimics a qdb project:
- 4 input columns and 1 output column of 2 MiB each, back to back;
- each pass runs `memset(out)` and then `out[i] = a0[i]*a1[i] + a2[i] - a3[i]`.

The variants are a 2 MiB-aligned region with and without `MADV_HUGEPAGE`, with the columns shifted by a stagger. THP backing was confirmed: AnonHugePages is 10–12 MiB with huge pages and 0 without.

| Pages | Stagger | ns/row (median of 3) | L2 refills, M | bus reads, M | LLC read misses, M |
|---|---:|---:|---:|---:|---:|
| 4 KiB | 0 | 4.99 | 8.0–8.1 | 167 | 33.6–33.8 |
| 2 MiB | 0 | 7.74 | 24.2–24.6 | 237–240 | 33.9–34.4 |
| 2 MiB | 4160 B | 6.75 | 8.2–8.3 | 160 | 33.1–33.3 |
| 2 MiB | 65600 B | 5.75 | — | — | — |

- On huge pages the five streams start at the same physical offset modulo 2 MiB. They therefore map to the same L2 sets, and L2 refills triple. On 4 KiB pages the physical page numbers scatter the streams.
- A stagger removes the extra refills, but the run is still 1.25–1.35× slower in cycles than on 4 KiB pages, with equal miss counts.
- Huge-page timings vary from run to run (6.42 / 7.78 / 7.74 ns/row), because the physical placement changes.

## Explanation

| Effect | Status | Detail |
|---|---|---|
| L2 set conflicts between same-offset columns | measured | The L2 is 8-way and physically indexed, so on huge pages every 2 MiB column of a batch starts in the same set. Five or more concurrent streams plus prefetch exceed the ways. This is the classic page-colouring problem of physically indexed caches (Kessler and Hill 1992, [doi:10.1145/138873.138876](https://doi.org/10.1145/138873.138876)). |
| Residual stall per miss on contiguous pages | hypothesis | Misses and bus reads are equal, yet stalls stay higher. One candidate is DRAM bank or row-buffer conflicts: contiguous physical pages keep same-offset streams in the same banks, while 4 KiB pages spread them (Zhang, Zhu and Zhang 2000, [doi:10.1145/360128.360134](https://doi.org/10.1145/360128.360134)). The 65600 B stagger being the best point fits this, but nothing has tested it. |
| Run-to-run spread with extent | measured | With extent, q6, q13 and q14 vary by 15–20% between identical runs (q6 2.55–3.57 s). With the system allocator they vary by 1–2%. Extent also madvises 2 MiB regions, so its placement changes between runs as well. |
| Stable extent cost on q18 | measured | q18 is 7–9% slower with extent than with system on both binaries tested. The cause has not been profiled. |

Huge pages trade TLB reach against physical placement. That trade-off and its fragmentation and bloat side effects are the subject of HawkEye (Panwar et al. 2019, [doi:10.1145/3297858.3304064](https://doi.org/10.1145/3297858.3304064)).

## Rules

| Memory | Variants | Rule |
|---|---|---|
| Batch buffers that a pipeline writes once and reads once | project and filter outputs, decoded Parquet columns | Keep the working set inside L2. With pipeline fusion, windows are sized from L2 and the row width, and window buffers are reused. That removes both the L2 spill and the same-offset aliasing, so no huge pages are needed. Do not fix aliasing by staggering offsets: it is a placement-dependent band-aid. |
| Long-lived arenas reused across batches | extent arenas, kernel state | Huge pages advised once are acceptable, but expect placement-dependent run-to-run spread on the A76 (see Explanation). |
| Large random-access structures | hash tables of joins and aggregates | The only place where fewer TLB walks should pay. Candidate, not measured: q21 shows twice the dTLB walks. |

## Measurement checklist

Record these with every A/B on Linux, because they change the result by up to 30%:
- the allocator (`--memory:allocator`);
- `ld.so --list-tunables | grep hugetlb` and `GLIBC_TUNABLES`;
- `/sys/kernel/mm/transparent_hugepage/enabled` and `defrag`;
- `AnonHugePages` of the process from `/proc/<pid>/smaps_rollup` during the run.

For code A/Bs of streaming queries (q6, q13, q14) on the A76:
- use enough repetitions to see the 15–20% extent spread, and report the spread;
- or compare under the system allocator, which is stable to 1–2%, and measure the allocator separately.

## Raw data

All runs are on the rpi5 in `~/agent-qdbperf/mystery/results/R55` … `R59`. Copies are on the Corsair drive under `bench-stand-runs/rpi5-mystery-2026-12-17/rpi5-results-copy/`:

| Run | Content |
|---|---|
| R55 | system vs extent, q1/q6 |
| R56 | cache and TLB counters |
| R57 | strace and smaps |
| R58 | hugetlb split, vmstat, kernel symbols |
| R59 | microbenchmark |

The microbenchmark source is `micro/alias.cpp` next to them.
