# XNAP Protocol

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [SPEC.md](https://github.com/ne4u/nginx-xngin/blob/main/SPEC.md)
- [docs/config-reference.md](https://github.com/ne4u/nginx-xngin/blob/main/docs/config-reference.md)

</details>



## Purpose and scope

The Xngin Agent Protocol (XNAP) is a framed, multiplexed binary protocol between an Nginx worker (the *engine*) and an external traffic-decision agent (the *agent*). A persistent connection can carry multiple in-flight requests concurrently, so a decision can be exchanged without opening a connection for each request. [SPEC.md:11-14](https://github.com/ne4u/nginx-xngin/blob/main/SPEC.md#L11-L14)

This parent page connects the protocol’s main concepts—frames, values, capabilities, and multiplexing—to the module’s codec entities. It stays at overview level; see [Wire Format Specification](Wire-Format-Specification), [C Codec Implementation](C-Codec-Implementation), and [Conformance Vectors](Conformance-Vectors) for details.

Sources: [SPEC.md:11-14](https://github.com/ne4u/nginx-xngin/blob/main/SPEC.md#L11-L14)

**Diagram: XNAP concepts and module entities**

```mermaid
graph TD
    Engine["Nginx worker / engine"] --> Conn["ngx_http_xngin_conn_t"]
    Conn --> Queue["Outbound packet queue"]
    Queue --> Packet["ngx_xnap_pkt_t"]
    Conn --> Streams["Stream table"]
    Streams --> Stream["ngx_xnap_stream_t"]
    Packet --> Values["ngx_xnap_val_t"]
```

Sources: [module/ngx_http_xngin_module.h:103-191](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L103-L191)

---

## Wire Format Specification

XNAP frames carry a length, type, flags, stream ID, frame ID, and payload. The protocol defines typed values—including integers, IP addresses, strings, binary data, nested KV lists, and string lists—and allows repeated KV names. [SPEC.md:68-94](https://github.com/ne4u/nginx-xngin/blob/main/SPEC.md#L68-L94), [SPEC.md:101-141](https://github.com/ne4u/nginx-xngin/blob/main/SPEC.md#L101-L141) The frame types cover connection setup, request notifications, verdicts, body transfer, stream cancellation, liveness checks, and control operations. [SPEC.md:114-128](https://github.com/ne4u/nginx-xngin/blob/main/SPEC.md#L114-L128)

The engine and agent exchange HELLO frames during connection setup, and use negotiated limits and capabilities to determine which protocol features are available. XNAP version 2 changes `http-response` BODY semantics: response bodies are carried undecoded, and the `decompressed` NOTIFY field is removed. For frame layouts, capability negotiation, and version-specific behavior, see [Wire Format Specification](Wire-Format-Specification). [SPEC.md:1-9](https://github.com/ne4u/nginx-xngin/blob/main/SPEC.md#L1-L9)

Sources: [SPEC.md:1-9](https://github.com/ne4u/nginx-xngin/blob/main/SPEC.md#L1-L9), [SPEC.md:68-94](https://github.com/ne4u/nginx-xngin/blob/main/SPEC.md#L68-L94), [SPEC.md:101-141](https://github.com/ne4u/nginx-xngin/blob/main/SPEC.md#L101-L141)

**Diagram: Frame processing from protocol terms to codec entities**

```mermaid
graph LR
    Frame["XNAP frame"] --> Packet["ngx_xnap_pkt_t"]
    Packet --> WriteBuffer["ngx_xnap_wbuf_t"]
    Packet --> ReadBuffer["ngx_xnap_rbuf_t"]
    ReadBuffer --> Value["ngx_xnap_val_t"]
    Connection["Persistent connection"] --> Stream["ngx_xnap_stream_t"]
    Stream --> Frame
```

Sources: [SPEC.md:101-128](https://github.com/ne4u/nginx-xngin/blob/main/SPEC.md#L101-L128), [module/ngx_http_xngin_module.h:90-153](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L90-L153)

---

## C Codec Implementation

The module’s codec provides write- and read-buffer primitives for serializing frames and parsing their values. Packet and value structures connect these primitives to the module’s connection and stream handling. [module/ngx_http_xngin_module.h:90-153](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L90-L153)

The codec is the implementation layer beneath the wire-format rules: it turns protocol values into frame payloads and reads them back. Its allocation, zero-copy packet handling, borrowed packets, and parsing details are covered in [C Codec Implementation](C-Codec-Implementation).

Sources: [module/ngx_http_xngin_module.h:90-153](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L90-L153)

**Diagram: Codec entities and their roles**

```mermaid
graph LR
    Notify["NOTIFY construction"] --> Wbuf["ngx_xnap_wbuf_t"]
    Wbuf --> Packet["ngx_xnap_pkt_t"]
    Packet --> Wire["XNAP frame bytes"]
    Wire --> Rbuf["ngx_xnap_rbuf_t"]
    Rbuf --> Value["ngx_xnap_val_t"]
```

Sources: [SPEC.md:101-112](https://github.com/ne4u/nginx-xngin/blob/main/SPEC.md#L101-L112), [module/ngx_http_xngin_module.h:90-153](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L90-L153)

---

## Conformance Vectors

Conformance vectors provide shared inputs for checking that protocol implementations agree on encoding and decoding. The repository’s child-page scope includes vector generation and tests across Python, Go, and Rust. See [Conformance Vectors](Conformance-Vectors) for the vector workflow and cross-language test details.

Sources: [SPEC.md:54-94](https://github.com/ne4u/nginx-xngin/blob/main/SPEC.md#L54-L94), [SPEC.md:101-141](https://github.com/ne4u/nginx-xngin/blob/main/SPEC.md#L101-L141)

