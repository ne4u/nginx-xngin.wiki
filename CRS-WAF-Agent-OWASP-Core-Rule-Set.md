# CRS WAF Agent (OWASP Core Rule Set)

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [agents/rust/examples/crs_waf/main.rs](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/examples/crs_waf/main.rs)
- [agents/rust/examples/crs_waf/waf.rs](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/examples/crs_waf/waf.rs)
- [agents/rust/tests/crs_waf.rs](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/tests/crs_waf.rs)

</details>



## 1. Purpose & Scope

The `crs_waf` reference agent provides real-world web application firewall (WAF) capabilities for `xngin` using the OWASP Core Rule Set (CRS) via the `zentinel-modsec` Rust crate [agents/rust/examples/crs_waf/main.rs:1-34](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/examples/crs_waf/main.rs#L1-L34). It demonstrates how an external agent can multiplex independent ModSecurity rulesets ("profiles") across distinct Nginx server or location blocks [agents/rust/examples/crs_waf/main.rs:1-13](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/examples/crs_waf/main.rs#L1-L13), resolve rules dynamically via config-bound variables (`xngin_var waf_profile`), handle both request-phase (phases 1-2) and response-phase (phases 3-4) rules, and enforce fail-closed security guarantees [agents/rust/examples/crs_waf/waf.rs:27-48](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/examples/crs_waf/waf.rs#L27-L48).

Sources: [agents/rust/examples/crs_waf/main.rs:1-34](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/examples/crs_waf/main.rs#L1-L34), [agents/rust/examples/crs_waf/waf.rs:27-48](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/examples/crs_waf/waf.rs#L27-L48)

---

## 2. Architecture & Profile Management (`main.rs`)

The entrypoint initializes a command-line interface supporting multiple profile paths, policy variable names, fallback defaults, and optional mTLS configuration [agents/rust/examples/crs_waf/main.rs:39-116](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/examples/crs_waf/main.rs#L39-L116). Each profile loads an independent ModSecurity engine instance from a configuration file that may include a full CRS tree [agents/rust/examples/crs_waf/main.rs:9-13](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/examples/crs_waf/main.rs#L9-L13), [123-136](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/examples/crs_waf/main.rs#L123-L136).

### Startup & Profile Loading Workflow

```mermaid
graph TD
    Start["main()"] --> Parse["Parse CLI Arguments"]
    Parse --> Check{Profiles Empty?}
    Check -->|Yes| ErrorExit["eprintln + exit(2)"]
    Check -->|No| LoadLoop["Iterate profiles"]
    LoadLoop --> ModSec["ModSecurity::from_file(path)"]
    ModSec --> Store["rulesets.insert(name, m)"]
    Store --> InitServer["Server::new(CrsWaf)"]
    InitServer --> TLSCheck{TLS Configured?}
    TLSCheck -->|Yes| SetTLS["srv.tls = server_config(...)"]
    TLSCheck -->|No| Listen["srv.listen(&listen)"]
    SetTLS --> Listen
```
*Sources: [agents/rust/examples/crs_waf/main.rs:39-163](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/examples/crs_waf/main.rs#L39-L163)*

The agent instantiates a `Server` structure from `xngin_rs` [agents/rust/examples/crs_waf/main.rs:148-153](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/examples/crs_waf/main.rs#L148-L153) and delegates incoming XNAP streams to the `CrsWaf` handler implementation [agents/rust/examples/crs_waf/waf.rs:14-25](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/examples/crs_waf/waf.rs#L14-L25).

Sources: [agents/rust/examples/crs_waf/main.rs:39-163](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/examples/crs_waf/main.rs#L39-L163), [agents/rust/examples/crs_waf/waf.rs:14-25](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/examples/crs_waf/waf.rs#L14-L25)

---

## 3. Transaction Glue & Rule Evaluation (`waf.rs`)

The core rule evaluation logic resides in `waf.rs` [agents/rust/examples/crs_waf/waf.rs:1-167](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/examples/crs_waf/waf.rs#L1-L167). It bridges `xngin_rs::Request` objects and `zentinel-modsec` transaction primitives.

### Key Structures and Methods

- **`CrsWaf`**: Holds the map of named rulesets (`rulesets`), the policy variable name (`policy_var`), and an optional fallback (`default_profile`) [agents/rust/examples/crs_waf/waf.rs:14-25](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/examples/crs_waf/waf.rs#L14-L25).
- **`engine_for`**: Inspects request variables for the policy variable. If missing or empty, it falls back to `default_profile`. If neither exists or the profile name is unknown, it returns an error enforcing fail-closed semantics [agents/rust/examples/crs_waf/waf.rs:31-48](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/examples/crs_waf/waf.rs#L31-L48).
- **`tx_request`**: Populates the ModSecurity transaction context with client/server IP addresses, ports, server name, URI, method, protocol version, and request headers [agents/rust/examples/crs_waf/waf.rs:54-88](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/examples/crs_waf/waf.rs#L54-L88).
- **`handle_request`**: Executes request phases 1 and 2 [agents/rust/examples/crs_waf/waf.rs:131-158](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/examples/crs_waf/waf.rs#L131-L158). It processes headers, checks for early phase-1 interventions, appends request bodies if present, processes phase-2 body rules, and returns a `Verdict::deny` or `Verdict::allow` [agents/rust/examples/crs_waf/waf.rs:133-157](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/examples/crs_waf/waf.rs#L133-L157).
- **`handle_response`**: Handles response phases 3 and 4 (`RESPONSE-9xx` data leak rules) for vhosts enabling response inspection [agents/rust/examples/crs_waf/waf.rs:164-167](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/examples/crs_waf/waf.rs#L164-L167).

### Request Evaluation Pipeline

```mermaid
graph TD
    Incoming["AgentHandler::handle(req)"] --> Engine["CrsWaf::engine_for(req)"]
    Engine --> CheckStream{Request Type?}
    CheckStream -->|http-request| ReqFlow["CrsWaf::handle_request"]
    CheckStream -->|http-response| RespFlow["CrsWaf::handle_response"]
    
    ReqFlow --> TxInit["CrsWaf::tx_request"]
    TxInit --> ProcH["tx.process_request_headers()"]
    ProcH --> Int1{Intervention?}
    Int1 -->|Yes| Deny1["CrsWaf::deny_of"]
    Int1 -->|No| BodyApp["tx.append_request_body()"]
    BodyApp --> ProcB["tx.process_request_body()"]
    ProcB --> Int2{Intervention?}
    Int2 -->|Yes| Deny2["CrsWaf::deny_of"]
    Int2 -->|No| Allow["CrsWaf::allow_of"]
```
*Sources: [agents/rust/examples/crs_waf/waf.rs:31-158](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/examples/crs_waf/waf.rs#L31-L158)*

Sources: [agents/rust/examples/crs_waf/waf.rs:1-167](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/examples/crs_waf/waf.rs#L1-L167)

---

## 4. Test Coverage & Validation (`crs_waf.rs`)

Unit tests in `agents/rust/tests/crs_waf.rs` validate the `CrsWaf` handler logic using inline ModSecurity rule configurations (`STRICT`, `LENIENT`, `DETECT`, `RESP_RULES`) without requiring external CRS downloads [agents/rust/tests/crs_waf.rs:1-154](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/tests/crs_waf.rs#L1-L154).

### Tested Scenarios

- **Profile Selection**: Verifies that different request profiles route to separate rulesets (e.g., matching `/x?q=evil` under `strict` versus `lenient`) [agents/rust/tests/crs_waf.rs:70-79](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/tests/crs_waf.rs#L70-L79).
- **Argument Inspection**: Ensures query string parameters are correctly evaluated by phase-2 rules and reported in verdict variables [agents/rust/tests/crs_waf.rs:81-87](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/tests/crs_waf.rs#L81-L87).
- **Fail-Closed Behavior**: Validates that missing profiles or unknown profile names result in a deny verdict with a `500` status code [agents/rust/tests/crs_waf.rs:97-111](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/tests/crs_waf.rs#L97-L111).
- **Early Verdicts (`early_verdict`)**: Confirms phase-1 rules (such as malicious User-Agent checks) trigger early denial before full body transmission [agents/rust/tests/crs_waf.rs:113-123](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/tests/crs_waf.rs#L113-L123).
- **Detection-Only Mode**: Verifies rules configured under `DetectionOnly` allow traffic while populating matched rule metadata in verdict variables [agents/rust/tests/crs_waf.rs:125-131](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/tests/crs_waf.rs#L125-L131).
- **Response Body Rules**: Checks that response body content matching sensitive patterns correctly triggers interception during phase-4 evaluation [agents/rust/tests/crs_waf.rs:133-154](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/tests/crs_waf.rs#L133-L154).

Sources: [agents/rust/tests/crs_waf.rs:1-154](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/tests/crs_waf.rs#L1-L154)

