# Connection & Stream Layer

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [module/ngx_http_xngin_conn.c](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_conn.c)
- [test/cases/test_balance_hash.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_balance_hash.py)
- [test/cases/test_conn_agent_limits.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_conn_agent_limits.py)
- [test/cases/test_conn_discon_drain.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_conn_discon_drain.py)
- [test/cases/test_conn_discon_log.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_conn_discon_log.py)
- [test/cases/test_conn_lifecycle.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_conn_lifecycle.py)
- [test/cases/test_conn_resolve.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_conn_resolve.py)
- [test/cases/test_conn_tls_name.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_conn_tls_name.py)
- [test/cases/test_resp_async_tap.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_resp_async_tap.py)
- [test/harness/dnsstub.py](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/dnsstub.py)
- [test/harness/test_dnsstub.py](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/test_dnsstub.py)

</details>



## Purpose and Scope

The Connection & Stream Layer manages persistent TCP or UNIX-domain socket connections between Nginx worker processes and external XNAP agents. It handles multiplexed streams over these connections, maintains an open-addressing stream hash table with backward-shift deletion, flushes write queues via vectorized I/O (`iovec`) with send-queue high-water marks, drives the socket receive state machine, monitors health via ping/pong heartbeats, and executes automatic reconnection, DNS re-resolution, and failover logic.

Sources: [module/ngx_http_xngin_conn.c:1-246](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_conn.c#L1-L246), [test/cases/test_conn_lifecycle.py:1-173](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_conn_lifecycle.py#L1-L173), [test/cases/test_conn_resolve.py:1-145](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_conn_resolve.py#L1-L145)

---

## Connection Lifecycle & Worker Initialization

During Nginx worker initialization, connection structures (`ngx_http_xngin_conn_t`) are allocated for each configured agent based on group weights and keepalive settings. Each connection object binds to a timer event, peer connection handle, and resolver hooks.

```mermaid
graph TD
    subgraph "NaturalLanguageSpace"
        A["WorkerInitialization"] --> B["AllocateConnectionStruct"]
        B --> C["ConnectToAgentEndpoint"]
        C --> D["CheckConnectionSuccess"]
    end
    subgraph "CodeEntitySpace"
        A1["ngx_http_xngin_conn_init_worker"] --> B1["ngx_pcalloc ngx_http_xngin_conn_t"]
        B1 --> C1["ngx_http_xngin_conn_connect"]
        C1 --> D1["ngx_event_connect_peer"]
        D1 --> E1{"SocketStatus"}
        E1 -->|ErrorOrAgain| F1["ngx_add_timer XNAP_RECONNECT_DELAY"]
        E1 -->|Success| G1["ngx_tcp_nodelay & Register Handlers"]
    end
    A --> A1
    B --> B1
    C --> C1
    D --> E1
```
Sources: [module/ngx_http_xngin_conn.c:210-246](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_conn.c#L210-L246), [test/cases/test_conn_lifecycle.py:57-70](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_conn_lifecycle.py#L57-L70)

Key functions involved in the worker lifecycle:
- `ngx_http_xngin_conn_init_worker()`: Iterates through configured agent groups and allocates worker-local connection pools [module/ngx_http_xngin_conn.c:210-246](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_conn.c#L210-L246).
- `ngx_http_xngin_conn_connect()`: Initiates non-blocking socket connections to agent endpoints ([module/ngx_http_xngin_conn.c:19-19](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_conn.c#L19-L19)).

Sources: [module/ngx_http_xngin_conn.c:19-246](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_conn.c#L19-L246)

---

## Stream Hash Table & Backward-Shift Deletion

To map incoming asynchronous agent responses back to the correct HTTP request context (`ngx_http_xngin_ctx_t`), each connection maintains a fixed-capacity stream hash table using open addressing. Stream IDs are odd numbers (`1, 3, 5, ...`), and their home slot is computed via `sid / 2` masked by the table capacity minus one.

Instead of tombstones, deletions utilize **backward-shift deletion** (Knuth 6.4R) to keep probe clusters contiguous and avoid clustering degradation.

```mermaid
graph TD
    subgraph "NaturalLanguageSpace"
        ST1["ComputeHomeSlot"] --> ST2["InsertStreamMapping"]
        ST2 --> ST3["FindStreamContext"]
        ST3 --> ST4["DeleteStreamAndShiftCluster"]
    end
    subgraph "CodeEntitySpace"
        S1["ngx_http_xngin_stream_home"] -->|ComputeHome| S2["ngx_http_xngin_stream_add"]
        S2 -->|LinearProbe| S3{"SlotEmpty?"}
        S3 -->|Yes| S4["Assign st->id & st->ctx"]
        F1["ngx_http_xngin_stream_find"] -->|ProbeChain| F2{"st->id == sid?"}
        F2 -->|Match| F3["Return st->ctx"]
        F2 -->|Zero| F4["Return NULL"]
        D1["ngx_http_xngin_stream_del"] -->|ClearSlot| D2["Knuth 6.4R Backward-Shift"]
        D2 -->|ShiftClusterElements| D3["MaintainContiguousChain"]
    end
    ST1 --> S1
    ST2 --> S2
    ST3 --> F1
    ST4 --> D1
```
Sources: [module/ngx_http_xngin_conn.c:153-236](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_conn.c#L153-L236)

### Stream Table Functions

| Function Name | Description | Source Reference |
| :--- | :--- | :--- |
| `ngx_http_xngin_stream_home` | Computes the initial home slot for a given odd stream ID. | [module/ngx_http_xngin_conn.c:153-157](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_conn.c#L153-L157) |
| `ngx_http_xngin_stream_add` | Inserts a stream ID and request context mapping into the open-addressing table. | [module/ngx_http_xngin_conn.c:160-181](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_conn.c#L160-L181) |
| `ngx_http_xngin_stream_find` | Resolves a stream ID (`sid`) to its associated `ngx_http_xngin_ctx_t`. | [module/ngx_http_xngin_conn.c:184-206](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_conn.c#L184-L206) |
| `ngx_http_xngin_stream_del` | Removes a stream mapping and performs backward-shift compaction. | [module/ngx_http_xngin_conn.c:210-236](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_conn.c#L210-L236) |

Sources: [module/ngx_http_xngin_conn.c:153-236](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_conn.c#L153-L236)

---

## Write Queue, Iovec Flush & Send-Queue Limits

Data destined for the agent is queued in memory structures and flushed to the underlying socket using vectorized I/O (`iovec`) via `ngx_http_xngin_conn_flush()` to minimize system calls and context switches.

- Unsent outbound packets are batched into vector arrays before executing socket writes.
- Send-queue high-water marks (configured via directives like `send_queue`) protect the worker from unbounded memory growth if an agent stalls ([test/cases/test_conn_agent_limits.py:54-78](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_conn_agent_limits.py#L54-L78)). When an agent's send queue exceeds the high-water mark, auxiliary frames such as unsolicited `PONG` responses are dropped to prevent further queue bloat.
- Gauge tracking functions like `ngx_http_xngin_conn_gauge()` maintain atomic or worker-local state tracking for ready status, down state, active stream counts, and queued outbound bytes ([module/ngx_http_xngin_conn.c:79-110](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_conn.c#L79-L110)).

Sources: [module/ngx_http_xngin_conn.c:21-110](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_conn.c#L21-L110), [test/cases/test_conn_agent_limits.py:42-78](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_conn_agent_limits.py#L42-L78)

---

## Receive State Machine & Handshake Encoding Primitives

Incoming bytes from the agent socket are buffered into `c->rbuf` (bounded by `XNAP_RBUF_MAX`) and parsed via a frame receive state machine. 

Handshake encoding primitives serialize variable-length integers and key-value metadata pairs during connection establishment:
- `xnap_enc_varint()`: Encodes unsigned 64-bit integers into XNAP variable-length format [module/ngx_http_xngin_conn.c:33-42](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_conn.c#L33-L42).
- `xnap_enc_kv_name()`: Serializes string keys with varint length prefix [module/ngx_http_xngin_conn.c:45-51](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_conn.c#L45-L51).
- `xnap_enc_kv_uint()`: Serializes unsigned integer configuration properties [module/ngx_http_xngin_conn.c:54-60](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_conn.c#L54-L60).
- `xnap_enc_kv_str()`: Serializes string configuration properties [module/ngx_http_xngin_conn.c:63-70](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_conn.c#L63-L70).

Sources: [module/ngx_http_xngin_conn.c:33-70](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_conn.c#L33-L70)

---

## Ping/Pong Health Monitoring, Reconnection & Failover

Agent connection health is continuously verified using periodic timer events (`ngx_http_xngin_conn_timer`). If an agent fails to respond or connection establishment fails:
1. `ngx_http_xngin_conn_fail_streams()` marks pending streams as failed [module/ngx_http_xngin_conn.c:20-20](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_conn.c#L20-L20).
2. The connection state is flagged as down.
3. Reconnection timers are scheduled via Nginx timer events to attempt reconnection.
4. If requests timeout or fail outright, fail-open or fail-close policy enforcement is applied to active request contexts, or requests are retried against backup agents or re-resolved endpoints ([test/cases/test_conn_lifecycle.py:78-118](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_conn_lifecycle.py#L78-L118), [test/cases/test_conn_resolve.py:65-98](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_conn_resolve.py#L65-L98)).

Sources: [module/ngx_http_xngin_conn.c:17-22](https://github.com/ne4u/nginx-xngin/blob/main/module/ngx_http_xngin_conn.c#L17-L22), [test/cases/test_conn_lifecycle.py:78-118](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_conn_lifecycle.py#L78-L118), [test/cases/test_conn_resolve.py:65-98](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_conn_resolve.py#L65-L98)

