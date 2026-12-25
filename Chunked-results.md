`qdbd` sends the answer of `POST /api/run` while the query runs, in HTTP chunks, and gathers nothing. This is in development: PR #1212, which needs resetius/coroio PR 333 (`TResponse::WriteLastChunk`). It is a step towards unbounded Kafka queries ([Kafka tables](Kafka-tables)), but every query takes this path.

Terms:
- *Part*: the CSV text (`TCsvSink`, the same bytes as before) of the result-sink chunks that reached the query actor since the client's last fetch.
- *Window*: `[transport] window_chunks` / `window_bytes`, the unconfirmed chunks a remote sink may have in flight.
- *Last chunk*: the zero-length chunk that ends a chunked body (RFC 9112, section 7.1), followed by the trailer fields.

## Responses

| Case | Status and framing | Rule |
|---|---|---|
| Rows | 200, `Transfer-Encoding: chunked` | The headers go out when the first part is ready. Each part goes out as chunks of at most 64 KiB. The last chunk carries the trailers. |
| Empty answer | 200, chunked | The headers go out at the finish. The response is the last chunk with its trailers. |
| `EXPLAIN` | 200, chunked | One chunk with the plan text, no timings and no trailers. |
| Error before the first part (parse, plan, compile, no compute nodes, a cancel before any row) | 400, or 503 with no compute nodes; `Content-Length` | Unchanged. |
| Error after the headers (a compute error, a cancel mid-stream) | 200 headers already sent | The error text is the last data chunk. The body has no last chunk, and the server closes the connection. curl exits with 18 ("transfer closed with outstanding read data remaining"); Python `http.client` raises `IncompleteRead`. |
| HTTP/1.0 request | 200, no `Transfer-Encoding` (RFC 9112, section 6.1); the body ends when the connection closes | The parts are written as they are. There are no trailers, so no `X-Qdb-Rows` and `X-Qdb-Execute-Seconds`. A late error appends its text before the close, and the client cannot tell this from a complete answer. Neither can it tell an answer cut by the write timeout, which may end mid-row. |

## Timings

| Field | Where | Why |
|---|---|---|
| `X-Qdb-Planning-Seconds`, `X-Qdb-KernelBuild-Seconds`, `X-Qdb-JitLLVM-Seconds` | Headers of an executed query | Known before the fragments start. |
| `X-Qdb-Rows`, `X-Qdb-Execute-Seconds` | Trailers, announced by `Trailer: X-Qdb-Rows, X-Qdb-Execute-Seconds` | Known at the finish only. |

`Execute` runs from sending the fragments to the sink's finish, so it now also counts the time the sink waits for a slow client.

## Flow and backpressure

| Step | Who | What |
|---|---|---|
| 1 | Router | `Ask<TExecuteQueryResponse>(TExecuteQuery)`. The reply is the first part, or the whole answer if it ends in that reply. |
| 2 | Query actor | Formats each `TDataChunk` at once and sends the pending text, with `More = true` and `Seq` of its last chunk, to the client's pending fetch. It does not confirm the chunk. |
| 3 | Router | For a part with `More`, first asks for the next part (`TFetchQueryResult`), then writes the part in chunks of at most 64 KiB (`WriteBodyChunk`). After the write it sends `TDataConfirm{Seq}`. |
| 4 | Query actor | Forwards the confirm to the result sink, which may then send more. |
| 5 | Query actor | At the finish, an error or a cancel, sends the last part (`More = false`, final `Timing`) and stops. If a fetch is still due because the client is writing a part, the actor stops the compute actors at once and answers that fetch next (`TAwaitFetch`). |

A client that does not read blocks the socket write, so no confirm goes back. The sink then stops at its window, and the graph waits behind it. qdbd holds at most the window's chunks, as text in the query actor. The compute slots stay taken while a client reads slowly.

A chunk (at most 64 KiB of a part) that waits `[http] write_timeout_ms` (default 60 s) for the client cancels the query, as a hang-up does: the router drops the write, and the body ends without its last chunk (PR #1218). Each chunk gets its own clock, so the timeout counts the client's progress, not the size of a part: with the default a client must take 64 KiB a minute. The chunk may already be partly on the wire. If the timeout hits while the headers are written, coroio still counts the response as complete and keeps the connection (resetius/coroio#334). The clock runs only while a write waits, so a query that sends nothing for a long time keeps running.

The fetch is asked before the write, so the query always has a fetch to answer with its end. Every fetch gets an answer, and no `Ask` actor is left behind.

A client that hangs up cancels the query in one of two ways:
- the hang-up wait (`CancelOnHangUp`, on kqueue and epoll);
- a failed write: the router sends `TCancelQuery` and keeps fetching, without writing, until the last part.

## Consumers

| Consumer | Effect |
|---|---|
| `curl -D <file>` | Writes the trailers after the blank line that ends the headers. Checked with curl 8.7.1 (macOS), 8.18.0 (Ubuntu 26.04) and 8.20.0 (Ubuntu 26.10). Scripts that `awk` the dump file still find `X-Qdb-Execute-Seconds`. |
| `benchmark/cluster/run_suite.sh` | On curl exit 18, the tail of the body, which ends with the error, goes to `<q>.err`. |
| `benchmark/cluster/run_tpch_cluster.sh` | The timings come from headers and trailers. The error status shows the tail of the body. |
| Browser `fetch` | Cannot read trailers. qdbd sends no `Access-Control-Expose-Headers`, so it could not read the timing headers before either. No UI calls qdbd: the workbench and Demo Lab run the `qdb` CLI. |
