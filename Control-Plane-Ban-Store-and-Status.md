# Control Plane: Ban Store & Status

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [changelog.d/115.added.md](https://github.com/ne4u/nginx-xngin/blob/main/changelog.d/115.added.md)
- [docs/metrics.md](https://github.com/ne4u/nginx-xngin/blob/main/docs/metrics.md)
- [module/ngx_http_xngin_ban.c](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_ban.c)
- [module/ngx_http_xngin_cache.c](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_cache.c)
- [module/ngx_http_xngin_status.c](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_status.c)
- [module/prometheus_xngin.conf](https://github.com/ne4u/nginx-xngin/blob/main/module/prometheus_xngin.conf)
- [test/cases/test_ban_after_dispatch.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_ban_after_dispatch.py)
- [test/cases/test_control_budget.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_control_budget.py)
- [test/cases/test_status_metrics.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_status_metrics.py)

</details>



## Purpose and Scope
This page covers the control plane and administrative capabilities of the `ngx_http_xngin_module`. Specifically, it details control-plane frames (`XNAP_FRAME_CONTROL`), rate-limiting control budgets, shared-memory and local ban storage stores (`XNAP_BAN_IP` and `XNAP_BAN_JA4`), early ban enforcement mechanisms, vhost/group scoping isolation, and the `xngin_status` administrative endpoint (`ngx_http_xngin_status_handler`).

Sources:
- [module/ngx_http_xngin_ban.c:1-45](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_ban.c#L1-L45)
- [module/ngx_http_xngin_status.c:1-35](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_status.c#L1-L35)

---

## 1. Control Frames & Administrative Actions

Control frames (`XNAP_FRAME_CONTROL`) allow connected external agents to asynchronously instruct the Nginx engine to execute administrative operations across worker processes. The protocol defines standard control payload operations such as `ban-ip`, `ban-ja4`, and cache-drop commands [module/ngx_http_xngin_ban.c:4-12](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_ban.c#L4-L12).

### Control Rate Budget & Flood Protection
To prevent malicious or runaway agents from flooding workers with control instructions, a per-group/per-connection control rate budget (`control_rate` directive) restricts how many control operations are applied per second [test/cases/test_control_budget.py:1-69](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_control_budget.py#L1-L69). Operations exceeding the budget are dropped, counted in `control_dropped` metrics exposed via `xngin_status`, and logged [test/cases/test_control_budget.py:39-69](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_control_budget.py#L39-L69).

Control frame types and ban identifiers are declared in the codebase headers:
- `XNAP_FRAME_CONTROL` carries asynchronous control directives.
- `XNAP_BAN_IP` (`0`) targets client IP address stores [module/ngx_http_xngin_ban.c:32-35](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_ban.c#L32-L35).
- `XNAP_BAN_JA4` (`1`) targets JA4 fingerprint ban stores [module/ngx_http_xngin_ban.c:32-35](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_ban.c#L32-L35).

Sources:
- [module/ngx_http_xngin_ban.c:4-45](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_ban.c#L4-L45)
- [test/cases/test_control_budget.py:1-69](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_control_budget.py#L1-L69)

---

## 2. Shared-Memory Ban Zones & Early Enforcement Architecture

Agent-pushed bans populate either a shared memory slab zone (`xngin_ban_zone`) for multi-worker synchronization or fall back to a per-worker red-black tree (`ngx_xngin_ban_local`) [module/ngx_http_xngin_ban.c:4-12](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_ban.c#L4-L12). Each ban record stores expiration timestamps, keys (IP or JA4 hash strings), and the owning group name to isolate rules per vhost or agent group.

### Ban Store Data Structures & Functions
- `ngx_xngin_ban_node_t`: Red-black tree node containing expiration, queue linkage, key length, group length, and trailing dynamic data bytes [module/ngx_http_xngin_ban.c:14-21](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_ban.c#L14-L21).
- `ngx_xngin_ban_store_t`: Encapsulates an `ngx_rbtree_t`, its sentinel, a tracking `ngx_queue_t` sorted by expiration, and an entry count [module/ngx_http_xngin_ban.c:23-28](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_ban.c#L23-L28).
- `ngx_xngin_ban_shctx_t`: Shared context containing two ban stores (`XNAP_BAN_IP` and `XNAP_BAN_JA4`) and a verification tag [module/ngx_http_xngin_ban.c:30-35](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_ban.c#L30-L35).
- `ngx_xngin_ban_rbtree_insert`: Custom RB-tree insertion function providing byte-level collision resolution by comparing keys and group names [module/ngx_http_xngin_ban.c:47-83](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_ban.c#L47-L83).
- `ngx_xngin_ban_store`: Resolves whether to use shared slab storage or worker-local fallbacks [module/ngx_http_xngin_ban.c:96-117](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_ban.c#L96-L117).
- `ngx_xngin_ban_find`: Traverses the red-black tree with hash collisions to locate matching ban rules [module/ngx_http_xngin_ban.c:123-155](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_ban.c#L123-L155).
- `ngx_xngin_ban_queue_insert`: Maintains an expire-ascending queue scanned from the tail for efficient insertions [module/ngx_http_xngin_ban.c:163-180](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_ban.c#L163-L180).
- `ngx_xngin_ban_expire` & `ngx_xngin_ban_evict_one`: Reaps expired nodes or evicts the soonest-expiring node when memory or capacity limits are reached [module/ngx_http_xngin_ban.c:201-224](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_ban.c#L201-L224).

```mermaid
graph TD
    ngx_shm_zone_t[ngx_shm_zone_t] --> ngx_xngin_ban_shctx_t[ngx_xngin_ban_shctx_t]
    ngx_xngin_ban_shctx_t --> stores_IP[stores_XNAP_BAN_IP]
    ngx_xngin_ban_shctx_t --> stores_JA4[stores_XNAP_BAN_JA4]
    stores_IP --> ngx_xngin_ban_store_t[ngx_xngin_ban_store_t]
    stores_JA4 --> ngx_xngin_ban_store_t[ngx_xngin_ban_store_t]
    ngx_xngin_ban_store_t --> ngx_xngin_ban_node_t[ngx_xngin_ban_node_t]
    ngx_xngin_ban_node_t --> ngx_xngin_ban_rbtree_insert[ngx_xngin_ban_rbtree_insert]
    ngx_xngin_ban_node_t --> ngx_xngin_ban_find[ngx_xngin_ban_find]
    ngx_xngin_ban_node_t --> ngx_xngin_ban_expire[ngx_xngin_ban_expire]
```
*Figure 1: Ban Store and Shared Memory Code Entity Mapping.*

Sources:
- [module/ngx_http_xngin_ban.c:1-232](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_ban.c#L1-L232)

---

## 3. The `xngin_status` Administrative Endpoint & Metrics

The `xngin_status` endpoint exposes a JSON-formatted administrative view of the module's state [module/ngx_http_xngin_status.c:5-12](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_status.c#L5-L12). It queries worker-local agent connections, tracking connection health, streams, shed/held counters, tap metrics, control dropped counts, and locks the shared-memory verdict cache to report hit/miss counters and entry counts [module/ngx_http_xngin_status.c:40-172](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_status.c#L40-L172).

### Shared Memory Statistics Zone (`xngin_stats`)
Instance-wide group counters and agent connection gauges live in the `xngin_stats` shared memory zone [module/ngx_http_xngin_status.c:20-38](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_status.c#L20-L38). Every worker process updates these counters atomically or writes directly to its designated process slot (`ngx_http_xngin_gauge_t` within `ngx_http_xngin_agent_node_t`) [module/ngx_http_xngin_status.c:70-98](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_status.c#L70-L98).

### Prometheus and Angie API Integration
The metrics exposed via `xngin_status prometheus` or Angie's API tree (`/status/http/xngin/`) map directly to the underlying counters and gauge sets [module/ngx_http_xngin_status.c:5-12](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_status.c#L5-L12). Templates like `module/prometheus_xngin.conf` define formatting rules for Prometheus scrapers [module/prometheus_xngin.conf:1-88](https://github.com/ne4u/nginx-xngin/blob/main/module/prometheus_xngin.conf#L1-L88).

```mermaid
graph TD
    ngx_http_xngin_status_handler[ngx_http_xngin_status_handler] --> ngx_http_xngin_stats_sh_t[ngx_http_xngin_stats_sh_t]
    ngx_http_xngin_stats_sh_t --> ngx_http_xngin_stats_node_t[ngx_http_xngin_stats_node_t]
    ngx_http_xngin_stats_sh_t --> ngx_http_xngin_agent_node_t[ngx_http_xngin_agent_node_t]
    ngx_http_xngin_agent_node_t --> ngx_http_xngin_gauge_t[ngx_http_xngin_gauge_t]
    ngx_http_xngin_status_handler --> ngx_http_output_filter[ngx_http_output_filter]
```
*Figure 2: Status Handler and Metrics Code Entity Mapping.*

Sources:
- [module/ngx_http_xngin_status.c:1-172](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_status.c#L1-L172)
- [module/prometheus_xngin.conf:1-88](https://github.com/ne4u/nginx-xngin/blob/main/module/prometheus_xngin.conf#L1-L88)
- [docs/metrics.md:1-124](https://github.com/ne4u/nginx-xngin/blob/main/docs/metrics.md#L1-L124)

