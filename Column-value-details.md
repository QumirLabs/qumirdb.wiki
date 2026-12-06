# Column value representation

Implementation reference checked against [`f5e786f`](https://github.com/resetius/qumirdb/commit/f5e786f35ed95cdaa452eeaf31da5bca18071771). Fundamental explanations remain in [docs/arch](https://github.com/resetius/qumirdb/tree/master/docs/arch).

[io.h](https://github.com/resetius/qumirdb/blob/f5e786f35ed95cdaa452eeaf31da5bca18071771/qdb/io/io.h) defines `TColumn` and `TRowSet`.

| Column field | Meaning |
|---|---|
| Data | Fixed-width values, packed booleans, or variable-width bytes |
| DataBitOffset | Offset for bitmap-backed values |
| Mask / MaskBitOffset | Validity bitmap and its bit offset; null mask means all valid |
| Offsets / OffsetWidth | String offsets; width 4 or 8, zero for fixed-width |

A rowset carries column/count metadata, selection, optional precomputed hashes,
and owner/destruction fields. A hash is defined only for selected rows.
[Column materialization](https://github.com/resetius/qumirdb/blob/f5e786f35ed95cdaa452eeaf31da5bca18071771/qdb/kernel/column_value.cpp) centralizes conversion
to kernel values; Qumir managed strings cannot be substituted for byte views.

## Reading Parquet strings

Since qumirdb PR #857 (#811), the scan reads every flat string column (`BYTE_ARRAY` whose Arrow
type is `STRING` or `LARGE_STRING`) itself with `TParquetColumnScan`
(`qdb/io/parquet/column_scan.cpp`), the reader that also decodes
[decimals](Decimal-arithmetic-typing#reading-parquet-decimals). Arrow's FileReader appended every
value to a dense `BinaryBuilder` with a reserve and an overflow check: 31% of single-threaded
TPC-H q1 on the Mac. `parquet::TypedColumnReader::ReadBatch` returns at most one page and here at
most 4096 values per call, as `ByteArray` pointers into the page (PLAIN) or its dictionary.

| Case | Variants | Rule |
|---|---|---|
| Data buffer | | lengths of the chunk summed first, the buffer grown once per chunk (doubling); then one copy and one offset store per value |
| Copy of a value | 1..16 bytes | two overlapping fixed-size loads and stores inside the value (three single bytes below 4): a `memcpy` call was 19% of a single-threaded scan of `l_returnflag` |
| | longer | `memcpy` |
| Offsets | `STRING` | 32 bits |
| | `LARGE_STRING` | 64 bits (files with a stored `large_utf8` Arrow schema) |
| | `STRING` past 2 GiB in one read | the offsets so far are widened to 64 bits and the batch comes as `LARGE_STRING`; `TParquetSource::Next` sets the batch schema field. Arrow split such a batch instead |
| NULL | | an empty value; the validity bitmap is allocated at the first NULL |
| Late lookup (`row_reader.cpp`) | | still the record reader with Arrow builder chunks; it fetches at most `late_materialization.max_rows` rows |

What is left in a string read is Arrow's dictionary gather into 16-byte `ByteArray` structs;
keeping the dictionary codes is step 2 of #811.

## Generated type helpers

The AST generator recursively produces helpers for the concrete pair of
types:

```text
rh_hash(LookupKey) -> i64
rh_hash(StoredKey) -> i64
rh_key_equal(StoredKey, LookupKey) -> bool
rh_key_equal(StoredKey, StoredKey) -> bool
key_owned_bytes(LookupKey) -> i64
key_clone_owned(LookupKey, <ptr u8>) -> StoredKey
```

Both hash overloads must use the same byte hash and struct combiner. Equality
must compare lengths first and then bytes. Composite helpers recurse through
nested fields and ignore generated padding.

`key_clone_owned` is recursive and type-directed. Fixed-width leaves are
copied directly. String leaves copy bytes into successive slices of one
caller-provided block and construct `OwnedString` handles pointing into those
slices.

Hashing changes require compatibility and performance checks; lookup and
stored representations must keep equal hashes for equal logical values. Hash values are process-local table
details; they are not persisted.


## Owned byte storage

Each new group receives one contiguous byte slice containing all string leaves
of its key. Generated clone code sets each `OwnedString.Data` into that slice.

Slices come from a table-owned chunked arena. Chunks start at 4 KiB and grow
geometrically up to 2 MiB; a request larger than that receives an exactly sized
chunk. Each chunk has a 24-byte `{magic, capacity, used}` header and allocations
bump the `used` offset. The magic distinguishes arena chunks from foreign or
legacy registry entries before their allocator fields are read; a mismatch
fails allocation without modifying the registry. This turns the allocation
cost from one allocation per unique string-bearing group into roughly one
allocation per arena chunk.

Only the most recent chunk accepts new slices. If a request does not fit, its
remaining tail is not revisited; this keeps allocation constant-time at the
cost of up to roughly 2x fragmentation for adversarial sizes. Ordinary short
string keys leave much smaller tails.

The table owns a registry of chunk bases. `aht_destroy` delegates its cleanup
to the shared `owned_arena_destroy` lifecycle helper, so allocation ownership
has one destruction path across aggregation and join kernels. Rehash copies
`OwnedString` handles and never clones or frees their bytes. If insertion fails
after allocation, the most recent slice is rewound; an empty chunk may remain
registered for reuse.

The registry reuses the three previously unused 8-byte scratch slots in
`HashTable`: `OwnedBlocks`, `OwnedBlockCount`, and `OwnedBlockCapacity` at
offsets 40, 48, and 56. The table ABI therefore remains 104 bytes.

Allocation must happen only after borrowed lookup reports a miss. A failure
during allocation or insertion must leave the table logically unchanged and
return an error.

## Float widths

A Parquet FLOAT (32-bit) column is read as `f32`: 4 bytes per value, no conversion,
in the native scan, in the late lookup and in the browser (`browser_parquet.js` maps FLOAT to
`f32`; hyparquet gives a `Float32Array` for a required column, which is copied as it is). NaN,
±inf, −0 and denormals keep their bits. DOUBLE stays `f64`.

| Part | FLOAT column `f` |
|---|---|
| Scan, late lookup | the Arrow `float32` buffer is the row-set column; the batch is not copied |
| Column statistics, row-group min/max | read as doubles (an `f32` value widens exactly), as for DOUBLE |
| Row-group predicate, comparison | exact: the `f32` range is an `f64` range of the same values; a literal beside `f32` operands is rounded to `f32` |
| Row-group predicate, `+ - *` on two `f32` operands | the `f64` result range is rounded outward to the `f32` grid (`rg_f32_round`) |
| Keys, sort, aggregates | stages 2 to 3 of the [Float32 engine plan](Float32-engine-plan) |

| SQL on a FLOAT column `f` | QumirDB | DuckDB 1.5.6 | PostgreSQL 18 (`real`) |
|---|---|---|---|
| `f = 0.1`, `f <= 0.1`, `f IN (0.1)` | `0.1` is `f64`; the row holding `0.1::FLOAT` does not match, `f > 0.1` matches it | `0.1` is DECIMAL(2,1), cast to FLOAT: the row matches | `0.1` is numeric, compared as double: no match |
| `f = 16777217` | no match for the row holding 16777216 | INTEGER cast to FLOAT: matches | no match |
| `f = 1e-1`, `f = 0.1::DOUBLE` | no match | DOUBLE comparison: no match | no match |
| `f + g` on two FLOAT columns | `f32` (16777216 + 3 = 16777220) | FLOAT (16777220) | `real` |
| printed value | float precision (`0.1`) | float precision (`0.1`) | float precision (`0.1`) |

- QumirDB compares like PostgreSQL. The regtest case
  `parquet_float/literal_compare` records this behaviour.
- The SQL type is PostgreSQL's REAL (decision of 2026-10-31): `CAST(... AS REAL)`
  is `f32` since stage 4 of the [Float32 engine plan](Float32-engine-plan), with
  PostgreSQL's result types, so a FLOAT column read as `f32` keeps the
  comparisons above. The plan makes REAL a 4-byte `f32` through the engine; it
  replaces the earlier proposal of a logical FLOAT over `f64`.
- Qumir has `f32` since [#410](https://github.com/resetius/qumirdb/pull/410); the engine keeps
  4-byte columns end to end since stage 6 of the [Float32 engine plan](Float32-engine-plan)
  ([#218](https://github.com/resetius/qumirdb/issues/218)).
