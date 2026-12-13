# leak_watch Response Monitoring Agent

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [agents/rust/examples/leak_watch/README.md](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/examples/leak_watch/README.md)
- [agents/rust/examples/leak_watch/main.rs](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/examples/leak_watch/main.rs)
- [agents/rust/examples/leak_watch/phrases.rs](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/examples/leak_watch/phrases.rs)
- [agents/rust/examples/leak_watch/watch.rs](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/examples/leak_watch/watch.rs)
- [agents/rust/tests/common/mod.rs](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/tests/common/mod.rs)
- [agents/rust/tests/common/tap.rs](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/tests/common/tap.rs)
- [agents/rust/tests/leak_watch_alloc.rs](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/tests/leak_watch_alloc.rs)
- [agents/rust/tests/leak_watch_bench.rs](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/tests/leak_watch_bench.rs)
- [agents/rust/tests/leak_watch_handler.rs](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/tests/leak_watch_handler.rs)
- [agents/rust/tests/leak_watch_phrases.rs](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/tests/leak_watch_phrases.rs)
- [agents/rust/tests/leak_watch_reload.rs](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/tests/leak_watch_reload.rs)
- [agents/rust/tests/leak_watch_stream.rs](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/tests/leak_watch_stream.rs)
- [test/cases/test_leak_watch.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_leak_watch.py)

</details>



## Purpose and Scope
The `leak_watch` utility is a reference monitoring agent built with the Rust SDK (`xngin_rs`) designed to inspect response bodies for data leaks—such as SQL errors, internal stack traces, and API secrets—mirroring the behavior of enterprise WAF rules (like OWASP CRS "data leakages" rules) [agents/rust/examples/leak_watch/README.md:1-7](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/examples/leak_watch/README.md#L1-L7). 

`leak_watch` operates by default in a non-blocking monitoring capacity (`--action log`), writing each detected pattern match as a single JSON line to an event log [agents/rust/examples/leak_watch/README.md:5-7](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/examples/leak_watch/README.md#L5-L7). When configured with `--action deny`, it can also block held responses (`xngin_response on`) that trigger a leak rule [agents/rust/examples/leak_watch/README.md:5-7](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/examples/leak_watch/README.md#L5-L7). It supports two types of response scanning streams:
- **Async Response Taps (`xngin_response async`)**: Nginx copies the first `xngin_res_body_max` body bytes to the agent while the response proceeds to the client unchanged [agents/rust/examples/leak_watch/README.md:9-13](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/examples/leak_watch/README.md#L9-L13).
- **Held Responses (`xngin_response on`)**: Nginx holds the response until the agent returns a verdict, allowing the agent to block leakage when `--action deny` is active [agents/rust/examples/leak_watch/README.md:14-16](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/examples/leak_watch/README.md#L14-L16).

Sources: [agents/rust/examples/leak_watch/README.md:1-21](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/examples/leak_watch/README.md#L1-L21)

---

## Architecture & Data Flow
The agent receives streamed `BODY` frames from `ngx_http_xngin_module` over the XNAP binary protocol. These frames are processed through the `BodySink` interface (`watch.rs`), decoded via `StreamDecoder`, and searched continuously across frame boundaries using windowed matchers (`phrases.rs`).

```mermaid
graph TD
    subgraph "Nginx Engine"
        Nginx["ngx_http_xngin_module"] -->|"xngin_response async / on"| XNAP["XNAP Wire Protocol"]
    end

    subgraph "leak_watch Agent (Rust)"
        XNAP --> Server["xngin_rs::Server"]
        Server --> Sink["watch::Watch::body_sink (BodySink)"]
        Sink --> Decoder["xngin_rs::decode::StreamDecoder"]
        Decoder --> Scan["phrases::Scan (Matcher)"]
        Scan -->|Match Found| EventLog["JSON Event Log (--events)"]
        Scan -->|Flow::Stop| Sink
    end

    classDef default font-family:monospace;
```

Sources: [agents/rust/examples/leak_watch/README.md:8-19](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/examples/leak_watch/README.md#L8-L19), [agents/rust/examples/leak_watch/watch.rs:1-13](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/examples/leak_watch/watch.rs#L1-L13)

---

## Core Components & Implementation

### 1. Phrase and Regex Matchers (`phrases.rs`)
The matching engine supports two mutually exclusive list configuration modes defined via CLI flags:
- **Literal Phrases (`--pm-file`)**: Implemented using Aho-Corasick or SIMD-accelerated packed searchers (`packed::Searcher`) for multi-pattern matching [agents/rust/examples/leak_watch/phrases.rs:1-58](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/examples/leak_watch/phrases.rs#L1-L58). Case-insensitivity (`--pm-icase`) folds ASCII letters to lowercase [agents/rust/examples/leak_watch/phrases.rs:101-105](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/examples/leak_watch/phrases.rs#L101-L105).
- **Regular Expressions (`--re-file`)**: Implemented via a compiled `RegexSet` with a configurable rolling match window (`--re-window`, bounded up to 1 MiB) [agents/rust/examples/leak_watch/phrases.rs:1-25](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/examples/leak_watch/phrases.rs#L1-L25).

The `Scan` struct maintains the state necessary to detect patterns split across chunk or frame boundaries [agents/rust/examples/leak_watch/phrases.rs:11-15](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/examples/leak_watch/phrases.rs#L11-L15).

Sources: [agents/rust/examples/leak_watch/phrases.rs:1-196](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/examples/leak_watch/phrases.rs#L1-L196)

### 2. Streaming Sinks, Held Responses, and Content-Encoding (`watch.rs`)
The `Watch` handler implements the `AgentHandler` and `BodySink` traits from `xngin_rs` [agents/rust/examples/leak_watch/watch.rs:1-52](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/examples/leak_watch/watch.rs#L1-L52). 

- **Decompression**: Automatically detects and decodes `Content-Encoding` headers (`gzip`, `deflate`, `br`, `zstd`) using `StreamDecoder` [agents/rust/examples/leak_watch/README.md:17-19](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/examples/leak_watch/README.md#L17-L19) [agents/rust/examples/leak_watch/watch.rs:1-14](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/examples/leak_watch/watch.rs#L1-L14).
- **Magic Byte Sniffing**: If `Content-Encoding` headers are absent, the sink checks for gzip or zstd magic bytes to perform dynamic sniffing (`sniffed`), except on held responses under `--action deny` [agents/rust/examples/leak_watch/README.md:54-63](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/examples/leak_watch/README.md#L54-L63) [agents/rust/examples/leak_watch/watch.rs:15-24](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/examples/leak_watch/watch.rs#L15-L24).
- **Short-circuiting**: Upon detecting the first pattern match, the sink returns `Flow::Stop`, writing an event record and halting further scanning for that stream [agents/rust/examples/leak_watch/README.md:20-21](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/examples/leak_watch/README.md#L20-L21) [agents/rust/examples/leak_watch/watch.rs:1-14](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/examples/leak_watch/watch.rs#L1-L14).

Sources: [agents/rust/examples/leak_watch/README.md:17-69](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/examples/leak_watch/README.md#L17-L69), [agents/rust/examples/leak_watch/watch.rs:1-199](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/examples/leak_watch/watch.rs#L1-L199)

### 3. CLI Flags, Lifecycle, and Signal Handling (`main.rs`)
`leak_watch` provides strict argument validation and manages runtime operation:
- **Exit Status `2`**: Triggered by invalid command-line inputs, unreadable lists, conflicting options, or out-of-bounds metrics/window parameters [agents/rust/examples/leak_watch/README.md:100-109](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/examples/leak_watch/README.md#L100-L109).
- **Exit Status `1`**: Triggered by I/O failures opening event files or binding network listeners [agents/rust/examples/leak_watch/README.md:110-112](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/examples/leak_watch/README.md#L110-L112).
- **Signals**: `SIGTERM`/`SIGINT` gracefully drain the event queue and exit; `SIGHUP` reopens the event log file (supporting log rotation) and reloads the pattern list [agents/rust/examples/leak_watch/main.rs:20-28](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/examples/leak_watch/main.rs#L20-L28).

Sources: [agents/rust/examples/leak_watch/README.md:82-112](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/examples/leak_watch/README.md#L82-L112), [agents/rust/examples/leak_watch/main.rs:1-160](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/examples/leak_watch/main.rs#L1-L160)

---

## Test Suite & Conformance
The reliability and performance characteristics of `leak_watch` are validated across multiple testing layers:
- **End-to-End Integration Tests (`test_leak_watch.py`)**: Orchestrates Nginx, the `leak_watch` binary, an upstream test server, and verifies JSON event outputs across various compression encodings, async taps, and held deny actions [test/cases/test_leak_watch.py:1-173](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_leak_watch.py#L1-L173).
- **Handler Unit Tests (`leak_watch_handler.rs`)**: Verifies JSON event structure, `early_verdict` for request steps, client IP parsing, and `x-request-id` header extraction [agents/rust/tests/leak_watch_handler.rs:1-140](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/tests/leak_watch_handler.rs#L1-L140).
- **Streaming & Chunking Tests (`leak_watch_stream.rs`)**: Tests push-decoder streams with fragmented chunks, overlapping matches, and interleaved concurrency [agents/rust/tests/leak_watch_stream.rs:1-131](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/tests/leak_watch_stream.rs#L1-L131).
- **List Reloading Tests (`leak_watch_reload.rs`)**: Confirms safe hot-swapping of phrase matchers during active connection streams [agents/rust/tests/leak_watch_reload.rs:1-98](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/tests/leak_watch_reload.rs#L1-L98).
- **Micro-benchmarks (`leak_watch_bench.rs`)**: Measures per-tap CPU overheads across compression codecs [agents/rust/tests/leak_watch_bench.rs:1-89](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/tests/leak_watch_bench.rs#L1-L89).

Sources: [test/cases/test_leak_watch.py:1-180](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_leak_watch.py#L1-L180), [agents/rust/tests/leak_watch_handler.rs:1-140](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/tests/leak_watch_handler.rs#L1-L140), [agents/rust/tests/leak_watch_stream.rs:1-131](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/tests/leak_watch_stream.rs#L1-L131), [agents/rust/tests/leak_watch_reload.rs:1-98](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/tests/leak_watch_reload.rs#L1-L98), [agents/rust/tests/leak_watch_bench.rs:1-89](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/tests/leak_watch_bench.rs#L1-L89)

