# Async Response Tap

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [module/ngx_http_xngin_conn.c](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_conn.c)
- [test/cases/test_cache_tap.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_cache_tap.py)
- [test/cases/test_resp_async_tap.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_resp_async_tap.py)
- [test/cases/test_tap_capacity.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_tap_capacity.py)
- [test/cases/test_tap_upstream_input.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_tap_upstream_input.py)
- [test/harness/resp_tap_util.py](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/resp_tap_util.py)
- [test/harness/test_prom_parse.py](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/test_prom_parse.py)

</details>



## Purpose and Scope

The Async Response Tap (`xngin_response async`) provides a non-blocking observation mechanism for Nginx HTTP response headers and bodies. Unlike synchronous response holding (`xngin_response on`), which intercepts and pauses the response downstream until the agent returns a verdict, the async tap transmits a `NOTIFY` frame containing response metadata followed by streaming `TAP` body frames to the xngin agent concurrently while the response flows unimpeded to the client. This section details configuration bounds, wire parity, data flow architecture, stream slot allocation, queue watermarks, payload truncation bounds (`res_body_max`), `sendfile` integration, and associated telemetry.

Sources: [test/cases/test_resp_async_tap.py:1-124](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_resp_async_tap.py#L1-L124), [test/cases/test_tap_capacity.py:1-12](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_tap_capacity.py#L1-L12)

---

## 1. Configuration Directives and Group Binding

Enabling the async response tap requires pairing the response directive with an active agent group specification. The module supports `xngin_response async` alongside content-type filtering directives such as `xngin_response_types` and timeout bounds via `xngin_tap_timeout`.

* **`xngin_response async`**: Instructs the response filter chain to tee response data to the designated agent group asynchronously.
* **`xngin_response_types`**: Restricts tap activation to matching MIME types (or `*` for all types) [test/cases/test_resp_async_tap.py:66-71](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_resp_async_tap.py#L66-L71).
* **`xngin_tap_timeout`**: Binds the maximum duration an idle or active tap can remain open before worker-level reclamation terminates the stream [test/cases/test_tap_capacity.py:1-12](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_tap_capacity.py#L1-L12).
* **Group Validation**: Locations configured with `xngin_response` must inherit or explicitly define either `xngin_group` or `xngin_response_group`. Omitting the group triggers a configuration warning and disables tapping at runtime [test/cases/test_resp_async_tap.py:84-107](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_resp_async_tap.py#L84-L107).

Sources: [test/cases/test_resp_async_tap.py:66-107](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_resp_async_tap.py#L66-L107)

---

## 2. Wire Parity and Data Flow Architecture

When configured in `async` mode, the module guarantees byte-for-byte wire parity with `xngin_response off` for the client. Early hints, headers, and body segments reach the downstream client immediately without waiting for agent acknowledgment, while parallel connections handle frame dispatch using event loop primitives such as `ngx_http_xngin_conn_write` defined in [module/ngx_http_xngin_conn.c:12-12](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_conn.c#L12-L12).

Title: "Data Flow and Wire Parity Architecture"
```mermaid
graph TD
    Client["ClientSocket"] -->|"Reads Body / Early Hints"| NginxWorker["ngx_http_xngin_module"]
    NginxWorker -->|"Direct Delivery"| Client
    NginxWorker -->|"Asynchronous NOTIFY / TAP"| AgentConn["ngx_http_xngin_conn_t"]
    AgentConn -->|"ngx_http_xngin_conn_write"| AgentSocket["XnginAgentSocket"]

    style Client fill:none,stroke:#333,stroke-width:1px
    style NginxWorker fill:none,stroke:#333,stroke-width:1px
    style AgentConn fill:none,stroke:#333,stroke-width:1px
    style AgentSocket fill:none,stroke:#333,stroke-width:1px
```
Sources: [test/cases/test_resp_async_tap.py:121-141](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_resp_async_tap.py#L121-L141), [module/ngx_http_xngin_conn.c:11-21](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_conn.c#L11-L21)

---

## 3. Response NOTIFY Metadata & Content Tracking

Before streaming body chunks, the async tap initializes a stream slot and emits a response `NOTIFY` frame containing response headers, HTTP status codes, content types, and content lengths. Test harnesses verify that static files and proxied responses correctly populate these telemetry fields prior to dispatch:

```python
rs = wait_stats(s.agents[0], lambda x: x["res_streams"])
r = rs["res_streams"][-1]
assert r["content_type"] == "text/html; charset=utf-8"
assert r["content_length"] == len(HTML)
```

* `content_type`: Captured from upstream or Nginx internal type resolution [test/cases/test_resp_async_tap.py:33-61](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_resp_async_tap.py#L33-L61).
* `content_length`: Tracks explicit length attributes or dynamic chunked boundaries.

Sources: [test/cases/test_resp_async_tap.py:33-62](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_resp_async_tap.py#L33-L62), [test/harness/resp_tap_util.py:1-12](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/resp_tap_util.py#L1-L12)

---

## 4. Tap Queues, Stream Slots, and Capacity Management

Each active tap claims a stream slot within the agent connection's stream table managed by `ngx_http_xngin_stream_add` and `ngx_http_xngin_stream_find` [module/ngx_http_xngin_conn.c:161-206](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_conn.c#L161-L206). The capacity of concurrent taps is bound by `max_streams` configured per agent group.

Title: "Stream Table Lookup and Gauge Management Pipeline"
```mermaid
graph TD
    StreamEntry["IncomingStreamID"] --> StreamHome["ngx_http_xngin_stream_home"]
    StreamHome --> StreamFind["ngx_http_xngin_stream_find"]
    StreamFind -->|Slot Empty| StreamAdd["ngx_http_xngin_stream_add"]
    StreamAdd --> ConnGauge["ngx_http_xngin_conn_gauge"]
    ConnGauge --> QueueWatermark["Worker Output Queue & HWM"]

    style StreamEntry fill:none,stroke:#333,stroke-width:1px
    style StreamHome fill:none,stroke:#333,stroke-width:1px
    style StreamFind fill:none,stroke:#333,stroke-width:1px
    style StreamAdd fill:none,stroke:#333,stroke-width:1px
    style ConnGauge fill:none,stroke:#333,stroke-width:1px
    style QueueWatermark fill:none,stroke:#333,stroke-width:1px
```

### Watermarks and Shedding
* **Memory Bounding**: Staged tap payloads stream incrementally in frames bounded by maximum payload thresholds (`FRAME = 16384 - 32` bytes) [test/harness/resp_tap_util.py:22-25](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/resp_tap_util.py#L22-L25).
* **Gauges**: Worker state metrics are updated idempotently via `ngx_http_xngin_conn_gauge` to track ready states, stream counts, and queued bytes [module/ngx_http_xngin_conn.c:79-110](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_conn.c#L79-L110).
* **Tap Timeouts**: Idle or unresponsive taps exceeding configured limits are forcefully reaped, releasing stream table identifiers back to the connection pool [test/cases/test_tap_capacity.py:1-12](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_tap_capacity.py#L1-L12).

Sources: [module/ngx_http_xngin_conn.c:79-206](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_conn.c#L79-L206), [test/cases/test_tap_capacity.py:1-185](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_tap_capacity.py#L1-L185), [test/harness/resp_tap_util.py:20-25](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/resp_tap_util.py#L20-L25)

---

## 5. Sendfile and Zero-Copy Handling

When Nginx serves static assets via `sendfile`, the response filter intercepts file descriptors without copying payload bytes into user-space memory buffers.
* The async response tap hooks into output chain links, teeing data buffers into the asynchronous tap queue.
* If file chunks exceed maximum frame sizes, they are segmented into valid XNAP `TAP` body blocks.
* Zero-copy semantics are preserved on client-facing sockets, ensuring async inspection introduces no performance degradation or latency penalty on the critical delivery path [test/cases/test_cache_tap.py:1-15](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_cache_tap.py#L1-L15).

Sources: [test/cases/test_resp_async_tap.py:49-62](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_resp_async_tap.py#L49-L62), [test/cases/test_cache_tap.py:1-41](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_cache_tap.py#L1-L41)

---

## 6. Tap Statistics and Telemetry

Operators can inspect async tap health and throughput via administrative status endpoints (such as `xngin_status`) or programmatic test assertions. Statistics exposed per agent group include:
* Active and historical `res_streams` counts [test/cases/test_resp_async_tap.py:39-44](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_resp_async_tap.py#L39-L44).
* Truncation and dropped frame metrics due to watermark shedding or timeouts [test/cases/test_tap_capacity.py:48-50](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_tap_capacity.py#L48-L50).
* URI patterns and stream lifecycle states (`LAST` frame delivery confirmation) [test/harness/resp_tap_util.py:147-168](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/resp_tap_util.py#L147-L168).

Sources: [test/cases/test_resp_async_tap.py:39-44](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_resp_async_tap.py#L39-L44), [test/cases/test_tap_capacity.py:48-50](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_tap_capacity.py#L48-L50), [test/harness/resp_tap_util.py:147-168](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/resp_tap_util.py#L147-L168)

