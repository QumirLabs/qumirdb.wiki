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

Open: how the oz module reaches the browser.

- **A static module**, built once for wasm32 and wasm64 and cached by the browser. It needs its
  own reserved region for static data and stack in `layout.sharedMemory`.
- **Inside the per-query kernel module** compiled by the server. No layout change, but every
  query module grows and compiles longer.

Step 1 checks how hard the layout reserve is.

## Steps

One PR per step.

| Step | What | Check |
|---|---|---|
| 0 | Survey the codecs, encodings and page versions in the browser sample datasets and in files from common writers (pyarrow and DuckDB default to SNAPPY with dictionaries, Polars to ZSTD) | table on this page |
| 1 | Byte source: a read-only sync handle per file in the worker, column chunks read into the arena, feature detection with fallback to the current path; check the module delivery options | read test, read-phase time |
| 2 | oz core: page headers (data page v1), UNCOMPRESSED, PLAIN for INT32/INT64/FLOAT/DOUBLE and DATE/DECIMAL over integers, definition levels for flat OPTIONAL columns | differential test against Arrow in the native qdb build (the same `.oz`), TPC-H and generated files |
| 3 | Dictionaries (PLAIN_DICTIONARY, RLE_DICTIONARY) for numbers and BYTE_ARRAY; PLAIN BYTE_ARRAY to offsets and bytes; BOOLEAN; FIXED_LEN_BYTE_ARRAY DECIMAL to `i64` | as step 2, plus NULLs and empty strings |
| 4 | SNAPPY in oz | differential test, native fuzz target |
| 5 | ZSTD as C code behind the same contract; GZIP and LZ4_RAW when needed | as step 4 |
| 6 | Data page v2, DELTA_BINARY_PACKED, DELTA_LENGTH_BYTE_ARRAY, DELTA_BYTE_ARRAY, BYTE_STREAM_SPLIT | as step 4 |
| 7 | Parquet dictionaries straight into dictionary columns ([Dictionary strings](Dictionary-strings)) once the runtime enables them | measurement |
| 8 | Drop hyparquet page decoding; hyparquet reads only the footer | A/B |

Measurement: TPC-H SF1 in Chrome, read-phase time and peak memory, current path against the new
one, ABBA order with an A/A control.

Verification: the RLE/bit-packed decoder and the page-header parser are candidates for Lean proofs
of "no write outside the output buffer for any input", through the usual oz dump import.
