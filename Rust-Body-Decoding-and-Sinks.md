# Rust Body Decoding & Sinks

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [agents/go/xngin/decode.go](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/decode.go)
- [agents/go/xngin/decode_test.go](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/decode_test.go)
- [agents/rust/examples/sink_gate.rs](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/examples/sink_gate.rs)
- [agents/rust/src/decode.rs](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/src/decode.rs)
- [agents/rust/src/decode_tests.rs](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/src/decode_tests.rs)
- [agents/rust/src/lib.rs](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/src/lib.rs)
- [agents/rust/src/stream_decode.rs](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/src/stream_decode.rs)
- [agents/rust/src/stream_decode_tests.rs](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/src/stream_decode_tests.rs)
- [agents/rust/tests/direct_bench.rs](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/tests/direct_bench.rs)
- [test/cases/test_sdk_sink.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_sdk_sink.py)

</details>



## Purpose & Scope

This leaf page details the Rust SDK (`xngin-rs`) implementation of request and response body decoding (`decode.rs`, `stream_decode.rs`) and streaming body consumption via the `BodySink` interface (`sink.rs`). Under the XNAP v2 protocol (SPEC §4.5), agents receive raw wire bytes that may be compressed using standard content codings (`gzip`, `deflate`, `br`, `zstd`). The SDK provides strict, memory-bounded decoders to protect agents from decompression bombs, alongside a zero-copy streaming interface (`BodySink`) for asynchronous response taps (`http-response` NOTIFY flagged `ASYNC | HAS_BODY`).

Sources: `agents/rust/src/decode.rs:1-31`, `agents/rust/src/sink.rs:1-16`, `test/cases/test_sdk_sink.py:1-8`

---

## 1. Response Body Decoding & Validation (`decode.rs`, `stream_decode.rs`)

When handling responses or requests, agents must reliably inspect compressed payloads without unbounded memory consumption or vulnerability to malformed streams. The module defines four supported content codings through the `Encoding` enum:

- `Encoding::Gzip` (`gzip`, `x-gzip`)
- `Encoding::Deflate` (both zlib-wrapped and raw deflate)
- `Encoding::Br` (`br`)
- `Encoding::Zstd` (`zstd`)

Sources: `agents/rust/src/decode.rs:41-65`

### Coding Negotiation and Strict Rules

The helper function `coding()` parses and validates the `Content-Encoding` header value. It enforces strict policies:
1. **Single Token Policy:** Exactly one coding token is allowed. Stacked codings (e.g., `gzip, gzip` or `identity, gzip`) or any comma-separated lists are strictly rejected with `CodingError::Multiple`.
2. **Case Insensitivity:** Tokens are trimmed and compared ASCII case-insensitively.
3. **Identity / Absent:** Missing values or `identity` evaluate to `None`.
4. **Unknown Codings:** Any unrecognized token returns `CodingError::Unknown`.

Sources: `agents/rust/src/decode.rs:89-106`

### Decoded-Byte Caps and Decompression Safety

To prevent denial-of-service via compression bombs, decoding operations enforce a caller-supplied byte cap. 
- `read_capped()` reads from the decompression reader while enforcing a hard limit of `cap + 1` bytes [agents/rust/src/decode.rs:168-179].
- If output size exceeds `cap`, it returns `DecodeError::OverCap { cap }` [agents/rust/src/decode.rs:145-147].
- `StreamDecoder` and push-mode decoding (`stream_decode.rs`) use bounded per-thread LIFO pools (`INFLATERS`, `ZSTDS`, `SCRATCHES`) to reuse decoder states and scratch buffers, preventing heap allocation overhead during heavy streaming loads [agents/rust/src/stream_decode.rs:82-130].

Sources: `agents/rust/src/decode.rs:134-179`, `agents/rust/src/stream_decode.rs:82-130`, `agents/rust/src/decode_tests.rs:1-51`

---

## 2. Streaming Body Sinks (`sink.rs`)

Response taps (`http-response` NOTIFY flagged `ASYNC`) allow the Nginx module to copy a prefix of the response body to the agent without blocking the client response. 

### Tap Slots and Skipping

Each connection enforces an active limit of tap streams via `Server::max_tap_streams` [agents/rust/src/sink.rs:11-15]. 
- **Slot Allocation:** A tap takes a slot upon receiving its NOTIFY frame and holds it until the sink terminates or `handle()` returns.
- **Skipped Taps:** If no tap slots are free, the tap is skipped entirely. The SDK automatically answers a plain `allow` to stop Nginx's copy, drops incoming BODY frames, and increments `ServerStats::taps_skipped`.

Sources: `agents/rust/src/sink.rs:1-35`

### The `BodySink` Trait & SDK Example (`sink_gate.rs`)

Handlers implementing `AgentHandler::body_sink` can return a `Box<dyn BodySink>` for taps carrying bodies (`ASYNC | HAS_BODY`). This bypasses standard buffer allocation:
- **`BodySink::chunk(&mut self, data: &[u8]) -> Flow`**: Receives individual BODY frame byte slices borrowed directly from the connection read buffer [agents/rust/examples/sink_gate.rs:75-76].
- **`Flow` Control:** Returns either `Flow::Continue` (keep streaming) or `Flow::Verdict` (abort the tap early, answer a deny or allow verdict to Nginx, and ignore subsequent frames) [agents/rust/examples/sink_gate.rs:76-100].
- **`BodySink::finish(self: Box<Self>, truncated: bool)`**: Invoked upon receiving BODY `LAST` or `LAST|TRUNCATED` [agents/rust/examples/sink_gate.rs:102-106].

> **Performance Note:** Sink callbacks run inline on the connection's read loop thread. Sinks must remain lightweight and non-blocking to prevent stalling other streams and requests on the same connection.

Sources: `agents/rust/examples/sink_gate.rs:75-129`, `agents/rust/src/lib.rs:10-16`

---

## 3. Architecture & Code Entity Mapping

The following diagrams bridge the natural language domain of body decoding and streaming sinks to the concrete Rust code entities within the `xngin-rs` crate.

### Diagram: Body Decoding and Sink Architecture Flow

```mermaid
graph TD
    Engine["Nginx Module / Engine"] -->| "NOTIFY + BODY Frames" | ConnectionLoop["server::conn"]
    ConnectionLoop -->| "Buffer / Parse" | NotifyView["proto::NotifyView"]
    
    NotifyView -->| "Standard Request" | AgentHandlerHandle["AgentHandler::handle"]
    NotifyView -->| "Async Response Tap" | AgentHandlerSink["AgentHandler::body_sink"]
    
    AgentHandlerSink -->| "Returns Some(Box<dyn BodySink>)" | SinkImpl["sink::BodySink Implementation"]
    SinkImpl -->| "chunk" | FlowCheck{"Flow::Continue / Stop"}
    SinkImpl -->| "finish" | DropSink["Drop / Complete Tap"]
    
    AgentHandlerHandle -->| "req.decoded_body" | StreamDecoder["decode::StreamDecoder"]
    StreamDecoder -->| "Strict Decompression" | DecompressorBackend["stream_decode::stream_decoder"]
    DecompressorBackend -->| "Capped Plaintext" | OutputBytes["Decoded Plaintext Bytes"]

    subgraph "Code Entity Space"
        ConnectionLoop
        NotifyView
        AgentHandlerHandle
        AgentHandlerSink
        SinkImpl
        StreamDecoder
        DecompressorBackend
    end
```

Sources: `agents/rust/src/decode.rs:1-38`, `agents/rust/src/sink.rs:1-70`, `agents/rust/src/server.rs:1-100`, `agents/rust/src/stream_decode.rs:1-60`

### Diagram: Stream State Machine and Invocation Loop

```mermaid
sequenceDiagram
    participant Engine as "Nginx Engine"
    participant Server as "server::conn"
    participant Handler as "AgentHandler"
    participant Sink as "BodySink"

    Engine->>Server: "FT_NOTIFY (ASYNC | HAS_BODY)"
    Server->>Handler: "body_sink(&NotifyView)"
    Handler-->>Server: "Some(BodySink)"
    
    loop For each BODY Frame
        Engine->>Server: "FT_BODY (chunk data)"
        Server->>Sink: "chunk(data)"
        Sink-->>Server: "Flow::Continue / Verdict"
    end

    alt Finish Normal
        Engine->>Server: "FT_BODY (LAST)"
        Server->>Sink: "finish(truncated)"
    else Flow::Stop Early
        Server->>Engine: "Send Verdict"
        Server->>Sink: "Drop"
    end
```

Sources: `agents/rust/examples/sink_gate.rs:75-107`, `agents/rust/src/server.rs:1-50`

---

## 4. Strict Limits and Security Enforcements

The decoding subsystem enforces strict cryptographic and window size constraints to safeguard agent resources:
- **Zstd Window Limit:** In accordance with RFC 9659, `ZSTD_WINDOW_LOG_MAX` restricts zstd window sizes to a maximum of 8 MB (overriding the zstd library default of 128 MiB) [agents/rust/src/decode.rs:108-110].
- **Brotli Strict Mode:** `brotli_strict()` utilizes `BrotliState::new_strict()` to reject oversized brotli windows (capping input handling at `BR_IN_MAX`) [agents/rust/src/decode.rs:126-132].
- **Multi-Member Gzip:** Gzip streams containing multiple concatenated members are fully decoded and verified end-to-end [agents/rust/src/decode_tests.rs:36-41].

Sources: `agents/rust/src/decode.rs:108-132`, `agents/rust/src/decode_tests.rs:36-61`

---

## 5. Direct Protocol Probes & Benchmarks (`direct_bench.rs`)

The `direct_bench.rs` integration test suite provides a standalone throughput probe for measuring agent protocol and body decoding performance without requiring an active Nginx instance in the path [agents/rust/tests/direct_bench.rs:1-14]:
- Drives a running agent with synthetic XNAP streams (`http-request` NOTIFY + body chunks in `BODY` frames) [agents/rust/tests/direct_bench.rs:36-92].
- Separates agent-side throughput from engine-mediated loopback delivery coalescing.
- Exercises frame serialization, varint encoding, and maximum frame size packet fragmentation logic.

Sources: `agents/rust/tests/direct_bench.rs:1-138`

