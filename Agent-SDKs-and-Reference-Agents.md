# Agent SDKs & Reference Agents

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [agents/go/xngin/server.go](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/server.go)
- [agents/go/xngin/server_test.go](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/server_test.go)
- [agents/rust/src/lib.rs](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/src/lib.rs)
- [agents/rust/src/stream_decode.rs](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/src/stream_decode.rs)

</details>



This page provides a high-level overview of the Agent Software Development Kits (SDKs) and shipped reference agents available in the `ne4u/nginx-xngin` repository. The SDKs enable developers to implement external offload agents in Go (`xngin-go`) and Rust (`xngin-rs`) that communicate with the Nginx module over the binary XNAP protocol.

For comprehensive implementation details, API references, and code walkthroughs, refer to the respective child pages:
- Go SDK: [Go SDK (xngin-go)](Go-SDK-xngin-go)
- Rust SDK: [Rust SDK (xngin-rs)](Rust-SDK-xngin-rs)
- Rust Body Decoding & Sinks: [Rust Body Decoding & Sinks](Rust-Body-Decoding-and-Sinks)
- Reference Agents: [Reference Agents: edge-guard, ja4-fp, mini-waf](Reference-Agents-edge-guard-ja4-fp-mini-waf)
- CRS WAF Agent: [CRS WAF Agent (OWASP Core Rule Set)](CRS-WAF-Agent-OWASP-Core-Rule-Set)
- leak_watch Response Monitoring Agent: [leak_watch Response Monitoring Agent](leak_watch-Response-Monitoring-Agent)

---

## 4.1. Go SDK (`xngin-go`)

The Go SDK provides an idiomatic, concurrent server framework and codec for building high-performance XNAP agents. At its core, the SDK defines the `Server` struct (`[agents/go/xngin/server.go:197-205](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/server.go#L197-L205)`), which manages incoming connections, parses multiplexed frames, and dispatches individual request streams to concurrent worker goroutines.

Developers implement the `Handler` interface (`[agents/go/xngin/server.go:165-169](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/server.go#L165-L169)`) or use the `HandlerFunc` adapter (`[agents/go/xngin/server.go:185-189](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/server.go#L185-L189)`) to evaluate incoming `Request` structs (`[agents/go/xngin/server.go:13-42](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/server.go#L13-L42)`) and return a structured `Verdict` (`[agents/go/xngin/server.go:59-85](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/server.go#L59-L85)`). The SDK also supports `EarlyHandler` (`[agents/go/xngin/server.go:180-182](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/server.go#L180-L182)`) for early evaluation before the request body finishes uploading.

Title: Go SDK Code Entity Flow
```mermaid
graph TD
    subgraph "Go SDK Runtime"
        Listener["net.Listener"] -->|"Accept()"| ServerStruct["agents/go/xngin/server.go:Server"]
        ServerStruct -->|"serveConn()"| ConnReader["c.Read"]
        ConnReader -->|"ParseFrames()"| FrameDispatcher["Frame Dispatcher"]
        FrameDispatcher -->|FrameEngineHello| HelloHandler["Send FrameAgentHello"]
        FrameDispatcher -->|FrameNotify| StreamGo["Goroutine per Stream"]
    end
    subgraph "User Logic"
        StreamGo -->|"Handle(ctx, *Request)"| UserHandler["agents/go/xngin/server.go:Handler"]
        UserHandler -->|"*Verdict"| VerdictMarshal["agents/go/xngin/server.go:Verdict.marshal"]
        VerdictMarshal -->|"Write FrameVerdict"| ServerStruct
    end
```
Sources: `agents/go/xngin/server.go:13-205`, `agents/go/xngin/server_test.go:47-111`

For detailed protocol mapping, codec internals, `ja4.go` fingerprinting utilities, and fuzz testing suites, see [Go SDK (xngin-go)](Go-SDK-xngin-go).

---

## 4.2. Rust SDK (`xngin-rs`)

The Rust SDK (`xngin-rs`) offers a memory-safe, asynchronous framework for building XNAP agents. Structured around core modules declared in `[agents/rust/src/lib.rs:1-40](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/src/lib.rs#L1-L40)`, the crate exposes a robust API for parsing frames (`proto.rs`), zero-copy serialization, and asynchronous server event loops (`server.rs`) using `tokio`.

Agents handle multiplexed streams with bounded concurrency via stream semaphores, supporting both standard request-response evaluation and asynchronous response taps.

Title: Rust SDK Crate Structure
```mermaid
graph TD
    subgraph "xngin-rs Crate"
        Lib["agents/rust/src/lib.rs"] --> ProtoMod["agents/rust/src/proto.rs"]
        Lib --> ServerMod["agents/rust/src/server.rs"]
        Lib --> DecodeMod["agents/rust/src/decode.rs"]
        Lib --> SinkMod["agents/rust/src/sink.rs"]
        ServerMod --> AsyncLoop["Async Server Event Loop"]
        ProtoMod --> WireCodecs["Frame Encoders & Decoders"]
    end
```
Sources: `agents/rust/src/lib.rs:1-41`

For Cargo workspace configuration, async reactor details, test harnesses, and protocol conformance test vectors, see [Rust SDK (xngin-rs)](Rust-SDK-xngin-rs).

---

## 4.2.1. Rust Body Decoding & Sinks

The Rust SDK provides specialized streaming decoders and sink abstractions for handling compressed request and response bodies. Implemented across `[agents/rust/src/stream_decode.rs:1-179](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/src/stream_decode.rs#L1-L179)` and related sink modules, the decoder manages multi-format content encodings (gzip, deflate, zlib, brotli, zstd) with per-thread LIFO scratch pools (`[agents/rust/src/stream_decode.rs:82-100](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/src/stream_decode.rs#L82-L100)`) to minimize allocation overhead under high throughput.

The `BodySink` trait (`[agents/rust/src/lib.rs:16](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/src/lib.rs#L16)`) enables streaming scan interfaces over asynchronous taps, enforcing decoded byte caps and re-window limits.

Title: Rust Body Decoding Pipeline
```mermaid
graph TD
    subgraph "Stream Decoding Engine"
        RawInput["Raw Body Chunks"] --> StreamDecoder["agents/rust/src/stream_decode.rs:StreamDecoder"]
        StreamDecoder --> ThreadPool["agents/rust/src/stream_decode.rs:pool"]
        ThreadPool --> ScratchBuffer["Scratch Buffers & Inflaters"]
        StreamDecoder --> SinkInterface["agents/rust/src/sink.rs:BodySink"]
    end
```
Sources: `agents/rust/src/stream_decode.rs:1-179`, `agents/rust/src/lib.rs:1-41`

For implementation details on `StreamDecoder`, outcomes, and sink benchmarks, see [Rust SDK (xngin-rs)](Rust-SDK-xngin-rs).

---

## 4.3. Reference Agents: `edge-guard`, `ja4-fp`, `mini-waf`

To demonstrate real-world usage of the SDKs, the repository includes three reference agents deployed in integration tests and production-like scenarios:

1. **`edge-guard`**: An IP Access Control List (ACL) and rate-limiting agent built with the Go SDK. It inspects connection attributes, validates client IPs against known allow/deny lists, and applies sliding-window rate limits.
2. **`ja4-fp`**: A JA4 TLS fingerprinting agent that analyzes ClientHello payloads forwarded by the Nginx module, generating cryptographic TLS fingerprints for bot detection and session tracking.
3. **`mini-waf`**: A lightweight Web Application Firewall written in Rust using `xngin-rs`. It evaluates request URIs, headers, and bodies against a set of compiled regex rules to detect SQL injection, cross-site scripting (XSS), and malicious payloads.

Title: Reference Agent Request Evaluation
```mermaid
graph LR
    NginxModule["ngx_http_xngin_module"] -->|"XNAP NOTIFY"| EdgeGuard["edge-guard: IP/Rate-Limit"]
    NginxModule -->|"XNAP NOTIFY"| Ja4Fp["ja4-fp: TLS Fingerprint"]
    NginxModule -->|"XNAP NOTIFY"| MiniWaf["mini-waf: Regex WAF"]
    EdgeGuard -->|"Verdict Allow/Deny"| NginxModule
    Ja4Fp -->|"Set $xngin_ja4"| NginxModule
    MiniWaf -->|"Verdict Block"| NginxModule
```
Sources: `agents/go/xngin/server.go:13-85`, `agents/rust/src/server.rs:1-176`

For command-line flag configurations, rule syntax, and detailed verdict logic for each reference agent, see [Reference Agents: edge-guard, ja4-fp, mini-waf](Reference-Agents-edge-guard-ja4-fp-mini-waf).

---

## 4.4. CRS WAF Agent (OWASP Core Rule Set)

The `crs_waf` example integrates the OWASP Core Rule Set via the `zentinel-modsec` engine in Rust. It utilizes `waf.rs` for rule evaluation and supports dynamic configuration profiles (`waf_profile`) injected through Nginx variables (`xngin_var`).

Title: CRS WAF Architecture
```mermaid
graph TD
    Nginx["ngx_http_xngin_module"] -->|"NOTIFY http-request"| CrsWaf["crs_waf: Rust Example"]
    CrsWaf -->|"waf.rs: Rule Evaluation"| ModSec["zentinel-modsec Engine"]
    ModSec -->|"Inspection Results"| CrsWaf
    CrsWaf -->|"VERDICT Deny/Allow"| Nginx
```
Sources: `agents/rust/src/lib.rs:1-41`

For setup instructions, rule compilation details, and integration tests, see [CRS WAF Agent (OWASP Core Rule Set)](CRS-WAF-Agent-OWASP-Core-Rule-Set).

---

## 4.5. leak_watch Response Monitoring Agent

The `leak_watch` example is a response monitoring agent built with `xngin-rs` designed to inspect HTTP response bodies for sensitive data leaks (such as API keys, PII, or internal stack traces). It leverages asynchronous response taps and the `BodySink` interface to stream and scan chunks against pattern lists within strict decoded-byte bounds.

When a leak or policy violation is detected, it can emit `Flow::Stop` to abort further inspection or trigger alerts via JSON event logging.

Title: leak_watch Response Tap Flow
```mermaid
graph TD
    NginxAsync["ngx_http_xngin_module: Async Tap"] -->|"NOTIFY http-response"| LeakWatch["leak_watch Agent"]
    LeakWatch -->|"BodySink Streaming Scan"| StreamDecoder["StreamDecoder"]
    StreamDecoder -->|"Pattern Matcher"| VerdictDecision["Flow::Stop / Event Log"]
```
Sources: `agents/rust/src/lib.rs:1-41`, `agents/rust/src/stream_decode.rs:1-50`

For CLI flags, pattern configuration, and event log schemas, see [leak_watch Response Monitoring Agent](leak_watch-Response-Monitoring-Agent).

