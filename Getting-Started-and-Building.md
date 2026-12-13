# Getting Started & Building

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/ne4u/nginx-xngin/blob/main/README.md)
- [docs/architecture.md](https://github.com/ne4u/nginx-xngin/blob/main/docs/architecture.md)
- [docs/examples.md](https://github.com/ne4u/nginx-xngin/blob/main/docs/examples.md)
- [module/config](https://github.com/ne4u/nginx-xngin/blob/main/module/config)

</details>



## Purpose and Scope

This page details the build prerequisites, compilation steps, environment variables (`XNGIN_NGINX_BIN`, `XNGIN_MODULE_SO`), reference agent execution, advanced build lanes, and containerized test setups for `ngx_http_xngin_module`. It serves as the comprehensive guide for setting up a development or test environment for the xngin codebase.

Sources: [module/config:1-33](https://github.com/ne4u/nginx-xngin/blob/main/module/config#L1-L33), [README.md:1-122](https://github.com/ne4u/nginx-xngin/blob/main/README.md#L1-L122)

---

## Building the Nginx Dynamic Module

The Nginx module consists of several C source files and header definitions managed by the module configuration script [module/config:1-33](https://github.com/ne4u/nginx-xngin/blob/main/module/config#L1-L33). Compiling the module requires downloading an Nginx source distribution, configuring it with the `--add-dynamic-module` flag, and building the shared object (`ngx_http_xngin_module.so`).

As specified in [module/config:12-17](https://github.com/ne4u/nginx-xngin/blob/main/module/config#L12-L17), the module compiles as an `HTTP_FILTER` module (`ngx_module_type=HTTP_FILTER`) to ensure its output response filters register correctly below `ngx_http_copy_filter_module`. This order prevents unmaterialized `in_file` buffers from being dropped.

### Compilation Procedure

To build the dynamic module on a target system:

```sh
curl -fsSL https://nginx.org/download/nginx-1.31.8.tar.gz | tar xz
cd nginx-1.31.8
./configure --add-dynamic-module=/path/to/repo/module \
            --with-http_ssl_module --with-http_v2_module \
            --with-http_slice_module \
            --prefix=$PWD/../install
make modules && make install
```

The build process links the source units enumerated in [module/config:18-30](https://github.com/ne4u/nginx-xngin/blob/main/module/config#L18-L30):
- `ngx_http_xngin_module.c`: Core module context, directives, and phase hooks [module/config:18](https://github.com/ne4u/nginx-xngin/blob/main/module/config#L18)
- `ngx_http_xngin_proto.c`: XNAP binary protocol codec primitives (`wbuf`/`rbuf`) [module/config:19](https://github.com/ne4u/nginx-xngin/blob/main/module/config#L19)
- `ngx_http_xngin_conn.c`: Persistent agent connection management and stream state machine [module/config:20](https://github.com/ne4u/nginx-xngin/blob/main/module/config#L20)
- `ngx_http_xngin_req.c`: Request inspection, body streaming, and verdict enforcement [module/config:21](https://github.com/ne4u/nginx-xngin/blob/main/module/config#L21)
- `ngx_http_xngin_resp.c`: Response header/body filters and upstream buffering [module/config:22](https://github.com/ne4u/nginx-xngin/blob/main/module/config#L22)
- `ngx_http_xngin_tls.c`: TLS ClientHello inspection and JA4 generation [module/config:23](https://github.com/ne4u/nginx-xngin/blob/main/module/config#L23)
- `ngx_http_xngin_cache.c`: Shared-memory rbtree verdict cache [module/config:24](https://github.com/ne4u/nginx-xngin/blob/main/module/config#L24)
- `ngx_http_xngin_ban.c`: Ban store and shared-memory zone early enforcement [module/config:25](https://github.com/ne4u/nginx-xngin/blob/main/module/config#L25)
- `ngx_http_xngin_repl.c`: Replacement body utilities [module/config:26](https://github.com/ne4u/nginx-xngin/blob/main/module/config#L26)
- `ngx_http_xngin_h2fp.c`: HTTP/2 and HTTP/3 fingerprinting logic [module/config:27](https://github.com/ne4u/nginx-xngin/blob/main/module/config#L27)
- `ngx_http_xngin_ja4h.c`: HTTP header/cookie fingerprinting [module/config:28](https://github.com/ne4u/nginx-xngin/blob/main/module/config#L28)
- `ngx_http_xngin_ja4t.c`: TCP SYN fingerprinting [module/config:29](https://github.com/ne4u/nginx-xngin/blob/main/module/config#L29)
- `ngx_http_xngin_status.c`: Administrative status endpoint [module/config:30](https://github.com/ne4u/nginx-xngin/blob/main/module/config#L30)

Diagram: Module Compilation Structure
```mermaid
graph TD
    subgraph "Build Configuration"
        Config["module/config"] -->|ngx_module_link| LinkType["HTTP_FILTER"]
    end
    subgraph "C Source Units"
        Config -->|ngx_module_srcs| ModC["ngx_http_xngin_module.c"]
        Config -->|ngx_module_srcs| ProtoC["ngx_http_xngin_proto.c"]
        Config -->|ngx_module_srcs| ConnC["ngx_http_xngin_conn.c"]
        Config -->|ngx_module_srcs| ReqC["ngx_http_xngin_req.c"]
        Config -->|ngx_module_srcs| RespC["ngx_http_xngin_resp.c"]
    end
    ModC & ProtoC & ConnC & ReqC & RespC -->|make modules| SO["ngx_http_xngin_module.so"]
```
Sources: [module/config:1-52](https://github.com/ne4u/nginx-xngin/blob/main/module/config#L1-L52)

---

## AWS-LC Build Lane

In addition to stock OpenSSL, the codebase supports building against AWS-LC. This build lane resolves a pinned AWS-LC release tag, builds it statically, and compiles Nginx against it with custom include and library paths [README.md:119-121](https://github.com/ne4u/nginx-xngin/blob/main/README.md#L119-L121).

```sh
# Build nginx + module against AWS-LC and run tests
AWSLC_TAG=v1.58.0 test/awslc/build.sh
```

Sources: [README.md:119-121](https://github.com/ne4u/nginx-xngin/blob/main/README.md#L119-L121)

---

## Environment Variables and Test Integration

Integration tests orchestrated by `pytest` require explicit path configurations pointing to the Nginx binary and the compiled dynamic module shared object [README.md:1-122](https://github.com/ne4u/nginx-xngin/blob/main/README.md#L1-L122).

### Required Environment Variables

- `XNGIN_NGINX_BIN`: Absolute path to the compiled `nginx` executable [README.md:1-122](https://github.com/ne4u/nginx-xngin/blob/main/README.md#L1-L122).
- `XNGIN_MODULE_SO`: Absolute path to the compiled `ngx_http_xngin_module.so` dynamic library [README.md:1-122](https://github.com/ne4u/nginx-xngin/blob/main/README.md#L1-L122).
- `XNGIN_REQUIRE_CARGO`: When set to `"1"`, forces cargo-dependent tests to fail rather than skip if tools or encoders are missing [README.md:1-122](https://github.com/ne4u/nginx-xngin/blob/main/README.md#L1-L122).

Sources: [README.md:1-122](https://github.com/ne4u/nginx-xngin/blob/main/README.md#L1-L122)

---

## Running Test Suites & Reference Agents

Testing requires executing harness unit tests, Go tests, Cargo tests, and the pytest integration suite [README.md:1-122](https://github.com/ne4u/nginx-xngin/blob/main/README.md#L1-L122).

```sh
# Run harness unit and conformance tests
python3 -m pytest test/harness -q
(cd agents/go && go test ./... && go vet ./...)
(cd agents/rust && cargo test)

# Run integration tests against Nginx binary and module
export XNGIN_NGINX_BIN=/path/to/nginx
export XNGIN_MODULE_SO=/path/to/objs/ngx_http_xngin_module.so
python3 -m pytest test/cases -q
```

Sources: [README.md:1-122](https://github.com/ne4u/nginx-xngin/blob/main/README.md#L1-L122)

---

## Containerized Testing & Docker Compose

Containerized execution environments are defined via `docker-compose.yml` and test Dockerfiles, orchestrating multi-stage builds compiling Nginx, the C module, Go agents, and Rust reference agents within container topologies [README.md:1-122](https://github.com/ne4u/nginx-xngin/blob/main/README.md#L1-L122).

Diagram: Containerized Execution Topology
```mermaid
graph TD
    subgraph "Build Stage"
        Dockerfile["test/Dockerfile"] -->|Compile| NginxBin["nginx"]
        Dockerfile -->|Compile| ModSo["ngx_http_xngin_module.so"]
        Dockerfile -->|Compile| Agents["ReferenceAgents"]
    end
    subgraph "Runtime Stage"
        NginxBin & ModSo --> NginxWorker["ngx_http_xngin_module"]
        NginxWorker -->|XNAP| Agents
    end
```
Sources: [README.md:1-122](https://github.com/ne4u/nginx-xngin/blob/main/README.md#L1-L122), [module/config:1-33](https://github.com/ne4u/nginx-xngin/blob/main/module/config#L1-L33)

