# ssl-fingerprint Companion Module

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [AGENTS.md](https://github.com/ne4u/nginx-xngin/blob/main/AGENTS.md)
- [ssl-fingerprint/config](https://github.com/ne4u/nginx-xngin/blob/main/ssl-fingerprint/config)
- [ssl-fingerprint/src/ngx_http_ssl_fingerprint_module.c](https://github.com/ne4u/nginx-xngin/blob/main/ssl-fingerprint/src/ngx_http_ssl_fingerprint_module.c)
- [ssl-fingerprint/src/ngx_ssl_fingerprint.c](https://github.com/ne4u/nginx-xngin/blob/main/ssl-fingerprint/src/ngx_ssl_fingerprint.c)
- [ssl-fingerprint/src/ngx_ssl_fingerprint.h](https://github.com/ne4u/nginx-xngin/blob/main/ssl-fingerprint/src/ngx_ssl_fingerprint.h)
- [test/bench/bench_fp_compare.py](https://github.com/ne4u/nginx-xngin/blob/main/test/bench/bench_fp_compare.py)

</details>



## Purpose and Scope
The `ssl-fingerprint` module pair provides patch-free SSL, TLS, and HTTP/2 client fingerprinting (JA4, greased extensions, and Akamai-format HTTP/2 fingerprints) directly within Nginx without requiring external XNAP agents or source patches to Nginx or OpenSSL. It ships as a bundled companion package alongside `nginx-xngin`.

Sources: `ssl-fingerprint/src/ngx_http_ssl_fingerprint_module.c:1-14()`, `ssl-fingerprint/config:1-17()`

---

## Source Layout & Architecture

The companion module splits functionality across HTTP and Stream contexts while sharing a core fingerprint engine configured via `ssl-fingerprint/config`:
- `ssl-fingerprint/src/ngx_http_ssl_fingerprint_module.c`: Registers HTTP variables (`$http_ssl_greased`, `$http_ssl_ja4`, `$http2_fingerprint`) and the `ja4` configuration directive.
- `ssl-fingerprint/src/ngx_stream_ssl_fingerprint_preread_module.c`: Registers Stream preread variables (`$stream_ssl_greased`, `$stream_ssl_ja4`) and initializes server-level SSL context callbacks.
- `ssl-fingerprint/src/ngx_ssl_fingerprint.c`: Implements OpenSSL message callback hooking (`SSL_CTX_set_msg_callback`), raw `ClientHello` extraction (`ngx_ssl_fp_msg_cb`), and lazy JA4 computation.
- `ssl-fingerprint/src/ngx_ssl_fp_h2.c`: Implements the cleartext recv tee and HPACK/FRAME parser for Akamai-style HTTP/2 fingerprints.

Sources: `ssl-fingerprint/config:1-38()`, `ssl-fingerprint/src/ngx_http_ssl_fingerprint_module.c:34-83()`, `ssl-fingerprint/src/ngx_ssl_fingerprint.c:46-172()`

---

## ClientHello Capture & Callback Integration

To capture the `ClientHello` message without modifying OpenSSL or Nginx internals, the module registers an OpenSSL message callback via `SSL_CTX_set_msg_callback()` during module post-configuration.

The callback function `ngx_ssl_fp_msg_cb` inspects incoming handshake records:
- Filters for `SSL3_RT_HANDSHAKE` record types where `write_p == 0` [ssl-fingerprint/src/ngx_ssl_fingerprint.c:122-124()].
- Captures the initial `SSL3_MT_CLIENT_HELLO` payload, copying it into the Nginx connection pool (`ch_raw`) [ssl-fingerprint/src/ngx_ssl_fingerprint.c:140-172()].
- Upon encountering the client's `SSL3_MT_FINISHED` message, it uninstalls the message callback (`SSL_set_msg_callback(ssl, NULL)`) to eliminate overhead for the remainder of the connection lifecycle [ssl-fingerprint/src/ngx_ssl_fingerprint.c:126-138()].

Sources: `ssl-fingerprint/src/ngx_ssl_fingerprint.c:82-172()`

---

## HTTP/2 Fingerprint Recv Tee

Because HTTP/2 state management in Nginx obscures raw client SETTINGS frames, pseudo-header ordering, and window updates, `ngx_ssl_fp_h2.c` installs a stream recv wrapper.

- `ngx_ssl_fp_h2_hook()` attaches to `c->ssl->handler` upon receipt of the client `Finished` message [ssl-fingerprint/src/ngx_ssl_fingerprint.c:128-131()].
- `ngx_ssl_fp_h2_recv()` tees the cleartext byte stream, feeding connection frames into an internal state machine that records client SETTINGS, connection-level `WINDOW_UPDATE` values, stream priorities, and HPACK pseudo-header sequence letters.

Sources: `ssl-fingerprint/src/ngx_ssl_fingerprint.c:127-131()`, `ssl-fingerprint/src/ngx_ssl_fingerprint.h:57-62()`

---

## Configuration Reference & Exposed Variables

Both the HTTP and Stream modules expose flags and variables to map connection fingerprints into Nginx access logs or upstream headers.

### HTTP Directives & Variables
- `ja4 on | off;`: Enables or disables JA4 and greased extension collection (default: `on` via merge config) [ssl-fingerprint/src/ngx_http_ssl_fingerprint_module.c:38-45(), 193-202()].
- `$http_ssl_greased`: Returns `"1"` or `"0"` indicating presence of GREASE extensions [ssl-fingerprint/src/ngx_http_ssl_fingerprint_module.c:76-77(), 106-114()].
- `$http_ssl_ja4`: Returns the computed JA4 fingerprint string [ssl-fingerprint/src/ngx_http_ssl_fingerprint_module.c:78-79(), 138-146()].
- `$http2_fingerprint`: Returns the Akamai-format HTTP/2 fingerprint string [ssl-fingerprint/src/ngx_http_ssl_fingerprint_module.c:80-81(), 164-172()].

### Stream Directives & Variables
- `ja4 on | off;`: Stream server context directive for enabling JA4 in stream preread [ssl-fingerprint/src/ngx_stream_ssl_fingerprint_preread_module.c:26-45()].
- `$stream_ssl_greased`: Stream equivalent for GREASE detection.
- `$stream_ssl_ja4`: Stream equivalent for JA4 fingerprint generation.

Sources: `ssl-fingerprint/src/ngx_http_ssl_fingerprint_module.c:38-83()`, `ssl-fingerprint/src/ngx_stream_ssl_fingerprint_preread_module.c:26-50()`

---

## Architectural Diagrams

### Diagram 1: Interception and Recv Tee Data Flow

```mermaid
graph TD
    Client["Client Connection"] -->|TLS Handshake| OpenSSL["OpenSSL Subsystem"]
    OpenSSL -->|SSL_CTX_set_msg_callback| MsgCB["ngx_ssl_fp_msg_cb"]
    MsgCB -->|ClientHello Bytes| Pool["Connection Pool ch_raw"]
    MsgCB -->|Client Finished| Hook["ngx_ssl_fp_h2_hook"]
    Hook -->|Swap c->recv| RecvTee["ngx_ssl_fp_h2_recv"]
    RecvTee -->|Parse Frames| H2Parser["ngx_ssl_fp_h2_feed"]
    H2Parser -->|Akamai fp| H2Var["$http2_fingerprint"]
    Pool -->|Lazy Parse| JA4Var["$http_ssl_ja4"]

    subgraph CodeEntitySpace ["Code Entity Space"]
        MsgCB
        Hook
        RecvTee
        H2Parser
    end
```
Sources: `ssl-fingerprint/src/ngx_ssl_fingerprint.c:82-172()`, `ssl-fingerprint/src/ngx_ssl_fingerprint.h:57-62()`

### Diagram 2: Module Initialization and Variable Resolution Pipeline

```mermaid
graph TD
    CFG["nginx.conf"] -->|Load Module| InitHttp["ngx_http_ssl_fingerprint_init"]
    CFG -->|Load Stream| InitStream["ngx_stream_ssl_fingerprint_preread_init"]
    InitHttp -->|Add Variables| VarReg["ngx_http_add_variable"]
    InitStream -->|Set Callback| CtxSet["ngx_ssl_fp_msg_cb_set"]
    VarReg -->|Get Handler| HttpGet["ngx_http_ssl_ja4"]
    HttpGet -->|Query Connection| Engine["ngx_ssl_fp_ja4"]

    subgraph CodeEntitySpace ["Code Entity Space"]
        InitHttp
        InitStream
        HttpGet
        Engine
    end
```
Sources: `ssl-fingerprint/src/ngx_http_ssl_fingerprint_module.c:204-221()`, `ssl-fingerprint/src/ngx_stream_ssl_fingerprint_preread_module.c:163-204()`

