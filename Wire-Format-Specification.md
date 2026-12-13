# Wire Format Specification

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [SPEC.md](https://github.com/ne4u/nginx-xngin/blob/main/SPEC.md)
- [agents/go/xngin/conformance_test.go](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/conformance_test.go)
- [agents/rust/src/conformance_tests.rs](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/src/conformance_tests.rs)
- [docs/config-reference.md](https://github.com/ne4u/nginx-xngin/blob/main/docs/config-reference.md)
- [test/cases/test_kvl_depth.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_kvl_depth.py)

</details>



## Purpose and Scope

This page defines the wire format specification for XNAP (xngin Agent Protocol), a framed, multiplexed binary protocol used between the Nginx engine worker and external decision agents. It details the underlying primitive encodings (varints, zigzag integers), typed value tags, frame layout headers, frame types, stream/frame ID assignment, KV payload structures, capabilities, protocol v2 body semantics, slim NOTIFY handling, and the handshake negotiation routines implemented in the Nginx module.

Sources: `SPEC.md:1-155`, `CHANGELOG.md:1-27`, `module/ngx_http_xngin_module.h:1-205`

---

## 1. Frame Layout & Header Specification

Every XNAP packet on the wire consists of a variable-length frame header followed immediately by an optional payload. The wire layout is designed for compactness and efficient multiplexing over TCP (with `TCP_NODELAY` enabled) or Unix domain sockets.

```
+-------------+--------+-----------+-----------+----------+==========+
| frame-len   | type   | flags     | stream-id | frame-id | payload  |
| varint      | u8     | u32 BE    | varint    | varint   |          |
+-------------+--------+-----------+-----------+----------+==========+
```

- `frame-len`: Encoded as an unsigned varint (`uint64_t`), counting every subsequent byte in the frame (`type` through `payload` inclusive). Receivers reject frames larger than `max-frame-size` (default `16384`) and frames where `frame-len < 6`.
- `type`: Unsigned 8-bit integer (`u8`) identifying the frame class [module/ngx_http_xngin_module.h:14-25](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L14-L25).
- `flags`: Unsigned 32-bit big-endian integer (`u32 BE`) containing stream lifecycle flags (bits 0-1) and frame-specific flags (bits 8+).
- `stream-id`: Unsigned varint identifying the stream multiplexed over the persistent connection. Engine-allocated streams use odd IDs; agent-allocated streams use even IDs.
- `frame-id`: Unsigned varint representing a per-stream sequence number starting at `0`, incremented for each frame sent on that stream.

```mermaid
graph TD
    subgraph "Natural Language Space"
        A["IncomingRequest"] --> B["BuildFrameHeader"]
        B --> C["SerializePayload"]
    end
    subgraph "Code Entity Space"
        D["ngx_http_xngin_module.h"] --> E["ngx_xnap_wbuf_t"]
        E --> F["ngx_xnap_wbuf_varint"]
        E --> G["ngx_xnap_wbuf_bytes"]
    end
    B -.-> D
    C -.-> E
    
    Sources: SPEC.md:51-63, module/ngx_http_xngin_module.h:109-149
```

Sources: `SPEC.md:51-108`, `module/ngx_http_xngin_module.h:14-149`

---

## 2. Primitive Encodings & Varint Implementation

XNAP utilizes unsigned LEB128 (`uvarint`) for all variable-length integers (`frame-len`, `stream-id`, `frame-id`, string/binary lengths, and unsigned integers). Each byte uses 7 payload bits (low bits first) with the high bit acting as a continuation bit (`0x80`).

Signed integers use zigzag encoding before varint serialization:
- `INT64`: `u = (v << 1) ^ (v >> 63)`
- `INT32`: `u = (v << 1) ^ (v >> 31)`

### Codec Implementation

The C module implements varint sizing, writing, and reading via specific helper functions declared in `module/ngx_http_xngin_module.h`:
- `ngx_xnap_varint_len(uint64_t v)`: Calculates the exact byte length needed to encode `v` [module/ngx_http_xngin_module.h:157](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L157).
- `ngx_xnap_wbuf_varint(ngx_xnap_wbuf_t *wb, uint64_t v)`: Serializes an unsigned varint into the write buffer [module/ngx_http_xngin_module.h:136](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L136).
- `ngx_xnap_wbuf_svarint(ngx_xnap_wbuf_t *wb, int64_t v)`: Applies zigzag encoding and delegates to `ngx_xnap_wbuf_varint` [module/ngx_http_xngin_module.h:137](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L137).
- `ngx_xnap_rbuf_varint(ngx_xnap_rbuf_t *rb)`: Decodes an unsigned varint from the read buffer with overflow guards [module/ngx_http_xngin_module.h:150](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L150).
- `ngx_xnap_rbuf_svarint(ngx_xnap_rbuf_t *rb)`: Decodes a zigzag-encoded signed integer [module/ngx_http_xngin_module.h:151](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L151).

```mermaid
graph TD
    subgraph "Encoding Pipeline"
        I1["IntegerInputv"] --> Z1["ZigzagTransform"]
        Z1 --> V1["ngx_xnap_wbuf_varint"]
        V1 --> W1["BufferWriteu8"]
    end
    subgraph "Decoding Pipeline"
        R1["ngx_xnap_rbuf_varint"] --> D1["LEB128ShiftLoop"]
        D1 --> S1["ngx_xnap_rbuf_svarint"]
        S1 --> O1["SignedOutput"]
    end

    Sources: SPEC.md:54-67, module/ngx_http_xngin_module.h:136-157
```

Sources: `SPEC.md:54-67`, `module/ngx_http_xngin_module.h:136-157`

---

## 3. Typed Value System & KV Payloads

Key-value payloads consist of typed values prefixed by an 8-bit type tag (`tag: u8`), followed by the type-specific encoding defined in `module/ngx_http_xngin_module.h:35-49`:

| tag | name | encoding |
|---|---|---|
| `0x00` | `XNAP_VT_NULL` | (none) [module/ngx_http_xngin_module.h:36](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L36) |
| `0x01` | `XNAP_VT_TRUE` | (none) [module/ngx_http_xngin_module.h:37](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L37) |
| `0x02` | `XNAP_VT_FALSE` | (none) [module/ngx_http_xngin_module.h:38](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L38) |
| `0x03` | `XNAP_VT_INT32` | zigzag varint [module/ngx_http_xngin_module.h:39](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L39) |
| `0x04` | `XNAP_VT_INT64` | zigzag varint [module/ngx_http_xngin_module.h:40](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L40) |
| `0x05` | `XNAP_VT_UINT32` | varint [module/ngx_http_xngin_module.h:41](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L41) |
| `0x06` | `XNAP_VT_UINT64` | varint [module/ngx_http_xngin_module.h:42](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L42) |
| `0x07` | `XNAP_VT_IPV4` | 4 bytes, network order [module/ngx_http_xngin_module.h:43](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L43) |
| `0x08` | `XNAP_VT_IPV6` | 16 bytes, network order [module/ngx_http_xngin_module.h:44](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L44) |
| `0x09` | `XNAP_VT_STR` | varint byte-len + UTF-8 bytes [module/ngx_http_xngin_module.h:45](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L45) |
| `0x0A` | `XNAP_VT_BIN` | varint byte-len + opaque bytes [module/ngx_http_xngin_module.h:46](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L46) |
| `0x0B` | `XNAP_VT_KVL` | varint byte-len + nested KV entries [module/ngx_http_xngin_module.h:47](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L47) |
| `0x0C` | `XNAP_VT_STRLIST` | varint count + count × STR [module/ngx_http_xngin_module.h:48](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L48) |

### KV Entries & Parsing

KV payloads are encoded as a sequence of entries terminated by the end of the frame:
`name-len: varint | name: bytes | value: typed-value`

Repeated names are legal (e.g., repeated headers inside a KVL). Order is preserved, and unknown names are ignored for forward compatibility [SPEC.md:124-134](https://github.com/ne4u/nginx-xngin/blob/main/SPEC.md#L124-L134).

Sources: `SPEC.md:68-94`, `module/ngx_http_xngin_module.h:35-49`

---

## 4. Frame Types & Lifecycle Flags

XNAP defines ten distinct frame types across engine and agent roles [module/ngx_http_xngin_module.h:14-25](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L14-L25), [SPEC.md:109-123](https://github.com/ne4u/nginx-xngin/blob/main/SPEC.md#L109-L123):

| type | name | sender | purpose |
|---|---|---|---|
| `0x01` | `XNAP_FRAME_ENGINE_HELLO` | engine | connection handshake [module/ngx_http_xngin_module.h:15](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L15) |
| `0x02` | `XNAP_FRAME_AGENT_HELLO` | agent | handshake reply [module/ngx_http_xngin_module.h:16](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L16) |
| `0x03` | `XNAP_FRAME_DISCON` | both | graceful disconnect [module/ngx_http_xngin_module.h:17](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L17) |
| `0x04` | `XNAP_FRAME_NOTIFY` | engine | request context [module/ngx_http_xngin_module.h:18](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L18) |
| `0x05` | `XNAP_FRAME_VERDICT` | agent | decision [module/ngx_http_xngin_module.h:19](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L19) |
| `0x06` | `XNAP_FRAME_BODY` | both | body chunk [module/ngx_http_xngin_module.h:20](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L20) |
| `0x07` | `XNAP_FRAME_ABORT` | both | cancel one stream [module/ngx_http_xngin_module.h:21](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L21) |
| `0x08` | `XNAP_FRAME_PING` | both | liveness + RTT probe [module/ngx_http_xngin_module.h:22](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L22) |
| `0x09` | `XNAP_FRAME_PONG` | both | echo reply [module/ngx_http_xngin_module.h:23](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L23) |
| `0x0A` | `XNAP_FRAME_CONTROL` | agent | engine control op (e.g. ban-ip, ban-ja4) [module/ngx_http_xngin_module.h:24](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L24) |

### Stream and Frame Flags

Stream lifecycle flags (bits 0-1) apply across frame headers [module/ngx_http_xngin_module.h:50-52](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L50-L52), [SPEC.md:135-143](https://github.com/ne4u/nginx-xngin/blob/main/SPEC.md#L135-L143):
- Bit 0 (`XNAP_FL_FIN`): Sender will send no more frames on this stream.
- Bit 1 (`XNAP_FL_ABORT`): Stream aborted.

Frame-specific flags (bits 8+) include [module/ngx_http_xngin_module.h:54-58](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L54-L58), [SPEC.md:144-152](https://github.com/ne4u/nginx-xngin/blob/main/SPEC.md#L144-L152):
- `NOTIFY` bit 8 (`XNAP_FL_NOTIFY_HAS_BODY`): Indicates `BODY` frames follow.
- `NOTIFY` bit 9 (`XNAP_FL_NOTIFY_ASYNC`): Verdict must not block the request.
- `BODY` bit 8 (`XNAP_FL_BODY_LAST`): Marks the final body chunk.
- `BODY` bit 9 (`XNAP_FL_BODY_TRUNCATED`): Body is partial due to capture cap or early tap stop.

Sources: `SPEC.md:109-152`, `module/ngx_http_xngin_module.h:14-59`

---

## 5. Stream and Frame IDs

`stream-id` multiplexes concurrent requests over a single persistent socket [SPEC.md:153-155](https://github.com/ne4u/nginx-xngin/blob/main/SPEC.md#L153-L155):
- **Engine-allocated streams**: Odd IDs (`1, 3, 5, ...`).
- **Agent-allocated streams**: Even IDs (`2, 4, 6, ...`) used for control or push operations.
- `frame-id` provides a per-stream sequence number starting at `0` for each frame sent on that specific stream.

Sources: `SPEC.md:153-155`

---

## 6. Handshake & Capability Negotiation

Upon establishing a TCP connection or Unix domain socket, the engine initiates communication by sending an `ENGINE_HELLO` frame (`0x01`), and the agent responds with an `AGENT_HELLO` frame (`0x02`). Protocol version is now `2` ([CHANGELOG.md:13](https://github.com/ne4u/nginx-xngin/blob/main/CHANGELOG.md#L13)). Version 1 agents are rejected at handshake.

Supported agent capabilities bitmask constants ([module/ngx_http_xngin_module.h:60-66](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L60-L66)):
- `XNAP_CAP_BODY` (`0x01`): Agent supports body streaming/inspection.
- `XNAP_CAP_ASYNC` (`0x02`): Agent supports asynchronous offload.
- `XNAP_CAP_VCACHE` (`0x04`): Agent supports shared-memory verdict caching instructions.
- `XNAP_CAP_RESP` (`0x08`): Agent supports HTTP response phase inspection.
- `XNAP_CAP_PUSH` (`0x10`): Agent supports stream push mechanisms.

Sources: `SPEC.md:68-69`, `CHANGELOG.md:13`, `module/ngx_http_xngin_module.h:60-66`

---

## 7. Protocol v2 Body Semantics & Slim NOTIFY

Under protocol v2, `http-response` BODY frames carry the body undecoded (as the upstream encoded it), the `decompressed` NOTIFY field is removed, and `xngin_res_body_max` / `xngin_res_oversize` bound wire bytes [CHANGELOG.md:6-10](https://github.com/ne4u/nginx-xngin/blob/main/CHANGELOG.md#L6-L10). `http-response` `content-length` and `body-len` are `UINT64` [SPEC.md:5-9](https://github.com/ne4u/nginx-xngin/blob/main/SPEC.md#L5-L9).

### Slim NOTIFY Handling

When an engine constructs a request `NOTIFY` that exceeds the negotiated `max-frame-size`, optional bulk fields (`ch-raw`, `quic-tp`, `ja4h-raw`) are dropped to produce a "slim" NOTIFY that fits within the cap [test/cases/test_notify_slim.py:1-8](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_notify_slim.py#L1-L8). If the slim NOTIFY still cannot fit or a step fails locally, the request is shed or handled according to configuration.

Sources: `CHANGELOG.md:6-17`, `SPEC.md:5-9`, `test/cases/test_notify_slim.py:1-108`

