# Benchmarks & Latency Budget

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [docs/benchmarks.md](https://github.com/ne4u/nginx-xngin/blob/main/docs/benchmarks.md)
- [docs/latency.md](https://github.com/ne4u/nginx-xngin/blob/main/docs/latency.md)
- [ssl-fingerprint/config](https://github.com/ne4u/nginx-xngin/blob/main/ssl-fingerprint/config)
- [ssl-fingerprint/src/ngx_http_ssl_fingerprint_module.c](https://github.com/ne4u/nginx-xngin/blob/main/ssl-fingerprint/src/ngx_http_ssl_fingerprint_module.c)
- [ssl-fingerprint/src/ngx_ssl_fingerprint.c](https://github.com/ne4u/nginx-xngin/blob/main/ssl-fingerprint/src/ngx_ssl_fingerprint.c)
- [ssl-fingerprint/src/ngx_ssl_fingerprint.h](https://github.com/ne4u/nginx-xngin/blob/main/ssl-fingerprint/src/ngx_ssl_fingerprint.h)
- [test/bench/bench.py](https://github.com/ne4u/nginx-xngin/blob/main/test/bench/bench.py)
- [test/bench/bench_fp.py](https://github.com/ne4u/nginx-xngin/blob/main/test/bench/bench_fp.py)
- [test/bench/bench_fp_compare.py](https://github.com/ne4u/nginx-xngin/blob/main/test/bench/bench_fp_compare.py)
- [test/bench/bench_fp_cpu.py](https://github.com/ne4u/nginx-xngin/blob/main/test/bench/bench_fp_cpu.py)
- [test/bench/k6_probe.js](https://github.com/ne4u/nginx-xngin/blob/main/test/bench/k6_probe.js)

</details>



## Purpose and Scope
This page details the latency design goals, overhead measurements, benchmark suites, load drivers, reference agents, TLS fingerprinting benchmarks, and architectural trade-offs of `ngx_http_xngin_module`. The primary objective of the xngin performance architecture is to offload decision-making (security WAF, rate-limiting, routing, JA4 inspection) to external agents over the binary XNAP protocol while maintaining a strict latency budget: under 1 ms added p99 latency for co-located agents.

Sources: `docs/benchmarks.md:1-29` [docs/benchmarks.md:1-29](https://github.com/ne4u/nginx-xngin/blob/main/docs/benchmarks.md#L1-L29), `docs/latency.md:1-5` [docs/latency.md:1-5](https://github.com/ne4u/nginx-xngin/blob/main/docs/latency.md#L1-L5)

---

## 1. Benchmark Harness & Evaluation Lanes (`test/bench/bench.py`)
Performance characteristics are evaluated using `test/bench/bench.py`, which instantiates a multi-worker Nginx process (4 workers) configured via `test/bench/bench.py:CONF` and exposes distinct feature lanes on a single port [test/bench/bench.py:1-210](https://github.com/ne4u/nginx-xngin/blob/main/test/bench/bench.py#L1-L210). The content handler is configured as `empty_gif` (an in-process, C-speed content handler) to isolate the exact CPU and wire overhead of the xngin module without upstream proxy noise.

### Evaluated Lanes
The harness configures multiple locations, each exercising a specific feature or agent combination:
- `/baseline`: No offload (`xngin_enable` off) [test/bench/bench.py:148-148](https://github.com/ne4u/nginx-xngin/blob/main/test/bench/bench.py#L148-L148)
- `/`: Standard blocking verdict over Unix Domain Sockets (UDS) with a Python stub agent [test/bench/bench.py:150-154](https://github.com/ne4u/nginx-xngin/blob/main/test/bench/bench.py#L150-L154)
- `/async`: Fire-and-forget asynchronous mode (`xngin_mode async`) [test/bench/bench.py:155-159](https://github.com/ne4u/nginx-xngin/blob/main/test/bench/bench.py#L155-L159)
- `/cache`: Blocking evaluation with verdict caching enabled (`xngin_cache_key $uri`) [test/bench/bench.py:160-164](https://github.com/ne4u/nginx-xngin/blob/main/test/bench/bench.py#L160-L164)
- `/body`: Body inspection with 1 KiB / 64 KiB payloads (`xngin_body_inspect on`) [test/bench/bench.py:165-169](https://github.com/ne4u/nginx-xngin/blob/main/test/bench/bench.py#L165-L169)
- `/resp`: Response inspection requiring a second round-trip (`xngin_response on`) [test/bench/bench.py:170-174](https://github.com/ne4u/nginx-xngin/blob/main/test/bench/bench.py#L170-L174)
- `/deny`: Agent returns a deny verdict with 403 status (no content handler) [test/bench/bench.py:175-178](https://github.com/ne4u/nginx-xngin/blob/main/test/bench/bench.py#L175-L178)
- `/tcpblock`: Blocking verdict over loopback TCP instead of UDS [test/bench/bench.py:179-182](https://github.com/ne4u/nginx-xngin/blob/main/test/bench/bench.py#L179-L182)
- `/goblock`: Blocking verdict using the Go `edge-guard` reference agent over UDS [test/bench/bench.py:183-186](https://github.com/ne4u/nginx-xngin/blob/main/test/bench/bench.py#L183-L186)
- `/cecho`: Blocking verdict using the minimal C echo agent (`echo_agent.c`) over UDS [test/bench/bench.py:187-190](https://github.com/ne4u/nginx-xngin/blob/main/test/bench/bench.py#L187-L190)
- `/rustblock`, `/rustasync`, `/rustcache`, `/rustbody`, `/rustresp`, `/rustdeny`, `/rusttcp`, `/rustmtls`: Lanes backed by the Rust `mini_waf` reference agent [test/bench/bench.py:191-209](https://github.com/ne4u/nginx-xngin/blob/main/test/bench/bench.py#L191-L209)

```mermaid
graph TD
    BenchPy["test/bench/bench.py:main"] --> NginxConfig["test/bench/bench.py:CONF"]
    NginxConfig --> NginxWorkers["Nginx Worker Processes (worker_processes 4)"]
    NginxWorkers -->|"location /baseline"| EmptyGif["empty_gif"]
    NginxWorkers -->|"location /cecho"| EchoAgent["echo_agent.c:conn_main"]
    NginxWorkers -->|"location /goblock"| GoAgent["xngin-go Server"]
    NginxWorkers -->|"location /cache"| ShmCache["xngin_cache_zone verdicts:8m"]

    subgraph "Code Entity Space"
        EmptyGif
        EchoAgent
        GoAgent
        ShmCache
    end
```
*Figure 5.3.1: Natural Language Space mapped to Code Entity Space across `test/bench/bench.py` and reference binaries.*

Sources: `test/bench/bench.py:1-210` [test/bench/bench.py:1-210](https://github.com/ne4u/nginx-xngin/blob/main/test/bench/bench.py#L1-L210), `docs/benchmarks.md:6-33` [docs/benchmarks.md:6-33](https://github.com/ne4u/nginx-xngin/blob/main/docs/benchmarks.md#L6-L33)

---

## 2. Load Drivers: k6 & ApacheBench (`k6_probe.js`)
Throughput is measured using closed-loop concurrency drivers:
- **k6 Driver (`test/bench/k6_probe.js`)**: Executes constant-VU probes per lane. Concurrency doubles (`64 → … → cap`) until the achieved request rate plateaus (<5% gain) or requests fail. The plateau is reported as the lane's max RPS [docs/benchmarks.md:16-19](https://github.com/ne4u/nginx-xngin/blob/main/docs/benchmarks.md#L16-L19), [test/bench/k6_probe.js:1-31](https://github.com/ne4u/nginx-xngin/blob/main/test/bench/k6_probe.js#L1-L31).
- **ApacheBench Fallback (`ab`)**: If `k6` is absent from `PATH`, the harness falls back to `ab -k -c 50 -n 5000` [docs/benchmarks.md:18-20](https://github.com/ne4u/nginx-xngin/blob/main/docs/benchmarks.md#L18-L20). Note that `ab` measures high saturation efficiently, whereas k6 closed-loop overhead can run ~20–30% lower on extremely fast lanes due to per-request interpreter cost.

Sources: `docs/benchmarks.md:16-23` [docs/benchmarks.md:16-23](https://github.com/ne4u/nginx-xngin/blob/main/docs/benchmarks.md#L16-L23), `test/bench/k6_probe.js:1-31` [test/bench/k6_probe.js:1-31](https://github.com/ne4u/nginx-xngin/blob/main/test/bench/k6_probe.js#L1-L31)

---

## 3. Minimal Reference Agent (`echo_agent.c`)
To isolate module overhead from agent compute cost, `test/bench/echo_agent.c` implements a minimal XNAP agent in C. It runs a detached pthread per connection running `conn_main()`, performing the following:
1. Responds to `FT_ENGINE_HELLO` with `FT_AGENT_HELLO`.
2. Answers the first `FT_NOTIFY` frame of each stream with a fixed `allow` verdict via `send_verdict()`.
3. Embeds its self-reported service time in verdict `vars` (`agentus`) for cross-checking engine metrics [docs/benchmarks.md:45-46](https://github.com/ne4u/nginx-xngin/blob/main/docs/benchmarks.md#L45-L46).
4. Responds to `FT_PING` with `FT_PONG`.

```mermaid
graph TD
    NginxModule["ngx_http_xngin_module (Access Phase)"] -->|"XNAP NOTIFY Frame"| EchoSock["Unix Socket / TCP Stream"]
    EchoSock --> ConnMain["echo_agent.c:conn_main"]
    ConnMain --> HandleFrame["echo_agent.c:handle_frame"]
    HandleFrame --> SendVerdict["echo_agent.c:send_verdict"]
    SendVerdict -->|"XNAP VERDICT Frame (allow, vars: {agentus})"| NginxModule

    subgraph "Code Entity Space: echo_agent.c"
        ConnMain
        HandleFrame
        SendVerdict
    end
```
*Figure 5.3.2: Code entity flow for the C echo benchmark agent (`echo_agent.c`).*

Sources: `docs/benchmarks.md:33-46` [docs/benchmarks.md:33-46](https://github.com/ne4u/nginx-xngin/blob/main/docs/benchmarks.md#L33-L46), `docs/latency.md:55-61` [docs/latency.md:55-61](https://github.com/ne4u/nginx-xngin/blob/main/docs/latency.md#L55-L61)

---

## 4. TLS Fingerprint Benchmarks (`bench_fp.py` & `bench_fp_compare.py`)
Fingerprinting overhead (JA4, `xngin_tls_inspect`, connection tees) is evaluated via dedicated scripts (`test/bench/bench_fp.py`, `test/bench/bench_fp_compare.py`, and `test/bench/bench_fp_cpu.py`) that measure per-handshake wall time (`hs_us`) and Nginx worker CPU consumption (`cpu_us_per_conn`) [test/bench/bench_fp.py:1-23](https://github.com/ne4u/nginx-xngin/blob/main/test/bench/bench_fp.py#L1-L23), [test/bench/bench_fp_compare.py:1-28](https://github.com/ne4u/nginx-xngin/blob/main/test/bench/bench_fp_compare.py#L1-L28), [test/bench/bench_fp_cpu.py:1-21](https://github.com/ne4u/nginx-xngin/blob/main/test/bench/bench_fp_cpu.py#L1-L21).

### Methodology & Metrics
- **Worker CPU Isolation**: Worker CPU per connection is sampled from `/proc/<wpid>/stat` (`utime+stime` jiffies converted via `proc_cpu_us()`) [test/bench/bench_fp_compare.py:112-130](https://github.com/ne4u/nginx-xngin/blob/main/test/bench/bench_fp_compare.py#L112-L130). Because JA4 extraction (`ch_raw` memory copy, byte-parsing, SHA256 hashing) runs entirely inside callbacks without extra syscalls, its cost is isolated in worker CPU.
- **Interleaved Pairs**: `run_pair()` alternates between plain and inspection server blocks in large blocks to cancel out thermal and background drift [test/bench/bench_fp_compare.py:154-172](https://github.com/ne4u/nginx-xngin/blob/main/test/bench/bench_fp_compare.py#L154-L172).

```mermaid
graph TD
    BenchFp["test/bench/bench_fp.py:main"] --> WorkerPid["test/bench/bench_fp_compare.py:worker_pid"]
    WorkerPid --> ProcStat["/proc/<wpid>/stat"]
    ProcStat --> ProcCpuUs["test/bench/bench_fp_compare.py:proc_cpu_us"]
    ProcCpuUs --> RunPair["test/bench/bench_fp_compare.py:run_pair"]
    RunPair --> HsOnce["test/bench/bench_fp_compare.py:hs_once"]

    subgraph "Code Entity Space: bench_fp_compare.py"
        WorkerPid
        ProcCpuUs
        RunPair
        HsOnce
    end
```
*Figure 5.3.3: TLS fingerprint benchmarking workflow across `bench_fp_compare.py` functions.*

Sources: `test/bench/bench_fp.py:1-23` [test/bench/bench_fp.py:1-23](https://github.com/ne4u/nginx-xngin/blob/main/test/bench/bench_fp.py#L1-L23), `test/bench/bench_fp_compare.py:1-173` [test/bench/bench_fp_compare.py:1-173](https://github.com/ne4u/nginx-xngin/blob/main/test/bench/bench_fp_compare.py#L1-L173), `test/bench/bench_fp_cpu.py:1-21` [test/bench/bench_fp_cpu.py:1-21](https://github.com/ne4u/nginx-xngin/blob/main/test/bench/bench_fp_cpu.py#L1-L21)

---

## 5. Measured Overheads & Engine Breakdown Metrics
The access log format captures breakdown metrics per request via Nginx variables:
- `$xngin_agent_rtt_us`: Total round-trip time [test/bench/bench.py:75-78](https://github.com/ne4u/nginx-xngin/blob/main/test/bench/bench.py#L75-L78).
- `$xngin_encode_us`: Engine CPU cost for NOTIFY/BODY encode and queue [docs/benchmarks.md:24-25](https://github.com/ne4u/nginx-xngin/blob/main/docs/benchmarks.md#L24-L25).
- `$xngin_syscall_us`: Time spent inside agent connection send/recv (`ngx_ssl_send`/`ngx_ssl_recv` for mTLS) [docs/benchmarks.md:26-27](https://github.com/ne4u/nginx-xngin/blob/main/docs/benchmarks.md#L26-L27).
- `$xngin_agent_us`: RTT minus attributed syscall receive time, representing agent-side wait (agent CPU + loopback propagation + scheduling latency) [docs/benchmarks.md:27-29](https://github.com/ne4u/nginx-xngin/blob/main/docs/benchmarks.md#L27-L29).
- `$xngin_agentus`: Self-reported service time returned by `echo_agent.c` [test/bench/bench.py:77-78](https://github.com/ne4u/nginx-xngin/blob/main/test/bench/bench.py#L77-L78), [docs/benchmarks.md:45-46](https://github.com/ne4u/nginx-xngin/blob/main/docs/benchmarks.md#L45-L46).

### Benchmark Summary Table
| Lane | run A p50 | run B p50 | run A p99 | run B p99 | run A rps | run B rps |
|---|---|---|---|---|---|---|
| baseline (no offload) | 34µs | 35µs | 46µs | 94µs | 64,309 | 62,533 |
| blocking, UDS (stub) | 88µs | 82µs | 156µs | 191µs | 38,541 | 38,270 |
| async (fire-and-forget) | 27µs | 28µs | 68µs | 76µs | 64,755 | 61,864 |
| verdict cache hit | 33µs | 27µs | 92µs | 80µs | 66,882 | 65,545 |
| body inspect, 1KiB POST | 95µs | 95µs | 213µs | 175µs | 30,160 | 28,157 |
| body inspect, 64KiB POST | 242µs | 234µs | 455µs | 403µs | 9,037 | 9,102 |
| response inspection | 84µs | 79µs | 196µs | 158µs | 38,669 | 38,242 |
| deny 403 (no content) | 74µs | 94µs | 180µs | 212µs | 36,730 | 36,179 |
| blocking, TCP agent | 101µs | 100µs | 206µs | 220µs | 34,161 | 33,705 |
| blocking, Go agent | 42µs | 42µs | 122µs | 106µs | 55,591 | 54,484 |
| blocking, C echo agent | 30µs | 31µs | 65µs | 89µs | 63,105 | 60,776 |

Sources: `docs/benchmarks.md:54-71` [docs/benchmarks.md:54-71](https://github.com/ne4u/nginx-xngin/blob/main/docs/benchmarks.md#L54-L71)

---

## 6. Latency Design Goals & Architectural Mitigations
Design goals require offload overhead to stay well under **1 ms added p99 latency** for co-located agents [docs/latency.md:4-4](https://github.com/ne4u/nginx-xngin/blob/main/docs/latency.md#L4-L4). Key architectural choices accomplish this:
1. **Pre-Warmed Persistent Connections**: Handshake and connection establishment costs are paid once during worker startup, not per request [docs/latency.md:10-10](https://github.com/ne4u/nginx-xngin/blob/main/docs/latency.md#L10-L10).
2. **Zero-Copy Serialization (`wbuf`)**: Headers are encoded directly into single write buffers without intermediate heap allocations [docs/latency.md:13-13](https://github.com/ne4u/nginx-xngin/blob/main/docs/latency.md#L13-L13).
3. **Custom Binary Protocol (XNAP)**: Avoids heavy framing/HPACK overheads of HTTP/2 or gRPC, costing only ~30–60 bytes per request [docs/latency.md:17-23](https://github.com/ne4u/nginx-xngin/blob/main/docs/latency.md#L17-L23).
4. **Streaming Dispatch**: Request and response body frames are forwarded incrementally as data arrives, overlapping agent analysis with client transfers [docs/benchmarks.md:49-52](https://github.com/ne4u/nginx-xngin/blob/main/docs/benchmarks.md#L49-L52).
5. **Verdict Cache**: Shared-memory rbtree zone (`xngin_cache_zone`) allows repeated keys to bypass the wire entirely [docs/latency.md:37-40](https://github.com/ne4u/nginx-xngin/blob/main/docs/latency.md#L37-L40).

Sources: `docs/latency.md:6-43` [docs/latency.md:6-43](https://github.com/ne4u/nginx-xngin/blob/main/docs/latency.md#L6-L43), `docs/benchmarks.md:49-52` [docs/benchmarks.md:49-52](https://github.com/ne4u/nginx-xngin/blob/main/docs/benchmarks.md#L49-L52)

