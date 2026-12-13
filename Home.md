# Overview

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [AGENTS.md](https://github.com/ne4u/nginx-xngin/blob/main/AGENTS.md)
- [README.md](https://github.com/ne4u/nginx-xngin/blob/main/README.md)
- [docs/architecture.md](https://github.com/ne4u/nginx-xngin/blob/main/docs/architecture.md)
- [docs/examples.md](https://github.com/ne4u/nginx-xngin/blob/main/docs/examples.md)

</details>



The `xngin` project provides `ngx_http_xngin_module`, an Nginx dynamic module that offloads HTTP request and response traffic inspection and decision-making to external agents over **XNAP**, a custom low-latency multiplexed binary protocol [README.md:6-11](https://github.com/ne4u/nginx-xngin/blob/main/README.md#L6-L11). It is designed for high-performance use cases including web application firewalls (WAF), access control lists (ACL), rate limiting, bot detection, authentication, and fraud scoring [README.md:10-11](https://github.com/ne4u/nginx-xngin/blob/main/README.md#L10-L11).

## System Architecture & Big Picture

The module intercepts requests during the HTTP access phase (and optionally the response phase), serializes request state into a `NOTIFY` frame, and dispatches it over persistent, multiplexed worker connections to local or remote agents [README.md:19-23](https://github.com/ne4u/nginx-xngin/blob/main/README.md#L19-L23), [docs/architecture.md:24-33](https://github.com/ne4u/nginx-xngin/blob/main/docs/architecture.md#L24-L33).

### Diagram: Request Processing Flow to Code Entities

```mermaid
graph TD
    Client["ClientRequest"] -->|"Access Phase"| Mod["ngx_http_xngin_module"]
    subgraph "Nginx Worker Process"
        Mod -->|"Serialize NOTIFY"| Proto["ngx_http_xngin_proto.c"]
        Proto -->|"Stream Demux"| Conn["ngx_http_xngin_conn.c"]
        Mod -->|"Response Filtering"| Resp["ngx_http_xngin_resp.c"]
    end
    Conn -->|"XNAP over UDS/TCP"| AgentServer["AgentServer"]
    AgentServer -->|"VERDICT"| Conn
    Conn -->|"Apply Verdict"| Mod
    Mod -->|"Allow / Upstream"| UpstreamBackend["UpstreamBackend"]

    classDef default fill:none,stroke:#000,stroke-width:2px;
```
Sources: [README.md:6-15](https://github.com/ne4u/nginx-xngin/blob/main/README.md#L6-L15), [docs/architecture.md:24-33](https://github.com/ne4u/nginx-xngin/blob/main/docs/architecture.md#L24-L33)

### Diagram: Configuration and Status Management Code Entities

```mermaid
graph LR
    subgraph "Configuration Mapping"
        Directive["xngin_agent_group Directive"] --> MainConf["ngx_http_xngin_main_conf_t"]
    end
    subgraph "Runtime & Administration"
        MainConf --> Group["ngx_http_xngin_group_t"]
        Group --> StatusHandler["ngx_http_xngin_status.c"]
    end

    classDef default fill:none,stroke:#000,stroke-width:2px;
```
Sources: [docs/architecture.md:24-86](https://github.com/ne4u/nginx-xngin/blob/main/docs/architecture.md#L24-L86)

## Repository Layout

The repository contains the C module source files, agent SDKs in Go and Rust, reference agents, conformance test suites, and documentation [README.md:70-78](https://github.com/ne4u/nginx-xngin/blob/main/README.md#L70-L78).

| Path | Description |
|---|---|
| `SPEC.md` | XNAP wire protocol specification [AGENTS.md:4](https://github.com/ne4u/nginx-xngin/blob/main/AGENTS.md#L4) |
| `module/` | The Nginx module source code in C (`ngx_http_xngin_module`) [AGENTS.md:5-7](https://github.com/ne4u/nginx-xngin/blob/main/AGENTS.md#L5-L7) |
| `agents/go/` | `xngin-go` SDK, `edge-guard`, and `ja4-fp` reference agents [AGENTS.md:10](https://github.com/ne4u/nginx-xngin/blob/main/AGENTS.md#L10) |
| `agents/rust/` | `xngin-rs` SDK, `mini_waf`, `crs_waf`, and `leak_watch` examples [AGENTS.md:11-18](https://github.com/ne4u/nginx-xngin/blob/main/AGENTS.md#L11-L18) |
| `test/` | Python test harness, stub agent, conformance vectors, and fuzz targets [AGENTS.md:26-40](https://github.com/ne4u/nginx-xngin/blob/main/AGENTS.md#L26-L40) |
| `docs/` | Architecture guides, benchmarks, and configuration reference [AGENTS.md:7](https://github.com/ne4u/nginx-xngin/blob/main/AGENTS.md#L7) |
| `packaging/` | Distro packaging pipeline scripts and smoke tests [AGENTS.md:50-54](https://github.com/ne4u/nginx-xngin/blob/main/AGENTS.md#L50-L54) |

Sources: [AGENTS.md:3-54](https://github.com/ne4u/nginx-xngin/blob/main/AGENTS.md#L3-L54)

## Child Pages & Scoping

This parent page serves as a high-level introduction to the project structure and offload architecture. For deeper technical and operational instructions, please consult the child pages:

- **Getting Started & Building [Getting Started & Building](Getting-Started-and-Building)** — Building the dynamic module against Nginx source, environment variables (`XNGIN_NGINX_BIN`, `XNGIN_MODULE_SO`), running reference agents, and using the test Dockerfile.
- **Configuration Reference [Configuration Reference](Configuration-Reference)** — Detailed explanation of all `xngin_*` configuration directives, agent group declarations, exposed variables (`$xngin_action`, `$xngin_ja4`, `$xngin_h2fp`, etc.), and example configuration blocks.
- **Packaging & Distribution [Packaging & Distribution](Packaging-and-Distribution)** — Distro packaging pipeline (`packaging/build.sh`, `resolve-version.sh`, `smoke.sh`), `dist.yml` lanes, and provenance attestation.

Sources: [AGENTS.md:50-84](https://github.com/ne4u/nginx-xngin/blob/main/AGENTS.md#L50-L84), [README.md:40-122](https://github.com/ne4u/nginx-xngin/blob/main/README.md#L40-L122)

