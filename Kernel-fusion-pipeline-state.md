Superseded by [[Pipeline kernel|Pipeline-kernel]] (implemented in #1085).

Draft design, not implemented. Estimate: [[Pipeline fusion estimate|Pipeline-fusion-estimate]] (not worth it as a general redesign now). What the state of a fused kernel looks like on the stage kernel ABI of #298 ([[Kernel ABI migrating an operator|Kernel-ABI-migrating-an-operator]]).

Fusion here means data-centric code generation (T. Neumann, "Efficiently Compiling Efficient Query Plans for Modern Hardware", PVLDB 4(9), 2011, doi:10.14778/2002938.2002940). One kernel runs one pipeline, from its source to its pipeline breaker, without materializing a `TRowSet` between the operators inside it.

## Rejected: a chain of kernels in one task

The state would be an array of `{execute, state, pending batch}`, one per operator, with the driver's status loop moved inside.
- Intermediate batches are still materialized with owner records; only the queue hops go away.
- The keep rule (only the current call's input, once) and per-node instrumentation would need exceptions.

## Pipeline state

Streaming operators keep no state between calls: `FilterState` and `ProjectState` hold only `{Params, Entry}`. So in a pipeline they contribute code, not state.

```
(type PipelineState <struct
  (Params <ptr KernelParams>)
  (Run <fnptr ...>)           ;; the fused code: filters, projections, probes, the sink's update
  (Builds <ptr <ptr u8>>)     ;; finished states of build tasks (hash tables), read-only
  (Sink <ptr u8>)             ;; the breaker's state (aggregate, sort...), or null when the output is a batch
  (Input <ptr TRowSet>)       ;; the kept source batch while it is being expanded
  (Cursor <ptr i64>)>)        ;; per probe level: the input row and the position in its match chain
```

| Part | Rule |
|---|---|
| Sink | Exactly the breaker library's state, made by its own `create` from its section of the words; opaque to the pipeline. |
| Builds | The new ABI element: `create` receives finished states of other tasks. They live in the query heap, are read-only after `FINISHED` and are shared by every probe lane (#952 in general form). |
| Cursor | Needed only when the output is a batch and probes expand rows (1:N). With a breaker sink one call consumes the whole input batch. |
| Words | The pipeline's words are the concatenation of its operators' sections; each part decodes its own section once in `create`. |
| Instrumentation | `qdb_observe_*` take the plan node id instead of a side, so EXPLAIN ANALYZE stays per node; row counts between fused operators are counted in the fused code and reported once per batch. |
| Retained inputs | Only the source batch is kept; the keep rule does not change. |

## Consequences

- The two-port hash join splits: its build becomes the sink of the build pipeline, its probe a step of the probe pipeline. The build, probe and materialize roles move there as code.
- The multi-port driver stays for boundaries where nothing fuses: symmetric and cross joins, exchanges.
- Filter and project remain kernels only at such boundaries.

## Open questions

- Where pipeline boundaries are cut: in the planner, or when building the task graph.
- How a probe task receives a build state: a dependency edge plus a query-level table of finished states.
- The measured cost of materialization between tasks today; it decides whether fusion pays off before a prototype.
