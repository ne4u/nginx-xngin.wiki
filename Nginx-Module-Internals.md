# Nginx Module Internals

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [AGENTS.md](https://github.com/ne4u/nginx-xngin/blob/main/AGENTS.md)
- [module/ngx_http_xngin_module.c](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.c)

</details>



This page provides a high-level architectural overview of `ngx_http_xngin_module` [module/ngx_http_xngin_module.h:1](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L1), covering its configuration parsing, access-phase request handling, persistent connection and streaming layers, request/response lifecycle filtering, TLS inspection callbacks, fingerprinting, control plane operations, shared-memory verdict caching, and companion modules.

For deep technical details, refer to the child pages linked throughout this section.

Title: "Module Architecture and Code Entities"
```mermaid
graph TD
    subgraph "Nginx Engine"
        NC["ngx_http_request_t"] --> HP["ngx_http_xngin_handler"]
    end

    subgraph "Module Core [module/ngx_http_xngin_module.h:1]"
        HP --> CFG["ngx_http_xngin_loc_conf_t"]
        HP --> CTX["ngx_http_xngin_ctx_t"]
        HP --> CONN["ngx_http_xngin_conn_t"]
        CONN --> PKT["ngx_xnap_wbuf_t"]
    end

    subgraph "External Agent"
        CONN -->|"XNAP Protocol"| AGENT["Xngin Agent"]
    end
```
Sources: [module/ngx_http_xngin_module.h:1](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L1), [module/ngx_http_xngin_module.h:155-178](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L155-L178)

---

## 3.1 Module Configuration & Phase Handler

The module integrates into Nginx via custom configuration directives and an access-phase hook (`ngx_http_xngin_handler`) [docs/architecture.md:25-29](https://github.com/ne4u/nginx-xngin/blob/main/docs/architecture.md#L25-L29). It maintains hierarchical configuration structures at the main, server, and location levels to control operational toggles like `xngin_enable`, backend group bindings (`xngin_group`), execution modes (`xngin_mode` supporting blocking and asynchronous workflows), and failure recovery strategies (`xngin_fail` for fail-open versus fail-close) [docs/multi-vhost.md:40-58](https://github.com/ne4u/nginx-xngin/blob/main/docs/multi-vhost.md#L40-L58). Additionally, it exposes runtime variables to Nginx script processing, including `$xngin_action`, `$xngin_ja4`, and `$xngin_rtt`.

For details, see [Module Configuration & Phase Handler](Module-Configuration-and-Phase-Handler).

Sources: [docs/multi-vhost.md:40-58](https://github.com/ne4u/nginx-xngin/blob/main/docs/multi-vhost.md#L40-L58), [docs/architecture.md:25-29](https://github.com/ne4u/nginx-xngin/blob/main/docs/architecture.md#L25-L29)

---

## 3.2 Connection & Stream Layer

The connection layer manages persistent TCP/Unix socket connections to external XNAP agents through `ngx_http_xngin_conn_t` structures [docs/architecture.md:30-34](https://github.com/ne4u/nginx-xngin/blob/main/docs/architecture.md#L30-L34). It implements bidirectional stream multiplexing over a single connection using odd-numbered stream IDs, backed by a stream hash table that handles tombstones for rapid cleanup [docs/architecture.md:30-34](https://github.com/ne4u/nginx-xngin/blob/main/docs/architecture.md#L30-L34). Outbound data is queued via zero-copy packet structures, while inbound frames are processed through a receive state machine. Connection health is actively maintained using periodic `PING`/`PONG` frames, triggering automatic reconnection and failover logic upon missed heartbeats [module/ngx_http_xngin_module.h:22-24](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L22-L24), [docs/latency.md:46-52](https://github.com/ne4u/nginx-xngin/blob/main/docs/latency.md#L46-L52).

Title: "Connection and Stream State Machine"
```mermaid
graph TD
    INIT["ngx_http_xngin_conn_t"] -->|"Connect Peer"| HELLO["XNAP_FRAME_ENGINE_HELLO"]
    HELLO -->|"Agent Ack"| READY["Ready State"]
    READY -->|"Allocate Stream"| STR["ngx_http_xngin_conn_t"]
    STR -->|"Queue Packet"| PKT["ngx_xnap_wbuf_t"]
    PKT -->|"Flush / Recv"| HEALTH["PING / PONG Check"]
    HEALTH -->|"Missed Pongs > XNAP_MAX_PONG_MISSES"| RECONN["Reconnect & Failover"]
```
Sources: [module/ngx_http_xngin_module.h:14-25](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L14-L25), [module/ngx_http_xngin_module.h:155-178](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L155-L178)

For details, see [Connection & Stream Layer](Connection-and-Stream-Layer).

Sources: [module/ngx_http_xngin_module.h:14-25](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L14-L25), [docs/latency.md:46-52](https://github.com/ne4u/nginx-xngin/blob/main/docs/latency.md#L46-L52)

---

## 3.3 Request Phase Processing

During the request phase, the module constructs `XNAP_FRAME_NOTIFY` payloads encapsulating headers, query parameters, and client metadata [docs/architecture.md:72-78](https://github.com/ne4u/nginx-xngin/blob/main/docs/architecture.md#L72-L78). When body inspection is enabled, request bodies are buffered or streamed asynchronously using helper routines [docs/architecture.md:72-78](https://github.com/ne4u/nginx-xngin/blob/main/docs/architecture.md#L72-L78). Once the agent evaluates the request, incoming verdict frames are decoded and applied to the Nginx request context, executing header modifications, body mutations, redirections, or immediate access denials [docs/architecture.md:80-84](https://github.com/ne4u/nginx-xngin/blob/main/docs/architecture.md#L80-L84).

For details, see [Request Phase Processing](Request-Phase-Processing).

Sources: [docs/architecture.md:72-84](https://github.com/ne4u/nginx-xngin/blob/main/docs/architecture.md#L72-L84)

---

## 3.4 Response Phase Processing

Response-phase handling extends inspection capabilities to upstream outputs via dedicated header and body filters. Upstream responses are conditionally buffered according to configured limits (`NGX_HTTP_XNGIN_BUFFERED`) before dispatching HTTP-response `NOTIFY` frames to the agent [docs/architecture.md:38-47](https://github.com/ne4u/nginx-xngin/blob/main/docs/architecture.md#L38-L47). The resulting response verdicts allow agents to modify, inspect, or truncate response data streams before delivery to the client [docs/architecture.md:38-47](https://github.com/ne4u/nginx-xngin/blob/main/docs/architecture.md#L38-L47).

For details, see [Response Phase Processing](Response-Phase-Processing).

Sources: [docs/architecture.md:38-47](https://github.com/ne4u/nginx-xngin/blob/main/docs/architecture.md#L38-L47)

### 3.4.1 Async Response Tap

The module supports an asynchronous response mode (`xngin_response async`) where response bodies are streamed without holding [module/ngx_http_xngin_module.h:126-130](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L126-L130). It copies a prefix of the response body as tap frames to the agent while letting the response pass through unaffected, protected by queue watermarks and timeout limits [module/ngx_http_xngin_module.h:134-149](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L134-L149).

For details, see [Async Response Tap](Async-Response-Tap).

Sources: [module/ngx_http_xngin_module.h:126-149](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L126-L149)

---

## 3.5 TLS Inspection & JA4

For server blocks configured with TLS inspection, the module hooks into OpenSSL handshake callbacks to capture raw client hello packets (`ch-raw`) [docs/architecture.md:60-70](https://github.com/ne4u/nginx-xngin/blob/main/docs/architecture.md#L60-L70). It computes engine-side JA4 fingerprints and enforces early connection termination rules via `xngin_tls_deny` configurations before completing the TLS handshake [docs/architecture.md:60-70](https://github.com/ne4u/nginx-xngin/blob/main/docs/architecture.md#L60-L70).

For details, see [TLS Inspection & JA4](TLS-Inspection-and-JA4).

Sources: [docs/architecture.md:60-70](https://github.com/ne4u/nginx-xngin/blob/main/docs/architecture.md#L60-L70)

---

## 3.6 Verdict Cache

To minimize latency under high throughput, the module incorporates a shared-memory red-black tree verdict cache [docs/architecture.md:54-57](https://github.com/ne4u/nginx-xngin/blob/main/docs/architecture.md#L54-L57). It evaluates custom cache keys, respects Time-To-Live (TTL) parameters provided by agents, and tracks distinct cache states including cache hits, misses, bypasses, and disabled modes (`XNAP_CACHE_HIT`, `XNAP_CACHE_MISS`, `XNAP_CACHE_BYPASS`, `XNAP_CACHE_DISABLED`) [module/ngx_http_xngin_module.h:98-102](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L98-L102).

For details, see [Verdict Cache](Verdict-Cache).

Sources: [module/ngx_http_xngin_module.h:98-102](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L98-L102), [docs/architecture.md:54-57](https://github.com/ne4u/nginx-xngin/blob/main/docs/architecture.md#L54-L57)

---

## 3.7 HTTP/2 & HTTP/3 Fingerprinting

The module includes specialized packet inspection hooks (`xngin_h2_inspect`) that tee off connection receive flows to parse HPACK-lite and QPACK-lite header blocks [docs/architecture.md:60-64](https://github.com/ne4u/nginx-xngin/blob/main/docs/architecture.md#L60-L64). This allows the engine to construct standard Akamai `h2-fp` and `h3-fp` fingerprints, expose them via `$xngin_h2fp` and `$xngin_h3fp` variables, and pass them to agents for advanced bot detection and client validation.

For details, see [HTTP/2 & HTTP/3 Fingerprinting](HTTP2-and-HTTP3-Fingerprinting).

Sources: [docs/architecture.md:60-64](https://github.com/ne4u/nginx-xngin/blob/main/docs/architecture.md#L60-L64)

---

## 3.8 Control Plane: Ban Store & Status

The control plane handles asynchronous administrative commands via `XNAP_FRAME_CONTROL` messages, supporting operations such as dynamic IP bans (`XNAP_BAN_IP`), JA4 signature bans (`XNAP_BAN_JA4`), and verdict cache invalidation [module/ngx_http_xngin_module.h:24-34](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L24-L34). Shared-memory ban zones enable early enforcement at the edge, while the `ngx_http_xngin_status_handler` administrative endpoint exposes real-time telemetry and operational metrics [module/ngx_http_xngin_status.c:40-172](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_status.c#L40-L172).

For details, see [Control Plane: Ban Store & Status](Control-Plane-Ban-Store-and-Status).

Sources: [module/ngx_http_xngin_module.h:24-34](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L24-L34), [module/ngx_http_xngin_status.c:40-172](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_status.c#L40-L172)

---

## 3.9 JA4H & JA4T Fingerprints

The module implements specialized inspection modules for HTTP header/cookie fingerprints (`ngx_http_xngin_ja4h.c`) and TCP SYN fingerprints (`ngx_http_xngin_ja4t.c`) [docs/architecture.md:60-70](https://github.com/ne4u/nginx-xngin/blob/main/docs/architecture.md#L60-L70). These components capture protocol-specific handshake and request characteristics to enhance bot detection and classification accuracy alongside Python-based validation oracles.

For details, see [JA4H & JA4T Fingerprints](JA4H-and-JA4T-Fingerprints).

Sources: [docs/architecture.md:60-70](https://github.com/ne4u/nginx-xngin/blob/main/docs/architecture.md#L60-L70)

---

## 3.10 ssl-fingerprint Companion Module

The repository includes a bundled `ssl-fingerprint` Nginx module pair (comprising HTTP and stream preread components) designed to compute JA3 and JA4 fingerprints directly inside Nginx without requiring external XNAP agents [docs/architecture.md:60-70](https://github.com/ne4u/nginx-xngin/blob/main/docs/architecture.md#L60-L70). This companion module ships alongside `xngin` for lightweight deployment scenarios.

For details, see [ssl-fingerprint Companion Module](ssl-fingerprint-Companion-Module).

Sources: [docs/architecture.md:60-70](https://github.com/ne4u/nginx-xngin/blob/main/docs/architecture.md#L60-L70)

