# Integration Test Scenarios

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [module/ngx_http_xngin_proto.c](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_proto.c)
- [test/cases/resp_path_util.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/resp_path_util.py)
- [test/cases/test_async_verdict.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_async_verdict.py)
- [test/cases/test_cache_body_cap.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_cache_body_cap.py)
- [test/cases/test_followup_shutdown.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_followup_shutdown.py)
- [test/cases/test_followup_subrequest.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_followup_subrequest.py)
- [test/cases/test_hdr_unset_list_parts.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_hdr_unset_list_parts.py)
- [test/cases/test_integration.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_integration.py)
- [test/cases/test_ja4h_inspect.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_ja4h_inspect.py)
- [test/cases/test_known_bugs_conn.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_known_bugs_conn.py)
- [test/cases/test_known_bugs_resp.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_known_bugs_resp.py)
- [test/cases/test_resp_path_misc.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_resp_path_misc.py)
- [test/cases/test_resp_path_streaming.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_resp_path_streaming.py)
- [test/cases/test_resp_scope.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_resp_scope.py)
- [test/cases/test_resp_terminate_closes.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_resp_terminate_closes.py)
- [test/cases/test_stack_ready.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_stack_ready.py)
- [test/cases/test_startup_window.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_startup_window.py)
- [test/harness/stacklib.py](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/stacklib.py)
- [test/harness/stub_agent.py](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/stub_agent.py)

</details>



## Purpose and Scope

This page documents the comprehensive end-to-end integration test scenarios implemented for the `nginx-xngin` module suite. These tests validate the full request and response lifecycles by orchestrating Nginx worker instances, the `ngx_http_xngin_module` binary protocol engine, Python-based scriptable stub agents (`stub_agent.py`), and custom TCP/HTTP backend echo servers (`resp_path_util.py`). The scenarios cover core policy verdicts, header/body mutations, startup windows, timeout handling, agent failover, response path wire framing, range request interactions, known-bug `xfail` markers, shared-memory verdict caching, control-plane bans, and malformed-frame protocol robustness.

Sources: [test/cases/test_integration.py:1-190](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_integration.py#L1-L190), [test/cases/test_known_bugs_resp.py:1-50](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_known_bugs_resp.py#L1-L50), [test/cases/test_startup_window.py:1-50](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_startup_window.py#L1-L50)

---

## 1. Test Harness Architecture & Fixtures

Integration tests are implemented in Python using `pytest` [test/cases/test_integration.py:12](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_integration.py#L12) and orchestrated via the `stack` fixture defined in `stacklib.py` [test/cases/test_integration.py:15](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_integration.py#L15). The harness uses `stacklib.Stack` to manage temporary configuration files, Unix/TCP sockets, and child processes (Nginx worker processes, stub agents managed by `stub_agent.py`, and `RawBackend` echo servers), ensuring clean isolation and teardown after every test.

Diagram: Test Harness Architecture to Code Entities
```mermaid
graph TD
    subgraph "NaturalLanguageSpace"
    PyTestRunner[""Python Test Runner""] -->|Executes| StackFixture[""Stack Fixture""]
    end
    subgraph "CodeEntitySpace"
    StackFixture -->|Instantiates| StackClass[""stacklib.Stack [test/harness/stacklib.py:1-182]()""]
    StackClass -->|SpawnsProcess| NginxProcess[""Nginx Binary [test/harness/stacklib.py:23-26]()""]
    StackClass -->|SpawnsAgent| StubAgent[""stub_agent.py [test/harness/stub_agent.py:1-173]()""]
    StackClass -->|SpawnsBackend| RawBackend[""RawBackend [test/cases/resp_path_util.py:72-87]()""]
    end
```
Sources: [test/cases/test_integration.py:12-16](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_integration.py#L12-L16), [test/harness/stacklib.py:1-182](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/stacklib.py#L1-L182), [test/cases/resp_path_util.py:72-87](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/resp_path_util.py#L72-L87)

---

## 2. Core Verdict, Policy & Mutation Scenarios

The test suite evaluates standard policy enforcement actions, custom responses, header manipulations, and variable exposure:

*   **Allow**: `test_allow` verifies that clean requests matching default allow rules complete successfully with an HTTP `200` status code and expected payload path [test/cases/test_integration.py:34-39](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_integration.py#L34-L39).
*   **Deny**: `test_deny` ensures requests matching deny criteria (such as URI patterns containing `/admin`) are blocked with HTTP `403`, and logs the corresponding action `act=deny` [test/cases/test_integration.py:41-52](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_integration.py#L41-L52).
*   **Custom Body Deny**: `test_deny_custom_body` checks that agents can return custom status codes (e.g., `451`), explicit content types, and custom body contents [test/cases/test_integration.py:54-63](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_integration.py#L54-L63).
*   **Header Mutation**: `test_header_mutation` tests header injection (`hdr_set` adding `x-xngin: seen`) and header removal (`hdr_unset` stripping `x-secret`), confirming the modifications reach the backend server [test/cases/test_integration.py:151-162](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_integration.py#L151-L162).
*   **Dedicated Slot Unsetting**: `test_header_unset_dedicated_slots` verifies that unsetting dedicated slot headers (`user-agent`, `cookie`) correctly clears `headers_in.<slot>` so that derived proxy variables (such as `$http_user_agent`) resolve empty rather than leaking stale values [test/cases/test_integration.py:164-178](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_integration.py#L164-L178).

Sources: [test/cases/test_integration.py:34-178](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_integration.py#L34-L178)

---

## 3. Timeout, Startup Window & Failover Robustness

Worker startup and agent connectivity states are tested extensively across test suites. When an Nginx worker starts or reloads, it connects to its configured agents and waits for the initial handshake (`AGENT_HELLO`).

*   **Startup Window Interception**: Handshake state machines guarantee that requests arriving while agent connections are still establishing block and wait for the handshake (up to `xngin_timeout`) to receive proper agent evaluation rather than bypassing or failing prematurely [test/cases/test_startup_window.py:1-50](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_startup_window.py#L1-L50).
*   **Fast Fail on Dead Agents**: Verifies that when an agent has nothing listening, requests run the configured fail policy immediately across reconnection attempts without unnecessarily paying the full `xngin_timeout` penalty [test/cases/test_startup_window.py:1-50](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_startup_window.py#L1-L50).
*   **Agent Failover**: `test_agent_failover` terminates the primary agent process mid-flight and verifies that active streams successfully failover to the secondary agent instance [test/cases/test_integration.py:115-135](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_integration.py#L115-L135).

Sources: [test/cases/test_startup_window.py:1-50](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_startup_window.py#L1-L50), [test/cases/test_integration.py:84-135](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_integration.py#L84-L135)

---

## 4. Response Path Suites, Wire Framing & Range Scenarios

Response-path tests use `RawBackend` and raw socket exchanges (`raw_exchange`) to verify exact HTTP wire framing, prevent response splitting on keep-alive connections, and handle complex scenarios like `HEAD` requests, bodyless statuses, and range requests under `xngin_response` [test/cases/test_resp_path_streaming.py:1-160](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_resp_path_streaming.py#L1-L160), [test/cases/resp_path_util.py:1-209](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/resp_path_util.py#L1-L209).

Diagram: Response Path Processing and Wire Framing Flow
```mermaid
graph TD
    subgraph "NaturalLanguageSpace"
    PipelinedClient[""Pipelined Client Exchange""] -->|SendsRequest| SocketStream[""Raw Socket Stream""]
    end
    subgraph "CodeEntitySpace"
    SocketStream -->|Accepts| RawExchange[""raw_exchange() [test/cases/resp_path_util.py:141-175]()""]
    RawExchange -->|Executes| RawBackendServe[""RawBackend._serve() [test/cases/resp_path_util.py:101-131]()""]
    RawBackendServe -->|ReturnsToNginx| NginxModuleResponse[""ngx_http_xngin_response.c [test/cases/test_resp_path_streaming.py:1-160]()""]
    NginxModuleResponse -->|Frames| SplitResponses[""split_responses() [test/cases/resp_path_util.py:196-209]()""]
    end
```
Sources: [test/cases/test_resp_path_streaming.py:1-160](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_resp_path_streaming.py#L1-L160), [test/cases/resp_path_util.py:101-209](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/resp_path_util.py#L101-L209)

*   **Streamed Hold Pinning**: `test_streamed_hold_does_not_pin_group_slots` ensures slow streamed responses (e.g., Server-Sent Events with `proxy_buffering off`) on a `max_streams=2` group do not starve other locations [test/cases/test_resp_path_streaming.py:48-74](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_resp_path_streaming.py#L48-L74).
*   **Upstream Premature Close**: `test_upstream_premature_close_not_hung` verifies that when an upstream closes prematurely mid-body, clients receive a proper status line and EOF promptly instead of waiting for `send_timeout` [test/cases/test_resp_path_streaming.py:154-160](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_resp_path_streaming.py#L154-L160).

Sources: [test/cases/test_resp_path_streaming.py:1-160](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_resp_path_streaming.py#L1-L160), [test/cases/resp_path_util.py:1-209](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/resp_path_util.py#L1-L209)

---

## 5. Known-Bug Xfail Markers & Regression Suites

The integration test suite incorporates strict `pytest.mark.xfail(strict=True)` markers for known edge-case bugs and regression targets across `test_known_bugs_resp.py` and `test_known_bugs_conn.py` [test/cases/test_known_bugs_resp.py:1-148](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_known_bugs_resp.py#L1-L148), [test/cases/test_known_bugs_conn.py:1-180](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_known_bugs_conn.py#L1-L180).

*   **Client Gone Before Terminal Verdict**: `test_client_gone_before_terminal_verdict_finalizes` verifies that a client closing or half-closing a TCP connection before a deny or fail-close verdict arrives still finalizes correctly, closes sockets, and writes access log lines [test/cases/test_known_bugs_conn.py:48-71](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_known_bugs_conn.py#L48-L71).
*   **Abandoned Replacement Fail-Open**: `test_abandoned_replacement_fail_open_no_original` checks that if an agent stalls or disconnects mid-streamed replacement under fail-open, the voided original response is not leaked and fail-close semantics govern safely [test/cases/test_known_bugs_resp.py:72-94](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_known_bugs_resp.py#L72-L94).

Sources: [test/cases/test_known_bugs_resp.py:1-148](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_known_bugs_resp.py#L1-L148), [test/cases/test_known_bugs_conn.py:1-180](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_known_bugs_conn.py#L1-L180)

---

## 6. Advanced Inspection, Caching, Control-Plane Bans & Fingerprints

*   **Verdict Caching**: Validates shared-memory verdict cache zones (`xngin_cache_zone` and `xngin_cache_key`). Subsequent identical requests record `cache=hit` in access logs and bypass agent notifications [test/cases/test_integration.py:115-137](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_integration.py#L115-L137).
*   **Control-Plane Bans**: `test_ban_no_satisfy_any_soften` confirms that agent-pushed IP ban operations (`ban-ip`) enforce hard denials that cannot be softened by `satisfy any` access control directives [test/cases/test_integration.py:100-113](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_integration.py#L100-L113).
*   **Async Mode**: `test_async_verdict_logged_and_slot_freed` exercises `xngin_mode async`, verifying that the asynchronous verdict populates log variables (`$xngin_action`, `$xngin_score`) while immediately freeing the agent stream slot without modifying request/response headers [test/cases/test_async_verdict.py:93-113](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_async_verdict.py#L93-L113).

Sources: [test/cases/test_integration.py:100-137](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_integration.py#L100-L137), [test/cases/test_async_verdict.py:93-113](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_async_verdict.py#L93-L113)

---

## 7. Protocol Robustness & Malformed-Frame Handling

To guarantee Nginx worker processes never crash under adversarial or corrupted agent communication, serialization primitives in `module/ngx_http_xngin_proto.c` and test harnesses enforce strict bounds checking [module/ngx_http_xngin_proto.c:1-305](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_proto.c#L1-L305). Harnesses inject malformed binary frames and raw garbage bytes to verify that:
1. The module catches decoding errors via `ngx_xnap_rbuf_varint()` [module/ngx_http_xngin_proto.c:243-263](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_proto.c#L243-L263) and `ngx_xnap_rbuf_need64()` [module/ngx_http_xngin_proto.c:289-298](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_proto.c#L289-L298), failing safely according to the configured fail policy.
2. Nginx worker processes survive without core dumps or unexpected signal terminations.
3. Subsequent requests on healthy connections continue to be processed normally.

Sources: [module/ngx_http_xngin_proto.c:1-305](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_proto.c#L1-L305), [test/cases/test_integration.py:1-190](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_integration.py#L1-L190)

