# Decimal arithmetic typing

How `DecimalBinaryValueType` (`qdb/kernel/annotate_type.cpp`) types a binary operator with
a DECIMAL operand, as of PR #404 (typing of `DECIMAL * DECIMAL`), PR #406 (its kernel), PR #429
(`SUM`) and PR #431 (integer operands).
*p* and *s* are precision and scale; *int digits* is `p - s`. `MaxDecimalPrecision` is 38,
the digits of `i128`; how a decimal is stored is in "Storage" below. An integer operand
counts as `DECIMAL(w, 0)` with `w` the digits of its SQL type (TINYINT 3, SMALLINT 5,
INTEGER 10, BIGINT 19). A literal beside a decimal is a decimal of its own digits: `100` is
`DECIMAL(3,0)`, `0.125` is `DECIMAL(3,3)` (a fractional literal of more than 18 digits stays
DOUBLE). DuckDB types an integer literal as INTEGER instead, so `DECIMAL(5,2) - 1` is
`DECIMAL(6,2)` here and `DECIMAL(13,2)` there; the value is the same. The same rules type the plan (`AnnotateExprType`) and the kernel
(`ExpandDecimal`), which then aligns the operands' scales with `qdb_decimal_scale_up`.

| SQL | Operands | Result type | Rule |
|---|---|---|---|
| `a + b`, `a - b` | decimal, decimal | `DECIMAL(min(38, max(int digits) + s + 1), s)`, `s = max(s1, s2)` | common scale, the wider integer part, one carry digit |
| `a + b`, `a - b` | decimal, integer | as decimal, decimal with the integer as `DECIMAL(w, 0)` | `DECIMAL(5,2) + BIGINT` is `DECIMAL(22,2)` |
| `a + b`, `a - b` | decimal, DOUBLE literal of more than 18 digits | `DECIMAL(min(38, p + 1), s)` of the decimal | the literal is converted to the decimal's scale |
| `a * b` | decimal, decimal | `DECIMAL(min(38, p1 + p2), s1 + s2)` | the digits of a product add; `s1 + s2 > 38` is a typing error (no DECIMAL type holds it: cast an operand to a smaller scale or to DOUBLE). Past 38 digits the `i128` product can overflow; see below |
| `a * b` | decimal, integer | `DECIMAL(min(38, p + w), s)` | the integer as `DECIMAL(w, 0)`; kernel `qdb_decimal_mul_i64` |
| `a / b` | decimal, decimal | `DECIMAL(int digits1 + s2 + s, s)`, `s = max(6, s1 + p2 + 1)`; when that precision passes 38: `DECIMAL(38, 38 - (int digits1 + s2))`, and DOUBLE when this scale is below `s1` | integral digits first, then fractional ones (`DecimalDivisionSpec`); a quotient that could not keep the dividend's scale is a DOUBLE. DuckDB types every `decimal / decimal` as DOUBLE |
| `a / b` | decimal, integer | the decimal's `DECIMAL(p, s)` | integer division of the scaled value (`qdb_decimal_div_i64`) |
| `a % b` | decimal, decimal or integer | `DECIMAL(min(38, max(int digits) + s), s)`, `s = max(s1, s2)` | common scale, the wider integer part (DuckDB's rule); the result takes the dividend's sign |
| `a < b`, `a = b`, ... | decimal, decimal or integer or fractional literal | `BOOLEAN` | both sides are scaled to the common scale |
| any of the above | decimal, non-literal DOUBLE | `DOUBLE` | an approximate operand makes the operation approximate: the decimal is converted like `CAST(... AS DOUBLE)` (except `%`, which has no DOUBLE kernel) |
| `NULL * a` | bare NULL, decimal | as `INTEGER * a` | a decimal in the NULL's place would double precision and scale |
| `CASE`, `COALESCE` | decimal, decimal or integer | `DECIMAL(min(38, max(int digits) + s), s)`, `s = max(s1, s2)` | an integer branch counts as `DECIMAL(w, 0)`; beside a non-literal DOUBLE the result is DOUBLE |
| `SUM(a)` (also the window `sum`) | decimal | `DECIMAL(38, s)` | a sum needs more digits than its terms, as in DuckDB; `avg` is `sum / count` and keeps that type |

Zero divisors: `/` and `%` of exact numbers yield NULL (a `NULLIF` guard is added when the
divisor is not a non-zero literal), so their result is nullable.

## Storage

As of PR #434 (with #433 and #435), `DecimalStorageOf` (`qdb/plan/types/decimal.h`) picks
the integer that holds the unscaled value: a plain `i64` for p <= 18, the 16-byte `BinInt`
struct around an `i128` for p 19..38. Keys, payload, sort and min/max treat an `i64`
decimal as the `i64` it is (`PhysicalValueType`); the Parquet scan reads decimal columns
into their storage itself (`TParquetColumnScan`). `ExpandDecimal` computes every operation
in a storage that holds its result:

| SQL | Storage of the computation | Rule |
|---|---|---|
| `a + b`, `a - b`, `a % b`, CASE / COALESCE | the result's | operands are converted to the result's spec; an `i64` result uses the `i64` operators |
| `a < b`, `a = b`, ... | common scale, wider integer part of both sides | a BIGINT side counts 19 digits, so `decimal < bigint` compares in `i128` |
| `a * b` | the result's | at most 18 digits: `i64` multiply; more: both operands widened to `i128` first |
| `a / b`, decimal / decimal | `i128` | the dividend is scaled up past both scales; an `i64` result is narrowed back |
| `a / b`, decimal / integer; `-a` | the operand's | |
| `SUM(a)` | `i128` | the result is `DECIMAL(38, s)`; an `i64` argument is widened per value |
| literal | `i64` | a literal has at most 18 digits |

A cast between the storages widens with `qdb_decimal_from_unscaled` and narrows with
`qdb_decimal64_narrow`; kernels for `i64` decimals are named `qdb_decimal64_*`. A function
call `ExpandDecimal` does not lower rejects an `i64` decimal argument, which would
otherwise reach it as the unscaled integer.

### Reading Parquet decimals

`TParquetColumnScan` (`qdb/io/parquet/column_scan.cpp`; `TDecimalColumnScan` in `decimal_scan.cpp`
before qumirdb PR #857, which added strings, see [Column value representation](Column-value-details#reading-parquet-strings))
reads every flat DECIMAL column of a scan itself; Arrow's FileReader would convert each value to `Decimal128`. It calls
`parquet::TypedColumnReader::ReadBatch`, which returns the levels and raw values of at most
one page and here at most 4096 rows per call, and stores each value in the storage of the
column's precision (`DecimalStorageOf`). A NULL row holds 0 and is cleared in the validity
bitmap, which is allocated at the first NULL.

| Parquet physical type | `i64` storage (p <= 18) | `i128` storage (p 19..38) | Rule |
|---|---|---|---|
| `INT64` | the page decoder writes into the output buffer | widened | no copy after the page decoder; with NULLs the dense values are spread in place from the back |
| `INT32` | widened from the 4096-row chunk | widened | |
| `FIXED_LEN_BYTE_ARRAY(L)`, L <= 16 | big-endian decode | big-endian decode | the decoder returns pointers into the page (PLAIN) or its dictionary; L is a template parameter, so a value is one or two loads and a byte swap; L > 8 for p <= 18 is decoded in `i128` and truncated |
| `BYTE_ARRAY` | big-endian decode | big-endian decode | lengths vary per value: a byte loop |

Before PR #443 the scan used the record reader: `FIXED_LEN_BYTE_ARRAY` and `BYTE_ARRAY`
values were copied into Arrow `FixedSizeBinaryBuilder`/`BinaryBuilder` chunks first and read
back one `GetView`/`IsNull` per value, about 10 ns per value more than `INT64` (#403). The
late lookup (`row_reader.cpp`) still decodes decimals through `Decimal128` (#444).

## DECIMAL * DECIMAL: the digit cap and DuckDB

The product rule above follows DuckDB 1.5.6 for operands that need 128-bit storage and
deviates for narrow ones. Observed with `SELECT typeof(a * b)` (DuckDB 1.5.6, 2026-10-30):

| Operands | DuckDB 1.5.6 | qdb | Note |
|---|---|---|---|
| `DECIMAL(10,0) * DECIMAL(10,0)` | `DECIMAL(18,0)` | `DECIMAL(20,0)` | both operands fit int64: DuckDB keeps int64 storage and raises `Overflow in multiplication of DECIMAL(18)` when the product does not fit 18 digits |
| `DECIMAL(15,2) * DECIMAL(15,2)` | `DECIMAL(18,4)` | `DECIMAL(30,4)` | same; TPC-H `l_extendedprice * (1 - l_discount)` is `DECIMAL(18,4)` there and `DECIMAL(31,4)` here, both `DECIMAL(38,4)` after `sum` in DuckDB |
| `DECIMAL(20,0) * DECIMAL(10,0)` | `DECIMAL(30,0)` | `DECIMAL(30,0)` | one operand already needs 128-bit storage: the digits add |
| `DECIMAL(18,0) * DECIMAL(19,0)` | `DECIMAL(37,0)` | `DECIMAL(37,0)` | |
| `DECIMAL(31,4) * DECIMAL(16,2)` | `DECIMAL(38,6)` | `DECIMAL(38,6)` | 47 digits capped at 38; DuckDB raises `Overflow in multiplication of DECIMAL(38)` when the product does not fit |
| `DECIMAL(38,10) * DECIMAL(5,3)` | `DECIMAL(38,13)` | `DECIMAL(38,13)` | |
| `DECIMAL(25,20) * DECIMAL(25,20)` | error: needed scale 40 | error: needs scale 40 | no DECIMAL type has scale 40 |

The 18-digit cap is DuckDB's storage decision (an int64 product with an overflow check
instead of widening to its 128-bit type). qdb computes every decimal in `i128`, so the
product keeps its true digit count; a declared `DECIMAL(18,4)` whose value has 26 digits
would be a wrong type here. Only the printed type differs: the scale, and so the printed
value, is the same `s1 + s2` in both engines.

Overflow of a `DECIMAL(38, s)` product: DuckDB reports a run-time error. qdb has no run-time
error channel from kernels; the `i128` product wraps, like `+`, `-`, unary `-` and
`decimal * integer` do today (issue #220 tracks the same gap for scale alignment).
