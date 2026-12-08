# Hash partitioning properties (in development)

Work in progress: qumirdb PR #874 and the stacked PR #885, not merged yet. It replaces the join-to-aggregate special case of the lowerer (`CanAggregateOnJoinPartitions`) with a property that every operator gets and that every keyed consumer checks before it inserts an exchange.

Terms used below:
- **lane**: one task of an operator in the lowered graph; lane `j` of one operator feeds lane `j` of the next over a one-to-one connection.
- **partitioning**: `THashPartitioning {Keys, Partitions, Hash}` in `plan_lowerer.cpp`. A row lies on lane `rh_hash(key) mod Partitions`, where the key takes one column of each class of `Keys`, in order.
- **class**: a set of columns that hold one value in every row, such as both keys of an inner join pair.
- **Hash**: the key type name (`NKernel::PhysicalKeyTypeName`, the `TypeName` of `BuildAggregateKeyDescriptor` or `BuildJoinKeyDescriptor`). `rh_hash` is generated from that type, so two exchanges with equal names hash equal keys alike; the router (`THashShuffleTask::TRouter`) is `mod P` everywhere.
- **kept side**: a join input that connects lane to lane, without a shuffle.
- **match**: an input satisfies a consumer that needs rows with equal `K` on one lane when each of its classes has a column in `K` (`MatchKeys`).

The property is derived from the logical plan (`OutputPartitioning`, memoized per operator), because `OutputLanes` decides the lane counts before the children are lowered. An operator with one output lane has none.

## Derivation

| Operator | Variants | Output partitioning |
|---|---|---|
| filter | | the input's |
| project | a key column passed as a plain column (`TIdentExpr`, no column aliases) | the input's, renamed |
| | a class with no passed column; computed columns | none |
| grouped aggregate | the input matches the group keys | the input's, restricted to the group key columns; no exchange |
| | otherwise, plain or partial cascade | its own shuffle: group keys, `AggregatePartitions`, aggregate key hash |
| | global, grouping sets (the set id it shuffles by is dropped) | none |
| window | partial, or the input matches the partition keys | the input's; no exchange |
| | hash exchange by `PARTITION BY` | partition keys, `JoinPartitions(lanes)`, aggregate key hash |
| | no `PARTITION BY`, range scheme | none |
| keyed join | inner | per key pair: both columns, plus the kept side's class |
| | left, left semi, left anti | the left columns (null extension erases the right key) |
| | right, right semi, right anti | the right columns |
| | full | none |
| source, union, sort, limit, keyless join, CTE reference | | none (a CTE spool cut between nodes deals its batches over every segment) |

## Join exchange

`TJoinExchange {KeepLeft, KeepRight, KeyOrder, Partitions, Hash}` is decided once per join (`JoinExchange`, memoized) and used by both `OutputLanes` and `LowerJoin`. `KeyOrder` lists the join key positions the hash takes, in hash order.

| Case | Variants | Rule |
|---|---|---|
| runtime filter | the join publishes one | #874: both sides shuffle by the join hash, as before, because the build side's shuffle tasks produce the filter. #885: one filter build task per build lane builds it before the exchange, and the join follows the rows below |
| both sides kept | both match the join keys at equal positions, with equal `Partitions` and `Hash` | partition `j` reads lane `j` of both sides |
| one side kept | it matches a subset of the join keys, and the other side's keys at those positions have the same key type name | the kept side connects lane to lane; the other side shuffles into the kept side's partitions by the aggregate hash of the matched keys |
| | both sides could be kept | the larger one by estimated rows; ties keep the left |
| partition count | the kept side has fewer partitions than the join would choose (`JoinPartitions(max lanes)`) | not kept: reuse never narrows a join |
| | the two sides have different counts | only one is kept; the other side reshuffles into its count |
| otherwise | | both sides shuffle by the join hash, as before |

`TOperatorKernelSpec::HasPrecomputedHash` is per input. A shuffled side reads `batch.Hash` only when its shuffle hashed the whole join key, in join order, with the join's own key type. A kept side always hashes its keys itself, since its rowsets may carry the hash of another key. A grouped aggregate on kept partitions computes its table hashes itself, as before.

## Several nodes

| Case | Rule |
|---|---|
| correctness | qdbd lowers one global graph and routes by lane index, never by node, so reuse is correct for any coloring the partitioner chooses |
| a kept edge that the split cuts | one remote stream (sink and source) for that lane, instead of the streams of a shuffle; the partitioner already prefers the consumer's color |
| one-to-one chains | not kept in one color on purpose; follow-up |

## Next steps

| Step | What | Gain |
|---|---|---|
| 2 | publish a runtime filter without the build side's repartition: PR #885, a filter build task per build lane | a join with a filter keeps partitions too; with default settings a 4-join chain on one key went 40 → 22 shuffle tasks and a CTE joined with itself 26 → 20 (TPC-H SF1, 18 workers) |
| | keep one-to-one components in one partitioner color | kept edges stop crossing nodes |
| | a lane-to-lane consumer of a final aggregate gets its whole lane as one rowset (TPC-DS q78: +4–8% on the Mac with #874). PR #889 (not merged yet) makes the row join materialize its matches one output batch per call; splitting the aggregate output into batches is an open owner question | q78 back within ~1–5% of master |
