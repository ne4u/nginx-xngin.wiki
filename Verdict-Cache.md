# Verdict Cache

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [module/ngx_http_xngin_ban.c](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_ban.c)
- [module/ngx_http_xngin_cache.c](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_cache.c)
- [module/ngx_http_xngin_status.c](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_status.c)
- [test/cases/test_cache_body_cap.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_cache_body_cap.py)
- [test/cases/test_followup_cache_lru.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_followup_cache_lru.py)
- [test/cases/test_followup_client_abort.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_followup_client_abort.py)
- [test/cases/test_followup_subrequest.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_followup_subrequest.py)
- [test/cases/test_ja4h_inspect.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_ja4h_inspect.py)
- [test/cases/test_resp_path_misc.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_resp_path_misc.py)
- [test/cases/test_startup_window.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_startup_window.py)
- [test/cases/test_status_metrics.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_status_metrics.py)

</details>



## Purpose and Scope

The verdict cache stores agent decisions in shared memory so requests can reuse a cached verdict instead of requiring a new agent decision. Its cache nodes combine an Nginx red-black-tree node for lookup with a queue link for recency and expiry management. This page describes the data structures and behavior visible in the supplied cache implementation and tests. [module/ngx_http_xngin_cache.c:4-40](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_cache.c#L4-L40)

Sources: [module/ngx_http_xngin_cache.c:4-40](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_cache.c#L4-L40)

---

## Cache States and Configuration

The cache node stores the verdict action, score, expiry time, and serialized response-related data. The supplied cache implementation excerpt does not show the request-side code that selects or records hit, miss, or bypass states, nor the directives that configure the cache key or shared-memory zone. Tests demonstrate cache hits through status counters and request logs, and configure caching with `xngin_cache_zone` and `xngin_cache_key`. [module/ngx_http_xngin_cache.c:24-40](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_cache.c#L24-L40), [test/cases/test_followup_cache_lru.py:45-56](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_followup_cache_lru.py#L45-L56)

| State or outcome | Meaning supported by the supplied files |
|---|---|
| Hit | The request reuses a cached verdict; the tests observe this through the cache `hits` counter and `cache=hit` log marker. [test/cases/test_followup_cache_lru.py:51-56](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_followup_cache_lru.py#L51-L56), [test/cases/test_followup_cache_lru.py:72-78](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_followup_cache_lru.py#L72-L78) |
| Miss / store | A request is sent through the normal decision path and a verdict may be stored; tests distinguish initial stores from subsequent hits using the counter. [test/cases/test_followup_cache_lru.py:51-56](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_followup_cache_lru.py#L51-L56), [test/cases/test_followup_cache_lru.py:89-98](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_followup_cache_lru.py#L89-L98) |
| Bypass / disabled | The supplied excerpt does not establish the implementation’s state names or exact bypass conditions. [module/ngx_http_xngin_cache.c:1-214](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_cache.c#L1-L214) |

The cache implementation defines bounds of 64 KiB for cached bodies, 80 KiB for a cache node, and 86,400 seconds for TTL. Its comments say a verdict is stored whole or not at all, and oversized payloads are not cached. [module/ngx_http_xngin_cache.c:4-11](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_cache.c#L4-L11)

Sources: [module/ngx_http_xngin_cache.c:4-11](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_cache.c#L4-L11), [module/ngx_http_xngin_cache.c:24-40](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_cache.c#L24-L40), [test/cases/test_followup_cache_lru.py:45-56](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_followup_cache_lru.py#L45-L56)

---

## Shared Memory Architecture and Node Layout

The cache obtains its shared context from `mmcf->cache_zone->data`; when no cache zone is configured, `ngx_http_xngin_cache_sh()` returns `NULL`. Cache nodes are allocated from the shared slab pool in the cache-management paths; the shown node-free function uses `ngx_slab_free_locked()` while the caller holds the slab mutex. [module/ngx_http_xngin_cache.c:114-122](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_cache.c#L114-L122), [module/ngx_http_xngin_cache.c:125-128](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_cache.c#L125-L128), [module/ngx_http_xngin_cache.c:158-168](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_cache.c#L158-L168)

A node embeds both an `ngx_rbtree_node_t` and an `ngx_queue_t`. Its flexible `data[]` region is laid out as key, owning group name, reason, deny body, content type, headers to set, and headers to unset. Length fields delimit each serialized portion. [module/ngx_http_xngin_cache.c:15-40](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_cache.c#L15-L40)

**Diagram: Shared cache structures and request lookup**

```mermaid
flowchart LR
    Request["Request cache key and group"] --> Find["ngx_http_xngin_cache_find"]
    Find --> Tree["ngx_http_xngin_cache_shctx_t rbtree"]
    Tree --> Node["ngx_http_xngin_cache_node_t"]
    Node --> Payload["data: key, group, reason, body, content type, header changes"]
    Node --> Queue["ngx_queue_t recency and expiry queue"]
    Find --> Result["Exact pair found or miss"]
```

Sources: [module/ngx_http_xngin_cache.c:15-40](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_cache.c#L15-L40), [module/ngx_http_xngin_cache.c:114-154](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_cache.c#L114-L154)

---

## CRC32 Cache Keys and Collision Walking

The cache node contains a tree key (`node->key`) and a `uint64_t key_h` field. The supplied excerpt does not show how the request cache key is hashed or confirm that the hash is CRC32; it does show how equal tree-key values are disambiguated. [module/ngx_http_xngin_cache.c:24-30](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_cache.c#L24-L30)

For equal tree keys, insertion orders nodes by a byte comparison of the stored key-plus-group data, with `key_len` as a tie-breaker. Lookup uses `ngx_http_xngin_cache_cmp()` to compare the requested key and group against a node’s stored pair, then follows exactly one child. This shared ordering makes collision lookup a directed descent rather than a walk of both subtrees. [module/ngx_http_xngin_cache.c:43-69](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_cache.c#L43-L69), [module/ngx_http_xngin_cache.c:72-110](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_cache.c#L72-L110), [module/ngx_http_xngin_cache.c:125-154](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_cache.c#L125-L154)

**Diagram: Equal-hash collision resolution in `ngx_http_xngin_cache_find`**

```mermaid
flowchart TD
    Start["ngx_http_xngin_cache_find"] --> Hash["Compare requested key_h with node key"]
    Hash -->|"Less than"| Left["Descend left"]
    Hash -->|"Greater than"| Right["Descend right"]
    Hash -->|"Equal"| Pair["ngx_http_xngin_cache_cmp: compare key and group bytes"]
    Pair -->|"Equal pair"| Hit["Return matching cache node"]
    Pair -->|"Less than stored pair"| Left
    Pair -->|"Greater than stored pair"| Right
    Left --> End["Continue until match or sentinel"]
    Right --> End
    End --> Miss["Return NULL when sentinel reached"]
```

Sources: [module/ngx_http_xngin_cache.c:43-69](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_cache.c#L43-L69), [module/ngx_http_xngin_cache.c:72-110](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_cache.c#L72-L110), [module/ngx_http_xngin_cache.c:125-154](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_cache.c#L125-L154)

---

## Group Scoping and TTLs from Agents

Each node stores the agent group name after the cache key. The implementation’s layout comment identifies this group as the name of the group whose agent stored the entry and says it scopes `CONTROL cache-drop` to the owner. Lookup compares both key and group, so identical keys in different groups occupy distinct cache identities. [module/ngx_http_xngin_cache.c:15-23](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_cache.c#L15-L23), [module/ngx_http_xngin_cache.c:43-69](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_cache.c#L43-L69)

The implementation defines `XNAP_CACHE_TTL_MAX` as 86,400 seconds. Cache nodes store an absolute `expire` time, and expiry checks compare that timestamp with the current time. The supplied excerpt does not show the code that reads an agent-provided TTL or converts it into `expire`, so that conversion is not described here. [module/ngx_http_xngin_cache.c:7-11](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_cache.c#L7-L11), [module/ngx_http_xngin_cache.c:24-30](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_cache.c#L24-L30), [module/ngx_http_xngin_cache.c:194-212](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_cache.c#L194-L212)

**Diagram: Group-scoped cache identity**

```mermaid
flowchart LR
    Agent["Agent verdict"] --> Owner["Owning agent group"]
    Key["Configured request cache key"] --> Pair["Lookup pair: key and group"]
    Owner --> Pair
    Pair --> Find["ngx_http_xngin_cache_find"]
    Find --> Stored["Node stores key bytes and group bytes"]
    Control["CONTROL cache-drop"] --> Scope["Group owner scoping"]
    Scope --> Stored
```

Sources: [module/ngx_http_xngin_cache.c:15-23](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_cache.c#L15-L23), [module/ngx_http_xngin_cache.c:43-69](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_cache.c#L43-L69), [module/ngx_http_xngin_cache.c:125-154](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_cache.c#L125-L154)

---

## LRU Eviction and Expiration Sweeps

The cache queue tracks recency; the implementation’s expiry fast path examines its tail, which is described as the least-recently-used end. It removes expired tail nodes until it reaches a live entry. Because recency order is not expiry order, `ngx_http_xngin_cache_reap_window()` also checks up to `XNAP_CACHE_SCAN` oldest entries for expired nodes. [module/ngx_http_xngin_cache.c:11](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_cache.c#L11), [module/ngx_http_xngin_cache.c:171-191](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_cache.c#L171-L191), [module/ngx_http_xngin_cache.c:194-212](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_cache.c#L194-L212)

Tests verify that a full cache evicts the LRU entry to make room for a new one, without treating a full zone as an error. They also exercise reclamation of expired entries ahead of live entries and a bounded store policy that gives up after 64 live evictions. [test/cases/test_followup_cache_lru.py:81-100](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_followup_cache_lru.py#L81-L100), [test/cases/test_followup_cache_lru.py:106-139](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_followup_cache_lru.py#L106-L139), [test/cases/test_followup_cache_lru.py:141-158](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_followup_cache_lru.py#L141-L158)

**Diagram: Expiry reclamation and bounded LRU eviction**

```mermaid
flowchart TD
    Store["Store verdict"] --> Expire["ngx_http_xngin_cache_expire_locked"]
    Expire --> Tail["Check LRU tail for expiry"]
    Tail -->|"Expired"| Free["ngx_http_xngin_cache_node_free"]
    Free --> Tail
    Tail -->|"Live tail or empty"| Window["Probe expired nodes in oldest-entry window"]
    Window --> Space{"Enough slab space?"}
    Space -->|"Yes"| Insert["Allocate and insert new cache node"]
    Space -->|"No"| Evict["Evict live LRU entries, bounded by XNAP_CACHE_EVICT_MAX"]
    Evict --> Space
    Evict -->|"Bound reached"| Skip["Do not cache this verdict"]
```

Sources: [module/ngx_http_xngin_cache.c:11](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_cache.c#L11), [module/ngx_http_xngin_cache.c:158-191](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_cache.c#L158-L191), [module/ngx_http_xngin_cache.c:194-212](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_cache.c#L194-L212), [test/cases/test_followup_cache_lru.py:81-100](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_followup_cache_lru.py#L81-L100), [test/cases/test_followup_cache_lru.py:141-158](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_followup_cache_lru.py#L141-L158)

