# CedarDB: strict comparison with an aggregate loses rows (TPC-H Q22)

A wrong result found on 2026-12-25 during [TPC-H SF100: CedarDB, DuckDB and QumirDB](TPC-H-SF100-CedarDB).
This page keeps everything needed to report it. Reported on 2026-12-25: https://github.com/cedardb/issues/issues/86.

`column > (select avg(...))` and `column < (select avg(...))` compare with the average rounded to the scale of the column.
Rows equal to the rounded value are lost.

| Item | Value |
|---|---|
| Version | `PostgreSQL 16.3 compatible CedarDB v2026-12-21, compiled on 2026-12-21, x86_64 build`, Community Edition |
| Archive | `cedar-amd64.tar.xz`, sha256 `bd4a48e90c263f045742fdbbcca64f22b5f26a1e6d21d97a2e14360e5c5b6c3b` |
| Host | Ubuntu 26.04, Ryzen AI Max Pro 385 (Zen 5, AVX-512), 16 threads |
| Settings | default; also seen with `memorysize` 42G |
| Issue tracker | https://github.com/cedardb/issues, template "Bug" |

## Small example

A new database with the default settings, in memory or on disk, `cedardb --interactive`:

```sql
create table a(v numeric(15,2));
insert into a values (1.00), (2.00), (2.00);  -- avg(v) = 1.666...
create table t as
  select i as id, cast(1.60 + (i % 16) * 0.01 as numeric(15,2)) as v from generate_series(1, 16) g(i);
select count(*) from t where v >  (select avg(v) from a);      -- 8, the right answer is 9
select count(*) from t where v - (select avg(v) from a) > 0;   -- 9
```

The lost row is `v = 1.67`: 1.67 > 1.666…, but not 1.67 > 1.67.

## What is affected

| Comparison | Result |
|---|---|
| `>` an average that rounds up (1.666… to 1.67) | wrong |
| `<` an average that rounds down (1.333… to 1.33) | wrong |
| `>` `max` of a `numeric(38,21)` column | wrong |
| `>` an average from a subquery in `FROM` | wrong |
| integer column `>` average of integers (166.67) | wrong |
| `>=`, `<=` with an average | right in the cases tried |
| `column - (subquery) > 0` | right |
| the average as a literal | right |
| `>` a plain table column, `numeric(20,6)`, `numeric(38,21)` or `double precision` | right |
| the same query over a view on a Parquet file | right |

The plan of the wrong query is a `singletonjoin` over a table scan. The cause inside CedarDB is not known; this is what SQL shows.

## TPC-H

| Item | Value |
|---|---|
| Query, scale | Q22, SF100 |
| Q22 country codes | 13, 31, 23, 29, 30, 18, 17: the validation values of the TPC-H specification, so no `qgen` seed is involved |
| Data | `dbgen` data: customers 3750001 to 3900000 are equal to the DuckDB 2.0.1 `dbgen(sf=100, children=100, step=25)` output, and `lineitem` has 600,037,902 rows. `dbgen` takes no seed |
| Load | `create table customer as (select * from 'customer.parquet')`, money columns `numeric(15,2)`, no keys |
| Average balance in Q22 | 4998.769056963132322922350 (1909115881682 cents over 3819172 customers) |
| Lost customer | `c_custkey` 3816516, `c_phone` 29-937-902-7054, `c_acctbal` 4998.77, no orders |
| Repeats | 8 of 8 executions |

| Row of country 29 | `numcust` | `totacctbal` |
|---|---:|---:|
| CedarDB, own storage | 91123 | 683678024.88 |
| CedarDB on Parquet | 91124 | 683683023.65 |
| DuckDB 2.0.1 | 91124 | 683683023.65 |
| QumirDB `a6b10970` | 91124 | 683683023.65 |

- The other six rows are right. Without the other conditions of Q22 the comparison loses 12 customers, all with the balance 4998.77.
- With the same codes SF1 and SF10 give right answers: at these scales no balance falls into the gap.

The query:

```sql
select cntrycode, count(*) as numcust, sum(c_acctbal) as totacctbal
from (
  select substring(c_phone from 1 for 2) as cntrycode, c_acctbal
  from customer
  where substring(c_phone from 1 for 2) in ('13', '31', '23', '29', '30', '18', '17')
    and c_acctbal > (
      select avg(c_acctbal) from customer
      where c_acctbal > 0.00
        and substring(c_phone from 1 for 2) in ('13', '31', '23', '29', '30', '18', '17'))
    and not exists (select * from orders where o_custkey = c_custkey)
) as custsale
group by cntrycode
order by cntrycode;
```
