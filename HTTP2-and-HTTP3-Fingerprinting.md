# HTTP/2 & HTTP/3 Fingerprinting

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/actions/example-agents/action.yml](https://github.com/ne4u/nginx-xngin/blob/main/github/actions/example-agents/action.yml)
- [changelog.d/111.added.md](https://github.com/ne4u/nginx-xngin/blob/main/changelog.d/111.added.md)
- [changelog.d/31.breaking.md](https://github.com/ne4u/nginx-xngin/blob/main/changelog.d/31.breaking.md)
- [module/ngx_http_xngin_h2fp.c](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_h2fp.c)
- [module/ngx_http_xngin_tls.c](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_tls.c)
- [test/cases/test_h2fp_parse.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_h2fp_parse.py)
- [test/cases/test_h3fp_grease.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_h3fp_grease.py)
- [test/cases/test_h3fp_stream.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_h3fp_stream.py)
- [test/conformance/gen_vectors.py](https://github.com/ne4u/nginx-xngin/blob/main/test/conformance/gen_vectors.py)
- [test/conformance/vectors.json](https://github.com/ne4u/nginx-xngin/blob/main/test/conformance/vectors.json)
- [test/harness/fp_oracle.py](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/fp_oracle.py)
- [test/harness/h2fp.py](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/h2fp.py)
- [test/harness/test_fp_norm.py](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/test_fp_norm.py)
- [test/harness/test_h2fp_client.py](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/test_h2fp_client.py)
- [test/harness/xnap.py](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/xnap.py)

</details>



## Purpose & Scope
This page details the implementation of HTTP/2 and HTTP/3 connection fingerprinting in the `ngx_http_xngin_module`. Because standard Nginx HTTP/2 and HTTP/3 parsers discard critical TLS and connection-level telemetry—such as client `SETTINGS` parameter order, `PRIORITY` frames, `WINDOW_UPDATE` increments, pseudo-header ordering (`m,a,s,p`), HTTP/3 control frame types, unidirectional stream ordering, and QPACK representation mixes—xngin implements a connection-level cleartext byte tee off `c->recv` [module/ngx_http_xngin_h2fp.c:1-22](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_h2fp.c#L1-L22). This captures the exact Akamai-style `h2-fp` and `h3-fp` strings without requiring modifications to core Nginx v2/v3 parsers [module/ngx_http_xngin_h2fp.c:1-22](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_h2fp.c#L1-L22), [changelog.d/31.breaking.md:1-11](https://github.com/ne4u/nginx-xngin/blob/main/changelog.d/31.breaking.md#L1-L11).

Sources: [module/ngx_http_xngin_h2fp.c:1-22](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_h2fp.c#L1-L22), [module/ngx_http_xngin_tls.c:1-19](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_tls.c#L1-L19), [changelog.d/31.breaking.md:1-11](https://github.com/ne4u/nginx-xngin/blob/main/changelog.d/31.breaking.md#L1-L11).

---

## 1. Connection Tee & Interception Mechanism

The interception layer hooks into connection initialization based on transport and protocol characteristics:
* **TLS HTTP/2 Sessions:** The ClientHello callback marks `hello->h2fp`, and a message callback swaps `c->ssl->handler` upon the client's `Finished` message [module/ngx_http_xngin_h2fp.c:7-11](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_h2fp.c#L7-L11). This wrapper executes immediately after Nginx assigns `c->recv = ngx_ssl_recv` and prior to reading any application data, wrapping the receive function with `ngx_http_xngin_h2fp_recv` [module/ngx_http_xngin_h2fp.c:7-11](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_h2fp.c#L7-L11), [module/ngx_http_xngin_h2fp.c:164-165](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_h2fp.c#L164-L165). `ngx_http_xngin_h2fp_defer()` in `tls.c` delays the first handshake call until Nginx assigns `c->ssl->handler` [module/ngx_http_xngin_tls.c:87](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_tls.c#L87).
* **Cleartext HTTP/2 (`h2c`) & QUIC:** Listening socket handlers (`ngx_http_xngin_ls_wrap_t`) and QUIC stream connections (`c->recv = ngx_quic_stream_recv`) are wrapped dynamically [module/ngx_http_xngin_h2fp.c:12-18](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_h2fp.c#L12-L18), [module/ngx_http_xngin_h2fp.c:138-143](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_h2fp.c#L138-L143).

Per-connection state hangs off connection pool cleanups via `ngx_pool_cleanup_add` with `ngx_http_xngin_h2fp_cleanup` (avoiding `ex_data` on `ngx_connection_t`), while HTTP/3 stream pieces aggregate on the session connection's context [module/ngx_http_xngin_h2fp.c:19-21](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_h2fp.c#L19-L21), [module/ngx_http_xngin_h2fp.c:73-75](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_h2fp.c#L73-L75), [module/ngx_http_xngin_h2fp.c:163](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_h2fp.c#L163).

```mermaid
graph TD
    A["ngx_connection_t"] --> B["ngx_http_xngin_ls_wrap_t"]
    B --> C["ngx_http_xngin_h2fp_cleanup"]
    C --> D["ngx_pool_cleanup_add"]
    D --> E["ngx_http_xngin_h2fp_recv"]
    E --> F["ngx_http_xngin_h2fp_feed"]
    F --> G["ngx_http_xngin_h2fp_frame"]

    style A fill:#none,stroke:#000,stroke-width:2px
    style B fill:#none,stroke:#000,stroke-width:2px
    style C fill:#none,stroke:#000,stroke-width:2px
    style D fill:#none,stroke:#000,stroke-width:2px
    style E fill:#none,stroke:#000,stroke-width:2px
    style F fill:#none,stroke:#000,stroke-width:2px
    style G fill:#none,stroke:#000,stroke-width:2px
```
Sources: [module/ngx_http_xngin_h2fp.c:7-21](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_h2fp.c#L7-L21), [module/ngx_http_xngin_h2fp.c:138-167](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_h2fp.c#L138-L167), [module/ngx_http_xngin_tls.c:153-155](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_tls.c#L153-L155).

---

## 2. HPACK-lite and QPACK-lite Parsing

Once raw frames are intercepted by `ngx_http_xngin_h2fp_feed`, the engine parses HTTP/2 and HTTP/3 header blocks and control streams using lightweight zero-copy parsers (`ngx_http_xngin_hpack` and `ngx_http_xngin_qpack`) [module/ngx_http_xngin_h2fp.c:166-171](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_h2fp.c#L166-L171).

```mermaid
graph TD
    H2Frame["ngx_http_xngin_h2fp_frame"] --> ParseType{"Frame Type / Stream?"}
    ParseType -->|SETTINGS| ParseSet["ngx_http_xngin_h2fp_feed Settings & Record Order"]
    ParseType -->|WINDOW_UPDATE| ParseWin["Capture Window Increment winupd"]
    ParseType -->|PRIORITY| ParsePri["Extract Priority Tuple pri"]
    ParseType -->|HEADERS| ParseHpack["ngx_http_xngin_hpack"]
    ParseType -->|H3 Control/Uni| ParseH3["Extract Control Frames & Uni Streams"]
    ParseHpack --> ExtractOrder["Extract Pseudo-Header Letter Order ord"]
    ParseH3 --> QpackParse["QPACK-lite Field Section Summary"]

    style H2Frame fill:#none,stroke:#000,stroke-width:2px
    style ParseType fill:#none,stroke:#000,stroke-width:2px
    style ParseSet fill:#none,stroke:#000,stroke-width:2px
    style ParseWin fill:#none,stroke:#000,stroke-width:2px
    style ParsePri fill:#none,stroke:#000,stroke-width:2px
    style ParseHpack fill:#none,stroke:#000,stroke-width:2px
    style ParseH3 fill:#none,stroke:#000,stroke-width:2px
    style ExtractOrder fill:#none,stroke:#000,stroke-width:2px
    style QpackParse fill:#none,stroke:#000,stroke-width:2px
```
Sources: [module/ngx_http_xngin_h2fp.c:166-171](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_h2fp.c#L166-L171), [test/cases/test_h3fp_stream.py:1-146](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_h3fp_stream.py#L1-L146).

The parser extracts and normalizes:
* **Settings & GREASE Normalization:** Decodes identifiers and values according to RFC 7540 §6.5.2 and RFC 9114 §7.2.4.1. GREASE settings matching `0x?a?a` (HTTP/2) or `0x1f*N + 0x21` (HTTP/3) collapse to the bare token `GREASE` [test/harness/h2fp.py:25-30](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/h2fp.py#L25-L30), [test/conformance/gen_vectors.py:52-62](https://github.com/ne4u/nginx-xngin/blob/main/test/conformance/gen_vectors.py#L52-L62), [test/harness/fp_oracle.py:39-40](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/fp_oracle.py#L39-L40).
* **Priorities:** Extracts stream ID, exclusivity, dependency stream, and weight into `f->pri` [module/ngx_http_xngin_h2fp.c:87-90](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_h2fp.c#L87-L90).
* **Pseudo-Headers:** Maps static table indices or literal references to single-character representations (`m` for method, `a` for authority, `s` for scheme, `p` for path) [module/ngx_http_xngin_h2fp.c:91](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_h2fp.c#L91).
* **QPACK-lite Parsing:** Captures Required Insert Count, Delta Base, dynamic table usage, indexed references, name references, literals, post-base references, and Huffman usage classification (`all`, `none`, `if_shorter`, `mixed`, or `u` when truncated or unknown) [changelog.d/31.breaking.md:1-11](https://github.com/ne4u/nginx-xngin/blob/main/changelog.d/31.breaking.md#L1-L11), [test/conformance/gen_vectors.py:80-120](https://github.com/ne4u/nginx-xngin/blob/main/test/conformance/gen_vectors.py#L80-L120).

Sources: [module/ngx_http_xngin_h2fp.c:84-135](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_h2fp.c#L84-L135), [test/conformance/gen_vectors.py:52-120](https://github.com/ne4u/nginx-xngin/blob/main/test/conformance/gen_vectors.py#L52-L120), [test/harness/fp_oracle.py:39-73](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/fp_oracle.py#L39-L73).

---

## 3. Akamai `h2-fp` & `h3-fp` Construction & Nginx Variables

The final fingerprint strings adhere strictly to canonical formats:
* **HTTP/2 (`h2-fp`):**
  $$\text{settings}|\text{window\_update}|\text{priorities}|\text{pseudo\_header\_order}$$
  Example: `1:65536,2:0,3:100,4:6291456,6:262144|15663105|0|m,a,s,p` [module/ngx_http_xngin_h2fp.c:125](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_h2fp.c#L125), [test/cases/test_h2fp_parse.py:94](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_h2fp_parse.py#L94).
* **HTTP/3 (`h3-fp`):** Uses a six-part stream format [changelog.d/31.breaking.md:1-11](https://github.com/ne4u/nginx-xngin/blob/main/changelog.d/31.breaking.md#L1-L11), [test/cases/test_h3fp_stream.py:137-145](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_h3fp_stream.py#L137-L145):
  $$\text{settings}|\text{ctrl\_frames}|\text{uni\_types}|\text{qpack}|\text{pseudo\_header\_order}|\text{huff}$$
  Example: `|GREASE,984832|0,3,2|0:0:0:3:1:0:0:0|m,s,a,p|none` [test/cases/test_h3fp_stream.py:137-145](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_h3fp_stream.py#L137-L145).

These computed fingerprints are exposed directly to Nginx configuration files and scripts via the `$xngin_h2fp` and `$xngin_h3fp` variables [test/bench/bench_fp.py:1-23](https://github.com/ne4u/nginx-xngin/blob/main/test/bench/bench_fp.py#L1-L23), [test/cases/test_h2fp_parse.py:39](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_h2fp_parse.py#L39).

Sources: [module/ngx_http_xngin_h2fp.c:125](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_h2fp.c#L125), [test/cases/test_h3fp_stream.py:137-145](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_h3fp_stream.py#L137-L145), [changelog.d/31.breaking.md:1-11](https://github.com/ne4u/nginx-xngin/blob/main/changelog.d/31.breaking.md#L1-L11).

---

## 4. Python Test Oracles & Benchmarking

Comprehensive test oracles and conformance vectors validate fingerprint generation accuracy and protocol parsing robustness.

### Test Oracles (`test/harness/h2fp.py` & `test/harness/fp_oracle.py`)
The reference Python harness provides `akamai_fp` and raw-frame clients to exercise custom `SETTINGS`, `WINDOW_UPDATE`, `PRIORITY`, pseudo-header permutations, QPACK representation mixes, and QUIC transport parameters [test/harness/h2fp.py:1-43](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/h2fp.py#L1-L43), [test/harness/fp_oracle.py:1-92](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/fp_oracle.py#L1-L92).

```python
def akamai_fp(settings, window_update, priorities, order):
    """Canonical fingerprint from the frames a client sent. GREASE
    setting ids render as the bare token GREASE."""
    s = ";".join("GREASE" if is_grease16(i) else f"{i}:{v}"
                 for i, v in settings)
    p = ",".join(f"{sid}:{int(ex)}:{dep}:{w}"
                 for sid, ex, dep, w in priorities) or "0"
    letters = order.split(",") if isinstance(order, str) else order
    return f"{s}|{window_update}|{p}|{','.join(letters)}"
```
Sources: [test/harness/h2fp.py:32-41](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/h2fp.py#L32-L41), [test/harness/fp_oracle.py:47-50](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/fp_oracle.py#L47-L50).

### Conformance Vectors (`test/conformance/vectors.json`)
Conformance tests across Python, Go, and Rust SDKs validate serialization and decoding against standardized vectors generated by `test/conformance/gen_vectors.py` [test/conformance/gen_vectors.py:1-37](https://github.com/ne4u/nginx-xngin/blob/main/test/conformance/gen_vectors.py#L1-L37), [test/conformance/vectors.json:1-50](https://github.com/ne4u/nginx-xngin/blob/main/test/conformance/vectors.json#L1-L50).

Sources: [test/conformance/gen_vectors.py:1-37](https://github.com/ne4u/nginx-xngin/blob/main/test/conformance/gen_vectors.py#L1-L37), [test/conformance/vectors.json:1-50](https://github.com/ne4u/nginx-xngin/blob/main/test/conformance/vectors.json#L1-L50).

