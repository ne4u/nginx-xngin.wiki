# Rust SDK (xngin-rs)

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [agents/rust/Cargo.lock](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/Cargo.lock)
- [agents/rust/Cargo.toml](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/Cargo.toml)
- [agents/rust/examples/leak_watch/metrics.rs](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/examples/leak_watch/metrics.rs)
- [agents/rust/src/proto.rs](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/src/proto.rs)
- [agents/rust/src/proto_tests.rs](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/src/proto_tests.rs)
- [agents/rust/src/server.rs](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/src/server.rs)
- [agents/rust/src/server_tests.rs](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/src/server_tests.rs)
- [agents/rust/src/sink.rs](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/src/sink.rs)
- [agents/rust/src/sink_tests.rs](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/src/sink_tests.rs)
- [agents/rust/tests/accept_emfile.rs](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/tests/accept_emfile.rs)
- [agents/rust/tests/common/listen.rs](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/tests/common/listen.rs)
- [agents/rust/tests/common/tls.rs](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/tests/common/tls.rs)
- [agents/rust/tests/leak_watch_metrics.rs](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/tests/leak_watch_metrics.rs)
- [agents/rust/tests/server_stats.rs](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/tests/server_stats.rs)

</details>



The `xngin-rs` crate is the official Rust SDK for building asynchronous XNAP (Xngin Agent Protocol) traffic-decision agents ([agents/rust/src/lib.rs:1-11](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/src/lib.rs#L1-L11), [agents/rust/Cargo.toml:1-6](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/Cargo.toml#L1-L6)). It provides a binary protocol codec, framing primitives, an asynchronous Tokio-based server loop with stream concurrency control, early verdict processing, mutual TLS support, and streaming body decoders.

---

## 1. Crate Structure & Cargo Setup

The crate is structured around core modules defined in [agents/rust/src/lib.rs:6-17](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/src/lib.rs#L6-L17): `lib.rs`, `proto.rs`, `server.rs`, `tls.rs`, `decode.rs`, `sink.rs`, and internal streaming helpers, backed by integration tests.

### Cargo Configuration and Dependencies
The `Cargo.toml` file configures the package with dependencies optimized for asynchronous runtimes, pattern matching, and secure transport ([agents/rust/Cargo.toml:1-30](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/Cargo.toml#L1-L30)):
- `tokio`: Async runtime utilizing `full` features for TCP, Unix sockets, and timers ([agents/rust/Cargo.toml:10](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/Cargo.toml#L10)).
- `async-trait`: Enables asynchronous trait methods on `AgentHandler` ([agents/rust/Cargo.toml:12](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/Cargo.toml#L12)).
- `tokio-rustls` & `rustls-pemfile`: Transport layer security handling ([agents/rust/Cargo.toml:13-14](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/Cargo.toml#L13-L14)).
- `aws-lc-rs` / crypto providers and compression crates (`flate2`, `brotli`, `zstd`) for body decompression ([agents/rust/Cargo.toml:18-24](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/Cargo.toml#L18-L24)).

Title: Crate Architecture Mapping Code Entities
```mermaid
graph TD
  Root["lib.rs"] --> ProtoModule["proto.rs"]
  Root --> ServerModule["server.rs"]
  Root --> TlsModule["tls.rs"]
  Root --> DecodeModule["decode.rs"]
  Root --> SinkModule["sink.rs"]
  ProtoModule --> ValueEnum["Value"]
  ProtoModule --> ReaderStruct["Reader"]
  ServerModule --> HandlerTrait["AgentHandler"]
  ServerModule --> ServerStruct["Server"]
  TlsModule --> TlsConfig["server_config()"]
  DecodeModule --> StreamDecoder["StreamDecoder"]
  SinkModule --> BodySink["BodySink"]
```
*Figure 1: Crate Architecture Mapping Code Entities*

Sources: [agents/rust/Cargo.toml:1-31](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/Cargo.toml#L1-L31), [agents/rust/src/lib.rs:1-17](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/src/lib.rs#L1-L17)

---

## 2. Wire Protocol Codec (`proto.rs`)

The `proto` module implements the XNAP v2 wire format specification ([agents/rust/src/proto.rs:1-6](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/src/proto.rs#L1-L6)). It processes variable-length integers (`enc_varint`, `enc_svarint`), typed dynamic attributes (`Value`, `ValueRef`), and frame parsing via zero-copy byte inspection (`Reader`) ([agents/rust/src/proto.rs:67-151](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/src/proto.rs#L67-L151)).

### Key Code Entities
- `Value`: An enum representing XNAP types (`Null`, `Bool`, `Int`, `Uint`, `Ipv4`, `Ipv6`, `Str`, `Bin`, `Kvl`, `StrList`) ([agents/rust/src/proto.rs:56-68](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/src/proto.rs#L56-L68)).
- `Reader`: Maintains a cursor position over a byte slice `&'a [u8]` to safely parse varints, fixed-size fields, and nested structures without redundant allocations ([agents/rust/src/proto.rs:67-151](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/src/proto.rs#L67-L151)).
- Frame types and flags: Constants like `FT_NOTIFY`, `FT_VERDICT`, `FL_FIN`, and capability flags (`CAP_BODY`, `CAP_RESP`, `CAP_PUSH`) ([agents/rust/src/proto.rs:15-44](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/src/proto.rs#L15-L44)).

Title: Protocol Decoding Data Flow
```mermaid
graph LR
  BytesInput["&[u8] Wire Payload"] --> ReaderInit["Reader::new()"]
  ReaderInit --> VarintDec["Reader::varint()"]
  ReaderInit --> ValueDec["Reader::value()"]
  ValueDec --> ParsedValue["Value::{Int, Str, Kvl, ...}"]
```
*Figure 2: Protocol Decoding Data Flow*

Sources: [agents/rust/src/proto.rs:1-228](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/src/proto.rs#L1-L228)

---

## 3. Asynchronous Server Loop, Concurrency & Early Verdict (`server.rs`)

The `server.rs` module manages incoming connections (TCP and Unix domain sockets), multiplexed request streams, background task spawning, and execution of user-defined handler logic ([agents/rust/src/server.rs:1-20](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/src/server.rs#L1-L20)).

### Stream Concurrency & Bounded Semaphore
To protect agent resources against Denial-of-Service attacks or slow request spikes, the server limits concurrent request processing across streams using a bounded Tokio semaphore (`tokio::sync::Semaphore`) ([agents/rust/src/server.rs:14](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/src/server.rs#L14)). Each connection loop acquires stream permits before spawning per-stream decision tasks, guaranteeing head-of-line independence where a blocked handler on one stream does not starve other concurrent requests ([agents/rust/src/server_tests.rs:128-162](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/src/server_tests.rs#L128-L162)).

### Core Traits and Structs
- `Request`: Contains parsed request metadata, method, headers, and body payloads ([agents/rust/src/server.rs:37-61](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/src/server.rs#L37-L61)).
- `Verdict`: Encapsulates decision outcomes (`allow`, `deny`, `redirect`), status codes, mutated headers, response replacements, and cache TTLs ([agents/rust/src/server.rs:88-112](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/src/server.rs#L88-L112)).
- `AgentHandler`: Trait defining `handle(&self, req: &Request) -> Verdict` and optional `early_verdict(&self, req: &Request) -> Option<Verdict>` ([agents/rust/src/server.rs:105-177](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/src/server.rs#L105-L177)).

Title: Asynchronous Stream Lifecycle and Semaphore Flow
```mermaid
graph TD
  ServerListen["Server::listen"] --> AcceptConn["tokio::spawn(conn)"]
  AcceptConn --> StreamLoop["Read Frame Loop"]
  StreamLoop --> AcquireSemaphore["Semaphore::acquire()"]
  AcquireSemaphore --> CheckEarly{"Has early_verdict?"}
  CheckEarly -- "Some(Verdict)" --> SendEarly["Write Verdict Immediately"]
  CheckEarly -- "None" --> AccumulateBody["Accumulate BODY Frames"]
  AccumulateBody --> InvokeHandle["AgentHandler::handle()"]
  InvokeHandle --> WriteVerdict["Verdict::marshal() & Write"]
```
*Figure 3: Asynchronous Stream Lifecycle and Semaphore Flow*

Sources: [agents/rust/src/server.rs:1-200](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/src/server.rs#L1-L200), [agents/rust/src/server_tests.rs:93-152](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/src/server_tests.rs#L93-L152)

---

## 4. Transport Security (`tls.rs`)

The `tls.rs` module configures secure transport layers for engine-to-agent communication where the agent operates as a TLS server and Nginx connects as a client.

### FIPS Integration via `aws-lc-rs`
To meet compliance requirements, `tls.rs` integrates cryptographic providers for secure handshakes. The configuration parses PEM-encoded certificates and private keys, and optionally configures mutual TLS (mTLS) client certificate verification.

Title: TLS Server Configuration and mTLS Verification Flow
```mermaid
graph TD
  CertInput["server_config(cert, key, client_ca)"] --> LoadCerts["certs() & private_key()"]
  LoadCerts --> CheckCa{"client_ca Provided?"}
  CheckCa -- "Yes" --> SetupMtls["WebPkiClientVerifier::builder()"]
  CheckCa -- "No" --> SetupNoAuth["builder.with_no_client_auth()"]
  SetupMtls --> BuildTls["ServerConfig Ready"]
  SetupNoAuth --> BuildTls
```
*Figure 4: TLS Server Configuration and mTLS Verification Flow*

Sources: [agents/rust/src/tls.rs:1-69](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/src/tls.rs#L1-L69)

---

## 5. Body Decoding & Streaming Sinks

The Rust SDK provides comprehensive support for decoding compressed request and response bodies (`Content-Encoding` handling such as gzip, deflate, brotli, and zstd) with memory bounds, decoded-byte caps, and streaming callback sinks (`BodySink`). 

For full technical details on `decode.rs`, `StreamDecoder`, `sink.rs`, and streaming tap benchmarks, see [Rust Body Decoding & Sinks](Rust-Body-Decoding-and-Sinks).

Sources: [agents/rust/src/decode.rs:1-50](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/src/decode.rs#L1-L50), [agents/rust/src/sink.rs:1-40](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/src/sink.rs#L1-L40), [agents/rust/src/stream_decode.rs:1-50](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/src/stream_decode.rs#L1-L50)

---

## 6. Test Suites & Conformance

The test suite validates protocol serialization correctness, boundary handling, and concurrency models ([agents/rust/src/lib.rs:18-40](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/src/lib.rs#L18-L40)).

### Test Coverage Highlights
- `proto_tests.rs`: Validates `varint_roundtrip`, `svarint_roundtrip`, `value_roundtrip`, partial frame slicing, and malformed vector defenses ([agents/rust/src/proto_tests.rs:3-126](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/src/proto_tests.rs#L3-L126)).
- `server_tests.rs`: Tests head-of-line independence using `slow_handler_does_not_stall_others` and verifies early verdict execution via `early_verdict_precedes_body` ([agents/rust/src/server_tests.rs:93-224](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/src/server_tests.rs#L93-L224)).

Sources: [agents/rust/src/lib.rs:18-41](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/src/lib.rs#L18-L41), [agents/rust/src/proto_tests.rs:1-213](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/src/proto_tests.rs#L1-L213), [agents/rust/src/server_tests.rs:1-224](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/src/server_tests.rs#L1-L224)

