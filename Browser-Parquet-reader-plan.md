# Browser Parquet column reader in oz (plan)

Plan for reading Parquet column data in the browser with oz code instead of hyparquet, written
against master [`47f8f50d`](https://github.com/QumirLabs/qumirdb/commit/47f8f50d7ec2ef5ac083dd35a49d43b7bd322620).
Status: plan, nothing implemented. The step PRs target the feature branch
[`browser-parquet-oz`](https://github.com/QumirLabs/qumirdb/tree/browser-parquet-oz), not master (owner, 2026-12-14).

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
- CI runs for pull requests into `browser-parquet-oz` (#1032).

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
2. JS and oz share a plain-data descriptor `PqChunk` in the arena:
   - in: chunk pointer and length, physical type and width, codec, `max_def_level` (0 or 1), row count;
   - out: data, mask and string offset pointers, and an error code.
3. The oz code (`qdb/kernel/parquet/*.oz`, listed in CMake explicitly):
   - parses page headers (a subset of the Thrift compact protocol; the footer is not touched);
   - decompresses each page into arena scratch;
   - expands definition levels (RLE/bit-packed hybrid) into the validity mask;
   - decodes the values into the output buffers.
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

## Steps

One PR per step.

| Step | What | Check |
|---|---|---|
| 0 | Survey the codecs, encodings and page versions in the browser sample datasets and in files from common writers (pyarrow and DuckDB default to SNAPPY with dictionaries, Polars to ZSTD) | table on this page |
| 1 | Byte source: a read-only sync handle per file in the worker, column chunks read into the arena, feature detection with fallback to the current path; check the module delivery options | read test, read-phase time |
| 2 | oz core: page headers (data page v1), UNCOMPRESSED, PLAIN for INT32/INT64/FLOAT/DOUBLE and DATE/DECIMAL over integers, definition levels for flat OPTIONAL columns | differential test against Arrow in the native qdb build (the same `.oz`), TPC-H and generated files |
| 3 | Dictionaries (PLAIN_DICTIONARY, RLE_DICTIONARY) for numbers and BYTE_ARRAY; PLAIN BYTE_ARRAY to offsets and bytes; BOOLEAN; FIXED_LEN_BYTE_ARRAY DECIMAL to `i64` | as step 2, plus NULLs and empty strings |
| 4 | ZSTD as C code behind the same contract: from here the oz path reads the site datasets | differential test, native fuzz target |
| 5 | SNAPPY in oz; GZIP and LZ4_RAW when needed | as step 4 |
| 6 | Data page v2, DELTA_BINARY_PACKED, DELTA_LENGTH_BYTE_ARRAY, DELTA_BYTE_ARRAY, BYTE_STREAM_SPLIT | as step 4 |
| 7 | Parquet dictionaries straight into dictionary columns ([Dictionary strings](Dictionary-strings)) once the runtime enables them | measurement |
| 8 | Drop hyparquet page decoding; hyparquet reads only the footer | A/B |

Measurement: TPC-H SF1 in Chrome, read-phase time and peak memory, current path against the new
one, ABBA order with an A/A control.

Verification: the RLE/bit-packed decoder and the page-header parser are candidates for Lean proofs
of "no write outside the output buffer for any input", through the usual oz dump import.
