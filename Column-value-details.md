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

The engine computes with one float width, `f64`. Parquet FLOAT (32-bit) is a
storage width only: `WidenFloatColumns` in
[source.cpp](https://github.com/resetius/qumirdb/blob/master/qdb/io/parquet/source.cpp)
casts every FLOAT column to `f64` (Arrow `Cast`) when it turns an Arrow batch
into a row set. Scans and late lookups share this step, so the source schema
says `f64` and every plan, SQL or `--sexpr`, sees an ordinary direct `f64`
column: row-group pruning (FLOAT statistics are read as doubles) and late
materialization work as for DOUBLE. Widening is exact; NaN, ±inf, −0 and
denormals keep their values. The browser runtime also maps FLOAT to `f64`
(`browser_parquet.js`).

| SQL on a FLOAT column `f` | QumirDB | DuckDB 1.5.6 | PostgreSQL 18 (`real`) |
|---|---|---|---|
| `f = 0.1`, `f <= 0.1`, `f IN (0.1)` | `0.1` is `f64`; the row holding `0.1::FLOAT` does not match, `f > 0.1` matches it | `0.1` is DECIMAL(2,1), cast to FLOAT: the row matches | `0.1` is numeric, compared as double: no match |
| `f = 16777217` | no match for the row holding 16777216 | INTEGER cast to FLOAT: matches | no match |
| `f = 1e-1`, `f = 0.1::DOUBLE` | no match | DOUBLE comparison: no match | no match |
| `f + g` on two FLOAT columns | `f64` (16777216 + 3 = 16777219) | FLOAT (16777220) | `real` |
| printed value | widened double (`0.10000000149011612`) | float precision (`0.1`) | float precision (`0.1`) |

- QumirDB compares like PostgreSQL. The regtest case
  `parquet_float/literal_compare` records this behaviour.
- Following DuckDB needs a FLOAT type in the planner, because after the scan `f`
  is a plain `f64`. Proposal: a logical FLOAT type (a named type over `f64`, like
  DECIMAL over `i128`) in the source schema. Typing rounds an integer or exact
  decimal operand of a FLOAT comparison through `f32`
  (`(cast (cast x f32) f64)`, folded for literals). This is exact because
  widening is exact and monotonic. FLOAT arithmetic rounds its result to `f32`
  in the same way.
- That also needs DECIMAL literals: QumirDB types `0.1` as `f64`, so it cannot
  tell `0.1` (FLOAT comparison in DuckDB) from `1e-1` (DOUBLE comparison).
- Qumir has `f32` since [#410](https://github.com/resetius/qumirdb/pull/410).
  Keeping 4-byte columns through the kernels (a first-class `f32`) is future
  work of [#218](https://github.com/resetius/qumirdb/issues/218).
