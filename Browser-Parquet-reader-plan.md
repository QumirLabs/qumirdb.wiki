# Browser Parquet column reader in oz (plan)

Plan for reading Parquet column data in the browser with oz code instead of hyparquet, written
against master [`47f8f50d`](https://github.com/QumirLabs/qumirdb/commit/47f8f50d7ec2ef5ac083dd35a49d43b7bd322620).
Status: steps 0–5 done (#1029, #1032, #1033, #1035, #1036, #1037, #1038, #1041); #1042 (step 4), #1043 (wasm SIMD for the reader module), #1044 (step 5), #1045 (hyparquet pinned); #1047 (step 7), #1049 (Safari), #1050–#1053 (copies, build option); step 6 waits for dictionary strings in the runtime. db.qumir.dev runs the branch (0.6.0-59 since 2026-12-15, with #1049–#1053 and the wasm32 regex fix #1056). The step PRs targeted the feature branch `browser-parquet-oz` (owner, 2026-12-14); the branch went to master as
#1057 ([`6f338114`](https://github.com/QumirLabs/qumirdb/commit/6f338114), 2026-12-16), and the branch is deleted.

## Now

The browser worker (`service/static/browser_worker.js`) takes the dataset file from OPFS as a
`File` (`handle.getFile()`). hyparquet reads the footer and decodes every page in JS through
`file.slice().arrayBuffer()`. `WasmSourceBatchBuilder` (`browser_runtime.js`) then copies the
values into the query's shared wasm arena: fixed-width data, a validity bit mask, and for
strings `i32` offsets plus bytes. One row group becomes one batch.

## Goal

- hyparquet keeps reading the footer (metadata); nothing else.
- Column chunk bytes go from OPFS straight into the arena with
  `FileSystemSyncAccessHandle.read(view, {at})`, where `view` is a `Uint8Array` over the shared
  wasm memory: no JS copy.
- oz code decompresses and decodes the pages and writes the same buffers that
  `WasmSourceBatchBuilder` writes today. The rest of the pipeline does not change.

## Decisions (owner, 2026-12-14)

- ZSTD is linked as C code (a reference decompressor built for wasm), not written in oz.
- Chrome only for now. Other browsers keep the hyparquet path.
- The native build keeps Arrow. The oz reader is built natively only to test it against Arrow.
- ZSTD comes before SNAPPY: every site dataset is ZSTD.
- The reader is a static wasm module (wasm32 and wasm64) built once and instantiated per query in the
  query's shared memory; see Design.
- CI ran for pull requests into `browser-parquet-oz` (#1032); #1057 removed that for master.

## Probe (2026-12-14, Chrome 153)

A worker read a 256 MB OPFS file into `WebAssembly.Memory({shared: true})`:

- `read()` accepts a view over the shared memory (a `SharedArrayBuffer`) and the bytes are correct.
- The default mode locks the file: a second sync handle fails with `NoModificationAllowedError`.
  With `{mode: "read-only"}` two handles open at once. `getFile()` still works while a sync handle
  is open.
- Throughput in GB/s, best of 4 runs, warm OS cache, the same destination region each time:

| Method | 1 MB chunks | 8 MB | 32 MB |
|---|---|---|---|
| sync handle into wasm memory (zero copy) | 42.9 | 34.6 | 24.6 |
| sync handle into a JS buffer, then copy | 18.7 | 17.8 | 14.4 |
| `file.slice().arrayBuffer()`, then copy (current) | 2.1 | 3.4 | 3.6 |
| `FileReaderSync`, then copy | 2.1 | 3.3 | 3.7 |

## Survey (step 0, 2026-12-14)

Page headers of every column chunk, read with a Thrift parser of our own. The site datasets match
`~/Projects/tpch/pq1`, `pq10` and `~/Projects/tpcds/pq1` in size; JPL was downloaded from db.qumir.dev.
The writer files come from one synthetic table, written with default settings: 1M rows, 13 columns
with NULLs, DATE, TIMESTAMP, DECIMAL(15,2) and DECIMAL(38,2).

| Writer / dataset | Codec | Encodings by physical type | Data page | Dictionary |
|---|---|---|---|---|
| tpch_scale1, tpch_scale10 (site; parquet-cpp-arrow 24.0.0) | ZSTD | INT32 (incl. DATE), DOUBLE, BYTE_ARRAY: RLE_DICTIONARY, PLAIN fallback | v1 | yes, every type; all REQUIRED |
| tpcds_scale1 (site; arrow 25.0.0) | ZSTD | same three types, same encodings | v1 | yes; 377 of 425 columns OPTIONAL |
| JPL_asteroids (site; arrow 24.0.0) | ZSTD | INT32, DOUBLE: RLE_DICTIONARY; BYTE_ARRAY: RLE_DICTIONARY, PLAIN fallback | v1 | yes; 1 of 35 OPTIONAL |
| pyarrow 26.0.1 default | SNAPPY | all types: RLE_DICTIONARY, PLAIN fallback; BOOLEAN PLAIN; DECIMAL as FLBA (7 for p=15, 16 for p=38) | v1 | yes, every non-bool column |
| DuckDB 2.0.1 default (1.5.6 identical) | SNAPPY | low-NDV columns: PLAIN_DICTIONARY; others PLAIN; DECIMAL(15,2) as INT64, (38,2) as FLBA(16) | v1 | only low-NDV columns |
| Polars 2.2.0 default | ZSTD | low-NDV columns: RLE_DICTIONARY; others PLAIN; DECIMAL(15,2) as INT64, (38,2) as FLBA(16) | v1 | only low-NDV columns |

Definition levels are RLE everywhere. None of the files has data page v2, DELTA_*, BYTE_STREAM_SPLIT,
GZIP or LZ4. Every site dataset is ZSTD with dictionaries for every type and uses only INT32,
DOUBLE and BYTE_ARRAY, so the oz path serves no site dataset until ZSTD and dictionaries are in.

## Design

1. The worker keeps one read-only sync handle per file. For each column chunk of a row group it
   takes from the footer the offset, `total_compressed_size`, codec, physical type, `type_length`,
   nullability and value count. It allocates the chunk buffer in the arena and reads the bytes into it.
2. The decoder is `qdb/kernel/parquet/decode.oz` from the owner's branch
   [`parquet-oz-decoder`](https://github.com/QumirLabs/qumirdb/tree/parquet-oz-decoder)
   (2026-10-24; owner's decision of 2026-12-14 to build on it). The host gives it the bytes of one
   column chunk and a description of how the values map to a column; its entry points are
   `pq_begin_chunk`, `pq_decode` (the next `rows` values into an output column) and `pq_release`.
   It parses the page headers (data page v1 and v2), loads dictionary pages, decodes definition
   levels and the RLE/bit-packed hybrid, and decodes PLAIN and dictionary values of INT32, INT64,
   DOUBLE, BOOLEAN and UTF-8 BYTE_ARRAY. Its one host primitive is `qdb_parquet_decompress`; in the
   browser module it is ZSTD in C. Design notes: `docs/arch/parquet_decoding.md` on that branch.
3. The native build keeps Arrow: the branch's `TParquetKernelScan` is not ported. Natively the
   decoder runs only in a test that compares it with Arrow.
4. The input is untrusted (users upload files). Every read is checked against the chunk length and
   every write against the output capacity; a malformed file gives an error code.
5. Fallback per column chunk: an unsupported codec, encoding or type is decoded by hyparquet as
   today, so no step loses a feature.

Module delivery (owner, 2026-12-14): a static wasm module built once for wasm32 and wasm64, cached
by the browser and instantiated per query with the query's `env.memory` and the kernels' `env`
(`createQdbEnv`, `qdb_alloc`; the ZSTD context comes from `qdb_alloc`). The kernel module is
linked stack-first: stack [0, 256 KiB), data from 1 MiB; the gap [256 KiB, 1 MiB) is unused. The
reader is linked into the gap (`--no-stack-first --global-base=262144 -z stack-size=65536`) and
the build checks that its `__heap_base` is at most 1 MiB. The rejected option, compiling the
reader into every per-query kernel module, makes each module and explain response 3-5 times
larger and V8 compiles the reader again for every query.

## Step 2: oz decoder (#1035, #1037)

- **Decoder:** `qdb/kernel/parquet/decode.oz`. The native engine does not use it (Arrow stays);
  natively only `test_parquet_decode` compiles it.
- **Host contract:** the host fills `PqColumn` before `pq_begin_chunk`:
  - `Chunk`/`ChunkSize`: the bytes from the first page header to the end of the chunk, plus 64
    readable padding bytes;
  - `Codec` (parquet.thrift CompressionCodec) and `Codecs` (an opaque context passed to
    `qdb_parquet_decompress`);
  - `Type` (physical type) and `MaxDef`;
  - `MaxPageSize` (#1037): the largest uncompressed page the host accepts; a larger page gives −1.
    It bounds every buffer a page header sizes to about 3× the limit; level, index and output
    buffers are bounded by the rows asked for.

  Call `pq_begin_chunk` once per chunk, `pq_decode(col, out, rows)` per batch and `pq_release` at
  the end. `pq_release` is always safe, also after an error and after a `qdb_alloc` that threw. An
  error ends the chunk: `pq_decode` returns the same code until the next `pq_begin_chunk`.
- **Output (`PqOutput`):** `Data` holds Width bytes per row, a bitmap for BOOLEAN, or string bytes
  in `qdb_alloc` storage that the decoder replaces when it outgrows `DataCap`; `DataSize` is the
  bytes used. `Offsets` has rows+1 int32 slots. `Mask` is a validity bitmap (1 = valid, LSB first),
  written only when `MaxDef` > 0. Also `NullCount` and `Row`. A null row gets 0 or an empty string.
- **Imports:** `qdb_alloc`, `qdb_free`,
  `qdb_parquet_decompress(codecs, codec, src, src_size, dst, dst_size) -> produced | -1`.
- **Supported:** BOOLEAN, INT32, INT64, FLOAT, DOUBLE, BYTE_ARRAY, FIXED_LEN_BYTE_ARRAY DECIMAL (step 5); flat columns; data page v1 and
  v2; PLAIN, PLAIN_DICTIONARY, RLE_DICTIONARY, RLE booleans.
- **Unsupported (−2):** INT96, other FIXED_LEN_BYTE_ARRAY, DELTA_*, BYTE_STREAM_SPLIT, repetition levels.
- **Error codes:**
  - −1 corrupt data, including a page larger than `MaxPageSize`, a definition level above `MaxDef`
    and a second dictionary page (as parquet-cpp);
  - −2 unsupported;
  - −3 decompression failed or the body is not its declared size;
  - −4 dictionary index out of range;
  - −5 chunk ended early;
  - −6 allocation failed;
  - −7 strings exceed int32 offsets.
- **Differences from the `parquet-oz-decoder` branch:** no `noinline` (current Qumir has no such
  attribute); `qdb_parquet_decompress` is declared in `decode.oz`; the host passes the physical
  type; header fields bounded to i32; an empty string dictionary (an all-NULL column) no longer
  fails; string storage grows per 1024 indices instead of rows × longest value; dictionary values
  are loaded unaligned; the error-path fixes, page limit and strictness of #1037.
- **Differential check:**
  `test_parquet_decode --gtest_filter='ParquetDecodeFiles.*' --files=<files|dirs, ':'-separated>`.
  The native test uses `MaxPageSize` = 16 MiB (the largest page in the checked files is 4.4 MB).
  On 2026-12-14: TPC-H SF1, TPC-DS SF1 and the step 0 writer files, 36 files, 32.2M rows,
  384.8M values, no mismatch; FIXED_LEN_BYTE_ARRAY columns return −2.

## Step 3: static reader module (#1038)

- **Module:** `service/parquet_reader` builds `parquet_decode32.wasm` and `parquet_decode64.wasm`
  from `decode.oz` (built by `qumirc --core -c -O3 --wasm32|--wasm64 --target-features +simd128
  --module-path qdb/modules --export ...` since #1057; qumirc options from Qumir #358) and the zstd
  v1.6.0 decompressor (`externals/zstd`, `lib/common` + `lib/decompress`, no libc, bulk memory).
  Linked into [256 KiB, 1 MiB): `--no-stack-first --global-base=262144 -z stack-size=65536`;
  `--initial-memory=1048576` fails the link past 1 MiB. Imports only `env.memory`, `env.qdb_alloc`
  and `env.qdb_free`. Sizes 90 KB (wasm32) and 96 KB (wasm64); `__heap_base` 330960 / 330992.
- **Kernel layout guarantee:** `RunWasmLd` passes `--stack-first` (wasm-ld's default, now explicit),
  `-z stack-size=262144` and `--global-base=1048576` (`WasmSlot0`), so kernel modules leave
  [256 KiB, 1 MiB) unused.
- **Delivery:** packages install the modules with the service's static files; a working copy builds
  them into `build/bin` and `qdb_web` serves a missing `.wasm` from there (`application/wasm`).
  CI and `deb.yml` install `clang-22`.
- **Glue (`service/static/parquet_reader.js`):** compiled once per worker, instantiated per query on
  the query's memory with `createQdbEnv`. Per row group and column the chunk is read with
  `readInto` (read-only sync handle) into a reused arena buffer + 64 bytes, and decoded straight
  into the `WasmSourceBatchBuilder` buffers. hyparquet reads the footer once and is passed it
  (#1030 on this path).
- **Page limit:** the browser sets `MaxPageSize` = 128 MiB (DuckDB writes data pages up to 100 MiB);
  a larger page fails the query as corrupt data. No limit on the decoded string bytes; no separate code
  for a page above the limit (owner, 2026-12-14).
- **Server:** `qdb_web` serves a missing `parquet_decode32.wasm`/`parquet_decode64.wasm` from the
  binary dir (only these two names).
- **SIMD (#1043):** the oz objects are compiled with `+simd128` (`TLLVMRunnerOptions::TargetFeatures`,
  Qumir #356; since #1057 `qumirc --target-features +simd128`); kernel modules keep the default features. zstd
  is built without `-msimd128`: it makes ZSTD pages 1–2% slower in Chrome 153. Sizes with SIMD: 92 KB
  (wasm32), 98 KB (wasm64); imports and `__heap_base` unchanged.
- **Fallback to hyparquet per chunk:** no sync handle, module not loaded, codec other than
  UNCOMPRESSED/SNAPPY/ZSTD, timestamps, JSON/BSON/geo, decimal scale mismatch, FIXED_LEN_BYTE_ARRAY other than DECIMAL (step 5),
  INT96, nested columns, decoder −2. Other negative codes fail the query.
- **Check (Chrome 153):** results identical to master on all 22 TPC-H SF1 queries (also over INT64
  DECIMAL data and wasm32), all 103 TPC-DS SF1 queries and the step 0 writer files; no fallback on
  the site datasets. Read-phase A/B in #1038.

## Step 4: SNAPPY (#1042)

- **Decompressor:** `qdb/kernel/parquet/snappy.oz`, raw Snappy blocks as Parquet SNAPPY pages hold
  them (not the framing format). `decode.oz` calls `pq_snappy` for codec 1;
  `qdb_parquet_decompress` serves only the other codecs, so the browser module needs no C for Snappy
  and the native test runs the oz code. `decode.oz` imports `snappy` with `(use snappy)` from its own
  directory, so qumirc and `test_parquet_decode` compile `decode.oz` alone.
- **Format and checks:** any failed check is −3 (decompression failed). "Produced" is the bytes
  written so far, "declared" the page's `uncompressed_page_size`.

| Element | Tag (low 2 bits) | Length | Offset | Check |
|---|---|---|---|---|
| length | — | varint of at most 5 bytes | — | equals declared |
| literal | `00` | 1–60 in the tag; tags 60–63: 1–4 more bytes hold length − 1 | — | length bytes and literal inside the page; produced + length ≤ declared |
| copy-1 | `01` | 4–11 in the tag | 11 bits: 3 in the tag, 8 in the next byte | offset byte inside the page; 1 ≤ offset ≤ produced; produced + length ≤ declared |
| copy-2 | `10` | 1–64 in the tag | 2 bytes, little-endian | as copy-1 |
| copy-4 | `11` | 1–64 in the tag | 4 bytes, little-endian | as copy-1 |
| end | — | — | — | produced = declared |

- **Copies:** literals of up to 16 bytes and copies from at least 16 bytes back move 16-byte words;
  they read at most 15 bytes past the page and write at most 15 bytes past the page size, inside the
  64 padding bytes of the chunk and of the decoder's page buffers. A copy is at most 64 bytes: four
  unrolled words. Overlapping copies with an offset below 16 use a byte loop. Both ends of a copy go
  through one pointer, because Qumir marks pointer parameters `noalias`.
- **Speed, native:** over a SNAPPY copy of TPC-H SF1 `lineitem` the oz decoder takes 213 ms against
  176 ms with the snappy library behind the host primitive; synthetic 1 MiB pages 2.0–3.4 GB/s
  (library 2.2–12.8 GB/s). With `simd128` (#1043) the 16-byte words are v128 loads and stores; Chrome 153 read phase: TPC-H Q1/Q6 over the SNAPPY `lineitem` −17%/−13%, over the ZSTD `lineitem` −13%/−10% (ABBA, A/A ±0.5%).
- **Check (2026-12-14):** `--files=` against parquet-cpp over the step 0 writer files, TPC-H SF1,
  TPC-DS SF1 and the SNAPPY `lineitem`: 37 files, 38.2M rows, 480.9M values, no mismatch; 2800
  random changes of snappy-library streams are accepted exactly when the library accepts them.
  Chrome 153: results identical to master on 16 queries; the only hyparquet chunks are the
  FIXED_LEN_BYTE_ARRAY `c_dec15` of the pyarrow file. Read-phase A/B in #1042.

## Step 5: FIXED_LEN_BYTE_ARRAY decimals (#1044)

- **Native semantics** (the module follows them):

| Parquet column | SQL type, storage | Values |
|---|---|---|
| FLBA DECIMAL(p, s), p ≤ 18 | DECIMAL(p, s), `i64` | big-endian two's complement, sign-extended; a value longer than 8 bytes keeps its low 8 bytes (`TParquetColumnScan` and the Arrow path), no error — #1048 |
| FLBA DECIMAL(p, s), 19 ≤ p ≤ 38 | DECIMAL(p, s), `BinInt` | sign-extended to 128 bits |
| FLBA longer than 16 bytes | — | not read by the column scan; Arrow fails |
| p > 38 | — | "DECIMAL256 parquet columns are not supported" |

- **Contract:** `PqColumn` (392 bytes) gains `TypeLength` (the footer's `type_length`) and
  `DecimalWidth` (8 or 16, `DecimalStorageBytes`), set by the host for a FIXED_LEN_BYTE_ARRAY
  DECIMAL; Kind 4 writes little-endian integers of `DecimalWidth` bytes. `TypeLength` outside 1–16
  or `DecimalWidth` other than 8 and 16 gives −2; a PLAIN page needs n · `TypeLength` bytes and a
  dictionary page count · `TypeLength`, else −1. A value shorter than 8 bytes is loaded with up to 7
  bytes after it, inside the 64 padding bytes. Dictionary values are converted when gathered.
- **Worker:** `parquet_reader.js` sends FIXED_LEN_BYTE_ARRAY DECIMAL chunks of `i64` and `binint`
  columns to the module; UUID, FLOAT16, plain fixed binary, a column with only the DECIMAL logical
  type (hyparquet reads `converted_type` only) and a scale mismatch fall back. Module 96/102 KB.
- **#1039:** fixed for every chunk the module reads (DECIMAL(18,2) past 2^53 and DECIMAL(38,2) past
  2^64 exact); hyparquet fallback chunks and browsers without the module keep it.
- **Check (2026-12-14):** `--files=` against parquet-cpp and the native reader over the step 0
  writer files, TPC-H SF1 decimal-flba7, TPC-H SF1 and TPC-DS SF1: 44 files, 40.9M rows, 506.4M
  values, no mismatch; the reviewer's pyarrow files with every precision 1–38 (760k values per
  module) against DuckDB 2.0.1: no mismatch. Chrome 153, wasm32 and wasm64: 40 queries identical to
  the base apart from the #1039 file; no hyparquet chunks (base: 495). Read phase: TPC-H Q1 over
  decimal-flba7 1426 → 123 ms, Q6 1279 → 89 ms (A/B in #1044).

## Safari (#1049)

- WebKit has no access modes, so a read-only sync handle is impossible there (handles are
  exclusive; `getFile()` and `slice()` still work while one is open). Where no read-only handle can
  be used (no `mode`, or Chrome refuses it because the file is open for writing) the worker gives
  the `File` a synchronous `readInto(view, at)`: one `FileReaderSync` per file reads
  `file.slice(at, at + view.length)` and the bytes are copied into the view (2.7–4.3 GB/s; Q1 bytes
  about 18 ms). A short read is an error, as with a sync handle; a dataset deleted during a query
  fails the query cleanly. `FileReaderSync` exists in dedicated workers in Safari and Firefox.
- Every dataset file now has `readInto`, so the module serves every browser: the start banner
  remains only for a module that failed to load; the "no read-only file access" and "file is open
  for writing" causes are gone.
- WebKit 27.2 (Playwright) read phase against hyparquet (6 rounds, ABBA + A/A): Q1/Q6 0.355/0.278
  of the base time with wasm64, 0.201/0.223 with wasm32. In WebKit wasm64 is about 1.9 times slower
  than wasm32 on the same module; whole-query TPC-H SF1 (ABBA ×2): WebKit wasm64 is 3.05× slower by geomean (13.6 s vs 70.2 s in
  sum; joins up to 21×, e.g. Q18 1.7 s vs 35 s), only 2.5× of it in the read phase; Chrome 153 wasm64
  is 1.08× slower. Peak arena 458 MB (Q18), no wasm32 failures. Default bits: owner decision pending.
  wasm32 bug found on the way: #1054 (regex handle table stride; CI runs test_reg_js on wasm64 only).

## Copies and build (#1050–#1052)

| Change | PR | Effect (Chrome 153, SF1, module active) |
|---|---|---|
| Initial string capacity of the decoder output: `max(rows + 16 KiB, min(uncompressed, 32 × chunk bytes, 128 MiB))`, footer values untrusted | #1050 | string-column read −8–9 % (Q13, `l_comment LIKE`); Q1 unchanged |
| `QDB_BUILD_PARQUET_READER_WASM` (default OFF) gates the module, the zstd C build, the wasm toolchain and `test_parquet_reader_js`; CI and the packages turn it on | #1051 | plain builds need no wasm toolchain or zstd submodule; without the module the page falls back to hyparquet with the start banner |
| Result materialization converts only rows that stay (selection, OFFSET, LIMIT; early stop across batches) | #1052 | `SELECT * … LIMIT 10` 1445 → 90 ms; filtered `LIMIT 100` 389 → 60 ms |
| Batch builder writes every slot instead of zero-filling buffers first; BOOLEAN bitmap sized `ceil(rows / 8)` bytes (was a byte per row); tests run on 0xA5-filled memory | #1053 | read phase neutral (fresh wasm memory is already zero); 8× smaller BOOLEAN buffers |

- A/B harness pitfall: `parquet_reader.js` fetches the `.wasm` relative to its own URL and `qdb_web`
  serves it only at the root, so a harness serving variants under subdirectories silently measures
  hyparquet. Check the `.wasm` answered 200.

## Steps

One PR per step.

| Step | What | Check |
|---|---|---|
| 0 | Survey the codecs, encodings and page versions in the browser sample datasets and in files from common writers (pyarrow and DuckDB default to SNAPPY with dictionaries, Polars to ZSTD) | table on this page |
| 1 | Byte source: a read-only sync handle per file in the worker, column chunks read into the arena, feature detection with fallback to the current path; check the module delivery options | read test, read-phase time |
| 2 | Port `decode.oz` to the current master (kernel ABI after #298, current qumir); a native test reads column chunks with `pread`, decodes them and compares with Arrow | TPC-H and TPC-DS SF1, the step 0 writer files, NULLs and empty strings |
| 3 | Static wasm module: `decode.oz` and ZSTD in C for wasm32 and wasm64, linked into [256 KiB, 1 MiB); the worker reads column chunks zero-copy into the arena, calls `pq_decode` into the `WasmSourceBatchBuilder` layout, and falls back to hyparquet per chunk. From here the oz path reads the site datasets | site queries match the hyparquet path; Chrome A/B of the read phase |
| 4 | SNAPPY behind `qdb_parquet_decompress` | as step 2, with the pyarrow and DuckDB files |
| 5 | FIXED_LEN_BYTE_ARRAY DECIMAL to `i64` and `BinInt`; DELTA_* and BYTE_STREAM_SPLIT only if a real file needs them | as step 2 |
| 6 | Parquet dictionaries straight into dictionary columns ([Dictionary strings](Dictionary-strings)) once the runtime enables them | measurement |
| 7 | The oz module decodes every column it supports; anything it cannot read (another browser without read-only sync handles, codecs GZIP/LZ4/BROTLI, INT96, timestamps, JSON/BSON/geo, nested columns) falls back to hyparquet, and the page shows a warning that disappears by itself (owner, 2026-12-14): at page start when the browser cannot use the module, at query run when chunks fell back, with the reason | A/B; warning shown once per cause |

Measurement: TPC-H SF1 in Chrome, read-phase time and peak memory, current path against the new
one, ABBA order with an A/A control.

Verification: the RLE/bit-packed decoder and the page-header parser are candidates for Lean proofs
of "no write outside the output buffer for any input", through the usual oz dump import.
