# Glossary

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [AGENTS.md](https://github.com/ne4u/nginx-xngin/blob/main/AGENTS.md)
- [CHANGELOG.md](https://github.com/ne4u/nginx-xngin/blob/main/CHANGELOG.md)
- [SPEC.md](https://github.com/ne4u/nginx-xngin/blob/main/SPEC.md)
- [docs/config-reference.md](https://github.com/ne4u/nginx-xngin/blob/main/docs/config-reference.md)

</details>



## Purpose and Scope

This page provides precise technical definitions for core terminology, protocol primitives, architectural structures, and operational states used across the `nginx-xngin` codebase. Each entry details the conceptual definition, its role within the system, and direct pointers to the underlying C implementation or specification files.

---

## 1. Protocol & Data Representation Terms

### XNAP (Xngin Agent Protocol)
The framed, multiplexed binary protocol used for communication between the Nginx worker (the *engine*) and external traffic-decision servers (the *agents*) [SPEC.md:1-15](https://github.com/ne4u/nginx-xngin/blob/main/SPEC.md#L1-L15). Modeled after HAProxy SPOP [SPEC.md:10-15](https://github.com/ne4u/nginx-xngin/blob/main/SPEC.md#L10-L15), XNAP runs over persistent Unix domain sockets or TCP streams, multiplexing multiple concurrent streams over a single connection [SPEC.md:16-22](https://github.com/ne4u/nginx-xngin/blob/main/SPEC.md#L16-L22). Version 2 shifts body decompression responsibilities to the agent side and utilizes updated UINT64 fields for lengths [SPEC.md:1-10](https://github.com/ne4u/nginx-xngin/blob/main/SPEC.md#L1-L10).

* **Implementation Pointers:** [module/ngx_http_xngin_module.h:12-30](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L12-L30), [SPEC.md:1-155](https://github.com/ne4u/nginx-xngin/blob/main/SPEC.md#L1-L155)
* **Sources:** [SPEC.md:1-22](https://github.com/ne4u/nginx-xngin/blob/main/SPEC.md#L1-L22), [module/ngx_http_xngin_module.h:12-30](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L12-L30)

### SID/FID (Stream ID / Frame ID)
* **SID (Stream ID):** A variable-length integer identifying a logical stream within a connection [SPEC.md:153-155](https://github.com/ne4u/nginx-xngin/blob/main/SPEC.md#L153-L155). Streams initiated by the engine use odd identifiers, while agent-initiated streams use even identifiers [SPEC.md:153-155](https://github.com/ne4u/nginx-xngin/blob/main/SPEC.md#L153-L155).
* **FID (Frame ID):** A per-stream monotonic sequence number starting at `0`, incremented for each frame transmitted on that stream to support pipelining and ordering [SPEC.md:100-113](https://github.com/ne4u/nginx-xngin/blob/main/SPEC.md#L100-L113).

```mermaid
graph TD
    subgraph "NaturalLanguageSpace"
        A["StreamID(SID)"] -->|"Odd for Engine, Even for Agent"| B["LogicalStream"]
        C["FrameID(FID)"] -->|"Per-stream Monotonic Sequence"| D["FrameOrdering"]
    end
    subgraph "CodeEntitySpace"
        E["ngx_xnap_stream_t"] -->|"holds stream identifier"| F["module/ngx_http_xngin_module.h:1-50"]
        G["ngx_http_xngin_conn_t"] -->|"manages connection state"| H["module/ngx_http_xngin_module.h:1-50"]
    end
```
*Sources:* [SPEC.md:100-155](https://github.com/ne4u/nginx-xngin/blob/main/SPEC.md#L100-L155), [module/ngx_http_xngin_module.h:1-50](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L1-L50)

### varint (Variable-Length Integer)
A compact integer encoding mechanism using unsigned LEB128 (7 payload bits per byte with a `0x80` continuation bit) [SPEC.md:56-64](https://github.com/ne4u/nginx-xngin/blob/main/SPEC.md#L56-L64). Signed integers (`svarint`) are mapped using zigzag encoding prior to varint serialization [SPEC.md:65-67](https://github.com/ne4u/nginx-xngin/blob/main/SPEC.md#L65-L67).

* **Implementation Pointers:** [module/ngx_http_xngin_module.h:155-190](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L155-L190), [SPEC.md:56-67](https://github.com/ne4u/nginx-xngin/blob/main/SPEC.md#L56-L67)
* **Sources:** [module/ngx_http_xngin_module.h:155-190](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L155-L190), [SPEC.md:56-67](https://github.com/ne4u/nginx-xngin/blob/main/SPEC.md#L56-L67)

### slim NOTIFY
An optimized `NOTIFY` frame format emitted when a full request context exceeds the negotiated `max-frame-size` [test/cases/test_notify_slim.py:1-8](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_notify_slim.py#L1-L8). Optional bulk fields (`ch-raw`, `quic-tp`, `ja4h-raw`) are dropped to ensure the frame fits within the framing constraint while preserving core routing headers and cryptographic fingerprints [test/cases/test_notify_slim.py:1-8](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_notify_slim.py#L1-L8).

* **Implementation Pointers:** [test/cases/test_notify_slim.py:1-171](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_notify_slim.py#L1-L171)
* **Sources:** [test/cases/test_notify_slim.py:1-171](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_notify_slim.py#L1-L171)

### ch-raw & JA4 / JA4H / JA4T / JA4L
* **ch-raw:** The raw, unparsed bytes of a TLS ClientHello message captured during the TLS handshake via OpenSSL callbacks [CHANGELOG.md:1-120](https://github.com/ne4u/nginx-xngin/blob/main/CHANGELOG.md#L1-L120).
* **JA4:** A standardized modular TLS fingerprint computed natively by the engine or agents from TLS parameters.
* **JA4H:** HTTP header/cookie fingerprint capturing sorted request headers and cookie structures [CHANGELOG.md:99-101](https://github.com/ne4u/nginx-xngin/blob/main/CHANGELOG.md#L99-L101).
* **JA4T / JA4L:** TCP SYN and transport layer characteristics including window size, options, and TTL [CHANGELOG.md:100-110](https://github.com/ne4u/nginx-xngin/blob/main/CHANGELOG.md#L100-L110).

* **Sources:** [CHANGELOG.md:99-110](https://github.com/ne4u/nginx-xngin/blob/main/CHANGELOG.md#L99-L110), [test/cases/test_notify_slim.py:1-100](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_notify_slim.py#L1-L100)

### GREASE
TLS protocol values (Generate Random Extensions And Sustain Extensibility) designed to prevent extensibility failures by periodically sending reserved or unrecognized values [SPEC.md:1-100](https://github.com/ne4u/nginx-xngin/blob/main/SPEC.md#L1-L100). Captured as part of `ch-raw` and forwarded to agents for TLS fingerprinting analysis [SPEC.md:1-100](https://github.com/ne4u/nginx-xngin/blob/main/SPEC.md#L1-L100).

* **Sources:** [SPEC.md:1-100](https://github.com/ne4u/nginx-xngin/blob/main/SPEC.md#L1-L100)

### h2-fp / h3-fp
* **h2-fp:** Akamai-format HTTP/2 connection fingerprint parsed via connection-level inspection (`xngin_h2_inspect`) using HPACK-lite [CHANGELOG.md:1-120](https://github.com/ne4u/nginx-xngin/blob/main/CHANGELOG.md#L1-L120).
* **h3-fp:** HTTP/3 connection fingerprint parsed via QPACK-lite over the client control stream [CHANGELOG.md:1-120](https://github.com/ne4u/nginx-xngin/blob/main/CHANGELOG.md#L1-L120).

* **Implementation Pointers:** [CHANGELOG.md:1-120](https://github.com/ne4u/nginx-xngin/blob/main/CHANGELOG.md#L1-L120)
* **Sources:** [CHANGELOG.md:1-120](https://github.com/ne4u/nginx-xngin/blob/main/CHANGELOG.md#L1-L120)

### HPACK-lite / QPACK-lite
Lightweight header compression decoders built directly into the Nginx module for parsing pseudo-header ordering in HTTP/2 and HTTP/3 frames without external dependencies [CHANGELOG.md:1-120](https://github.com/ne4u/nginx-xngin/blob/main/CHANGELOG.md#L1-L120).

* **Sources:** [CHANGELOG.md:1-120](https://github.com/ne4u/nginx-xngin/blob/main/CHANGELOG.md#L1-L120)

---

## 2. Architecture, State & Control Flow Terms

### Verdict
The decision returned by an agent in a `VERDICT` frame [SPEC.md:110-125](https://github.com/ne4u/nginx-xngin/blob/main/SPEC.md#L110-L125) instructing the engine how to process a request or response [README.md:1-50](https://github.com/ne4u/nginx-xngin/blob/main/README.md#L1-L50). Verdict types include allow, deny (with custom status code and body), redirect, request/response header modification, and body replacement [README.md:1-50](https://github.com/ne4u/nginx-xngin/blob/main/README.md#L1-L50).

* **Sources:** [SPEC.md:110-125](https://github.com/ne4u/nginx-xngin/blob/main/SPEC.md#L110-L125)

### Agent Group
A logical configuration construct (`ngx_http_xngin_group_t`) defining a collection of backend agents with load-balancing weights, keepalive settings, and connection limits [docs/config-reference.md:1-26](https://github.com/ne4u/nginx-xngin/blob/main/docs/config-reference.md#L1-L26).

```mermaid
graph TD
    subgraph "NaturalLanguageSpace"
        A["AgentGroup"] -->|"Clusters Backend Servers"| B["LoadBalancingAndFailover"]
        C["Capabilities"] -->|"Negotiates Feature Bitmask"| D["ProtocolFeatures"]
        E["FailMode"] -->|"Determines Outage Action"| F["FailOpenOrClose"]
    end
    subgraph "CodeEntitySpace"
        G["ngx_http_xngin_group_t"] -->|"defines agent collection"| H["module/ngx_http_xngin_module.h:1-50"]
        I["ngx_http_xngin_agent_t"] -->|"individual endpoint"| J["module/ngx_http_xngin_module.h:1-50"]
        K["ngx_http_xngin_conn_t"] -->|"persistent connection"| L["module/ngx_http_xngin_module.h:1-50"]
    end
```
*Sources:* [docs/config-reference.md:1-26](https://github.com/ne4u/nginx-xngin/blob/main/docs/config-reference.md#L1-L26), [module/ngx_http_xngin_module.h:1-50](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L1-L50)

### Capabilities (`CAP_RESP` / `CAP_PUSH` / `CAP_ASYNC` / `CAP_BODY` / `CAP_VCACHE`)
Bitmask flags negotiated during the connection handshake (`ENGINE_HELLO` / `AGENT_HELLO`) indicating supported optional protocol features [module/ngx_http_xngin_module.h:60-66](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L60-L66):
* `XNAP_CAP_BODY` (`0x01`): Body streaming support [module/ngx_http_xngin_module.h:61](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L61)
* `XNAP_CAP_ASYNC` (`0x02`): Asynchronous execution mode [module/ngx_http_xngin_module.h:62](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L62)
* `XNAP_CAP_VCACHE` (`0x04`): Verdict caching opt-in [module/ngx_http_xngin_module.h:63](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L63)
* `XNAP_CAP_RESP` (`0x08`): Response inspection support [module/ngx_http_xngin_module.h:64](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L64)
* `XNAP_CAP_PUSH` (`0x10`): Agent-initiated push streams [module/ngx_http_xngin_module.h:65](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L65)

* **Implementation Pointers:** [module/ngx_http_xngin_module.h:60-66](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L60-L66)
* **Sources:** [module/ngx_http_xngin_module.h:60-66](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L60-L66)

### Fail-Open / Fail-Close
The behavior enforced when an agent connection fails, times out, or encounters a fatal transmission error [module/ngx_http_xngin_module.h:110-113](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L110-L113):
* **Fail-Close (`XNAP_FAIL_CLOSE`):** Rejects the request or response (returns an HTTP 503 error) [module/ngx_http_xngin_module.h:111](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L111)
* **Fail-Open (`XNAP_FAIL_OPEN`):** Bypasses the agent decision and allows the request or response to proceed normally [module/ngx_http_xngin_module.h:112](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L112)

* **Implementation Pointers:** [module/ngx_http_xngin_module.h:110-113](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L110-L113)
* **Sources:** [module/ngx_http_xngin_module.h:110-113](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L110-L113)

### Borrowed Packet
An optimization structure (`ngx_xnap_pkt_t`) where packet data pointers reference provably stable memory (such as single-buffer request bodies or pool-held response chains) rather than performing explicit memory copies [CHANGELOG.md:1-120](https://github.com/ne4u/nginx-xngin/blob/main/CHANGELOG.md#L1-L120). Borrowed packets are materialized into owned copies before the corresponding memory pool is destroyed [CHANGELOG.md:1-120](https://github.com/ne4u/nginx-xngin/blob/main/CHANGELOG.md#L1-L120).

* **Implementation Pointers:** [module/ngx_http_xngin_module.h:150-190](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L150-L190), [CHANGELOG.md:1-120](https://github.com/ne4u/nginx-xngin/blob/main/CHANGELOG.md#L1-L120)
* **Sources:** [CHANGELOG.md:1-120](https://github.com/ne4u/nginx-xngin/blob/main/CHANGELOG.md#L1-L120), [module/ngx_http_xngin_module.h:150-190](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L150-L190)

### Tombstone
Internal stream lifecycle state or slot representation used within stream management tables to clean up resources after a stream receives a `FIN` or `ABORT` frame, preventing race conditions during concurrent stream reuse.

* **Sources:** [module/ngx_http_xngin_module.h:12-30](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L12-L30)

### Ban Zone & Control Plane
Shared-memory zones targeted by control-plane `CONTROL` frames (`XNAP_FRAME_CONTROL`) to enforce early blocks against malicious IPs (`XNAP_BAN_IP`) or JA4 fingerprints (`XNAP_BAN_JA4`) without invoking agents over the wire [module/ngx_http_xngin_module.h:24-34](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L24-L34).

* **Implementation Pointers:** [module/ngx_http_xngin_module.h:24-34](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L24-L34)
* **Sources:** [module/ngx_http_xngin_module.h:24-34](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L24-L34)

### tap / tap_dropped / tap_trunc & Async Response Tap
* **tap (`XNAP_FRAME_TAP`):** Passive response inspection mode (`xngin_response async`) where the engine copies a prefix of response body bytes to the agent while streaming data to the client unchanged [CHANGELOG.md:78-87](https://github.com/ne4u/nginx-xngin/blob/main/CHANGELOG.md#L78-L87).
* **tap_dropped:** Count of response taps skipped because the agent connection send queue exceeded watermarks [CHANGELOG.md:92](https://github.com/ne4u/nginx-xngin/blob/main/CHANGELOG.md#L92).
* **tap_trunc:** Count of response taps truncated due to reaching `xngin_res_body_max`, file-backed bytes (`sendfile`), queue watermarks, or timeout [CHANGELOG.md:29-66](https://github.com/ne4u/nginx-xngin/blob/main/CHANGELOG.md#L29-L66).

* **Implementation Pointers:** [module/ngx_http_xngin_module.h:26-30](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L26-L30), [CHANGELOG.md:78-92](https://github.com/ne4u/nginx-xngin/blob/main/CHANGELOG.md#L78-L92)
* **Sources:** [module/ngx_http_xngin_module.h:26-30](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L26-L30), [CHANGELOG.md:78-92](https://github.com/ne4u/nginx-xngin/blob/main/CHANGELOG.md#L78-L92)

### BodySink
A streaming interface in the Rust SDK (`BodySink`) that receives response tap `BODY` frames incrementally as they arrive, enabling real-time stream scanning and memory-efficient content inspection without buffering entire bodies [CHANGELOG.md:37-48](https://github.com/ne4u/nginx-xngin/blob/main/CHANGELOG.md#L37-L48).

* **Sources:** [CHANGELOG.md:37-48](https://github.com/ne4u/nginx-xngin/blob/main/CHANGELOG.md#L37-L48)

---

## 3. Benchmarking, Testing & Operations Terms

### Lanes
Execution concurrency buckets and traffic load profiles defined in benchmarking scripts and packaging workflows to measure performance, latency distribution, and module compatibility across distributions [CHANGELOG.md:102-120](https://github.com/ne4u/nginx-xngin/blob/main/CHANGELOG.md#L102-L120).

* **Sources:** [CHANGELOG.md:102-120](https://github.com/ne4u/nginx-xngin/blob/main/CHANGELOG.md#L102-L120)

### Conformance Vectors
JSON-encoded test suites consumed by cross-language test harnesses in Python, Go, and Rust to validate protocol serialization, deserialization, and strict compliance with the XNAP specification.

* **Sources:** [SPEC.md:1-155](https://github.com/ne4u/nginx-xngin/blob/main/SPEC.md#L1-L155)