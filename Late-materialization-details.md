# Late materialization settings and lookup

Implementation reference checked against [`f5e786f`](https://github.com/resetius/qumirdb/commit/f5e786f35ed95cdaa452eeaf31da5bca18071771); the planner rule against [`5c5a48e8`](https://github.com/QumirLabs/qumirdb/commit/5c5a48e8e53e07871ef17c9bff2d92a6048cfefe). Fundamental explanations remain in [docs/arch](https://github.com/resetius/qumirdb/tree/master/docs/arch).

## Row Locator

The row locator is one `u64` value. The high 32 bits store the Parquet row
group id. The low 32 bits store the row offset in that group.

The name `__row_id__` is reserved. A Parquet file cannot have a column with
this name. A SQL query cannot use it as an output name.

## Planner Rule

How `ApplyLateMaterialization`
([late_materialization.cpp](https://github.com/QumirLabs/qumirdb/blob/5c5a48e8e53e07871ef17c9bff2d92a6048cfefe/qdb/plan/passes/late_materialization.cpp),
master `5c5a48e8`) treats each plan shape. The pass runs on the main plan and on
every CTE materialization after CTE demands are known. Terms:

- *Row chain*: filters only, down to one Parquet source (`MatchRowChain`); the
  columns the filters read are the *early columns*.
- *Direct columns*: the output projection lists plain identifiers of physical
  source columns, one output per projection, no alias lists, not `__row_id__`
  (`DirectOutputColumns`). Sort keys must be direct columns of the ordering
  projection too; they join the early columns.
- *Eager scan*: the source reads every output column. *Narrow scan + lookup*: the
  chain reads the early columns and the row locator, and a lookup task fetches the
  output columns for the at most `n` surviving rows.
- Settings (`[late_materialization]`): `enabled` (true), `max_rows` (100),
  `min_savings` (2.0; must be finite and at least 1). The cost estimate comes
  from `EstimateLookup` (below); the rewrite is taken when
  `(NarrowBytes + LookupBytes) * min_savings <= EagerBytes`.

| Plan shape | Eager scan | Narrow scan + lookup | Rule (`--verbose` reason) |
|---|---|---|---|
| `SELECT cols FROM t WHERE ... LIMIT n`: `Project(Limit(filters(source)))` | `n > max_rows`, or the savings are below `min_savings` | `n <= max_rows` and the savings reach `min_savings` | `output limit exceeds threshold`, `estimated byte savings are below threshold`; without the outer `Project` (`PushDownLimits` emits it) there is no output mapping and the shape is not considered |
| `SELECT cols FROM t WHERE ... ORDER BY k LIMIT n`: `[Project](TopSort(Project(filters(source))))`, `Limit(Sort(Project(...)))`, or `Limit(TopSort(...))` under `LIMIT n OFFSET m` | as above; also when a sort key is not a direct output column | as above, with `k` read early | `top-sort key is not a direct output column` |
| computed outputs (`a + 1`, `f(x)`, `*`-expansions with alias lists) | always | never | `final projection is not a direct source-column projection` |
| no `LIMIT`, or `LIMIT 0` | always | never | not a candidate; no reason is printed |
| a join, aggregate, `DISTINCT`, window or second source between the source and the limit | always | never | `plan is not a single-source row-preserving chain` |
| a source without row lookup (not an `IRowLookupSource`), or a file with a physical `__row_id__` column | always | never | `source has no row lookup capability`, `source contains a physical __row_id__ column` |
| a source that cannot estimate bytes | always | never | `source cannot estimate late-materialization bytes` |
| `enabled = false`, or `min_savings < 1` | always | never | `disabled`, `invalid minimum savings factor` |
| browser plans | always | never | `plan_export` turns the rule off; the browser runtime has no lookup task |

The cost model adds the narrow scan bytes and the lookup bytes. It gets
compressed and uncompressed sizes from Parquet metadata. It uses 1 MiB as an
estimated page size. It also computes an upper bound from full row-group
chunks. The lower value becomes the lookup estimate. This estimate is not an
exact count of bytes from disk.

## Parquet Lookup

The source resolves column names and types once for each lookup task. Each task
gets a read-only physical row reader. The readers share the `FileReader` that
the source has already opened. QDB does not open the file again.

For supported flat primitive, string and DECIMAL columns, the reader first
tries the page path. This path reads only pages that contain requested rows.
Some column types and page layouts cannot use this path. In that case, the
reader loads the affected row groups and then selects the rows. Both paths keep
column order and duplicate column names.

A DECIMAL column is read as the unscaled integer that Parquet stores: `INT32`,
`INT64`, or big-endian two's complement bytes in a `FIXED_LEN_BYTE_ARRAY` (any
length up to 16) or `BYTE_ARRAY`. The reader widens it to the 16-byte
`Decimal128` of the column type; the scale comes from the schema, so no value
is rescaled. The regression suite `decimal_parquet` covers `FLBA(4)`,
`FLBA(7)`, `FLBA(8)` and `FLBA(16)`; the unit test
`test_parquet_row_reader` also covers the integer storages.

If the page path starts, only `Invalid` and `NotImplemented` can cause a move
to the row-group path. An I/O error or a memory error stops the query.

The shared `FileReader` depends on three current rules:

- The input is an Arrow `ReadableFile`.
- Arrow pre-buffer is off.
- The lookup code does not use page-index or bloom-filter readers.

Code that changes one of these rules must also check shared access again.

## Logical Plan

The logical operator stores its input, locator name, and column map. It does
not store a live source pointer. After an S-expression parse, `SourceFactory`
provides the source. The plan pipeline checks that the operator has one lookup
source and then turns row locators on.

## CLI and Browser

These settings control the rule (see [Settings reference](Settings-reference)):

```text
--late_materialization:enabled=true|false
--late_materialization:max_rows=<n>
--late_materialization:min_savings=<factor>
```

`enabled = true` is the default. The default maximum is 100 rows. The default minimum
cost factor is 2.0. With `--verbose`, QDB prints the planner decision and its
byte estimates.

The browser runtime has no source lookup task. Plan export turns late
materialization off for browser plans.
