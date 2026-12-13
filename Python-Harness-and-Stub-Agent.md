# Python Harness & Stub Agent

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [test/cases/conftest.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/conftest.py)
- [test/cases/test_harness_ports.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_harness_ports.py)
- [test/cases/test_integration.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_integration.py)
- [test/cases/test_resp_bodyless_status.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_resp_bodyless_status.py)
- [test/harness/backend.py](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/backend.py)
- [test/harness/conftest.py](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/conftest.py)
- [test/harness/fcgi_backend.py](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/fcgi_backend.py)
- [test/harness/scgi_backend.py](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/scgi_backend.py)
- [test/harness/stacklib.py](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/stacklib.py)
- [test/harness/stub_agent.py](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/stub_agent.py)
- [test/harness/test_fcgi_backend.py](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/test_fcgi_backend.py)
- [test/harness/test_free_port.py](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/test_free_port.py)
- [test/harness/test_scgi_backend.py](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/test_scgi_backend.py)
- [test/harness/test_stacklib_waits.py](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/test_stacklib_waits.py)
- [test/harness/test_stub_stats.py](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/test_stub_stats.py)
- [test/harness/test_xnap_codec.py](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/test_xnap_codec.py)

</details>



## Purpose and Scope

This section covers the Python-based testing harness located in `test/harness/`, which provides the core testing, orchestration, and validation infrastructure for `ngx_http_xngin_module`. The harness includes a dependency-free XNAP version 2 reference codec (`test/harness/xnap.py`), a scriptable test agent (`test/harness/stub_agent.py`), process orchestration and mTLS cert generation (`test/harness/stacklib.py`), an echo backend server (`test/harness/backend.py`), pytest fixtures (`test/cases/conftest.py`), and independent fingerprinting oracles [test/harness/stacklib.py:1-6](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/stacklib.py#L1-L6), [test/harness/stub_agent.py:1-42](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/stub_agent.py#L1-L42), [test/harness/xnap.py:1-11](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/xnap.py#L1-L11).

Sources: `test/harness/stacklib.py:1-6`, `test/harness/stub_agent.py:1-42`, `test/harness/xnap.py:1-11` [test/harness/stacklib.py:1-6](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/stacklib.py#L1-L6), [test/harness/stub_agent.py:1-42](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/stub_agent.py#L1-L42), [test/harness/xnap.py:1-11](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/xnap.py#L1-L11)

---

## Architecture and Integration Flow

The test harness orchestrates Nginx, external or stub agents, and a backend echo server within an isolated temporary runtime environment per test case using `stacklib.py` [test/harness/stacklib.py:1-6](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/stacklib.py#L1-L6), [test/cases/conftest.py:141-161](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/conftest.py#L141-L161).

```mermaid
graph TD
    subgraph "Pytest Test Case"
    P["conftest.py"] --> S["stacklib.py:Stack"]
    end

    subgraph "Orchestrated Stack"
    S --> N["nginx (ngx_http_xngin_module)"]
    S --> A["stub_agent.py"]
    S --> B["backend.py"]
    end

    N -- "XNAP Protocol" --> A
    N -- "HTTP proxy_pass" --> B

    style P fill:none,stroke:#000,stroke-width:1px
    style S fill:none,stroke:#000,stroke-width:1px
    style N fill:none,stroke:#000,stroke-width:1px
    style A fill:none,stroke:#000,stroke-width:1px
    style B fill:none,stroke:#000,stroke-width:1px
```
Sources: `test/harness/stacklib.py:1-199`, `test/harness/backend.py:1-146`, `test/cases/conftest.py:141-161` [test/harness/stacklib.py:1-199](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/stacklib.py#L1-L199), [test/harness/backend.py:1-146](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/backend.py#L1-L146), [test/cases/conftest.py:141-161](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/conftest.py#L141-L161)

---

## XNAP Reference Codec (`xnap.py`)

The `test/harness/xnap.py` script provides a pure Python, zero-dependency implementation of the Xngin Agent Protocol (XNAP) version 2 specification [test/harness/xnap.py:1-11]. It serves as the reference implementation for serialization, deserialization, and conformance verification against shared vectors like `test/conformance/vectors.json` [test/harness/test_xnap_codec.py:1-12](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/test_xnap_codec.py#L1-L12).

### Key Classes and Functions
* `enc_varint(v)` / `enc_svarint(v)`: Serializes unsigned and signed variable-length integers [test/harness/test_xnap_codec.py:42-50](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/test_xnap_codec.py#L42-L50).
* `enc_val(val)`: Encodes Python native types into tagged binary value types [test/harness/xnap.py:74-111](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/xnap.py#L74-L111).
* `enc_frame(ftype, flags, sid, fid, payload)`: Packs header fields (`ftype`, `flags`, stream ID `sid`, frame ID `fid`) along with length-prefixed binary payloads [test/harness/test_xnap_codec.py:97-98](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/test_xnap_codec.py#L97-L98).
* `Reader`: Stateful binary parser managing bounds checking and type decoding [test/harness/test_xnap_codec.py:43-63](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/test_xnap_codec.py#L43-L63).
* `Frame`: Container holding decoded frame attributes (`type`, `flags`, `sid`, `fid`, `payload`) and helper methods like `kvs()` [test/harness/test_xnap_codec.py:64-75](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/test_xnap_codec.py#L64-L75).

```mermaid
graph TD
    subgraph "Codec Execution Flow"
    RAW["RawWireBytes"] --> FEED["xnap.Reader"]
    FEED -->|Parse Frame Header| FH["xnap.Frame (type, flags, sid, fid)"]
    FH -->|Parse Payload KVs| KVS["xnap.Frame.kvs()"]
    KVS -->|Decode Typed Values| VAL["Native Python Types (str, int, bytes, KVL)"]
    end

    style RAW fill:none,stroke:#000,stroke-width:1px
    style FEED fill:none,stroke:#000,stroke-width:1px
    style FH fill:none,stroke:#000,stroke-width:1px
    style KVS fill:none,stroke:#000,stroke-width:1px
    style VAL fill:none,stroke:#000,stroke-width:1px
```
Sources: `test/harness/xnap.py:1-242`, `test/harness/test_xnap_codec.py:1-101` [test/harness/xnap.py:1-242](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/xnap.py#L1-L242), [test/harness/test_xnap_codec.py:1-101](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/test_xnap_codec.py#L1-L101)

---

## Scriptable Stub Agent (`stub_agent.py`)

The scriptable stub agent (`test/harness/stub_agent.py`) listens on UNIX domain sockets or TCP ports, handshakes with Nginx instances, evaluates incoming notification payloads against JSON-defined rules, and generates verdicts or anomalous behaviors [test/harness/stub_agent.py:1-66].

### Core Components
* `Stats`: Tracks operational counters including `notifies`, `verdicts`, `bodies`, `pings`, `conns`, `aborts`, and detailed response stream statistics (`res_streams`, `res_last`, `res_trunc`), refreshing a JSON snapshot atomically [test/harness/stub_agent.py:81-133](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/stub_agent.py#L81-L133).
* `decode_body(headers, wire, cap)`: Decodes response wire bodies per their `Content-Encoding` headers [test/harness/stub_agent.py:160-173](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/stub_agent.py#L160-L173).
* `load_rules(path)`: Parses declarative integration test rules specifying matchers and actions [test/harness/stub_agent.py:153-157](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/stub_agent.py#L153-L157).

Sources: `test/harness/stub_agent.py:1-193` [test/harness/stub_agent.py:1-193](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/stub_agent.py#L1-L193)

---

## Stack Orchestration & mTLS Cert Generation (`stacklib.py` & `backend.py`)

### Stack Orchestration (`stacklib.py`)
The `Stack` class manages the end-to-end integration lifecycle:
* Allocates non-colliding ephemeral ports using `free_port()` ensuring test isolation [test/harness/stacklib.py:106-125](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/stacklib.py#L106-L125), [test/cases/test_harness_ports.py:16-26](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_harness_ports.py#L16-L26).
* Provisions temporary directory hierarchies and spawns `stub_agent.py` processes configured with dedicated rules and stats files [test/harness/stub_agent.py:1-6](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/stub_agent.py#L1-L6), [test/cases/test_stub_stats.py:78-84](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_stub_stats.py#L78-L84).
* Writes customized `nginx.conf` templates containing `load_module`, log formats exposing all `$xngin_*` variables, upstream definitions, and `proxy_pass` blocks [test/harness/stacklib.py:112-174](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/stacklib.py#L112-L174).

### Echo Backend (`backend.py`)
The `backend.py` script runs a lightweight HTTP server using `ThreadingHTTPServer` that echoes request paths, headers, and bodies as structured JSON alongside custom endpoints for testing compression and streaming behaviors (`/big`, `/nolength`, `/gzip-big`, `/gzip-corrupt`) [test/harness/backend.py:1-145](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/backend.py#L1-L145).

Sources: `test/harness/stacklib.py:1-182`, `test/harness/backend.py:1-146`, `test/cases/test_harness_ports.py:16-26` [test/harness/stacklib.py:1-182](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/stacklib.py#L1-L182), [test/harness/backend.py:1-146](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/backend.py#L1-L146), [test/cases/test_harness_ports.py:16-26](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_harness_ports.py#L16-L26)

---

## Fingerprinting Oracles & Pytest Integration

Independent oracles and test fixtures ensure correctness across the engine, SDKs, and harness:
* **Fingerprint Oracles**: Includes modules like `h2fp.py` providing protocol-specific fingerprinting validation.
* **Test Fixtures (`conftest.py`)**: Automatically provisions, yields, and tears down test stacks inside isolated `tmp_path` environments, validating socket cleanup and readiness handshakes [test/cases/conftest.py:132-176](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/conftest.py#L132-L176), [test/harness/test_stacklib_waits.py:47-88](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/test_stacklib_waits.py#L47-L88).

Sources: `test/cases/conftest.py:1-176`, `test/harness/test_stacklib_waits.py:47-88`, `test/cases/test_integration.py:16-27` [test/cases/conftest.py:1-176](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/conftest.py#L1-L176), [test/harness/test_stacklib_waits.py:47-88](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/test_stacklib_waits.py#L47-L88), [test/cases/test_integration.py:16-27](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_integration.py#L16-L27)

