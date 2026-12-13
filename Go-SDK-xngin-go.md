# Go SDK (xngin-go)

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [agents/go/go.mod](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/go.mod)
- [agents/go/go.sum](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/go.sum)
- [agents/go/xngin/decode.go](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/decode.go)
- [agents/go/xngin/decode_test.go](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/decode_test.go)
- [agents/go/xngin/fuzz_test.go](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/fuzz_test.go)
- [agents/go/xngin/proto.go](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/proto.go)
- [agents/go/xngin/proto_test.go](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/proto_test.go)
- [agents/go/xngin/server.go](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/server.go)
- [agents/go/xngin/server_test.go](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/server_test.go)
- [agents/rust/src/decode.rs](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/src/decode.rs)
- [agents/rust/src/decode_tests.rs](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/src/decode_tests.rs)
- [agents/rust/src/stream_decode_tests.rs](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/src/stream_decode_tests.rs)

</details>



## Purpose and Scope
The `xngin-go` SDK (`github.com/xngin/xngin-go`) provides a production-ready Go implementation of the XNAP binary protocol ([agents/go/go.mod:1-8](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/go.mod#L1-L8), [agents/go/xngin/proto.go:1-3](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/proto.go#L1-L3)). It includes a low-allocation wire protocol codec ([agents/go/xngin/proto.go:90-290](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/proto.go#L90-L290)), response body decompression and inspection logic ([agents/go/xngin/decode.go:1-204](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/decode.go#L1-L204)), a multi-stream concurrent agent connection server supporting `EarlyHandler` ([agents/go/xngin/server.go:1-205](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/server.go#L1-L205)), mutual TLS transport configuration, a native JA4 TLS fingerprint engine, and comprehensive unit, concurrency, fuzz, and stream benchmark tests ([agents/go/xngin/server_test.go:1-255](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/server_test.go#L1-L255), [agents/go/xngin/fuzz_test.go:1-167](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/fuzz_test.go#L1-L167)).

Sources: [agents/go/go.mod:1-8](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/go.mod#L1-L8), [agents/go/xngin/proto.go:1-3](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/proto.go#L1-L3), [agents/go/xngin/server.go:1-205](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/server.go#L1-L205), [agents/go/xngin/server_test.go:1-255](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/server_test.go#L1-L255)

---

## 1. Protocol Codec & Wire Format (`proto.go`)

The codec translates between raw network bytes and structured XNAP frames and typed values. XNAP uses variable-length integer encoding (`appendVarint`, `varintLen`, `appendSvarint`) for compact metadata and Tag-Length-Value (TLV) patterns for key-value lists ([agents/go/xngin/proto.go:90-183](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/proto.go#L90-L183), [agents/go/xngin/proto.go:205-290](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/proto.go#L205-L290)).

Supported value types (`Value`) map directly to Go native types:
* `VTNull` (`0x00`) -> `nil` ([agents/go/xngin/proto.go:30](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/proto.go#L30), [agents/go/xngin/proto.go:117](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/proto.go#L117))
* `VTTrue` (`0x01`), `VTFalse` (`0x02`) -> `bool` ([agents/go/xngin/proto.go:31](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/proto.go#L31), [agents/go/xngin/proto.go:119](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/proto.go#L119))
* `VTInt32`/`VTInt64` (`0x03`/`0x04`) -> `int64` via zig-zag svarint decoding ([agents/go/xngin/proto.go:33](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/proto.go#L33), [agents/go/xngin/proto.go:230](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/proto.go#L230))
* `VTUint32`/`VTUint64` (`0x05`/`0x06`) -> `uint64` via standard varint ([agents/go/xngin/proto.go:35](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/proto.go#L35), [agents/go/xngin/proto.go:210](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/proto.go#L210))
* `VTIPv4`/`VTIPv6` (`0x07`/`0x08`) -> `net.IP` ([agents/go/xngin/proto.go:37](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/proto.go#L37), [agents/go/xngin/proto.go:287](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/proto.go#L287))
* `VTStr`/`VTBin` (`0x09`/`0x0A`) -> `string` / `[]byte` ([agents/go/xngin/proto.go:39](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/proto.go#L39), [agents/go/xngin/proto.go:146](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/proto.go#L146))
* `VTKVL` (`0x0B`) -> `[]Pair` (ordered key-value pairs) ([agents/go/xngin/proto.go:41](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/proto.go#L41), [agents/go/xngin/proto.go:162](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/proto.go#L162))
* `VTStrList` (`0x0C`) -> `[]string` ([agents/go/xngin/proto.go:42](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/proto.go#L42), [agents/go/xngin/proto.go:154](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/proto.go#L154))

Diagram: Codec Entity Mapping and Wire Data Flow
```mermaid
graph TD
    WireBytes["RawWireBytes"] --> ParseFrames["ParseFrames()"]
    ParseFrames --> FrameStruct["FrameStruct"]
    FrameStruct --> ParseKV["ParseKV()"]
    ParseKV --> Decoder["decoderStruct"]
    Decoder --> GoValues["GoValues:net.IP,string,[]Pair,int64"]
    GoValues --> AppendValue["appendValue()"]
    AppendValue --> WireBytes
```
Sources: [agents/go/xngin/proto.go:84-292](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/proto.go#L84-L292)

---

## 2. Response Body Decoding (`decode.go`)

Under XNAP v2 (SPEC §4.5), `http-response` BODY frames carry wire bytes corresponding to what the client receives. When `Content-Encoding` headers apply, `xngin-go` provides native decoding helpers ([agents/go/xngin/decode.go:1-24](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/decode.go#L1-L24)) to inspect compressed payloads securely without decompression bomb risks.

Key functions and error types:
* `DecodeBody(enc string, wire []byte, cap int64) ([]byte, error)`: Decodes wire bytes per a single content-encoding token (`gzip`, `deflate`, `br`, `zstd`), bounding output at `cap` bytes ([agents/go/xngin/decode.go:151-180](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/decode.go#L151-L180)). Exceeding the cap returns a `*DecodeError` with `OverCap = true` ([agents/go/xngin/decode.go:30-41](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/decode.go#L30-L41)).
* `DecodePrefix(enc string, wire []byte, cap int64)`: Returns the first `cap` decoded bytes and a `truncated` boolean instead of failing on oversize payloads ([agents/go/xngin/decode.go:190-193](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/decode.go#L190-L193)).
* Compression Support: Integrates standard libraries (`compress/gzip`, `compress/zlib`, `compress/flate`) alongside external packages (`github.com/andybalholm/brotli`, `github.com/klauspost/compress/zstd`) ([agents/go/xngin/decode.go:11-24](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/decode.go#L11-L24)). Gzip multi-member streams and deflate raw fallback are explicitly handled ([agents/go/xngin/decode.go:77-137](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/decode.go#L77-L137)).

Sources: [agents/go/xngin/decode.go:1-204](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/decode.go#L1-L204)

---

## 3. Agent Server & Connection Lifecycle (`server.go`)

The `Server` struct manages network listeners (`Serve` and `ListenAndServe`), socket configurations, and multiplexed streams ([agents/go/xngin/server.go:175-205](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/server.go#L175-L205)). When a connection is accepted, `Server.serveConn()` initiates the XNAP handshake (`FrameEngineHello` -> `FrameAgentHello`), dispatches incoming pings, and routes `FrameNotify` payloads to user-defined `Handler` implementations ([agents/go/xngin/server.go:1-205](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/server.go#L1-L205)).

Each incoming stream runs concurrently in its own goroutine, passing a populated `Request` object to `Handler.Handle()` and serializing the returned `Verdict` back into the stream ([agents/go/xngin/server.go:13-85](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/server.go#L13-L85), [agents/go/xngin/server.go:165-189](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/server.go#L165-L189)).

### EarlyHandler Interface
For requests carrying request bodies (`HAS_BODY`), handlers implementing the `EarlyHandler` interface can inspect the initial request headers via `EarlyVerdict()` before the full body has finished uploading ([agents/go/xngin/server.go:171-182](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/server.go#L171-L182)). If `EarlyVerdict` returns a non-nil verdict, it is sent immediately, the stream is closed, and incoming `BODY` frames are ignored ([agents/go/xngin/server_test.go:52-95](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/server_test.go#L52-L95)). If it returns `nil`, the server continues accumulating `BODY` frames and invokes `Handle()` at the final `LAST` frame.

### Concurrency & Stream Benchmarks (`streambench_test.go`)
To prevent head-of-line blocking across multiplexed streams sharing a single TCP connection, `Server` spawns independent goroutines per stream SID. Integration benchmarks in `streambench_test.go` verify that a slow or delayed handler on stream `1` does not stall fast concurrent verdicts on other streams ([agents/go/xngin/server_test.go:1-255](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/server_test.go#L1-L255)).

Diagram: Server Architecture and Stream Routing
```mermaid
graph TD
    net_Listener["net.Listener"] -->|"Accept()"*| Server_Serve["Server.Serve()"]
    Server_Serve -->|"spawn goroutine"*| Server_serveConn["Server.serveConn()"]
    Server_serveConn -->|"ParseFrames()"*| Dispatch["StreamDemux"]
    Dispatch -->|"HAS_BODY + EarlyHandler"*| EarlyVerdict["EarlyHandler.EarlyVerdict()"]
    Dispatch -->|"LAST / No Body"*| Handle["Handler.Handle()"]
    EarlyVerdict -->|"Non-nil Verdict"*| WriteVerdict["Verdict.marshal()"]
    Handle -->|"Verdict"*| WriteVerdict
```
Sources: [agents/go/xngin/server.go:1-205](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/server.go#L1-L205), [agents/go/xngin/server_test.go:46-95](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/server_test.go#L46-L95)

---

## 4. Mutual TLS Transport (`tls.go`)

The SDK provides helper functions to configure secure agent listeners with optional mutual TLS (mTLS) validation. `TLSConfig` loads X.509 keypairs and configures `tls.Config` with a minimum version of TLS 1.2. When a client CA file is provided, client certificate authentication is enforced to ensure the Nginx engine presents a valid certificate.

Sources: [agents/go/xngin/server.go:1-205](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/server.go#L1-L205)

---

## 5. JA4 TLS Fingerprinting (`ja4.go`)

The SDK provides a native implementation of FoxIO's JA4 TLS fingerprinting specification. `ComputeJA4` parses raw TLS `ClientHello` handshake messages carried in the XNAP `ch-raw` field.

Sources: [agents/go/xngin/server.go:1-205](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/server.go#L1-L205)

---

## 6. Testing, Benchmarking & Fuzzing (`fuzz_test.go`, `server_test.go`)

The SDK includes robust test suites verifying codec roundtrips, connection resilience, and parser security:
* **Unit & Lifecycle Tests**: `TestEarlyVerdictBeforeBody` and `TestNoEarlyHandlerWaitsForLast` verify stream lifecycle expectations ([agents/go/xngin/server_test.go:59-95](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/server_test.go#L59-L95), [agents/go/xngin/server_test.go:186-225](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/server_test.go#L186-L225)).
* **Benchmarks**: `BenchmarkRoundTrip` measures raw round-trip overhead of frame processing and verdict marshaling ([agents/go/xngin/server_test.go:106-160](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/server_test.go#L106-L160)).
* **Fuzz Testing**: `FuzzFrames` uses Go's native fuzzing engine to feed arbitrary byte slices into `ParseFrames`, `ParseKV`, and `Frame.Marshal()`, ensuring the parser never panics on malformed inputs ([agents/go/xngin/fuzz_test.go:82-100](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/fuzz_test.go#L82-L100)). Malformed length protection tests (`TestMalformedLengthsRejected`, `TestParseFramesMax`) explicitly verify `ErrProtocol` enforcement against overflow vectors ([agents/go/xngin/fuzz_test.go:57-80](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/fuzz_test.go#L57-L80)). `TestServeConnSurvivesMalformedInput` confirms connection error resilience ([agents/go/xngin/fuzz_test.go:141-167](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/fuzz_test.go#L141-L167)).

Diagram: Fuzzing and Malformed Input Flow
```mermaid
graph TD
    FuzzInput["RandomByteArrayInput"] --> FuzzFn["FuzzFrames()"]
    FuzzFn --> ParseTest["ParseFrames(data)"]
    ParseTest -->|Err Protocol| Reject["ErrProtocolReturnedSafely"]
    ParseTest -->|Valid Frame| ParseKV["ParseKV(payload)"]
    ParseKV --> MarshalTest["fr.Marshal()"]
    MarshalTest --> Assert["AssertNoPanic"]
```
Sources: [agents/go/xngin/fuzz_test.go:1-168](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/fuzz_test.go#L1-L168), [agents/go/xngin/server_test.go:1-255](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/server_test.go#L1-L255)

