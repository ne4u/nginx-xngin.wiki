# TLS Inspection & JA4

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [agents/go/cmd/ja4-fp/main.go](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/cmd/ja4-fp/main.go)
- [agents/go/xngin/ja4.go](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/ja4.go)
- [agents/go/xngin/ja4_test.go](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/ja4_test.go)
- [module/ngx_http_xngin_h2fp.c](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_h2fp.c)
- [module/ngx_http_xngin_tls.c](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_tls.c)
- [test/cases/test_ja4_parse.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_ja4_parse.py)
- [test/cases/test_ja4t_opts.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_ja4t_opts.py)
- [test/cases/test_tls_vhost_warn.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_tls_vhost_warn.py)
- [test/harness/ja4.py](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/ja4.py)
- [test/harness/test_ja4.py](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/test_ja4.py)

</details>



## Purpose and Scope
This page details the implementation of TLS inspection within `ngx_http_xngin_module`, covering raw `ClientHello` extraction via OpenSSL diagnostic message callbacks (`SSL_CTX_set_msg_callback`), SNI virtual server resolution (`ngx_http_xngin_tls_pick`), QUIC transport parameter handling (`NGX_QUIC`), the native C engine JA4/JA4one/JA4L fingerprinting pipeline, and early handshake termination via `xngin_tls_deny`. It explains data flow across connection pools, app-data storage indices, and integration seams with OpenSSL.

Sources: `module/ngx_http_xngin_tls.c:1-212`, `test/cases/test_tls_vhost_warn.py:1-115`

---

## 1. ClientHello Capture via OpenSSL Callbacks
The module intercepts incoming TLS handshakes using OpenSSL diagnostic message callbacks (`SSL_CTX_set_msg_callback`). The raw `ClientHello` message—including its 4-byte handshake header—is captured before OpenSSL's internal state machine consumes or modifies it, up to the capture limit `XNAP_CH_CAP` (65,536 bytes) [module/ngx_http_xngin_tls.c:23-190](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_tls.c#L23-L190).

The capture mechanism is implemented in `ngx_http_xngin_msg_cb`, which checks whether the incoming handshake message corresponds to a `ClientHello` (`content_type == SSL3_RT_HANDSHAKE`, `write_p == 0`, `p[0] == SSL3_MT_CLIENT_HELLO`) [module/ngx_http_xngin_tls.c:149-190](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_tls.c#L149-L190). It allocates a buffer via `ngx_pcalloc` and `ngx_pnalloc` in the connection pool (`c->pool`) to store `ch_raw` [module/ngx_http_xngin_tls.c:123-140](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_tls.c#L123-L140).

To avoid ex-data index collisions when linking static TLS libraries (such as AWS-LC or BoringSSL alongside Nginx), the module uses `SSL_set_app_data` (ex_data slot 0, which is statically reserved for the application) rather than dynamically allocated ex-data indexes [module/ngx_http_xngin_tls.c:78-84](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_tls.c#L78-L84).

For modern Nginx versions (`NGX_XNGIN_TLS_ARG` active on `nginx_version >= 1029002`), the module hooks into `ngx_ssl_client_hello_arg_index` to safely chain with Nginx's built-in SNI validation and callbacks without overwriting user slots [module/ngx_http_xngin_tls.c:40-75](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_tls.c#L40-L75).

```mermaid
graph TD
    Client["TLS Client"] -->|"ClientHello"| OpenSSL["OpenSSL Subsystem"]
    OpenSSL -->|"SSL_CTX_set_msg_callback"| MsgCb["ngx_http_xngin_msg_cb"]
    MsgCb -->|"Check type & size"| Check{{"p[0] == SSL3_MT_CLIENT_HELLO"}}
    Check -->|"Yes"| Alloc["ngx_pcalloc & ngx_pnalloc"]
    Alloc -->|"Store"| HelloStruct["ngx_http_xngin_hello_t"]

    classDef code fill:#f5f5f5,stroke:#333,stroke-width:1px;
    class MsgCb,Check,Alloc,HelloStruct code
```
*Figure 1: OpenSSL Message Callback Flow for Raw ClientHello Capture (`ngx_http_xngin_msg_cb`).*

Sources: `module/ngx_http_xngin_tls.c:40-190`

---

## 2. SNI Virtual Server Resolution & `ngx_http_xngin_tls_pick`
Each server block on the listener addresses can maintain its own deny list and group bindings (`ngx_http_xngin_tls_srv_t`) [module/ngx_http_xngin_tls.c:49-55](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_tls.c#L49-L55). When a `ClientHello` arrives, the SNI extension is parsed via `ngx_http_xngin_tls_hello_sni` to identify the target virtual host [module/ngx_http_xngin_tls.c:103](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_tls.c#L103).

The function `ngx_http_xngin_tls_pick` matches the extracted SNI string against configured server entries, falling back to the default server entry if no SNI matches or if the extension is absent [module/ngx_http_xngin_tls.c:108-110](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_tls.c#L108-L110). This ensures that JA4 security bans and policies are correctly scoped to the specific virtual server requested by the client.

As tested in `test_tls_vhost_warn.py`, OpenSSL runs ClientHello callbacks on the connection's initial `SSL_CTX` (the default server of the listen address) before SNI selects a specific virtual host. If a vhost defines `xngin_tls_deny` without its listen's default server enabling an xngin TLS inspection directive, a configuration warning is emitted and the deny rule has no effect [test/cases/test_tls_vhost_warn.py:1-115](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_tls_vhost_warn.py#L1-L115).

```mermaid
graph TD
    Hello["ngx_http_xngin_hello_t"] --> Extract["ngx_http_xngin_hello_sni"]
    Extract --> Pick["ngx_http_xngin_tls_pick"]
    Pick --> Match{{"SNI Match Found?"}}
    Match -->|"Yes"| Srv["ngx_http_xngin_tls_srv_t"]
    Match -->|"No"| Default["Default cscf Entry"]

    classDef code fill:#f5f5f5,stroke:#333,stroke-width:1px;
    class Extract,Pick,Match,Srv,Default code
```
*Figure 2: SNI Resolution Pipeline for Scoped Policy Enforcement (`ngx_http_xngin_tls_pick`).*

Sources: `module/ngx_http_xngin_tls.c:49-110`, `test/cases/test_tls_vhost_warn.py:1-115`

---

## 3. QUIC Transport Parameters
When compiled with QUIC support (`NGX_QUIC`), transport parameters exchanged during the handshake are captured and appended to the inspection context via `ngx_http_xngin_quic_tp` [module/ngx_http_xngin_tls.c:10-12](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_tls.c#L10-L12), [105-107](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_tls.c#L105-L107). These parameters feed into extended fingerprinting and stream parameter verification.

Sources: `module/ngx_http_xngin_tls.c:10-12, 105-107`

---

## 4. Engine JA4, JA4one, and JA4L Fingerprint Computation
The C module computes the JA4 TLS client fingerprint directly from the parsed `ClientHello` attributes [module/ngx_http_xngin_tls.c:97-98](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_tls.c#L97-L98). The fingerprint generation logic strictly mirrors the specification implemented in test harnesses (`test/harness/ja4.py`) and SDKs (`agents/go/xngin/ja4.go`).

### Computation Steps
1. **Version Mapping**: Extracts legacy version or inspects `supported_versions` extensions (`0x002b`), mapping protocol versions to standard identifiers [module/ngx_http_xngin_tls.c:97-98](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_tls.c#L97-L98).
2. **GREASE & Dynamic Extension Filtering**: Iterates over ciphers, extensions, and signature algorithms, dropping GREASE values. For JA4one variants, it drops dynamic extensions that vary between fresh and resumed handshakes: pre_shared_key (`XNAP_JA4_EXT_PSK`, `0x0029`) and padding (`XNAP_JA4_EXT_PAD`, `0x0015`) [module/ngx_http_xngin_tls.c:25-28](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_tls.c#L25-L28), [97-98](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_tls.c#L97-L98).
3. **Hashing**: Serializes filtered lists into ASCII representations and computes truncated 12-character SHA-256 hexadecimal digests [module/ngx_http_xngin_tls.c:13-14](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_tls.c#L13-L14), [97-98](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_tls.c#L97-L98).
4. **JA4L Computation**: Computes TCP-level or TLS-level summary metrics via `ngx_http_xngin_ja4l` upon reaching the client `Finished` message in `ngx_http_xngin_msg_cb` [module/ngx_http_xngin_tls.c:99-100](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_tls.c#L99-L100), [178](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_tls.c#L178).

```mermaid
graph TD
    CH["ngx_http_xngin_hello_t"] --> Parse["ngx_http_xngin_ja4_compute"]
    Parse --> Filter["GREASE & PSK/Padding Filter"]
    Filter --> Sort["u16 Array Sorting"]
    Sort --> Map["Version Mapping"]
    Map --> Hash["SHA-256 Hex12 Digest"]
    Hash --> Result["Final JA4 String"]

    classDef code fill:#f5f5f5,stroke:#333,stroke-width:1px;
    class Parse,Filter,Sort,Map,Hash code
```
*Figure 3: JA4 Fingerprint Computation Pipeline in the C Engine (`ngx_http_xngin_ja4_compute`).*

Sources: `module/ngx_http_xngin_tls.c:25-28, 97-100, 178`, `test/harness/ja4.py:1-160`, `agents/go/xngin/ja4.go:1-120`

---

## 5. Early Handshake Termination & `ngx_http_xngin_denied`
The module provides helper functions like `ngx_http_xngin_denied` to evaluate computed JA4 fingerprints against statically configured deny lists (`ngx_array_t *deny`) and dynamically pushed agent group scopes (`ngx_array_t *groups`) [module/ngx_http_xngin_tls.c:101-102](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_tls.c#L101-L102). When a match occurs, the TLS handshake is aborted prior to request processing.

| Function / Struct | Type | Description |
| :--- | :--- | :--- |
| `ngx_http_xngin_tls_srv_t` | Struct | Holds virtual server configuration, deny lists, and accessible groups |
| `ngx_http_xngin_hello_t` | Struct | Stores connection-level TLS inspection metadata and `ch_raw` buffer |
| `ngx_http_xngin_denied()` | Function | Compares connection JA4 fingerprint against deny arrays |
| `ngx_http_xngin_msg_cb()` | Function | Intercepts OpenSSL diagnostic messages and triggers JA4L/h2 hooks |

Sources: `module/ngx_http_xngin_tls.c:49-102, 148-190`

