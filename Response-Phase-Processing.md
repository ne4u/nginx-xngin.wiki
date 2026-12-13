# Response Phase Processing

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [module/ngx_http_xngin_module.h](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h)
- [module/ngx_http_xngin_resp.c](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_resp.c)
- [test/cases/resp_path_util.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/resp_path_util.py)
- [test/cases/test_known_bugs_conn.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_known_bugs_conn.py)
- [test/cases/test_known_bugs_resp.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_known_bugs_resp.py)
- [test/cases/test_res_hdr_edits.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_res_hdr_edits.py)
- [test/cases/test_resp_path_precond.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_resp_path_precond.py)
- [test/cases/test_resp_path_streaming.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_resp_path_streaming.py)
- [test/cases/test_resp_terminate_closes.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_resp_terminate_closes.py)

</details>



This page details the response phase processing architecture within `ngx_http_xngin_module`. The response phase handles upstream response interception, header and body filters, response buffering, asynchronous agent round-trips (`http-response NOTIFY`), compression inflation for inspection (gzip/brotli), and verdict-time response mutations (`res-hdr-set`, `res-hdr-unset`, and `res-body`), as well as introducing asynchronous response tapping.

Sources: [module/ngx_http_xngin_resp.c:1-15](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_resp.c#L1-L15), [module/ngx_http_xngin_module.h:1-25](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L1-L25)

---

## 3.4.1 Response Filter Hook Architecture

The module acts as both a header filter and a body filter by capturing and replacing Nginx's top-level filter hooks during module initialization (`ngx_http_xngin_filters_init`). This allows `ngx_http_xngin_module` to intercept outgoing responses before any bytes are transmitted to the client, keeping `headers_out` fully mutable.

Title: "Filter Hook Architecture Code Mapping"
```mermaid
graph TD
    subgraph "Initialization Space"
        Init["ngx_http_xngin_filters_init"] --> HookH["ngx_http_top_header_filter"]
        Init --> HookB["ngx_http_top_body_filter"]
    end
    subgraph "Execution Filter Space"
        HookH --> CustH["ngx_http_xngin_header_filter"]
        HookB --> CustB["ngx_http_xngin_body_filter"]
        CustH --> NextH["ngx_http_xngin_next_header"]
        CustB --> NextB["ngx_http_xngin_next_body"]
    end
```

Sources: [module/ngx_http_xngin_resp.c:18-38](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_resp.c#L18-L38), [module/ngx_http_xngin_resp.c:115-128](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_resp.c#L115-L128)

---

## 3.4.2 Upstream Response Buffering, Body Collection, and Inflation

When an `http-response` inspection agent is enabled, the module must hold the response headers and collect the response body before dispatching a notification to the agent. Because upstream services reuse their buffer allocations once consumed, the response filter copies each incoming buffer into pool-owned memory (`ngx_chain_t` nodes) until `last_buf` is encountered.

* **Buffer Duplication:** Incoming buffers are traversed and cloned into Nginx request pool allocations.
* **Stream Accumulation:** `ngx_http_xngin_resp_collect` manages the accumulation state, appending chunks to the context's body chain.
* **Hold State:** `ctx->resp_hold` is asserted, causing the header filter to return `NGX_OK` without invoking the downstream filter chain, preventing premature transmission.

### Gzip and Brotli Inflation for Inspection

If the upstream response contains compressed content (e.g., via `content-encoding: gzip` or `br`), the module can optionally inflate the payload for inspection.

* **Brotli Inspection:** Utilizes Brotli decoder bindings to stream-decode Brotli payloads into a contiguous buffer.
* **Gzip/Deflate Inspection:** Utilizes zlib's `inflateInit2` to automatically detect gzip or deflate streams.
* **Size Limits and Bypasses:** If the inflated size exceeds `res_body_max`, the function returns `NGX_BUSY`, causing the module to bypass inspection and forward the original compressed chain safely. Corrupt inputs return `NGX_ERROR` to trigger the configured fail policy.

Sources: [module/ngx_http_xngin_resp.c:10-15](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_resp.c#L10-L15), [module/ngx_http_xngin_resp.c:77-78](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_resp.c#L77-L78)

---

## 3.4.3 HTTP-Response NOTIFY and Agent Dispatch

Once the full response body or configured collection limit is reached, the module builds an XNAP `NOTIFY` frame containing response attributes and triggers an agent round-trip.

Title: "Response Dispatch and Verdict State Machine"
```mermaid
stateDiagram-v2
    direction TB
    [*] --> ngx_http_xngin_resp_collect: "CollectBuffers"
    ngx_http_xngin_resp_collect --> ngx_http_xngin_resp_dispatch: "LastBufferReached"
    ngx_http_xngin_resp_dispatch --> WaitVerdict: "SendNotifyOverXnap"
    WaitVerdict --> ngx_http_xngin_resp_timeout: "TimerExpired"
    WaitVerdict --> ngx_http_xngin_resp_finalize: "ReceiveVerdict"
    ngx_http_xngin_resp_timeout --> ngx_http_xngin_resp_fail: "FailOpenOrClose"
    ngx_http_xngin_resp_fail --> ngx_http_xngin_resp_finalize: "FallbackEmit"
```

* `ngx_http_xngin_resp_dispatch`: Serializes response metadata into the XNAP protocol stream and registers the request context [module/ngx_http_xngin_resp.c:74-74](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_resp.c#L74-L74).
* `ngx_http_xngin_resp_timeout`: Handles agent response timeouts, invoking fail-open or fail-close error handlers [module/ngx_http_xngin_resp.c:62-62](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_resp.c#L62-L62).
* `ngx_http_xngin_resp_fail`: Applies failure policies when the agent times out or disconnects [module/ngx_http_xngin_resp.c:75-76](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_resp.c#L75-L76).
* `ngx_http_xngin_resp_collect`: Collects inbound chunks into request memory pools [module/ngx_http_xngin_resp.c:77-78](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_resp.c#L77-L78).

Sources: [module/ngx_http_xngin_resp.c:61-78](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_resp.c#L61-L78)

---

## 3.4.4 Response Verdicts, Mutations, and Limits

When a verdict is received from the agent (or a fail-open/fail-close policy triggers), response headers and bodies are mutated accordingly before emission.

### Mutation Handling Functions

| Function Name | Role / Implementation Details |
| :--- | :--- |
| `ngx_http_xngin_res_hdr_unset_one` | Iterates over `r->headers_out`, clears matching header hashes, and calls specialized clear functions. |
| `ngx_http_xngin_res_hdr_set_one` | Updates existing headers or pushes new entries into `r->headers_out.headers`. |
| `ngx_http_xngin_resp_release` / `settle` | Finalizes the response state, applies headers, and passes the body chain down the filter chain [module/ngx_http_xngin_resp.c:70-71](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_resp.c#L70-L71). |

Sources: [module/ngx_http_xngin_resp.c:68-72](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_resp.c#L68-L72)

---

## 3.4.5 Async Response Tap Overview

For low-overhead monitoring and non-blocking auditing, `xngin_response async` enables asynchronous response tapping. Unlike synchronous holding modes, async tapping forwards frames to agents without delaying client delivery or holding response buffers.

For deep technical details on tap frames, res_body_max truncation, tap queue watermarks, queue shedding, and sendfile handling, see [Async Response Tap](Async-Response-Tap).

Sources: [module/ngx_http_xngin_resp.c:27-38](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_resp.c#L27-L38)

