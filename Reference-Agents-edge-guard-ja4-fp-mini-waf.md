# Reference Agents: edge-guard, ja4-fp, mini-waf

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [agents/go/cmd/edge-guard/main.go](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/cmd/edge-guard/main.go)
- [agents/go/cmd/edge-guard/main_test.go](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/cmd/edge-guard/main_test.go)
- [agents/go/cmd/ja4-fp/main.go](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/cmd/ja4-fp/main.go)
- [agents/go/xngin/ja4.go](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/ja4.go)
- [agents/go/xngin/ja4_test.go](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/ja4_test.go)
- [agents/rust/examples/mini_waf.rs](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/examples/mini_waf.rs)
- [test/harness/ja4.py](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/ja4.py)
- [test/harness/test_ja4.py](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/test_ja4.py)

</details>



## Purpose and Scope
This page provides a detailed technical reference for the three production-grade reference agents included with `xngin`:
- `edge-guard`: A Go-based IP allow/deny ACL and sharded token-bucket rate limiting agent [agents/go/cmd/edge-guard/main.go:1-16](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/cmd/edge-guard/main.go#L1-L16).
- `ja4-fp`: A Go-based TLS client fingerprinting agent that consumes raw `ClientHello` bytes (`ch-raw`) and emits JA4/JA4_r headers and variables [agents/go/cmd/ja4-fp/main.go:1-11](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/cmd/ja4-fp/main.go#L1-L11), utilizing the `ComputeJA4` codec helper [agents/go/xngin/ja4.go:1-15](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/ja4.go#L1-L15).
- `mini-waf`: A Rust-based regex Web Application Firewall (WAF) example that matches patterns across URIs, headers, and bodies, accumulating an anomaly score with support for early header evaluation [agents/rust/examples/mini_waf.rs:1-114](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/examples/mini_waf.rs#L1-L114).

Sources: [agents/go/cmd/edge-guard/main.go:1-16](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/cmd/edge-guard/main.go#L1-L16), [agents/go/cmd/ja4-fp/main.go:1-11](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/cmd/ja4-fp/main.go#L1-L11), [agents/go/xngin/ja4.go:1-15](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/ja4.go#L1-L15), [agents/rust/examples/mini_waf.rs:1-114](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/examples/mini_waf.rs#L1-L114)

---

## 1. Edge-Guard: IP ACL & Rate Limiting Agent (`edge-guard`)

The `edge-guard` agent evaluates client IP addresses against CIDR allowlists and denylists, and enforces a per-client token-bucket rate limit across a sharded map structure [agents/go/cmd/edge-guard/main.go:1-16](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/cmd/edge-guard/main.go#L1-L16).

### CLI Flags
- `-listen`: Socket path or TCP address to bind to (e.g., `unix:/run/xngin/edge-guard.sock` or `tcp:127.0.0.1:7777`) [agents/go/cmd/edge-guard/main.go:7](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/cmd/edge-guard/main.go#L7).
- `-allow`: Comma-separated list of CIDR blocks for allowed sources [agents/go/cmd/edge-guard/main.go:8](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/cmd/edge-guard/main.go#L8).
- `-deny`: Comma-separated list of CIDR blocks for denied sources [agents/go/cmd/edge-guard/main.go:9](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/cmd/edge-guard/main.go#L9).
- `-rate`: Requests per second per client IPv4 address or IPv6 `/64` prefix (`0` disables rate limiting) [agents/go/cmd/edge-guard/main.go:10](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/cmd/edge-guard/main.go#L10).
- `-burst`: Token bucket capacity size [agents/go/cmd/edge-guard/main.go:11](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/cmd/edge-guard/main.go#L11).
- `-max-buckets`: Rate-limit table cap (default `100000`, partitioned across shards) [agents/go/cmd/edge-guard/main.go:12](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/cmd/edge-guard/main.go#L12), [34](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/cmd/edge-guard/main.go#L34).
- `-ttl`: Verdict cache TTL in seconds for positive allow/deny verdicts [agents/go/cmd/edge-guard/main.go:13](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/cmd/edge-guard/main.go#L13).
- `-tls-cert`, `-tls-key`, `-tls-client-ca`: Optional mTLS flags for secure communication with the engine [agents/go/cmd/edge-guard/main.go:14-16](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/cmd/edge-guard/main.go#L14-L16).

### Sharded Token Bucket Architecture & Eviction
To prevent hot clients from serializing every request through a single global mutex, `edge-guard` spreads the bucket table across 64 independent shards using an inline FNV-1a hash over raw address bytes [agents/go/cmd/edge-guard/main.go:36-38](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/cmd/edge-guard/main.go#L36-L38), [124-134](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/cmd/edge-guard/main.go#L124-L134):
- **Key Normalization**: `rateKey` maps IPv4 addresses and normalizes IPv6 addresses to their `/64` prefix to prevent quota draining via address rotation [agents/go/cmd/edge-guard/main.go:105-122](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/cmd/edge-guard/main.go#L105-L122).
- **LRU Eviction**: Each shard maintains a linked-list LRU (`s.lru`) alongside a hash map (`s.buckets`). When bucket counts exceed `maxBuckets / numShards`, idle buckets or the oldest entries are evicted via `evictLocked` [agents/go/cmd/edge-guard/main.go:46-50](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/cmd/edge-guard/main.go#L46-L50), [176-185](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/cmd/edge-guard/main.go#L176-L185).

### Verdict Logic and Implementation
Incoming requests are processed by `guard.Handle` [agents/go/cmd/edge-guard/main.go:228-249](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/cmd/edge-guard/main.go#L228-L249):
1. Extracts source IP via `r.GetIP("src-ip")` and computes the rate key [agents/go/cmd/edge-guard/main.go:229-230](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/cmd/edge-guard/main.go#L229-L230).
2. Checks denylists; if matched, returns a `403` verdict with `guard: denylist` [agents/go/cmd/edge-guard/main.go:238-247](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/cmd/edge-guard/main.go#L238-L247).
3. Checks allowlists if configured; non-matching clients are denied [agents/go/cmd/edge-guard/main.go:249](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/cmd/edge-guard/main.go#L249).
4. Evaluates rate tokens via `takeToken`. Exceeding the bucket capacity yields a `429 Too Many Requests` status, `retry-after` headers, and `guard: ratelimit` [agents/go/cmd/edge-guard/main.go:188-213](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/cmd/edge-guard/main.go#L188-L213).
5. Clamps cache TTLs via `denyTTL` so cached denies never outlive the bucket refill window [agents/go/cmd/edge-guard/main.go:149-164](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/cmd/edge-guard/main.go#L149-L164).

Sources: [agents/go/cmd/edge-guard/main.go:1-249](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/cmd/edge-guard/main.go#L1-L249)

---

## 2. JA4 Fingerprint Agent (`ja4-fp`) & Codec

The `ja4-fp` agent computes TLS client fingerprints (`JA4` and `JA4_r`) directly from raw `ClientHello` payloads forwarded via the `ch-raw` NOTIFY field [agents/go/cmd/ja4-fp/main.go:1-11](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/cmd/ja4-fp/main.go#L1-L11), [29](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/cmd/ja4-fp/main.go#L29).

### CLI Flags
- `-listen`: Socket path or TCP address to bind to (default `unix:/tmp/xngin-ja4.sock`) [agents/go/cmd/ja4-fp/main.go:75-76](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/cmd/ja4-fp/main.go#L75-L76).

### Verdict Logic & Fingerprint Codec (`ja4.go`)
The implementation mirrors the Nginx module's internal `ngx_http_xngin_ja4()` parser to ensure matching fingerprint hashes [agents/go/xngin/ja4.go:1-15](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/ja4.go#L1-L15):
1. If `ch-raw` is missing or empty (e.g. plaintext HTTP), the request passes through with an allow verdict [agents/go/cmd/ja4-fp/main.go:29-33](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/cmd/ja4-fp/main.go#L29-L33).
2. `xngin.ComputeJA4(raw)` parses the TLS handshake message, strips GREASE values, sorts cipher suites and extensions, determines TLS versions, and computes SHA-256 truncation hashes [agents/go/xngin/ja4.go:22-261](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/ja4.go#L22-L261).
3. The resulting strings are injected into request headers (`x-ja4`, `x-ja4-raw`), response headers, and Nginx context variables (`$xngin_agent_ja4`, `$xngin_agent_ja4_r`, `$xngin_agent_ja4one`, `$xngin_ja4_match`) [agents/go/cmd/ja4-fp/main.go:50-71](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/cmd/ja4-fp/main.go#L50-L71).

Sources: [agents/go/cmd/ja4-fp/main.go:1-87](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/cmd/ja4-fp/main.go#L1-L87), [agents/go/xngin/ja4.go:1-261](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/ja4.go#L1-L261)

---

## 3. Rust Regex WAF Example (`mini-waf`)

The `mini-waf` agent demonstrates regex-based security filtering in Rust, accumulating anomaly scores across URIs, headers, and request bodies [agents/rust/examples/mini_waf.rs:1-7](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/examples/mini_waf.rs#L1-L7).

### CLI Flags & Server Setup
- `--listen`: Socket path or TCP address (default `unix:/tmp/xngin-waf.sock`) [agents/rust/examples/mini_waf.rs:151](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/examples/mini_waf.rs#L151).
- `--threshold`: Anomaly score threshold for blocking requests (default `100`) [agents/rust/examples/mini_waf.rs:152](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/examples/mini_waf.rs#L152).
- `--tls-cert`, `--tls-key`, `--tls-client-ca`: Optional mTLS configuration parameters [agents/rust/examples/mini_waf.rs:153-179](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/examples/mini_waf.rs#L153-L179).

### Rule Scopes and Verdict Logic
Rules are statically defined with matching scopes (`Scope::Uri`, `Scope::Header`, `Scope::Body`), anomaly scores, and compiled regex patterns [agents/rust/examples/mini_waf.rs:15-56](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/examples/mini_waf.rs#L15-L56):
- **URI & Header Inspection**: Evaluates path traversal, SQL injection, XSS tags, and bad user agents [agents/rust/examples/mini_waf.rs:36-48](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/examples/mini_waf.rs#L36-L48).
- **Body Inspection**: Scans request bodies for SQL fragments or command injection strings [agents/rust/examples/mini_waf.rs:49-55](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/examples/mini_waf.rs#L49-L55).
- **Early Verdicts**: `AgentHandler::early_verdict` evaluates URI and header rules at NOTIFY time before the request body arrives. If the score exceeds the threshold, the agent denies the request early, preventing the engine from streaming the body [agents/rust/examples/mini_waf.rs:99-114](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/examples/mini_waf.rs#L99-L114).
- **Full Handler**: `AgentHandler::handle` evaluates all rules (including body rules) and returns either a `403 Forbidden` verdict with triggered rules listed in `waf_rules`, or an allow verdict [agents/rust/examples/mini_waf.rs:116-146](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/examples/mini_waf.rs#L116-L146).

Sources: [agents/rust/examples/mini_waf.rs:1-198](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/examples/mini_waf.rs#L1-L198)

---

## 4. Architecture & Data Flow Diagrams

### Diagram 1: Reference Agent Evaluation Flow (Code Entity Mapping)
The following diagram bridges natural language space to code entity space by mapping engine dispatch calls to agent handler functions (`guard.Handle`, `MiniWaf::handle`, `fp.Handle`).

```mermaid
graph TD
    ClientRequest["ClientRequest"] --> NginxModule["ngx_http_xngin_module"]
    NginxModule -->|"XNAP NOTIFY"| ServerStream["ServerStream"]
    
    subgraph "GoAndRustReferenceAgents"
        ServerStream --> Router{AgentDispatcher}
        Router -->|"edge-guard"| GuardHandle["guard.Handle"]
        Router -->|"mini-waf"| WafHandle["MiniWaf::handle"]
        Router -->|"ja4-fp"| FpHandle["fp.Handle"]
        
        GuardHandle --> GuardLogic["guard.takeToken & rateKey"]
        WafHandle --> WafLogic["MiniWaf::score_headers & Regex::is_match"]
        FpHandle --> FpLogic["xngin.ComputeJA4"]
    end
    
    GuardLogic --> VerdictOut["Verdict Struct"]
    WafLogic --> VerdictOut
    FpLogic --> VerdictOut
    
    VerdictOut -->|"XNAP VERDICT"| NginxModule
    NginxModule -->|"Action Apply"| ClientResponse["Client Response"]
```

Sources: [agents/go/cmd/edge-guard/main.go:228-249](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/cmd/edge-guard/main.go#L228-L249), [agents/rust/examples/mini_waf.rs:94-146](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/examples/mini_waf.rs#L94-L146), [agents/go/cmd/ja4-fp/main.go:29-72](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/cmd/ja4-fp/main.go#L29-L72)

### Diagram 2: TLS Fingerprinting Pipeline in `ja4-fp` (Code Entity Mapping)
This diagram details the data flow specifically for TLS inspection and JA4 computation within `ja4-fp` using exact function and structure references.

```mermaid
graph LR
    TLSClientHello["TLS ClientHello"] --> NginxEngine["ngx_http_xngin_ja4"]
    NginxEngine -->|"ch-raw field"| NotifyFrame["XNAP NOTIFY Frame"]
    NotifyFrame --> SocketStream["Unix/TCP Socket"]
    SocketStream --> ServerStruct["xngin.Server"]
    ServerStruct --> HandlerInvoke["fp.Handle"]
    HandlerInvoke --> ExtractRaw["r.Fields['ch-raw']"]
    ExtractRaw --> ComputeInvoke["xngin.ComputeJA4"]
    ComputeInvoke --> PopulateVars["Set Headers & Variables"]
    PopulateVars --> VerdictReturn["Verdict Allow + Mutate"]
```

Sources: [agents/go/cmd/ja4-fp/main.go:29-72](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/cmd/ja4-fp/main.go#L29-L72), [agents/go/xngin/ja4.go:125-256](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/ja4.go#L125-L256)

