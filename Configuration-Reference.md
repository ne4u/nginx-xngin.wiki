# Configuration Reference

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [SPEC.md](https://github.com/ne4u/nginx-xngin/blob/main/SPEC.md)
- [docs/config-reference.md](https://github.com/ne4u/nginx-xngin/blob/main/docs/config-reference.md)
- [docs/multi-vhost.md](https://github.com/ne4u/nginx-xngin/blob/main/docs/multi-vhost.md)
- [test/cases/test_config_bounds.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_config_bounds.py)
- [test/cases/test_followup_range.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_followup_range.py)
- [test/cases/test_resp_path_wire.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_resp_path_wire.py)

</details>



The purpose of this page is to provide a complete configuration reference for `ngx_http_xngin_module`, detailing all available directives across main, server, and location contexts, agent group pools, mTLS security setup, exposed Nginx variables (`$xngin_action`, `$xngin_ja4`, `$xngin_h2fp`, `$xngin_h3fp`, etc.), verdict field semantics, load-time configuration bounds, and multi-vhost deployment models.

---

## 1. Directive Reference

Directives are parsed and registered through the Nginx command table defined in `module/ngx_http_xngin_module.c` [module/ngx_http_xngin_module.c:78-185](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.c#L78-L185). They control agent upstream pools, policy enforcement modes, body inspection buffers, caching parameters, and TLS interception callbacks.

### Main Context Directives

| Directive | Type | Default | Description |
|---|---|---|---|
| `xngin_agent_group` | block | — | Defines an upstream pool of XNAP agents with connection parameters, health check intervals, and weights [docs/config-reference.md:6-21](https://github.com/ne4u/nginx-xngin/blob/main/docs/config-reference.md#L6-L21). |
| `xngin_cache_zone` | command | — | Allocates a shared memory rbtree zone for verdict caching in the format `name:size` [docs/config-reference.md:23](https://github.com/ne4u/nginx-xngin/blob/main/docs/config-reference.md#L23). |
| `xngin_ban_zone` | command | — | Allocates a shared memory zone for `CONTROL`-pushed bans [docs/config-reference.md:24-25](https://github.com/ne4u/nginx-xngin/blob/main/docs/config-reference.md#L24-L25). |

Sources: `module/ngx_http_xngin_module.c:78-99`, `docs/config-reference.md:6-26`

### Server and Location Context Directives

| Directive | Context | Default | Description |
|---|---|---|---|
| `xngin_enable` | location | `off` | Enables or disables xngin policy offload for the location block [docs/config-reference.md:32](https://github.com/ne4u/nginx-xngin/blob/main/docs/config-reference.md#L32). |
| `xngin_group` | location | — | Binds the location to a named `xngin_agent_group` pool. Repeatable for sequential decision chains [docs/config-reference.md:33](https://github.com/ne4u/nginx-xngin/blob/main/docs/config-reference.md#L33). |
| `xngin_response_group` | location | — | Group used for `http-response` streams (defaults to the first `xngin_group`) [docs/config-reference.md:34](https://github.com/ne4u/nginx-xngin/blob/main/docs/config-reference.md#L34). |
| `xngin_mode` | location | `blocking` | Sets enforcement mode: `blocking` waits for agent verdict; `async` operates as fire-and-forget for auditing [docs/config-reference.md:35](https://github.com/ne4u/nginx-xngin/blob/main/docs/config-reference.md#L35). |
| `xngin_timeout` | location | `50ms` | Maximum bound (1ms–10m) to wait for agent verdict before triggering failure handling [docs/config-reference.md:36](https://github.com/ne4u/nginx-xngin/blob/main/docs/config-reference.md#L36). |
| `xngin_fail` | location | `close` | Failure policy when agent times out or disconnects: `open` passes request through; `close` returns HTTP 503 [docs/config-reference.md:37](https://github.com/ne4u/nginx-xngin/blob/main/docs/config-reference.md#L37). |
| `xngin_body_inspect` | location | `off` | Captures request body content and forwards it within the `NOTIFY` frame [docs/config-reference.md:38](https://github.com/ne4u/nginx-xngin/blob/main/docs/config-reference.md#L38). |
| `xngin_ja4h_inspect` | server, location | `on` | Sends per-request JA4H fingerprint in request NOTIFY (`off` skips computing it for NOTIFY, but `$xngin_ja4h` still computes when read) [docs/config-reference.md:47](https://github.com/ne4u/nginx-xngin/blob/main/docs/config-reference.md#L47). |
| `xngin_body_max` | location | `64k` | Maximum capture size for request bodies; over-cap bodies follow `xngin_body_uninspectable` [docs/config-reference.md:39](https://github.com/ne4u/nginx-xngin/blob/main/docs/config-reference.md#L39). |
| `xngin_body_replace` | location | `on` | Keeps request body in a single contiguous buffer (`request_body_in_single_buf`) for replacement [docs/config-reference.md:40](https://github.com/ne4u/nginx-xngin/blob/main/docs/config-reference.md#L40). |
| `xngin_upload_drain` | location | `on` | Reads client upload to completion before answering verdicts (`on`) or answers mid-upload denies immediately (`off`) [docs/config-reference.md:41](https://github.com/ne4u/nginx-xngin/blob/main/docs/config-reference.md#L41). |
| `xngin_cache_key` | location | — | Complex value expression used to generate cache keys for the verdict rbtree cache [docs/config-reference.md:42](https://github.com/ne4u/nginx-xngin/blob/main/docs/config-reference.md#L42). |
| `xngin_response` | location | `off` | Controls response inspection: `on` (hold upstream response for agent inspection), `async` (passive response tap), or `off` [docs/config-reference.md:43](https://github.com/ne4u/nginx-xngin/blob/main/docs/config-reference.md#L43). |
| `xngin_response_types` | http, srv, loc | `*` | Content-Types held or tapped by response inspection [docs/config-reference.md:54](https://github.com/ne4u/nginx-xngin/blob/main/docs/config-reference.md#L54). |
| `xngin_tap_timeout` | srv, loc | `10s` | Bounds how long an async response tap may stay open (1ms–10m) [CHANGELOG.md:29-31](https://github.com/ne4u/nginx-xngin/blob/main/CHANGELOG.md#L29-L31). |
| `xngin_res_body_max` | location | `64k` | Response body capture cap for `http-response` streams [docs/config-reference.md:44](https://github.com/ne4u/nginx-xngin/blob/main/docs/config-reference.md#L44). |
| `xngin_res_oversize` | location | `pass` | Policy for responses exceeding `xngin_res_body_max` (`pass` or `fail`) [docs/config-reference.md:57](https://github.com/ne4u/nginx-xngin/blob/main/docs/config-reference.md#L57). |
| `xngin_var` | location | — | Evaluates an Nginx variable per request and ships it in `vars` KVL [docs/config-reference.md:45](https://github.com/ne4u/nginx-xngin/blob/main/docs/config-reference.md#L45). |
| `xngin_header_include` | location | — | Header allowlist for NOTIFY headers [docs/config-reference.md:46](https://github.com/ne4u/nginx-xngin/blob/main/docs/config-reference.md#L46). |
| `xngin_header_exclude` | location | — | Header blocklist to strip sensitive headers before crossing to agents [docs/config-reference.md:47](https://github.com/ne4u/nginx-xngin/blob/main/docs/config-reference.md#L47). |
| `xngin_internal` | location | `on` | Skips xngin on subrequests and internal redirects when `off` [docs/config-reference.md:48](https://github.com/ne4u/nginx-xngin/blob/main/docs/config-reference.md#L48). |
| `xngin_status` | location | — | Installs a JSON status content handler on its location [docs/config-reference.md:49](https://github.com/ne4u/nginx-xngin/blob/main/docs/config-reference.md#L49). |
| `xngin_tls_inspect` | server | `off` | Captures ClientHello raw bytes and computes JA4 fingerprints on default server SSL context [README.md:54-56](https://github.com/ne4u/nginx-xngin/blob/main/README.md#L54-L56). |
| `xngin_h2_inspect` | server | `off` | Captures HTTP/2 and HTTP/3 connection fingerprints by teeing connection bytes [README.md:57-61](https://github.com/ne4u/nginx-xngin/blob/main/README.md#L57-L61). |
| `xngin_tls_deny` | server | — | Repeatable rule that immediately aborts TLS handshakes with `illegal_parameter` when JA4 matches [README.md:69-70](https://github.com/ne4u/nginx-xngin/blob/main/README.md#L69-L70). |

Sources: `module/ngx_http_xngin_module.c:100-185`, `docs/config-reference.md:30-81`, `CHANGELOG.md:29-31`

---

## 2. Configuration Parsing Architecture & Load-Time Bounds

The configuration system validates constraints at load time (`nginx -t`) to prevent worker resource exhaustion [CHANGELOG.md:18-23](https://github.com/ne4u/nginx-xngin/blob/main/CHANGELOG.md#L18-L23). Specifically:
- Server weights must be between `1` and `256` [CHANGELOG.md:18](https://github.com/ne4u/nginx-xngin/blob/main/CHANGELOG.md#L18).
- Timeouts (`xngin_timeout`, per-step `timeout=`, `xngin_tap_timeout`) must be between `1ms` and `10m` [CHANGELOG.md:19](https://github.com/ne4u/nginx-xngin/blob/main/CHANGELOG.md#L19).
- The total number of agent connections opened per worker (`keepalive` × `weight` summed over all servers of all groups) must not exceed Nginx's `worker_connections` limit [CHANGELOG.md:20-23](https://github.com/ne4u/nginx-xngin/blob/main/CHANGELOG.md#L20-L23).

The following diagram bridges the Natural Language configuration space to the underlying C code entities in `module/ngx_http_xngin_module.c` responsible for command registration and parsing.

Title: Directive Parsing and Configuration Hierarchy

```mermaid
graph TD
    ConfigSpace[""UserNginxConfiguration""] -->|Parsed by| CmdTable[""ngx_http_xngin_commands (module/ngx_http_xngin_module.c)""]
    CmdTable -->|MainConf| MainCreate[""ngx_http_xngin_create_main_conf""]
    CmdTable -->|SrvConf| SrvCreate[""ngx_http_xngin_create_srv_conf""]
    CmdTable -->|LocConf| LocCreate[""ngx_http_xngin_create_loc_conf""]
    
    MainCreate --> AgentGroup[""ngx_http_xngin_agent_group""]
    SrvCreate --> SrvMerge[""ngx_http_xngin_merge_srv_conf""]
    LocCreate --> LocMerge[""ngx_http_xngin_merge_loc_conf""]

    AgentGroup --> SSLConfig[""ngx_http_xngin_group_ssl""]
    SrvMerge --> TLSInspect[""xngin_tls_inspect/xngin_tls_deny""]
    LocMerge --> PhaseHandler[""ngx_http_xngin_handler""]
```
Sources: `module/ngx_http_xngin_module.c:4-185`, `docs/config-reference.md:5-40`, `CHANGELOG.md:18-23`

---

## 3. Agent Groups & mTLS Configuration

Agent groups define backend pools of XNAP agents. The engine acts as a client connecting to agent servers over TCP or Unix domain sockets.

### Agent Group Directives

| Directive | Default | Description |
|---|---|---|
| `server <addr>` | — | `unix:/path` or `host:port`; supports `weight=1..256`, `max_streams=`, `backup`, `resolve` [docs/config-reference.md:6-10](https://github.com/ne4u/nginx-xngin/blob/main/docs/config-reference.md#L6-L10). |
| `balance hash <complex>` | — | Sticky pick by per-request key (e.g. `$binary_remote_addr`) mapping to an agent and connection [docs/config-reference.md:14](https://github.com/ne4u/nginx-xngin/blob/main/docs/config-reference.md#L14). |
| `resolve_interval <t>` | `30s` | Re-resolution period for `resolve` servers [docs/config-reference.md:15](https://github.com/ne4u/nginx-xngin/blob/main/docs/config-reference.md#L15). |
| `keepalive n` | `2` | Connections per worker per weight unit [docs/config-reference.md:11](https://github.com/ne4u/nginx-xngin/blob/main/docs/config-reference.md#L11). |
| `ping_interval t` | `10s` | Health and RTT probe interval (min 1s) [docs/config-reference.md:12](https://github.com/ne4u/nginx-xngin/blob/main/docs/config-reference.md#L12). |
| `max_streams n` | `4096` | Per-connection stream cap [docs/config-reference.md:13](https://github.com/ne4u/nginx-xngin/blob/main/docs/config-reference.md#L13). |
| `control_rate n\|off` | `off` | Maximum CONTROL frames applied per second per connection (drops excess and counts `control_dropped`) [CHANGELOG.md:32-36](https://github.com/ne4u/nginx-xngin/blob/main/CHANGELOG.md#L32-L36). |
| `ssl on\|off` | `off` | Enables TLS transport to agents; engine connects as TLS client [docs/config-reference.md:16](https://github.com/ne4u/nginx-xngin/blob/main/docs/config-reference.md#L16). |
| `ssl_trusted_certificate <path>` | — | CA bundle verifying agent certificates [docs/config-reference.md:17](https://github.com/ne4u/nginx-xngin/blob/main/docs/config-reference.md#L17). |
| `ssl_certificate <path>` | — | Engine client certificate for mutual TLS [docs/config-reference.md:18](https://github.com/ne4u/nginx-xngin/blob/main/docs/config-reference.md#L18). |
| `ssl_certificate_key <path>` | — | Private key for engine client certificate [docs/config-reference.md:19](https://github.com/ne4u/nginx-xngin/blob/main/docs/config-reference.md#L19). |
| `ssl_server_name <name>` | — | Expected agent hostname sent as SNI and verified against SAN/CN [docs/config-reference.md:20](https://github.com/ne4u/nginx-xngin/blob/main/docs/config-reference.md#L20). |

Sources: `docs/config-reference.md:6-21`, `CHANGELOG.md:32-36`, `docs/examples.md:188-195`

---

## 4. Exposed Nginx Variables

The module exposes internal execution metrics, agent verdicts, and cryptographic fingerprints as read-only Nginx variables through getter callbacks [module/ngx_http_xngin_module.c:52-76].

| Variable Name | Description | Getter Function |
|---|---|---|
| `$xngin_action` | Final verdict action (`allow`, `deny`, `redirect`) | `ngx_http_xngin_var_action` [module/ngx_http_xngin_module.c:52](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.c#L52) |
| `$xngin_score` | Integer threat or risk score returned by agent | `ngx_http_xngin_var_score` [module/ngx_http_xngin_module.c:54](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.c#L54) |
| `$xngin_reason` | Human-readable string explaining the verdict | `ngx_http_xngin_var_reason` [module/ngx_http_xngin_module.c:56](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.c#L56) |
| `$xngin_error` | Operational error status (`timeout`, `down`, `proto`) | `ngx_http_xngin_var_error` [module/ngx_http_xngin_module.c:58](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.c#L58) |
| `$xngin_agent_rtt_us` | Engine-to-agent round-trip time in microseconds | `ngx_http_xngin_var_rtt` [module/ngx_http_xngin_module.c:60](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.c#L60) |
| `$xngin_encode_us` | Engine CPU encode and queue duration | `ngx_http_xngin_var_us` [module/ngx_http_xngin_module.c:62](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.c#L62) |
| `$xngin_cache` | Verdict cache lookup state (`hit`, `miss`, `bypass`) | `ngx_http_xngin_var_cache` [module/ngx_http_xngin_module.c:64](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.c#L64) |
| `$xngin_ja4` | Engine-computed JA4 TLS fingerprint | `ngx_http_xngin_var_ja4` [module/ngx_http_xngin_module.c:66](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.c#L66) |
| `$xngin_h2fp` | HTTP/2 fingerprint (Akamai format) | `ngx_http_xngin_var_h2fp` [module/ngx_http_xngin_module.c:68](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.c#L68) |
| `$xngin_h3fp` | HTTP/3 fingerprint | `ngx_http_xngin_var_h3fp` [module/ngx_http_xngin_module.c:70](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.c#L70) |
| `$xngin_<name>` | Dynamically exposed key from verdict `vars` | `ngx_http_xngin_var_prefix` [module/ngx_http_xngin_module.c:72](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.c#L72) |
| `$xngin_agent` | Name of the active agent serving the request | `ngx_http_xngin_var_agent` [module/ngx_http_xngin_module.c:74](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.c#L74) |

Sources: `module/ngx_http_xngin_module.c:52-76`, `docs/config-reference.md:82-92`

### Variable Resolution Data Flow

The following diagram bridges the Natural Language variable references to the C getter functions defined in `module/ngx_http_xngin_module.c`.

Title: Variable Resolution Architecture

```mermaid
graph TD
    VarAccess[""NginxVariableEval($xngin_*)"""] -->|Dispatched to| VarHandler[""GetterFunctions(module/ngx_http_xngin_module.c)""]
    
    VarHandler -->|"ngx_http_xngin_var_action"| ActVal[""RetrieveActionStr""]
    VarHandler -->|"ngx_http_xngin_var_ja4"| JA4Val[""FetchSSL_CTXJA4Hash""]
    VarHandler -->|"ngx_http_xngin_var_h2fp"| H2Val[""FetchHTTP/2AkamaiFP""]
    VarHandler -->|"ngx_http_xngin_var_prefix"| DynVal[""LookupKVmapinrequestctx""]
    VarHandler -->|"ngx_http_xngin_var_rtt"| RTTVal[""ExtractmicrosecondRTT""]

    ActVal --> Output[""ExposedtoNginxLog/RewriteModules""]
    JA4Val --> Output
    H2Val --> Output
    DynVal --> Output
    RTTVal --> Output
```
Sources: `module/ngx_http_xngin_module.c:52-76`, `docs/config-reference.md:82-92`

---

## 5. Verdict Field Specification

When an agent replies with a `VERDICT` frame under XNAP protocol v2 [CHANGELOG.md:6-17](https://github.com/ne4u/nginx-xngin/blob/main/CHANGELOG.md#L6-L17), the fields dictate runtime actions, mutations, and caching attributes:

| Field | Wire Type | Effect & Description |
|---|---|---|
| `action` | STRING | Mandatory field: `allow`, `deny`, or `redirect` [docs/examples.md:1-216](https://github.com/ne4u/nginx-xngin/blob/main/docs/examples.md#L1-L216). |
| `status` | INT32 | HTTP status code for denials (default `403`), or status override on response streams [docs/examples.md:166-176](https://github.com/ne4u/nginx-xngin/blob/main/docs/examples.md#L166-L176). |
| `body` | BINARY/STRING | Custom response body payload sent on denial [docs/examples.md:166-176](https://github.com/ne4u/nginx-xngin/blob/main/docs/examples.md#L166-L176). |
| `content-type` | STRING | Content-Type header value for custom denial bodies [docs/examples.md:166-176](https://github.com/ne4u/nginx-xngin/blob/main/docs/examples.md#L166-L176). |
| `location` | STRING | Target URI for HTTP redirection (`action: redirect`) [docs/examples.md:1-216](https://github.com/ne4u/nginx-xngin/blob/main/docs/examples.md#L1-L216). |
| `hdr-set` / `hdr-unset` | KVL / STRLIST | Request headers to inject or strip before forwarding upstream [docs/examples.md:22-42](https://github.com/ne4u/nginx-xngin/blob/main/docs/examples.md#L22-L42). |
| `req-body` | BINARY/STRING | Replaces the upstream-bound request body (requires `xngin_body_inspect`) [docs/examples.md:43-64](https://github.com/ne4u/nginx-xngin/blob/main/docs/examples.md#L43-L64). |
| `res-hdr-set` / `res-hdr-unset` | KVL / STRLIST | Response headers to inject or strip toward the downstream client [docs/examples.md:65-79](https://github.com/ne4u/nginx-xngin/blob/main/docs/examples.md#L65-L79). |
| `res-body` | BINARY/STRING | Replaces the response body (clears `Content-Length` and `ETag`) [docs/examples.md:80-94](https://github.com/ne4u/nginx-xngin/blob/main/docs/examples.md#L80-L94). |
| `vars` | KVL | Custom key-value pairs exposed as `$xngin_<name>` variables [docs/examples.md:111-120](https://github.com/ne4u/nginx-xngin/blob/main/docs/examples.md#L111-L120). |
| `cache-ttl` | UINT32 | Time-to-live in seconds for caching the verdict in shared memory [docs/multi-vhost.md:145-165](https://github.com/ne4u/nginx-xngin/blob/main/docs/multi-vhost.md#L145-L165). |
| `reason` / `score` | STRING / INT32 | Populates `$xngin_reason` and `$xngin_score` variables [docs/config-reference.md:82-92](https://github.com/ne4u/nginx-xngin/blob/main/docs/config-reference.md#L82-L92). |

Sources: `CHANGELOG.md:6-17`, `docs/config-reference.md:1-92`, `docs/examples.md:1-216`

---

## 6. Multi-Vhost Agent Policies & Isolation

The configuration model splits cleanly between the shared agent fleet and per-vhost policy wiring:
- **The Fleet**: Defined once at `http{}` using `xngin_agent_group` — a named connection pool shared by every vhost referencing it [docs/multi-vhost.md:6-10](https://github.com/ne4u/nginx-xngin/blob/main/docs/multi-vhost.md#L6-L10).
- **Policy Wiring**: Managed via location configuration directives that inherit downward (`http` → `server` → `location`) [docs/multi-vhost.md:11-14](https://github.com/ne4u/nginx-xngin/blob/main/docs/multi-vhost.md#L11-L14).
- **Isolation Boundaries**: Shared conns multiplex freely, while verdict caches use `(group-name, key)` scoping to prevent cross-tenant collisions [docs/multi-vhost.md:140-150](https://github.com/ne4u/nginx-xngin/blob/main/docs/multi-vhost.md#L140-L150).

Sources: `docs/multi-vhost.md:1-170`

---

## 7. Example Configuration Recipes

### Production API Gateway Protection

```nginx
http {
    xngin_agent_group waf {
        server unix:/run/xngin/waf.sock max_streams=256;
        server 10.0.0.5:7777 weight=2 max_streams=128;
        keepalive 2;
        ping_interval 10s;
        control_rate 50;
    }

    xngin_cache_zone verdicts:8m;
    xngin_ban_zone bans:1m;

    server {
        listen 443 ssl;
        server_name api.example.com;

        ssl_certificate     /etc/ssl/cert.pem;
        ssl_certificate_key /etc/ssl/key.pem;
        xngin_tls_inspect on;
        xngin_h2_inspect on;
        xngin_tls_deny    T123456789; # Instant handshake abort for bad JA4

        location /api {
            xngin_enable on;
            xngin_group waf;
            xngin_mode blocking;
            xngin_timeout 40ms;
            xngin_fail open;
            
            xngin_body_inspect on;
            xngin_body_max 32k;
            xngin_cache_key $binary_remote_addr$uri;
            
            proxy_pass http://backend_upstream;
        }
    }
}
```
Sources: `docs/config-reference.md:5-26, 72-81`, `docs/examples.md:10-18, 143-152`, `docs/multi-vhost.md:21-58`, `CHANGELOG.md:32-36`

