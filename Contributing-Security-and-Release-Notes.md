# Contributing, Security & Release Notes

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [CHANGELOG.md](https://github.com/ne4u/nginx-xngin/blob/main/CHANGELOG.md)
- [changelog.d/126.added.md](https://github.com/ne4u/nginx-xngin/blob/main/changelog.d/126.added.md)
- [changelog.d/126.changed.md](https://github.com/ne4u/nginx-xngin/blob/main/changelog.d/126.changed.md)
- [changelog.d/127.added.md](https://github.com/ne4u/nginx-xngin/blob/main/changelog.d/127.added.md)
- [changelog.d/127.breaking.md](https://github.com/ne4u/nginx-xngin/blob/main/changelog.d/127.breaking.md)
- [changelog.d/README.md](https://github.com/ne4u/nginx-xngin/blob/main/changelog.d/README.md)

</details>



## Purpose and Scope
This page outlines project operational guidelines, contribution workflows, issue/PR standards, security policies, licensing terms, the changelog fragment workflow, and release history for `nginx-xngin`. It serves as the definitive reference for developers contributing to the C module, SDKs, or reference agents.

---

## 1. Contribution Guidelines & Setup

Contributing to `nginx-xngin` requires setting up a multi-language development environment comprising an Nginx source tarball, a C compiler, Go 1.22+, the Rust toolchain, and Python 3 with `pytest`.

### Development Setup
To build the dynamic module against an Nginx source tree and execute the test suites, use the following flow:

```sh
# Build the dynamic module against Nginx source
cd nginx-<ver>
./configure --add-dynamic-module=/path/to/repo/module \
            --with-http_ssl_module
make modules

# Run unit, harness, and integration tests
python3 -m pytest test/harness -q
(cd agents/go && go test ./... && go vet ./...)
(cd agents/rust && cargo test)

export XNGIN_NGINX_BIN=/path/to/nginx
export XNGIN_MODULE_SO=/path/to/objs/ngx_http_xngin_module.so
python3 -m pytest test/cases -q
```

### Contribution Rules
- **`SPEC.md` is normative**: Any wire-format modification must update `SPEC.md`, all three codec implementations (Python harness, Go SDK, Rust SDK), and conformance vectors (`test/conformance/vectors.json`), which are regenerated via `python3 test/conformance/gen_vectors.py`.
- **C Module Standards**: Follow Nginx-style C coding conventions. Avoid external dependencies and locks on the hot path.
- **Test Coverage**: All test suites must pass successfully. New verdict fields, capabilities, or configuration directives require corresponding test coverage.
- **Secret Hygiene**: Never commit secrets, `.env` files, TLS certificates/keys, or history artifacts.

Sources: `CHANGELOG.md:1-122`

---

## 2. Issue & Pull Request Templates

To maintain code quality and streamline triage, issues and pull requests must follow standardized templates.

### Bug Reports
Bug reports submitted via `.github/ISSUE_TEMPLATE/bug_report.md` capture environment details, unexpected behavior, reproduction configurations, and logs:
- Nginx version output (`nginx -V`) [.github/ISSUE_TEMPLATE/bug_report.md:6](https://github.com/ne4u/nginx-xngin/blob/main/.github/ISSUE_TEMPLATE/bug_report.md#L6)
- Module source version [.github/ISSUE_TEMPLATE/bug_report.md:7](https://github.com/ne4u/nginx-xngin/blob/main/.github/ISSUE_TEMPLATE/bug_report.md#L7)
- Active agent implementation (`stub`, `edge-guard`, `mini-waf`, `ja4-fp`, or custom) [.github/ISSUE_TEMPLATE/bug_report.md:8](https://github.com/ne4u/nginx-xngin/blob/main/.github/ISSUE_TEMPLATE/bug_report.md#L8)
- Steps to reproduce (`nginx.conf`, agent rules, or `curl` commands) [.github/ISSUE_TEMPLATE/bug_report.md:14](https://github.com/ne4u/nginx-xngin/blob/main/.github/ISSUE_TEMPLATE/bug_report.md#L14)
- Diagnostic logs (`error_log` lines and agent execution statistics) [.github/ISSUE_TEMPLATE/bug_report.md:16](https://github.com/ne4u/nginx-xngin/blob/main/.github/ISSUE_TEMPLATE/bug_report.md#L16)

### Feature Requests
Feature requests logged via `.github/ISSUE_TEMPLATE/feature_request.md` require:
- A clearly defined use case [.github/ISSUE_TEMPLATE/feature_request.md:6](https://github.com/ne4u/nginx-xngin/blob/main/.github/ISSUE_TEMPLATE/feature_request.md#L6)
- Proposed changes (directives, verdict fields, protocol modifications, or SDK updates) [.github/ISSUE_TEMPLATE/feature_request.md:8](https://github.com/ne4u/nginx-xngin/blob/main/.github/ISSUE_TEMPLATE/feature_request.md#L8)
- Specification impact assessment detailing whether changes affect `SPEC.md` [.github/ISSUE_TEMPLATE/feature_request.md:10](https://github.com/ne4u/nginx-xngin/blob/main/.github/ISSUE_TEMPLATE/feature_request.md#L10)

### Pull Request Checklist
All pull requests must include test verification evidence as defined in `.github/PULL_REQUEST_TEMPLATE.md`:
- [ ] Python harness tests (`python3 -m pytest test/harness -q`) [.github/PULL_REQUEST_TEMPLATE.md:4](https://github.com/ne4u/nginx-xngin/blob/main/.github/PULL_REQUEST_TEMPLATE.md#L4)
- [ ] Go SDK tests (`go test ./... && go vet ./...`) [.github/PULL_REQUEST_TEMPLATE.md:5](https://github.com/ne4u/nginx-xngin/blob/main/.github/PULL_REQUEST_TEMPLATE.md#L5)
- [ ] Rust SDK tests (`cargo test`) [.github/PULL_REQUEST_TEMPLATE.md:6](https://github.com/ne4u/nginx-xngin/blob/main/.github/PULL_REQUEST_TEMPLATE.md#L6)
- [ ] Integration test scenarios (`python3 -m pytest test/cases -q`) [.github/PULL_REQUEST_TEMPLATE.md:7](https://github.com/ne4u/nginx-xngin/blob/main/.github/PULL_REQUEST_TEMPLATE.md#L7)
- [ ] Specification updates (`SPEC.md` and conformance vectors regenerated if wire format changed) [.github/PULL_REQUEST_TEMPLATE.md:10-11](https://github.com/ne4u/nginx-xngin/blob/main/.github/PULL_REQUEST_TEMPLATE.md#L10-L11)

Sources: `.github/ISSUE_TEMPLATE/bug_report.md:1-17`, `.github/ISSUE_TEMPLATE/feature_request.md:1-11`, `.github/PULL_REQUEST_TEMPLATE.md:1-11`

---

## 3. Security Policy & Vulnerability Reporting

Because `nginx-xngin` sits inline on production traffic paths—handling request bodies, TLS ClientHellos, and critical allow/deny decisions—security is treated with high priority [SECURITY.md:3-4](https://github.com/ne4u/nginx-xngin/blob/main/SECURITY.md#L3-L4).

### Reporting a Vulnerability
- **Do not open a public issue** [SECURITY.md:8](https://github.com/ne4u/nginx-xngin/blob/main/SECURITY.md#L8).
- Use GitHub Security private advisories or email the maintainer profile address [SECURITY.md:10-11](https://github.com/ne4u/nginx-xngin/blob/main/SECURITY.md#L10-L11).
- Include affected versions, reproduction steps, traffic captures, and the component affected (`module/`, SDKs, or protocol) [SECURITY.md:13-14](https://github.com/ne4u/nginx-xngin/blob/main/SECURITY.md#L13-L14).
- Maintainers aim to acknowledge reports within 48 hours and coordinate disclosure prior to fixing on `main` [SECURITY.md:16-17](https://github.com/ne4u/nginx-xngin/blob/main/SECURITY.md#L16-L17).

### Security Scope & Supported Versions
- **In Scope**: Memory safety in the C module (`module/`), XNAP codec parsing across all implementations, fail-open/close correctness, verdict cache integrity, and denial-of-service resilience against malformed frames or oversized bodies [SECURITY.md:21-24](https://github.com/ne4u/nginx-xngin/blob/main/SECURITY.md#L21-L24).
- **Out of Scope**: Example reference agents (`edge-guard`, `mini-waf`, `ja4-fp`) are demonstrations rather than hardened production WAFs [SECURITY.md:26-27](https://github.com/ne4u/nginx-xngin/blob/main/SECURITY.md#L26-L27).

| Version | Supported |
|---|---|
| `main` | Yes [SECURITY.md:33](https://github.com/ne4u/nginx-xngin/blob/main/SECURITY.md#L33) |
| Tagged Releases | Latest release only (until v1.0) [SECURITY.md:34](https://github.com/ne4u/nginx-xngin/blob/main/SECURITY.md#L34) |

Sources: `SECURITY.md:1-35`

---

## 4. Licensing

The project is licensed under the Apache License, Version 2.0 [LICENSE:1-2](https://github.com/ne4u/nginx-xngin/blob/main/LICENSE#L1-L2). 

Key permissions and conditions under the license:
- **Copyright and Patent Grants**: Perpetual, worldwide, non-exclusive, royalty-free copyright and patent grants from contributors [LICENSE:66-87](https://github.com/ne4u/nginx-xngin/blob/main/LICENSE#L66-L87).
- **Redistribution Requirements**: Must redistribute a copy of the License, retain attribution notices, and clearly mark modified files [LICENSE:89-122](https://github.com/ne4u/nginx-xngin/blob/main/LICENSE#L89-L122).

Sources: `LICENSE:1-125`

---

## 5. Changelog.d Fragment Workflow & Release Assembly

To prevent git merge conflicts on `CHANGELOG.md` across concurrent pull requests, changes are recorded using independent fragment files under `changelog.d/` rather than modifying `CHANGELOG.md` directly [changelog.d/README.md:3-8](https://github.com/ne4u/nginx-xngin/blob/main/changelog.d/README.md#L3-L8).

### Fragment Naming & Categories
Contributors create a file named `changelog.d/<name>.<category>.md`, where `<name>` is typically the PR or issue number, and `<category>` is one of the supported types [changelog.d/README.md:10-13](https://github.com/ne4u/nginx-xngin/blob/main/changelog.d/README.md#L10-L13). 

| Category | Lands under `CHANGELOG.md` heading |
|---|---|
| `breaking` | `### Changed (breaking)` [changelog.d/README.md:21](https://github.com/ne4u/nginx-xngin/blob/main/changelog.d/README.md#L21) |
| `added` | `### Added` [changelog.d/README.md:22](https://github.com/ne4u/nginx-xngin/blob/main/changelog.d/README.md#L22) |
| `changed` | `### Changed` [changelog.d/README.md:23](https://github.com/ne4u/nginx-xngin/blob/main/changelog.d/README.md#L23) |
| `fixed` | `### Fixed` [changelog.d/README.md:24](https://github.com/ne4u/nginx-xngin/blob/main/changelog.d/README.md#L24) |

*Note*: Fragment names must not start with fuzzing artifact prefixes (`crash-`, `leak-`, `timeout-`, `oom-`) because `.gitignore` ignores files with those prefixes globally, which would prevent git from tracking them [changelog.d/README.md:14-17](https://github.com/ne4u/nginx-xngin/blob/main/changelog.d/README.md#L14-L17), [26-28](https://github.com/ne4u/nginx-xngin/blob/main/changelog.d/README.md#L26-L28).

### Assembling a Release
At release time, maintainers execute the assembly script to compile `CHANGELOG.md` from the accumulated fragments:
```sh
python3 changelog.d/assemble.py 1.2.3            # write CHANGELOG.md, drop fragments
python3 changelog.d/assemble.py 1.2.3 --dry-run  # preview, touch nothing
```
This script groups entries under a new version heading below `## [Unreleased]`, orders them by category, and removes the fragment files unless `--keep` is specified [changelog.d/README.md:43-52](https://github.com/ne4u/nginx-xngin/blob/main/changelog.d/README.md#L43-L52).

Sources: `changelog.d/README.md:1-53`

---

## 6. Changelog & Release Notes

### [Unreleased]

#### Changed (breaking)
- **XNAP protocol version 2.** The engine no longer decompresses response bodies: `http-response` BODY frames carry the body undecoded (as the upstream encoded it), the `decompressed` field is gone, and `xngin_res_body_max`/`xngin_res_oversize` now bound wire bytes. Decode (gzip/deflate/br/zstd), the decoded-size bound, and the undecodable policy moved to agents — see SPEC §4.5. HELLO `version` is now `2`; v1 agents are rejected at handshake and the `xngin_fail` policy answers their requests [CHANGELOG.md:6-14](https://github.com/ne4u/nginx-xngin/blob/main/CHANGELOG.md#L6-L14).
- KVL values nest at most 32 levels deep (SPEC §3.2); a deeper frame is malformed. The Rust and Go SDK decoders return a protocol error for it instead of recursing once per level (a deep enough NOTIFY overflowed the Rust decoder's stack); a Rust tap's `NotifyView` refuses it too, so such a tap never reaches `body_sink`. The engine closes an agent conn whose AGENT_HELLO, VERDICT or CONTROL nests deeper, as for a bad frame header; it never recursed into KVLs [CHANGELOG.md:18-24](https://github.com/ne4u/nginx-xngin/blob/main/CHANGELOG.md#L18-L24).
- Config bounds checked at load: `server ... weight=` is 1–256; `xngin_timeout` and the per-step `timeout=` are 1ms–10m; worker connections constrained by keepalive × weight sum [CHANGELOG.md:25-30](https://github.com/ne4u/nginx-xngin/blob/main/CHANGELOG.md#L25-L30).
- An `xngin_agent_group` name and a `server` address must be valid UTF-8, or `nginx -t` fails [CHANGELOG.md:31-33](https://github.com/ne4u/nginx-xngin/blob/main/CHANGELOG.md#L31-L33).
- Rust SDK: `Server` gained a private field, so build it with `Server::new` [CHANGELOG.md:34-36](https://github.com/ne4u/nginx-xngin/blob/main/CHANGELOG.md#L34-L36).

#### Added
- **`xngin_status prometheus` & `json`**: Prometheus text format 0.0.4 metrics export (`xngin_shed_total`, `xngin_held_total`, `xngin_held_timeout_total`, `xngin_control_dropped_total`, `xngin_tap_total{result}`, `xngin_tap_truncated_total{reason}`, `xngin_agent_conns{state}`, `xngin_agent_streams`, `xngin_agent_queued_bytes`, and verdict-cache families). `json` names the default [CHANGELOG.md:39-46](https://github.com/ne4u/nginx-xngin/blob/main/CHANGELOG.md#L39-L46).
- **`xngin_status` per group & agent metrics**: Detailed breakdown of tap truncation reasons (`tap_trunc_cap`, `tap_trunc_file`, `tap_trunc_queue`, `tap_trunc_timeout`) and per-agent connection states (`conns_ready`, `conns_down`, `streams`, `queued_bytes`) [CHANGELOG.md:47-52](https://github.com/ne4u/nginx-xngin/blob/main/CHANGELOG.md#L47-L52).
- **`$xngin_tap` variable**: Exposes the outcome of the request's response tap (`done`, `trunc_cap|file|queue|timeout`, `dropped`, `aborted`) for access logs [CHANGELOG.md:53-55](https://github.com/ne4u/nginx-xngin/blob/main/CHANGELOG.md#L53-L55).
- **Angie & freenginx support**: Builds and runs on Angie 1.12.x and, best-effort, freenginx 1.30.x/1.31.x [CHANGELOG.md:61-63](https://github.com/ne4u/nginx-xngin/blob/main/CHANGELOG.md#L61-L63).
- **`xngin_tap_timeout <time>`**: Binds how long an async response tap may stay open before ending `LAST|TRUNCATED` (default 10s) [CHANGELOG.md:64-66](https://github.com/ne4u/nginx-xngin/blob/main/CHANGELOG.md#L64-L66).
- **`control_rate n|off`**: Limits CONTROL frames applied per second per connection to protect shared-memory ban zones [CHANGELOG.md:67-71](https://github.com/ne4u/nginx-xngin/blob/main/CHANGELOG.md#L67-L71).
- **Rust SDK Body Sinks**: `AgentHandler::body_sink` streams async response tap BODY frames as they arrive without buffering [CHANGELOG.md:72-84](https://github.com/ne4u/nginx-xngin/blob/main/CHANGELOG.md#L72-L84).
- **`leak_watch` Example Agent**: Rust example agent monitoring `xngin_response async` taps for data leaks using Aho-Corasick or RegexSet [CHANGELOG.md:85-91](https://github.com/ne4u/nginx-xngin/blob/main/CHANGELOG.md#L85-L91).
- **Rust SDK Tap Budget**: `Server::max_tap_streams` isolates response tap concurrency slots from request inspection `max_streams` [CHANGELOG.md:92-99](https://github.com/ne4u/nginx-xngin/blob/main/CHANGELOG.md#L92-L99).
- **`decode::StreamDecoder` (Rust)**: Push-mode response body decoder for streamed pieces [CHANGELOG.md:100-109](https://github.com/ne4u/nginx-xngin/blob/main/CHANGELOG.md#L100-L109).
- **CI coverage job**: gcov/gcovr line, function, and branch coverage of `module/` from the integration suite [CHANGELOG.md:110-112](https://github.com/ne4u/nginx-xngin/blob/main/CHANGELOG.md#L110-L112).
- **`xngin_response async`**: Passive response tap copying the first `xngin_res_body_max` body bytes to agents while responses flow unchanged to clients [CHANGELOG.md:113-122](https://github.com/ne4u/nginx-xngin/blob/main/CHANGELOG.md#L113-L122).

Sources: `CHANGELOG.md:1-122`, `changelog.d/README.md:1-53`

---

## 7. Contribution & CI Architecture

The diagram below bridges natural language contributor actions to the code entities and test verification targets enforced by the CI pipeline and contribution workflow.

Title: "Contribution Verification Pipeline Architecture"
```mermaid
graph TD
    A["DeveloperContribution"] --> B["GitHubPullRequest"]
    B --> C["CiWorkflowExecution"]
    
    subgraph "Code Entity Space"
        C --> D["ModuleBuild:module/ngx_http_xngin_module.c"]
        C --> E["PythonHarness:test/harness/xnap.py"]
        C --> F["GoSdkAndAgents:agents/go/"]
        C --> G["RustSdkAndAgents:agents/rust/"]
    end

    subgraph "Verification Targets"
        D --> H["IntegrationTests:test/cases/"]
        E --> I["StubAgent:test/harness/stub_agent.py"]
        F --> J["GoUnitTests:agents/go/go_test.go"]
        G --> K["RustUnitTests:agents/rust/Cargo.toml"]
    end

    H --> L["MergeToMain"]
    J --> L
    K --> L

    classDef default stroke:#333,fill:#fff,stroke-width:1px;
```
*Figure 1: Contribution verification pipeline mapping natural language tasks to code verification entities.*

Sources: `CHANGELOG.md:1-122`, `.github/PULL_REQUEST_TEMPLATE.md:1-11`, `changelog.d/README.md:1-53`

