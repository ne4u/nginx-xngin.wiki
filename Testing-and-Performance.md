# Testing & Performance

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [test/cases/test_integration.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_integration.py)
- [test/harness/stacklib.py](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/stacklib.py)
- [test/harness/stub_agent.py](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/stub_agent.py)

</details>



The testing and performance framework for `ngx_http_xngin_module` validates protocol correctness, end-to-end security verdicts, resilience against malformed inputs, and runtime latency profiles. This parent page provides a high-level overview of the Python testing harness, integration test scenarios, latency benchmarks, fuzzing systems, and debug tooling. 

For deep technical details, implementations, and comprehensive coverage, refer to the respective child pages:
- Python Harness & Stub Agent: See [Python Harness & Stub Agent](Python-Harness-and-Stub-Agent)
- Integration Test Scenarios: See [Integration Test Scenarios](Integration-Test-Scenarios)
- Benchmarks & Latency Budget: See [Benchmarks & Latency Budget](Benchmarks-and-Latency-Budget)
- Fuzzing: See [Fuzzing](Fuzzing)
- Wireshark Dissector & Debug Tooling: See [Wireshark Dissector & Debug Tooling](Wireshark-Dissector-and-Debug-Tooling)

---

## Architecture of the Testing and Benchmarking Stack

The following diagram maps the test orchestration, agent simulation, and benchmark harness components from natural language descriptions to the underlying Python, C, and integration test code entities.

Diagram: Test Stack Architecture Mapping
```mermaid
graph TD
    subgraph NaturalLanguage["Natural Language Concepts"]
        Harness["Python Test Harness"]
        StubAgent["Scriptable Stub Agent"]
        NginxProxy["Nginx + xngin Module"]
        BenchRunner["Benchmark Lanes Runner"]
    end

    subgraph CodeSpace["Code Entity Space"]
        StackLib["stacklib orchestration"]
        StubPy["stub_agent.py"]
        ModuleC["ngx_http_xngin_module.c"]
        BenchPy["bench.py"]
        IntTest["test_integration.py"]
    end

    Harness --> StackLib
    StubAgent --> StubPy
    NginxProxy --> ModuleC
    BenchRunner --> BenchPy
    StackLib --> IntTest
```
Sources: [test/harness/stacklib.py:1-169](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/stacklib.py#L1-L169), [test/harness/stub_agent.py:1-55](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/stub_agent.py#L1-L55)

---

## 5.1 Python Harness & Stub Agent

The test harness orchestrates ephemeral Nginx instances, scriptable stub agents, and upstream echo servers to enable rapid local integration and failure injection testing [test/harness/stacklib.py:1-169](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/stacklib.py#L1-L169). 

- **Reference Codec (`xnap.py`)**: Implements the XNAP binary protocol serialization and deserialization in Python to simulate agent responses or craft raw protocol streams [test/harness/stub_agent.py:78-79](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/stub_agent.py#L78-L79).
- **Stub Agent (`stub_agent.py`)**: A configurable agent that processes incoming XNAP frames and applies rules defined per test case, such as deliberate packet dropping, malformed frame insertion, or custom action execution (`allow`, `deny`, `redirect`) [test/harness/stub_agent.py:1-42](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/stub_agent.py#L1-L42).
- **Stack Orchestration (`stacklib`)**: Manages the lifecycle of Nginx worker processes, Unix Domain Sockets (UDS) / TCP listeners, and log redirection [test/harness/stacklib.py:106-169](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/stacklib.py#L106-L169).

For complete details on fixtures, codecs, and agent scripting, see [Python Harness & Stub Agent](Python-Harness-and-Stub-Agent).

Sources: [test/harness/stacklib.py:1-169](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/stacklib.py#L1-L169), [test/harness/stub_agent.py:1-55](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/stub_agent.py#L1-L55)

---

## 5.2 Integration Test Scenarios

Integration scenarios validate complex HTTP flows and module resilience under fault conditions. The test suite exercises normal access control, header/body mutations, timeout handlings, fail-open/fail-close behaviors, and stream failover across multiple agent processes [test/cases/test_integration.py:1-179](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_integration.py#L1-L179).

Diagram: Integration Scenario Flow
```mermaid
graph TD
    subgraph TestScenarios["Integration Test Scenarios"]
        AllowTest["test_allow"]
        DenyTest["test_deny"]
        TimeoutTest["test_timeout_fail_close"]
        FailoverTest["test_agent_failover"]
        CacheTest["test_verdict_cache"]
        GarbageTest["test_garbage_agent"]
    end

    subgraph Implementation["Code Entity Implementation"]
        IntPy["test_integration.py"]
        ModuleHandler["ngx_http_xngin_access_handler"]
        StreamLayer["ngx_xngin_stream_t"]
    end

    AllowTest --> IntPy
    DenyTest --> IntPy
    TimeoutTest --> IntPy
    FailoverTest --> IntPy
    CacheTest --> IntPy
    GarbageTest --> IntPy
    IntPy --> ModuleHandler
    IntPy --> StreamLayer
```
Sources: [test/cases/test_integration.py:1-179](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_integration.py#L1-L179), [test/harness/stacklib.py:1-182](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/stacklib.py#L1-L182)

Key test behaviors implemented in the harness suite include:
- **Verdicts & Custom Bodies**: Ensuring correct status codes and response content injection [test/cases/test_integration.py:54-63](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_integration.py#L54-L63).
- **Timeouts & Fail-Close/Open**: Verifying module behavior when agents exceed configured timeout limits [test/harness/stacklib.py:140-148](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/stacklib.py#L140-L148).
- **Agent Failover**: Testing stream recovery and reconnections across agent lifecycles [test/harness/stacklib.py:106-169](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/stacklib.py#L106-L169).
- **Malformed Frames & Garbage**: Injecting invalid byte sequences to ensure worker stability and correct failure verdicts [test/harness/stub_agent.py:26-29](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/stub_agent.py#L26-L29).

For detailed scenario breakdowns, see [Integration Test Scenarios](Integration-Test-Scenarios).

Sources: [test/cases/test_integration.py:1-179](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_integration.py#L1-L179), [test/harness/stacklib.py:1-182](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/stacklib.py#L1-L182), [test/harness/stub_agent.py:1-42](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/stub_agent.py#L1-L42)

---

## 5.3 Benchmarks & Latency Budget

The benchmarking suite measures the performance overhead introduced by `ngx_http_xngin_module` across multiple feature lanes against a native Nginx baseline.

### Measured Lanes Overview

| Lane | p50 Latency | Throughput (RPS) | Overhead Summary |
| :--- | :--- | :--- | :--- |
| **Baseline (No Offload)** | ~34µs | ~63,000 | Reference native in-process handler speed |
| **Blocking, UDS (Stub)** | ~85µs | ~38,000 | Adds ~50µs per XNAP round-trip over Python stub |
| **Async Mode** | ~27µs | ~63,000 | Zero-cost fire-and-forget offload |
| **Verdict Cache Hit** | ~30µs | ~66,000 | Shared-memory rbtree lookup bypasses agent |
| **Blocking, Go Agent** | ~42µs | ~55,000 | Real wire cost of ~12µs per round-trip with Go agent |

For complete methodological notes, latency budgets, and execution commands, see [Benchmarks & Latency Budget](Benchmarks-and-Latency-Budget).

Sources: [test/harness/stacklib.py:1-50](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/stacklib.py#L1-L50)

---

## 5.4 Fuzzing

Protocol robustness is maintained using dedicated fuzz targets that test serialization and deserialization primitives against malicious or corrupted input streams. The fuzzing suite includes Rust `cargo-fuzz` targets for the core codec and Go-based fuzz tests to verify protocol parser safety.

For configuration files, corpus structures, and execution steps, see [Fuzzing](Fuzzing).

Sources: [test/harness/stub_agent.py:26-29](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/stub_agent.py#L26-L29)

---

## 5.5 Wireshark Dissector & Debug Tooling

To aid in protocol debugging and inspection of live engine-agent traffic, the repository provides custom Lua dissectors (`tools/wireshark/xngin.lua`) alongside captured `pcapng` integration fixtures.

For usage instructions, Lua script integration, and pcap capture analysis, see [Wireshark Dissector & Debug Tooling](Wireshark-Dissector-and-Debug-Tooling).

Sources: [test/harness/stacklib.py:1-30](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/stacklib.py#L1-L30)

