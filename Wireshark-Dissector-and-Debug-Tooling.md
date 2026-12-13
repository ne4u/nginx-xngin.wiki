# Wireshark Dissector & Debug Tooling

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [test/harness/data/xngin-get-post.pcapng](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/data/xngin-get-post.pcapng)
- [test/harness/test_wireshark_xngin.py](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/test_wireshark_xngin.py)
- [tools/wireshark/xngin.lua](https://github.com/ne4u/nginx-xngin/blob/main/tools/wireshark/xngin.lua)

</details>



## Purpose and scope

This page documents the XNAP Wireshark dissector, the recorded `xngin-get-post.pcapng` fixture, and the test that compares dissector output with the Python protocol decoder. It also describes practical ways to select XNAP traffic for inspection. The dissector is written for Wireshark 4.2 or newer and is tested on Wireshark 4.6. [tools/wireshark/xngin.lua:1-7](https://github.com/ne4u/nginx-xngin/blob/main/tools/wireshark/xngin.lua#L1-L7) [test/harness/test_wireshark_xngin.py:1-8](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/test_wireshark_xngin.py#L1-L8)

Sources: [tools/wireshark/xngin.lua:1-7](https://github.com/ne4u/nginx-xngin/blob/main/tools/wireshark/xngin.lua#L1-L7) [test/harness/test_wireshark_xngin.py:1-8](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/test_wireshark_xngin.py#L1-L8)

## Dissector overview

The Lua plugin registers the `XNGIN` protocol, displayed as “xngin Agent Protocol (XNAP).” It recognizes frame types including `ENGINE_HELLO`, `AGENT_HELLO`, `NOTIFY`, `VERDICT`, `BODY`, `PING`, `PONG`, and `CONTROL`, and defines value-type names for NULL, booleans, integer and IP types, strings, binary values, KVL, and STRLIST. [tools/wireshark/xngin.lua:12-33](https://github.com/ne4u/nginx-xngin/blob/main/tools/wireshark/xngin.lua#L12-L33)

The dissector registers fields for frame length, type, flags, stream ID (`sid`), frame ID (`fid`), messages, key/value entries, body bytes, and undecoded data. It also defines fields for pairing NOTIFY and VERDICT frames and for reporting verdict timing. [tools/wireshark/xngin.lua:68-100](https://github.com/ne4u/nginx-xngin/blob/main/tools/wireshark/xngin.lua#L68-L100)

| Field family | What it exposes |
|---|---|
| Frame header | `xngin.len`, `xngin.type`, `xngin.flags`, `xngin.sid`, `xngin.fid` [tools/wireshark/xngin.lua:70-76](https://github.com/ne4u/nginx-xngin/blob/main/tools/wireshark/xngin.lua#L70-L76) |
| Payload values | `xngin.msg`, `xngin.kv.*`, `xngin.body`, `xngin.data` [tools/wireshark/xngin.lua:77-92](https://github.com/ne4u/nginx-xngin/blob/main/tools/wireshark/xngin.lua#L77-L92) |
| Request/verdict correlation | `xngin.notify_in`, `xngin.verdict_in`, `xngin.verdict_time` [tools/wireshark/xngin.lua:94-100](https://github.com/ne4u/nginx-xngin/blob/main/tools/wireshark/xngin.lua#L94-L100) |
| Flags and capabilities | Boolean fields are created for the defined flag and capability bits [tools/wireshark/xngin.lua:51-66](https://github.com/ne4u/nginx-xngin/blob/main/tools/wireshark/xngin.lua#L51-L66)[tools/wireshark/xngin.lua:102-111](https://github.com/ne4u/nginx-xngin/blob/main/tools/wireshark/xngin.lua#L102-L111) |
| Expert information | Registered diagnostics cover malformed lengths, oversized frames, deep KVL nesting, reserved types, unpaired verdicts, cut frames, unknown frame types, and HELLO frame-size warnings [tools/wireshark/xngin.lua:117-147](https://github.com/ne4u/nginx-xngin/blob/main/tools/wireshark/xngin.lua#L117-L147) |

Sources: [tools/wireshark/xngin.lua:12-33](https://github.com/ne4u/nginx-xngin/blob/main/tools/wireshark/xngin.lua#L12-L33) [tools/wireshark/xngin.lua:51-111](https://github.com/ne4u/nginx-xngin/blob/main/tools/wireshark/xngin.lua#L51-L111) [tools/wireshark/xngin.lua:117-147](https://github.com/ne4u/nginx-xngin/blob/main/tools/wireshark/xngin.lua#L117-L147)

### Mapping XNAP concepts to dissector entities

This diagram maps protocol names to the constants and field registrations that represent them in the Lua plugin.

**Diagram: XNAP names and Lua entities**

```mermaid
flowchart LR
    A["XNAP frame"] --> B["frame_types"]
    B --> C["ENGINE_HELLO"]
    B --> D["AGENT_HELLO"]
    B --> E["NOTIFY"]
    B --> F["VERDICT"]
    B --> G["BODY"]
    B --> H["CONTROL"]
    A --> I["F.len"]
    A --> J["F.type"]
    A --> K["F.flags"]
    A --> L["F.sid"]
    A --> M["F.fid"]
    E --> N["F.notify_in"]
    F --> O["F.verdict_in"]
    F --> P["F.verdict_time"]
```

Sources: [tools/wireshark/xngin.lua:16-23](https://github.com/ne4u/nginx-xngin/blob/main/tools/wireshark/xngin.lua#L16-L23) [tools/wireshark/xngin.lua:68-100](https://github.com/ne4u/nginx-xngin/blob/main/tools/wireshark/xngin.lua#L68-L100)

### Mapping value types and capabilities

The dissector gives protocol value tags readable names and exposes HELLO capability bits as boolean fields. The registered capability bits are BODY, ASYNC, VCACHE, RESP, and PUSH. [tools/wireshark/xngin.lua:25-33](https://github.com/ne4u/nginx-xngin/blob/main/tools/wireshark/xngin.lua#L25-L33) [tools/wireshark/xngin.lua:62-66](https://github.com/ne4u/nginx-xngin/blob/main/tools/wireshark/xngin.lua#L62-L66) [tools/wireshark/xngin.lua:108-111](https://github.com/ne4u/nginx-xngin/blob/main/tools/wireshark/xngin.lua#L108-L111)

**Diagram: XNAP value and capability registrations**

```mermaid
flowchart LR
    A["value_types"] --> B["VT.STR"]
    A --> C["VT.BIN"]
    A --> D["VT.KVL"]
    A --> E["VT.STRLIST"]
    A --> F["VT.IPV4"]
    A --> G["VT.IPV6"]
    B --> H["F.kv_str"]
    C --> I["F.kv_bin"]
    D --> J["F.kv"]
    E --> K["F.kv_item"]
    A --> L["F.kv_type"]
    M["CAP_BITS"] --> N["F.cap_body"]
    M --> O["F.cap_async"]
    M --> P["F.cap_vcache"]
    M --> Q["F.cap_resp"]
    M --> R["F.cap_push"]
```

Sources: [tools/wireshark/xngin.lua:25-33](https://github.com/ne4u/nginx-xngin/blob/main/tools/wireshark/xngin.lua#L25-L33) [tools/wireshark/xngin.lua:62-66](https://github.com/ne4u/nginx-xngin/blob/main/tools/wireshark/xngin.lua#L62-L66) [tools/wireshark/xngin.lua:70-90](https://github.com/ne4u/nginx-xngin/blob/main/tools/wireshark/xngin.lua#L70-L90) [tools/wireshark/xngin.lua:108-111](https://github.com/ne4u/nginx-xngin/blob/main/tools/wireshark/xngin.lua#L108-L111)

## How to make Wireshark dissect XNAP traffic

The plugin supports three ways to identify XNAP traffic: Wireshark’s **Decode As** for a TCP port, the `xngin.tcp_ports` preference, or a heuristic that looks for `ENGINE_HELLO` or `AGENT_HELLO` at the start of a connection. The script can be loaded with Wireshark’s `tshark -X lua_script:xngin.lua` option or installed in the personal Lua plugins folder. [tools/wireshark/xngin.lua:1-7](https://github.com/ne4u/nginx-xngin/blob/main/tools/wireshark/xngin.lua#L1-L7)

For a capture where the agent port is known, use **Decode As** to associate that TCP port with XNGIN. This is the approach used by the test, which configures TCP port `41019` for the `xngin` dissector. If the port is not known, the script’s documented heuristic can identify connections whose opening frame is a HELLO. [test/harness/test_wireshark_xngin.py:66-67](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/test_wireshark_xngin.py#L66-L67) [test/harness/test_wireshark_xngin.py:80-86](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/test_wireshark_xngin.py#L80-L86) [tools/wireshark/xngin.lua:5-7](https://github.com/ne4u/nginx-xngin/blob/main/tools/wireshark/xngin.lua#L5-L7)

The test enables TCP stream desegmentation and relative sequence numbers. These settings are useful when inspecting a stream because XNAP frames may be carried across TCP segments; the test also disables TCP and IP checksum checks for its capture analysis. [test/harness/test_wireshark_xngin.py:80-85](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/test_wireshark_xngin.py#L80-L85)

Sources: [tools/wireshark/xngin.lua:1-10](https://github.com/ne4u/nginx-xngin/blob/main/tools/wireshark/xngin.lua#L1-L10) [test/harness/test_wireshark_xngin.py:66-86](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/test_wireshark_xngin.py#L66-L86)

## Capture fixture

The recorded fixture is `test/harness/data/xngin-get-post.pcapng`. Its packet data includes a loopback TCP exchange, XNAP HELLO traffic, and HTTP request and response bytes. [test/harness/data/xngin-get-post.pcapng:3-26](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/data/xngin-get-post.pcapng#L3-L26) The harness identifies the capture as the recorded input to the dissector comparison and lists the packet numbers that complete XNAP frames. Some listed packets carry two completed frames, so the list has more frame entries than distinct packet numbers. [test/harness/test_wireshark_xngin.py:1-5](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/test_wireshark_xngin.py#L1-L5) [test/harness/test_wireshark_xngin.py:75-78](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/test_wireshark_xngin.py#L75-L78)

The fixture includes a `GET /page?q=1&lang=en` request and corresponding HTTP response data, alongside XNAP payload bytes representing a `http-request` notification and a `http-response` notification. [test/harness/data/xngin-get-post.pcapng:42-53](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/data/xngin-get-post.pcapng#L42-L53) [test/harness/data/xngin-get-post.pcapng:60-80](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/data/xngin-get-post.pcapng#L60-L80)

Sources: [test/harness/test_wireshark_xngin.py:1-5](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/test_wireshark_xngin.py#L1-L5) [test/harness/test_wireshark_xngin.py:75-78](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/test_wireshark_xngin.py#L75-L78) [test/harness/data/xngin-get-post.pcapng:3-26](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/data/xngin-get-post.pcapng#L3-L26) [test/harness/data/xngin-get-post.pcapng:42-53](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/data/xngin-get-post.pcapng#L42-L53) [test/harness/data/xngin-get-post.pcapng:60-80](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/data/xngin-get-post.pcapng#L60-L80)

## Dissector test and comparison contract

`test/harness/test_wireshark_xngin.py` runs `tshark` over the recorded capture and synthetic pcaps, then compares the resulting PDML frame by frame with the Python `xnap.py` decoder’s interpretation of the same bytes. [test/harness/test_wireshark_xngin.py:1-8](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/test_wireshark_xngin.py#L1-L8)

The test requires both `tshark` and `os.memfd_create`. Outside CI, it skips when those requirements are unavailable; when `CI` is set, a missing `tshark` fails the run rather than silently leaving the dissector untested. It supplies the Lua script and capture to `tshark` through memfd file descriptors and points its configuration directories at an empty directory, avoiding dependence on local plugin, Decode As, or preference settings. [test/harness/test_wireshark_xngin.py:10-13](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/test_wireshark_xngin.py#L10-L13) [test/harness/test_wireshark_xngin.py:61-73](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/test_wireshark_xngin.py#L61-L73)

The documented PDML contract requires one `xngin` protocol item per XNAP frame. A malformed or desynchronized chunk may have an `xngin` item without `xngin.type`. For decoded frames, the contract includes the header fields, the appropriate message or payload fields, and NOTIFY/VERDICT pairing fields. For key/value entries, it specifies a `xngin.kv` container with name, type, and a value field appropriate to the value type. [test/harness/test_wireshark_xngin.py:15-34](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/test_wireshark_xngin.py#L15-L34)

The test’s comparison rules distinguish byte-exact content from interpreted values: names, strings, binary values, STRLIST items, reserved values, messages, and bodies are compared using their hexadecimal `value`; type and flags are compared by `value`; integers and IP addresses are compared by their displayed `show` value. It also specifies how `xngin.kv.len` represents lengths for string-like values and item counts for STRLIST. [test/harness/test_wireshark_xngin.py:35-44](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/test_wireshark_xngin.py#L35-L44)

Sources: [test/harness/test_wireshark_xngin.py:1-13](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/test_wireshark_xngin.py#L1-L13) [test/harness/test_wireshark_xngin.py:15-44](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/test_wireshark_xngin.py#L15-L44) [test/harness/test_wireshark_xngin.py:61-73](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/test_wireshark_xngin.py#L61-L73)

### Test data flow

The harness uses `xnap.Reader` to walk the expected bytes while retaining tags and byte content. It reads KV names as bytes, branches on value tags, recursively walks KVL values with a depth limit, and handles STRLIST as a count followed by length-prefixed items. This preserves distinctions useful to the comparison, including raw STR bytes and reserved tags. [test/harness/test_wireshark_xngin.py:99-148](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/test_wireshark_xngin.py#L99-L148)

**Diagram: fixture-to-PDML comparison flow**

```mermaid
flowchart LR
    A["xngin-get-post.pcapng"] --> B["tshark"]
    C["tools/wireshark/xngin.lua"] --> B
    D["TCP Decode As port 41019"] --> B
    B --> E["PDML"]
    F["XNAP bytes"] --> G["xnap.Reader"]
    G --> H["walk_kvs"]
    H --> I["walk_val"]
    E --> J["frame-by-frame comparison"]
    I --> J
```

Sources: [test/harness/test_wireshark_xngin.py:1-13](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/test_wireshark_xngin.py#L1-L13) [test/harness/test_wireshark_xngin.py:61-86](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/test_wireshark_xngin.py#L61-L86) [test/harness/test_wireshark_xngin.py:99-148](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/test_wireshark_xngin.py#L99-L148)

## Practical inspection tips

- **Start with port identification.** If the engine-agent TCP port is known, use **Decode As** to select XNGIN for that port; the test demonstrates this selection with port `41019`. Otherwise, the dissector documents a HELLO-based heuristic. [test/harness/test_wireshark_xngin.py:66-67](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/test_wireshark_xngin.py#L66-L67) [test/harness/test_wireshark_xngin.py:86](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/test_wireshark_xngin.py#L86) [tools/wireshark/xngin.lua:5-7](https://github.com/ne4u/nginx-xngin/blob/main/tools/wireshark/xngin.lua#L5-L7)
- **Let TCP reassembly operate.** The test enables `tcp.desegment_tcp_streams` and relative sequence numbers before invoking `tshark`, settings that support reading the XNAP stream across TCP segments. [test/harness/test_wireshark_xngin.py:80-84](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/test_wireshark_xngin.py#L80-L84)
- **Inspect correlation fields.** When present, `xngin.notify_in`, `xngin.verdict_in`, and `xngin.verdict_time` expose NOTIFY/VERDICT relationships and timing in the packet details. [tools/wireshark/xngin.lua:94-100](https://github.com/ne4u/nginx-xngin/blob/main/tools/wireshark/xngin.lua#L94-L100)
- **Use expert items to triage decode issues.** The plugin registers diagnostics for malformed frames, bad or oversized lengths, excessive KVL depth, unknown frame types, reserved value types, cut frames, and VERDICT frames without a seen NOTIFY. [tools/wireshark/xngin.lua:117-147](https://github.com/ne4u/nginx-xngin/blob/main/tools/wireshark/xngin.lua#L117-L147)
- **Keep the test environment isolated when reproducing harness behavior.** The test uses memfd descriptors for its script and capture and empty configuration directories so personal preferences and plugins do not affect its result. [test/harness/test_wireshark_xngin.py:10-13](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/test_wireshark_xngin.py#L10-L13)

Sources: [tools/wireshark/xngin.lua:5-7](https://github.com/ne4u/nginx-xngin/blob/main/tools/wireshark/xngin.lua#L5-L7) [tools/wireshark/xngin.lua:94-100](https://github.com/ne4u/nginx-xngin/blob/main/tools/wireshark/xngin.lua#L94-L100) [tools/wireshark/xngin.lua:117-147](https://github.com/ne4u/nginx-xngin/blob/main/tools/wireshark/xngin.lua#L117-L147) [test/harness/test_wireshark_xngin.py:10-13](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/test_wireshark_xngin.py#L10-L13) [test/harness/test_wireshark_xngin.py:66-86](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/test_wireshark_xngin.py#L66-L86)

