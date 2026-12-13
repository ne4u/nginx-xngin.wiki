# Module Configuration & Phase Handler

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [module/ngx_http_xngin_module.c](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.c)
- [test/cases/test_internal_off_rewrite.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_internal_off_rewrite.py)

</details>



## Purpose and Scope

This document details the configuration layer and access-phase request handling within `ngx_http_xngin_module`. It covers directive parsing (`ngx_http_xngin_commands`), main (`ngx_http_xngin_main_conf_t`), server (`ngx_http_xngin_srv_conf_t`), and location (`ngx_http_xngin_loc_conf_t`) configuration structures, request execution modes (blocking vs. async), fail-open/fail-close resilience logic, sequential agent group chaining, and the HTTP variables exposed to Nginx configuration contexts.

Sources: [module/ngx_http_xngin_module.c:1-165](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.c#L1-L165), [module/ngx_http_xngin_module.h:84-104](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L84-L104)

---

## 1. Directive Parsing & Configuration Structures

The module defines a rich set of Nginx directives at the main, server, and location configuration levels [module/ngx_http_xngin_module.c:121-165](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.c#L121-L165). Directives are processed via custom configuration handlers or standard Nginx type helpers (`ngx_conf_set_flag_slot`, `ngx_conf_set_str_slot`, `ngx_conf_set_msec_slot`).

### Configuration Structures

- `ngx_http_xngin_main_conf_t`: Stores main-level state, including shared memory zones for verdict caches, ban stores, and agent group definitions (`ngx_http_xngin_agent_group`) [module/ngx_http_xngin_module.c:123-128](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.c#L123-L128).
- `ngx_http_xngin_srv_conf_t`: Server-level configuration inherited or overridden across virtual servers, created via `ngx_http_xngin_create_srv_conf` [module/ngx_http_xngin_module.c:5](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.c#L5).
- `ngx_http_xngin_loc_conf_t`: Location-level configuration containing directives such as `xngin_enable`, `xngin_group`, `xngin_mode`, `xngin_response_group` [module/ngx_http_xngin_module.c:144-163](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.c#L144-L163).

### Configuration Directive Mapping

The directive table (`ngx_http_xngin_commands`) maps configuration directives to their corresponding handlers and struct offsets:

| Directive | Context | Type | Description / Handler |
| :--- | :--- | :--- | :--- |
| `xngin_agent_group` | `main` | Block / Take1 | Defines an external agent endpoint group (`ngx_http_xngin_agent_group`) [module/ngx_http_xngin_module.c:123-128](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.c#L123-L128) |
| `xngin_cache_zone` | `main` | Take1 | Sets up shared memory zone for verdict caching (`ngx_http_xngin_cache_zone`) [module/ngx_http_xngin_module.c:130-135](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.c#L130-L135) |
| `xngin_ban_zone` | `main` | Take1 | Configures shared memory ban zones (`ngx_http_xngin_ban_zone_set`) [module/ngx_http_xngin_module.c:137-142](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.c#L137-L142) |
| `xngin_enable` | `srv`, `loc` | Flag | Enables or disables xngin processing (`ngx_conf_set_flag_slot`) [module/ngx_http_xngin_module.c:144-149](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.c#L144-L149) |
| `xngin_group` | `srv`, `loc` | 1MORE | Selects the agent group name (`ngx_http_xngin_group_set`) [module/ngx_http_xngin_module.c:151-156](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.c#L151-L156) |
| `xngin_response_group` | `srv`, `loc` | Take1 | Selects response group name (`ngx_conf_set_str_slot`) [module/ngx_http_xngin_module.c:158-163](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.c#L158-L163) |

Title: Configuration Parsing to Code Entities
```mermaid
graph TD
    conf["nginx.conf"] --> cmds["ngx_http_xngin_commands"]
    cmds -->|"xngin_agent_group"| ag_handler["ngx_http_xngin_agent_group"]
    cmds -->|"xngin_cache_zone"| cache_handler["ngx_http_xngin_cache_zone"]
    cmds -->|"xngin_ban_zone"| ban_handler["ngx_http_xngin_ban_zone_set"]
    cmds -->|"xngin_enable"| flag_handler["ngx_conf_set_flag_slot"]
    
    ag_handler --> main_conf["ngx_http_xngin_create_main_conf"]
    cache_handler --> main_conf
    ban_handler --> main_conf
    flag_handler --> loc_conf["ngx_http_xngin_create_loc_conf"]
```
*Figure 1: Mapping configuration file directives to parser functions and configuration creation routines.*

Sources: [module/ngx_http_xngin_module.c:121-165](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.c#L121-L165), [test/cases/test_internal_off_rewrite.py:1-40](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_internal_off_rewrite.py#L1-L40)

---

## 2. Access-Phase Handler & Request Flow

The module hooks into the Nginx HTTP access phase via initialization routines, registering `ngx_http_xngin_handler` [module/ngx_http_xngin_module.c:54](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.c#L54). When a request enters the access phase, `ngx_http_xngin_handler` inspects the location configuration (`ngx_http_xngin_loc_conf_t`) and determines whether to bypass or launch an agent query via `ngx_http_xngin_launch` [module/ngx_http_xngin_module.c:65-66](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.c#L65-L66).

Title: Access-Phase Handler Execution Flow
```mermaid
graph TD
    Start["ngx_http_xngin_handler"] --> CheckEnable{"r->loc_conf enable == 0?"}
    CheckEnable -- Yes --> Decline["return NGX_DECLINED"]
    CheckEnable -- No --> CheckCache{"Verdict Cache Hit?"}
    CheckCache -- Yes --> ApplyCached["ngx_http_xngin_terminal (Cached Verdict)"]
    CheckCache -- No --> ModeCheck{"Mode: Blocking vs Async?"}
    ModeCheck -- Blocking --> LaunchBlock["ngx_http_xngin_launch (Blocking)"]
    ModeCheck -- Async --> LaunchAsync["ngx_http_xngin_launch (Async)"]
    LaunchBlock --> AwaitResponse["Wait for XNAP VERDICT Frame"]
    LaunchAsync --> AwaitResponse
    AwaitResponse --> ErrorCheck{"Agent Timeout / Error?"}
    ErrorCheck -- Yes --> FailMode{"Fail-Open or Fail-Close?"}
    ErrorCheck -- No --> Terminal["ngx_http_xngin_terminal"]
    FailMode -- Open --> Pass["return NGX_OK (Proceed)"]
    FailMode -- Close --> Deny["return HTTP 502 / Deny"]
```
*Figure 2: Access-phase request execution flow from handler entry through cache lookup, dispatch, and verdict application.*

### Execution Modes and Resilience

- **Blocking vs. Async Modes**: Configured via `xngin_mode` (defining `XNAP_MODE_BLOCKING` or `XNAP_MODE_ASYNC`), controlling whether the Nginx worker yields control using event wait primitives or processes requests asynchronously over persistent connection streams [module/ngx_http_xngin_module.c:26-27](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.c#L26-L27), [module/ngx_http_xngin_module.h:84-104](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L84-L104).
- **Fail-Open / Fail-Close**: Managed via `xngin_fail` (`XNAP_FAIL_OPEN` or `XNAP_FAIL_CLOSE`). If an agent times out or disconnects:
  - *Fail-Open* (`XNAP_FAIL_OPEN`) allows the request to pass (`NGX_OK`), ensuring availability over strict security guarantees [module/ngx_http_xngin_module.c:28-29](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.c#L28-L29).
  - *Fail-Close* (`XNAP_FAIL_CLOSE`) rejects the request with an HTTP error status (e.g., `502 Bad Gateway`), prioritizing strict enforcement [module/ngx_http_xngin_module.c:28-29](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.c#L28-L29).

Sources: [module/ngx_http_xngin_module.c:26-57](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.c#L26-L57), [module/ngx_http_xngin_module.h:84-104](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.h#L84-L104)

---

## 3. Sequential Group Chaining

Multiple agent groups can be chained sequentially using multi-group location syntax (`xngin_group group1 group2;`) [module/ngx_http_xngin_module.c:24-25](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.c#L24-L25). When sequential group chaining is configured:
1. The request is dispatched to the first agent group in the chain.
2. If the first agent returns an `allow` verdict, the request context moves to the next configured group in sequence.
3. If any group returns a terminal verdict (`deny`, `redirect`), processing stops immediately, and that verdict is applied.
4. If all groups in the chain allow the request, the final pass verdict takes effect.

Sources: [module/ngx_http_xngin_module.c:24-25](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.c#L24-L25), [module/ngx_http_xngin_module.c:151-156](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.c#L151-L156)

---

## 4. Exposed Nginx Variables

The module registers runtime variables that can be accessed in log formats or configuration conditionals using `ngx_http_variable_value_t` callbacks [module/ngx_http_xngin_module.c:68-101](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.c#L68-L101).

| Variable Name | Handler Function | Description |
| :--- | :--- | :--- |
| `$xngin_action` | `ngx_http_xngin_var_action` | Final verdict action returned by the agent (e.g., `allow`, `deny`, `redirect`) [module/ngx_http_xngin_module.c:68-69](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.c#L68-L69) |
| `$xngin_score` | `ngx_http_xngin_var_score` | Numeric threat or risk score [module/ngx_http_xngin_module.c:70-71](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.c#L70-L71) |
| `$xngin_reason` | `ngx_http_xngin_var_reason` | Textual reason or rule ID triggering the verdict [module/ngx_http_xngin_module.c:72-73](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.c#L72-L73) |
| `$xngin_error` | `ngx_http_xngin_var_error` | Error string if communication or parsing failed [module/ngx_http_xngin_module.c:74-75](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.c#L74-L75) |
| `$xngin_rtt` | `ngx_http_xngin_var_rtt` | Round-trip time in milliseconds for the agent exchange [module/ngx_http_xngin_module.c:76-77](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.c#L76-L77) |
| `$xngin_us` | `ngx_http_xngin_var_us` | Microsecond precision timing for agent RPC execution [module/ngx_http_xngin_module.c:78-79](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.c#L78-L79) |
| `$xngin_tap` | `ngx_http_xngin_var_tap` | Response tap logging/status indicator [module/ngx_http_xngin_module.c:80-81](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.c#L80-L81) |
| `$xngin_cache` | `ngx_http_xngin_var_cache` | Verdict cache status (`HIT`, `MISS`, `BYPASS`) [module/ngx_http_xngin_module.c:82-83](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.c#L82-L83) |
| `$xngin_ja4` | `ngx_http_xngin_var_ja4` | Computed TLS JA4 client fingerprint [module/ngx_http_xngin_module.c:84-85](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.c#L84-L85) |
| `$xngin_h2fp` | `ngx_http_xngin_var_h2fp` | HTTP/2 fingerprint [module/ngx_http_xngin_module.c:90-91](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.c#L90-L91) |
| `$xngin_h3fp` | `ngx_http_xngin_var_h3fp` | HTTP/3 fingerprint [module/ngx_http_xngin_module.c:92-93](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.c#L92-L93) |
| `$xngin_ja4h` | `ngx_http_xngin_var_ja4h` | HTTP header/cookie fingerprint [module/ngx_http_xngin_module.c:94-95](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.c#L94-L95) |
| `$xngin_ja4t` | `ngx_http_xngin_var_ja4t` | TCP SYN fingerprint [module/ngx_http_xngin_module.c:96-97](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.c#L96-L97) |
| `$xngin_agent` | `ngx_http_xngin_var_agent` | Identifier of the responding agent [module/ngx_http_xngin_module.c:100-101](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.c#L100-L101) |

Sources: [module/ngx_http_xngin_module.c:68-101](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_module.c#L68-L101)

