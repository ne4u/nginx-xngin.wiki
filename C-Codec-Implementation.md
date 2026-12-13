# C Codec Implementation

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [module/ngx_http_xngin_proto.c](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_proto.c)
- [test/cases/test_async_verdict.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_async_verdict.py)
- [test/cases/test_hdr_unset_list_parts.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_hdr_unset_list_parts.py)
- [test/cases/test_notify_slim.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_notify_slim.py)
- [test/cases/test_resp_scope.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_resp_scope.py)

</details>



## Purpose and Scope
This page details the implementation of the binary serialization and deserialization layer for the `nginx-xngin` module, known as the XNAP codec. It covers the write buffer (`ngx_xnap_wbuf_t`) and read buffer (`ngx_xnap_rbuf_t`) primitives, variable-length integer (varint) encoding and decoding, zero-copy packet buffer reserve and commit operations, borrowed packets utilizing request pool memory, typed agent value parsing (`ngx_xnap_val_t`), and slim `NOTIFY` bounds handling when payloads exceed frame size limits. All primitives operate directly on raw binary frames exchanged between Nginx and external XNAP agents.

Sources: `module/ngx_http_xngin_module.h:35-178`, `module/ngx_http_xngin_proto.c:1-303`, `test/cases/test_notify_slim.py:1-120`

---

## 1. Write Buffer (`ngx_xnap_wbuf_t`) & Serialization Primitives

The write buffer structure `ngx_xnap_wbuf_t` tracks memory allocation, write pointers, and capacity boundaries for serialization [module/ngx_http_xngin_module.h:155-163](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L155-L163). Two initialization modes are supported: pool-backed dynamic growth (`ngx_xnap_wbuf_init`) and fixed-bounds stack allocation (`ngx_xnap_wbuf_init_fixed`) [module/ngx_http_xngin_proto.c:4-25](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_proto.c#L4-L25).

### Serialization Flow Diagram
The diagram below maps conceptual serialization steps to their respective C functions in the codebase, bridging natural language concepts to concrete code entities.

```mermaid
graph TD
    Start["RequestData"] -->|"ngx_xnap_wbuf_init"| Init[ngx_xnap_wbuf_init]
    Init --> Ensure["ngx_xnap_wbuf_ensure"]
    Ensure --> EncodeVar["ngx_xnap_wbuf_varint"]
    Ensure --> EncodeBytes["ngx_xnap_wbuf_bytes"]
    EncodeVar --> KV["ngx_xnap_wbuf_kv_str"]
    EncodeBytes --> KV
    KV --> Out["SerializedXNAPFrame"]

    subgraph CodeEntities ["Code Entities"]
        F1["module/ngx_http_xngin_proto.c:4-12"]
        F2["module/ngx_http_xngin_proto.c:28-66"]
        F3["module/ngx_http_xngin_proto.c:113-126"]
        F4["module/ngx_http_xngin_proto.c:150-161"]
    end

    Init -.->|"defined in"| F1
    Ensure -.->|"defined in"| F2
    EncodeVar -.->|"defined in"| F3
    KV -.->|"defined in"| F4
```
Sources: `module/ngx_http_xngin_module.h:155-163`, `module/ngx_http_xngin_proto.c:4-161`

### Key Write Functions
*   `ngx_xnap_wbuf_init`: Allocates the initial buffer block from an Nginx memory pool (`ngx_pool_t`) [module/ngx_http_xngin_proto.c:4-12](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_proto.c#L4-L12).
*   `ngx_xnap_wbuf_init_fixed`: Binds the writer to a pre-allocated static memory region without pool dependency; write overflow returns an error instead of reallocating [module/ngx_http_xngin_proto.c:17-25](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_proto.c#L17-L25).
*   `ngx_xnap_wbuf_ensure`: Internal helper that doubles buffer capacity when remaining space is insufficient [module/ngx_http_xngin_proto.c:28-66](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_proto.c#L28-L66).
*   `ngx_xnap_wbuf_varint`: Encodes a `uint64_t` using little-endian Base-128 varint format [module/ngx_http_xngin_proto.c:113-126](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_proto.c#L113-L126).
*   `ngx_xnap_wbuf_svarint`: Zig-zag encodes a signed `int64_t` into a standard varint [module/ngx_http_xngin_proto.c:130-133](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_proto.c#L130-L133).
*   `ngx_xnap_wbuf_kv_str`, `ngx_xnap_wbuf_kv_uint`, `ngx_xnap_wbuf_kv_ip`: Appends typed key-value pairs (string, unsigned int, IPv4/IPv6 socket addresses) to the buffer [module/ngx_http_xngin_proto.c:150-238](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_proto.c#L150-L238).

Sources: `module/ngx_http_xngin_proto.c:4-238`

---

## 2. Read Buffer (`ngx_xnap_rbuf_t`) & Deserialization Primitives

The read buffer structure `ngx_xnap_rbuf_t` encapsulates frame parsing state, tracking current traversal pointers (`pos`), boundary limits (`end`), and an explicit error flag (`err`) [module/ngx_http_xngin_module.h:165-169](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L165-L169).

### Deserialization Flow Diagram
The diagram below maps reading primitives to the underlying decoding functions.

```mermaid
graph TD
    Stream["RawSocketReadBuffer"] --> RBuf["ngx_xnap_rbuf_t"]
    RBuf --> ReadVar["ngx_xnap_rbuf_varint"]
    RBuf --> ReadSVar["ngx_xnap_rbuf_svarint"]
    RBuf --> ReadVal["ngx_xnap_rbuf_val"]
    ReadVal --> ParseKV["ngx_xnap_rbuf_val"]
    ParseKV --> ValStruct["ngx_xnap_val_t"]

    subgraph CodeEntities ["Code Entities"]
        E1["module/ngx_http_xngin_module.h:165-169"]
        E2["module/ngx_http_xngin_proto.c:243-264"]
        E3["module/ngx_http_xngin_proto.c:266-273"]
        E4["module/ngx_http_xngin_proto.c:301-305"]
    end

    RBuf -.->|"defined in"| E1
    ReadVar -.->|"defined in"| E2
    ReadSVar -.->|"defined in"| E3
    ReadVal -.->|"defined in"| E4
```
Sources: `module/ngx_http_xngin_module.h:165-169`, `module/ngx_http_xngin_proto.c:243-305`

### Key Read Functions
*   `ngx_xnap_rbuf_varint`: Decodes a Base-128 varint into a `uint64_t`, setting `rb->err = 1` on buffer underrun or overflow [module/ngx_http_xngin_proto.c:243-264](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_proto.c#L243-L264).
*   `ngx_xnap_rbuf_svarint`: Decodes a zig-zag encoded varint back into a signed `int64_t` [module/ngx_http_xngin_proto.c:266-273](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_proto.c#L266-L273).
*   `ngx_xnap_rbuf_val`: Inspects a type prefix byte and parses the corresponding payload into an `ngx_xnap_val_t` container [module/ngx_http_xngin_proto.c:301-305](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_proto.c#L301-L305) [module/ngx_http_xngin_module.h:35-49](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L35-L49).

Sources: `module/ngx_http_xngin_module.h:35-49`, `module/ngx_http_xngin_proto.c:243-305`

---

## 3. Zero-Copy Packet Reserve, Commit, and Borrowed Packets

Outbound communication with agents uses packet queues and buffers to avoid redundant memory copies when framing messages [module/ngx_http_xngin_module.h:155-163](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L155-L163).

*   **Reserve & Commit:** When an agent connection needs to transmit a frame, connection management routines acquire or allocate packet memory blocks from free lists or connection pools. Writers format headers and payload directly, advancing pointers. Once complete, packets are committed and appended to the connection output queue.
*   **Borrowed Packets:** For large payloads such as HTTP request bodies or static files, packet buffers can reference memory allocated directly within the Nginx request pool by setting an owner pool reference and zeroing fixed capacity. This avoids copying data into secondary packet buffers. Borrowed packets must be materialized or transmitted before the request pool is destroyed and are never cached.
*   **Recycling:** Sent packets are returned to the connection's free list to minimize memory fragmentation and allocator overhead.

Sources: `module/ngx_http_xngin_module.h:155-178`

---

## 4. Parsing Agent Values

Values returned from agents or serialized by Nginx are unified under the `ngx_xnap_val_t` structure [module/ngx_http_xngin_module.h:171-178](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L171-L178).

### Value Type Representation
```c
typedef struct {
    u_char       type;
    int64_t      i;
    uint64_t     u;
    ngx_str_t    s;                 /* STR/BIN/IPV4/IPV6 bytes */
    u_char      *sub;               /* KVL / STRLIST raw payload */
    size_t       sub_len;
} ngx_xnap_val_t;
```
Sources: `module/ngx_http_xngin_module.h:171-178`

### Supported XNAP Value Types (`XNAP_VT_*`)
The codec maps wire type identifiers to `ngx_xnap_val_t` fields:
*   `XNAP_VT_NULL`, `XNAP_VT_TRUE`, `XNAP_VT_FALSE`: Represented by `type` alone [module/ngx_http_xngin_module.h:35-38](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L35-L38) without auxiliary payloads.
*   `XNAP_VT_INT32`, `XNAP_VT_INT64`: Decoded into signed integer field `i` [module/ngx_http_xngin_module.h:39-40](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L39-L40).
*   `XNAP_VT_UINT32`, `XNAP_VT_UINT64`: Decoded into unsigned integer field `u` [module/ngx_http_xngin_module.h:41-42](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L41-L42).
*   `XNAP_VT_IPV4`, `XNAP_VT_IPV6`, `XNAP_VT_STR`, `XNAP_VT_BIN`: Stored as raw byte spans inside `ngx_str_t s` [module/ngx_http_xngin_module.h:43-46](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L43-L46).
*   `XNAP_VT_KVL`, `XNAP_VT_STRLIST`: Maintained as nested compound sub-buffers pointing to `sub` with length `sub_len` for lazy or recursive parsing [module/ngx_http_xngin_module.h:47-48](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L47-L48).

Sources: `module/ngx_http_xngin_module.h:35-49`, `module/ngx_http_xngin_module.h:171-178`

---

## 5. Slim `NOTIFY` Bounds & Over-Cap Handling

When constructing a `NOTIFY` frame for request inspection, optional bulk fields (such as raw client hello `ch-raw`, QUIC transport parameters `quic-tp`, or raw cookie headers `ja4h-raw`) can cause the serialized frame size to exceed the agent's negotiated `max-frame-size` [test/cases/test_notify_slim.py:1-8](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_notify_slim.py#L1-L8).

*   **Slim Re-encoding:** If a full `NOTIFY` exceeds the capacity bound, the encoder strips bulk fields or selectively drops heavy components while retaining high-level fingerprints (e.g., `ja4`, `ja4h`) [test/cases/test_notify_slim.py:58-72](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_notify_slim.py#L58-L72).
*   **Dispatch Branches:** The module handles cases where bulk fields alone exceed the cap (encoding slim straight away, such as a padded ClientHello) as well as cases where the full `NOTIFY` exceeds the cap and requires re-encoding [test/cases/test_notify_slim.py:1-8](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_notify_slim.py#L1-L8).
*   **Exclusion Logic:** Excluded headers or oversized optional payloads are prevented from incorrectly charging the send queue or causing async step shedding unless bounds are explicitly breached [test/cases/test_notify_slim.py:135-170](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_notify_slim.py#L135-L170).

Sources: `test/cases/test_notify_slim.py:1-170`

