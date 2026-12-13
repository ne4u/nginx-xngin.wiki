# Request Phase Processing

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [changelog.d/119.fixed.md](https://github.com/ne4u/nginx-xngin/blob/main/changelog.d/119.fixed.md)
- [module/ngx_http_xngin_repl.c](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_repl.c)
- [module/ngx_http_xngin_req.c](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_req.c)
- [test/cases/test_config_errors.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_config_errors.py)
- [test/cases/test_known_bugs_req.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_known_bugs_req.py)
- [test/cases/test_notify_build.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_notify_build.py)
- [test/cases/test_req_body_paths.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_req_body_paths.py)
- [test/cases/test_req_verdict_paths.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_req_verdict_paths.py)
- [test/cases/test_verdict_field_types.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_verdict_field_types.py)

</details>



This page details the request phase processing pipeline within `ngx_http_xngin_module`. The scope covers the interception of HTTP requests during the Nginx access phase, the serialization of request metadata into an XNAP `NOTIFY` frame (including slim NOTIFY optimizations and large variable handling), request body inspection and streaming policies using zero-copy borrowed buffers, multi-stream agent dispatch, early verdicts, and the subsequent parsing and application of agent verdicts (including header mutations, body alterations, denies, redirects, commit semantics, and fail-open/fail-close overrides).

Sources: `module/ngx_http_xngin_module.h` [module/ngx_http_xngin_module.h:1-211](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L1-L211), `module/ngx_http_xngin_req.c` [module/ngx_http_xngin_req.c:1-210](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_req.c#L1-L210)

---

## 1. NOTIFY Construction & Slim NOTIFY

When an HTTP request enters the access phase handler, the module constructs an XNAP `NOTIFY` frame payload (`XNAP_FRAME_NOTIFY`). This serialization routine uses `ngx_xnap_wbuf_t` write buffers to serialize structured metadata, including the request method, scheme, URI, and nested key-value lists (`KVL`) representing HTTP headers and forwarded variables.

Key functions and gates involved in NOTIFY construction:
- `ngx_http_xngin_emit_headers()`: A shared two-pass KVL header emitter that calculates the exact payload length first, then streams entries straight into the write buffer without staging buffers [module/ngx_http_xngin_req.c:103-188](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_req.c#L103-L188).
- `ngx_http_xngin_hdr_pass()`: Evaluates include/exclude gates for individual header names using case-insensitive comparison [module/ngx_http_xngin_req.c:29-64](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_req.c#L29-L64).
- `ngx_http_xngin_hdr_emit()`: Filters headers to ensure mandatory protocol fields like `content-encoding` are preserved when body decoding is enabled [module/ngx_http_xngin_req.c:73-86](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_req.c#L73-L86).
- `ngx_http_xngin_vars_prepare()`: Snapshots `xngin_var` values into `ctx->vars_vals` prior to binding so that re-encodes see consistent values [module/ngx_http_xngin_req.c:195-210](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_req.c#L195-L210).

Slim NOTIFY optimizations occur when subrequests or requests without bodies (or bodies exceeding `xngin_body_max`) are processed. In these scenarios, body inspection is bypassed or truncated, emitting a headers-only notification flagged as `body-truncated` to avoid unnecessary payload transmission [test/cases/test_req_body_paths.py:39-65](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_req_body_paths.py#L39-L65). Large Nginx variables exceeding normal per-variable limits trigger alternative multi-segment encoding paths to ensure complete propagation without buffer overflows [test/cases/test_notify_build.py:38-77](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_notify_build.py#L38-L77).

Title: "Code Entity Space for NOTIFY Construction"
```mermaid
graph TD
    A["ngx_http_request_t"] --> B["ngx_http_xngin_emit_headers"]
    A --> C["ngx_http_xngin_vars_prepare"]
    B --> D["ngx_http_xngin_hdr_pass"]
    B --> E["ngx_http_xngin_hdr_emit"]
    B --> F["ngx_xnap_wbuf_t"]
    C --> F
    F --> G["XNAP_FRAME_NOTIFY"]
```
Sources: `module/ngx_http_xngin_req.c` [module/ngx_http_xngin_req.c:29-210](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_req.c#L29-L210), `test/cases/test_req_body_paths.py` [test/cases/test_req_body_paths.py:39-65](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_req_body_paths.py#L39-L65)

---

## 2. Body Inspection, Streaming & Zero-Copy Borrowed Buffers

Depending on location configuration rules (`xngin_body_inspect`), request bodies may be buffered in memory or streamed incrementally to the external agent.

- **Buffered Inspection:** If content length is defined and fits within configured memory thresholds, the request body is loaded prior to dispatch using buffer chain sizing and partial collection helpers [module/ngx_http_xngin_req.c:6-13](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_req.c#L6-L13).
- **Streaming Mode:** If the agent returns a `body-stream` verdict, body chunks are transmitted via subsequent `XNAP_FRAME_BODY` frames carrying stream identifiers (`SID`) and accumulated through `ngx_http_xngin_repl_body()` [module/ngx_http_xngin_repl.c:125-171](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_repl.c#L125-L171).
- **Zero-Copy Borrowed Buffers:** The codec leverages zero-copy borrowed buffers within `ngx_xnap_wbuf_t` to pass network buffer chains directly without redundant memory allocations.

Sources: `module/ngx_http_xngin_module.h` [module/ngx_http_xngin_module.h:47-64](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L47-L64), `module/ngx_http_xngin_req.c` [module/ngx_http_xngin_req.c:6-13](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_req.c#L6-L13), `module/ngx_http_xngin_repl.c` [module/ngx_http_xngin_repl.c:125-171](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_repl.c#L125-L171)

---

## 3. Dispatch & Early Verdicts

Once the `NOTIFY` frame (and optional body frames) is built, it is assigned to an active peer connection belonging to an agent group. 

- **Stream Allocation:** Each request is allocated a unique odd-numbered stream ID (`stream_id`) to avoid collision with server-initiated streams [module/ngx_http_xngin_module.h:167-170](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L167-L170).
- **Early Verdicts:** Agents can return an `XNAP_FRAME_VERDICT` early—before the entire request body has been transmitted—allowing for rapid rejection of malicious uploads based solely on headers or initial body chunks. A second verdict arriving while a streamed replacement is still due (`repl_wait`) is recognized as a protocol error (`proto`), dropping the stream with an `ABORT` frame [module/ngx_http_xngin_repl.c:53-79](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_repl.c#L53-L79).

Title: "Dispatch and Early Verdict Flow"
```mermaid
graph TD
    A["ngx_http_xngin_ctx_t"] --> B["ngx_http_xngin_chain_next"]
    B --> C["ngx_http_xngin_conn_t"]
    C --> D["XNAP_FRAME_NOTIFY"]
    D --> E["EarlyVerdictEvaluation"]
    E -->|Deny/Redirect| F["ngx_http_xngin_fail"]
    E -->|Allow/Modify| G["ngx_http_xngin_apply_req_body"]
    E -->|ProtocolError| H["ngx_http_xngin_repl_drop"]
```
Sources: `module/ngx_http_xngin_module.h` [module/ngx_http_xngin_module.h:147-191](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L147-L191), `module/ngx_http_xngin_req.c` [module/ngx_http_xngin_req.c:6-23](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_req.c#L6-L23), `module/ngx_http_xngin_repl.c` [module/ngx_http_xngin_repl.c:53-120](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_repl.c#L53-L120)

---

## 4. Verdict Application & Safeguards

When the agent evaluates the request, it replies with an `XNAP_FRAME_VERDICT`. The module parses this verdict and applies the specified directives to the Nginx request execution chain, with strict validation on wire types and safety boundaries.

Supported verdict actions and safeguards include:
- **Header Mutations:** Adding, modifying, or unsetting request headers via `ngx_http_xngin_hdr_set()` [module/ngx_http_xngin_req.c:14-15](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_req.c#L14-L15) and `ngx_http_xngin_hdr_unset()` [module/ngx_http_xngin_req.c:16-17](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_req.c#L16-L17), with safety checks stripping unsafe characters (CR, LF, NUL, colon names) and protecting framing headers like `Content-Length` and `Transfer-Encoding` [test/cases/test_req_verdict_paths.py:79-110](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_req_verdict_paths.py#L79-L110).
- **Body Mutation:** Modifying or replacing request bodies using `ngx_http_xngin_apply_req_body()` [module/ngx_http_xngin_req.c:21-22](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_req.c#L21-L22).
- **Denial & Interception:** Terminating requests with HTTP error codes or custom error pages via `ngx_http_xngin_fail()`.
- **Commit Semantics & Fail Policies:** Once a verdict commits (`ngx_http_xngin_committed()`), fail-open configurations are automatically overridden to fail-close (`ngx_http_xngin_fail_policy()`) to prevent partial or uninspected originals from leaking upstream [module/ngx_http_xngin_repl.c:14-49](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_repl.c#L14-L49).

Title: "Verdict Processing and Application Flow"
```mermaid
graph TD
    A["XNAP_FRAME_VERDICT"] --> B["ngx_http_xngin_parse_verdict"]
    B --> C["VerdictDispatcher"]
    C -->|Allow| D["ngx_http_xngin_chain_next"]
    C -->|ModifyHeaders| E["ngx_http_xngin_hdr_set"]
    C -->|ModifyBody| F["ngx_http_xngin_apply_req_body"]
    C -->|DenyOrRedirect| G["ngx_http_xngin_fail"]
    C -->|CommitError| H["ngx_http_xngin_fail_policy"]
    H -->|FailOpenOverridden| I["FailClose503"]
```
Sources: `module/ngx_http_xngin_module.h` [module/ngx_http_xngin_module.h:78-81](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L78-L81), `module/ngx_http_xngin_req.c` [module/ngx_http_xngin_req.c:14-23](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_req.c#L14-L23), `module/ngx_http_xngin_repl.c` [module/ngx_http_xngin_repl.c:14-49](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_repl.c#L14-L49)

