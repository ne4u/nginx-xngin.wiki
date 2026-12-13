# JA4H & JA4T Fingerprints

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [module/ngx_http_xngin_ja4h.c](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_ja4h.c)
- [module/ngx_http_xngin_ja4t.c](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_ja4t.c)
- [test/cases/test_ja4_parse.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_ja4_parse.py)
- [test/cases/test_ja4h_cookie_cap.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_ja4h_cookie_cap.py)
- [test/cases/test_ja4t_opts.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_ja4t_opts.py)
- [test/harness/ja4t.py](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/ja4t.py)

</details>



## Purpose and Scope
This page details the implementation of HTTP header/cookie fingerprinting (`JA4H`) and TCP SYN packet fingerprinting (`JA4T`) within the `nginx-xngin` module. It covers the C implementations (`module/ngx_http_xngin_ja4h.c` and `module/ngx_http_xngin_ja4t.c`), runtime controls, cookie capping mechanisms, and their corresponding test suites and Python oracles.

Sources: [module/ngx_http_xngin_ja4h.c:1-12](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_ja4h.c#L1-L12), [module/ngx_http_xngin_ja4t.c:1-14](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_ja4t.c#L1-L14)

---

## 1. JA4H HTTP Header & Cookie Fingerprint Implementation

The `JA4H` fingerprint provides a per-request HTTP signature structured as `a_b_c_d`, capturing request methods, protocol versions, cookie/referer presence, header wire-order hashes, and normalized `Accept-Language` tags.

### Section Architecture and Computation Flow
The module computes JA4H directly from `r->headers_in` at NOTIFY-build time, preserving the original wire order across HTTP/1.x, HTTP/2, and HTTP/3 without requiring a separate capture engine.

```mermaid
graph TD
    IncomingRequest["Incoming Request r"] --> ngx_http_xngin_ja4h_c["module/ngx_http_xngin_ja4h.c"]
    ngx_http_xngin_ja4h_c --> ngx_http_xngin_ja4h_lang["ngx_http_xngin_ja4h_lang"]
    ngx_http_xngin_ja4h_c --> ngx_http_xngin_ja4h_sha12["ngx_http_xngin_ja4h_sha12"]
    ngx_http_xngin_ja4h_c --> ngx_http_xngin_ja4h_cookie["ngx_http_xngin_ja4h_cookie"]
    ngx_http_xngin_ja4h_lang --> AcceptLangHash["Accept-Language Hash (a)"]
    ngx_http_xngin_ja4h_sha12 --> HeaderOrderHash["Header Wire-Order Hash (b)"]
    ngx_http_xngin_ja4h_cookie --> CookieHashes["Cookie Name/Pair Hashes (c, d)"]
    AcceptLangHash --> FinalJA4H["Final JA4H String"]
    HeaderOrderHash --> FinalJA4H
    CookieHashes --> FinalJA4H
```
*Diagram 1: JA4H Dataflow to Code Entities*

Sources: [module/ngx_http_xngin_ja4h.c:1-11](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_ja4h.c#L1-L11), [module/ngx_http_xngin_ja4h.c:83-129](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_ja4h.c#L83-L129)

### Method Mapping and Cookie Capping
Methods are mapped to two-character codes via `ngx_http_xngin_ja4h_methods` [module/ngx_http_xngin_ja4h.c:32-79]. Unknown methods fall back to `"00"`. 

To prevent memory exhaustion and excessive sorting overhead from client-controlled cookie floods, cookie fields are capped at `XNAP_JA4H_COOKIE_MAX` (256 fields) [module/ngx_http_xngin_ja4h.c:22]:
- Cookies are split on `;` with leading whitespace trimmed [module/ngx_http_xngin_ja4h.c:195-198].
- Fields past the cap are ignored, ensuring stable sorting bounds [test/cases/test_ja4h_cookie_cap.py:1-7].

Sources: [module/ngx_http_xngin_ja4h.c:21-23](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_ja4h.c#L21-L23), [test/cases/test_ja4h_cookie_cap.py:1-46](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_ja4h_cookie_cap.py#L1-L46)

---

## 2. Inspection Control and NOTIFY Integration

The behavior of JA4H transmission in agent notifications is controlled via module configuration directives and inspection flags.

### Inspection Modes and Variables
- When enabled, both `ja4h` and `ja4h-raw` are included in every request NOTIFY frame sent to the external agent.
- Variables such as `$xngin_ja4h` compute on demand when evaluated by Nginx configuration contexts.

Sources: [test/cases/test_ja4h_cookie_cap.py:34-45](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_ja4h_cookie_cap.py#L34-L45)

---

## 3. JA4T TCP SYN Fingerprint Implementation

TCP SYN fingerprinting (`JA4T`) extracts network stack characteristics from the client's initial TCP handshake packet. Because Nginx's standard accept path does not expose raw packets, the module enables `TCP_SAVE_SYN` on inspected listeners on Linux and retrieves saved packets via `TCP_SAVED_SYN` [module/ngx_http_xngin_ja4t.c:1-10].

### Parsing Flow (`ngx_http_xngin_ja4t_parse`)

```mermaid
graph TD
    RawPacket["Raw TCP Packet pkt"] --> ngx_http_xngin_ja4t_parse["ngx_http_xngin_ja4t_parse"]
    ngx_http_xngin_ja4t_parse --> IpVersionCheck{"IP Version Check"}
    IpVersionCheck -->|IPv4| ExtractIhl["Extract IHL & TCP Offset"]
    IpVersionCheck -->|IPv6| StepExtensions["Step Over Extension Headers"]
    ExtractIhl --> ParseTcp["Parse TCP Header & Options"]
    StepExtensions --> ParseTcp
    ParseTcp --> ExtractFields["Extract Window, Kinds, MSS, WScale"]
    ExtractFields --> FormatString["Format JA4T Fingerprint String out"]
```
*Diagram 2: JA4T Parsing Flow in Code*

Sources: [module/ngx_http_xngin_ja4t.c:40-123](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_ja4t.c#L40-L123)

### Option Processing Rules
The parser extracts options in wire order, handling specific protocol constraints:
- EOL (kind `0`) and No-Op (kind `1`) are tracked [module/ngx_http_xngin_ja4t.c:140-149].
- Option kinds after an EOL marker remain in the option kinds list, but `MSS` (kind `2`) and Window Scale (`wscale`, kind `3`) values are ignored if they appear after EOL [module/ngx_http_xngin_ja4t.c:160-170].
- Absent values default to `"00"` [module/ngx_http_xngin_ja4t.c:1-14].

Sources: [module/ngx_http_xngin_ja4t.c:1-14](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_ja4t.c#L1-L14), [module/ngx_http_xngin_ja4t.c:132-172](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_ja4t.c#L132-L172)

---

## 4. Python Oracles & Conformance Test Suites

Independent Python reference implementations (`ja4h.py` and `ja4t.py`) validate the accuracy of the C module implementations.

### Oracle Implementations
- `test/harness/ja4h.py` mirrors the C `ja4h` computation, verifying method codes, header ordering, `Accept-Language` normalization, and cookie name-value sorting.
- `test/harness/ja4t.py` implements a matching packet parser (`compute_ja4t`) for IPv4 and IPv6 synthetic SYN payloads to test edge cases such as truncated options and extension header traversal [test/harness/ja4t.py:15-87].

Sources: [test/harness/ja4t.py:15-87](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/ja4t.py#L15-L87)

