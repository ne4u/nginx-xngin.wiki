# CI Pipeline

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/actions/example-agents/action.yml](https://github.com/ne4u/nginx-xngin/blob/main/github/actions/example-agents/action.yml)
- [.github/workflows/ci.yml](https://github.com/ne4u/nginx-xngin/blob/main/github/workflows/ci.yml)
- [CONTRIBUTING.md](https://github.com/ne4u/nginx-xngin/blob/main/CONTRIBUTING.md)
- [changelog.d/111.added.md](https://github.com/ne4u/nginx-xngin/blob/main/changelog.d/111.added.md)
- [test/awslc/build.sh](https://github.com/ne4u/nginx-xngin/blob/main/test/awslc/build.sh)
- [test/cases/test_h2fp_parse.py](https://github.com/ne4u/nginx-xngin/blob/main/test/cases/test_h2fp_parse.py)
- [test/harness/h2fp.py](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/h2fp.py)
- [test/harness/test_h2fp_client.py](https://github.com/ne4u/nginx-xngin/blob/main/test/harness/test_h2fp_client.py)

</details>



The continuous integration (CI) pipeline for `ne4u/nginx-xngin` is orchestrated via GitHub Actions and defined in [.github/workflows/ci.yml:1-479](https://github.com/ne4u/nginx-xngin/blob/main/.github/workflows/ci.yml#L1-L479) alongside auxiliary build scripts such as `test/awslc/build.sh` [test/awslc/build.sh:1-131](https://github.com/ne4u/nginx-xngin/blob/main/test/awslc/build.sh#L1-L131). It ensures cross-language correctness, protocol conformance, module build stability, code coverage, memory safety (ASan/UBSan), fork compatibility (Angie, freenginx), and AWS-LC crypto compliance across the C-based Nginx module, Python test harness, Go SDK/agents, and Rust SDK/agents.

## Workflow Architecture

The CI pipeline executes multiple specialized jobs on Ubuntu runners (`ubuntu-latest`): the `changelog` fragment validation job, the `unit` test suite, the `integration` test suite, parallel `integration-forks` matrix jobs, the `coverage` metrics reporting job, and sanitization/crypto compliance lanes [.github/workflows/ci.yml:1-479](https://github.com/ne4u/nginx-xngin/blob/main/.github/workflows/ci.yml#L1-L479).

```mermaid
graph TD
    subgraph "GitHub Actions Workflow [.github/workflows/ci.yml:1-480]"
        Trigger["Push / Pull Request [.github/workflows/ci.yml:5-10]"] --> ChangelogJob["Job: changelog [.github/workflows/ci.yml:19-42]"]
        Trigger --> UnitJob["Job: unit [.github/workflows/ci.yml:43-61]"]
        Trigger --> IntegrationJob["Job: integration [.github/workflows/ci.yml:62-121]"]
        Trigger --> ForksJob["Job: integration-forks [.github/workflows/ci.yml:122-159]"]
        
        subgraph "Changelog Validation [.github/workflows/ci.yml:19-42]"
            ChangelogJob --> CheckDiff["Verify changelog.d fragments [.github/workflows/ci.yml:28-41]"]
        end

        subgraph "Unit Test Suite [.github/workflows/ci.yml:43-61]"
            UnitJob --> CheckoutU["actions/checkout@v6 [.github/workflows/ci.yml:46-46]"]
            CheckoutU --> SetupPy["actions/setup-python@v6 [.github/workflows/ci.yml:47-48]"]
            CheckoutU --> SetupGo["actions/setup-go@v6 [.github/workflows/ci.yml:49-50]"]
            CheckoutU --> SetupRust["dtolnay/rust-toolchain@stable [.github/workflows/ci.yml:51-51]"]
            SetupPy --> RunPytest["pytest test/harness [.github/workflows/ci.yml:58-58]"]
            SetupGo --> RunGo["go test ./... && go vet ./... [.github/workflows/ci.yml:59-59]"]
            SetupRust --> RunCargo["cargo test [.github/workflows/ci.yml:60-60]"]
        end

        subgraph "Integration Test Suite [.github/workflows/ci.yml:62-121]"
            IntegrationJob --> CheckoutI["actions/checkout@v6 [.github/workflows/ci.yml:72-72]"]
            CheckoutI --> Deps["apt-get install libpcre2-dev zlib1g-dev libssl-dev [.github/workflows/ci.yml:81-82]"]
            Deps --> BuildNginx["configure & make nginx-1.31.8 [.github/workflows/ci.yml:83-100]"]
            BuildNginx --> RunCases["pytest test/cases with xdist -n 4 [.github/workflows/ci.yml:111-113]"]
        end

        subgraph "Forks Matrix [.github/workflows/ci.yml:122-159]"
            ForksJob --> BuildAngie["Build Angie-1.12.6 + Module [.github/workflows/ci.yml:130-159]"]
            ForksJob --> BuildFreenginx["Build freenginx-1.30.3 + Module [.github/workflows/ci.yml:130-159]"]
        end
    end
```
Sources: [.github/workflows/ci.yml:1-479](https://github.com/ne4u/nginx-xngin/blob/main/.github/workflows/ci.yml#L1-L479)

## Changelog Validation Job

The `changelog` job runs on pull requests to enforce the repository's changelog fragment policy [.github/workflows/ci.yml:19-42](https://github.com/ne4u/nginx-xngin/blob/main/.github/workflows/ci.yml#L19-L42). Direct modifications to `CHANGELOG.md` are prohibited to prevent merge conflicts; instead, user-visible changes must add a fragment file under `changelog.d/<pr>.<category>.md` where category is one of `breaking`, `added`, `changed`, or `fixed` [CONTRIBUTING.md:141-145](https://github.com/ne4u/nginx-xngin/blob/main/CONTRIBUTING.md#L141-L145).

Sources: [.github/workflows/ci.yml:19-42](https://github.com/ne4u/nginx-xngin/blob/main/.github/workflows/ci.yml#L19-L42), [CONTRIBUTING.md:141-145](https://github.com/ne4u/nginx-xngin/blob/main/CONTRIBUTING.md#L141-L145)

## Unit Testing Job

The `unit` job validates individual components across Python, Go, and Rust without requiring a compiled Nginx binary installation [.github/workflows/ci.yml:43-61](https://github.com/ne4u/nginx-xngin/blob/main/.github/workflows/ci.yml#L43-L61). It executes on `ubuntu-latest`, installs `tshark` for Wireshark dissector tests, and exercises unit suites [.github/workflows/ci.yml:43-61](https://github.com/ne4u/nginx-xngin/blob/main/.github/workflows/ci.yml#L43-L61).

| Step | Action / Tool | Target Path / Command | Role in Pipeline |
| :--- | :--- | :--- | :--- |
| Checkout | `actions/checkout@v6` | `.` [.github/workflows/ci.yml:46-46](https://github.com/ne4u/nginx-xngin/blob/main/.github/workflows/ci.yml#L46-L46) | Fetches repository code. |
| Python Setup | `actions/setup-python@v6` | `python-version: '3.12'` [.github/workflows/ci.yml:47-48](https://github.com/ne4u/nginx-xngin/blob/main/.github/workflows/ci.yml#L47-L48) | Prepares the Python environment for harness tests. |
| Go Setup | `actions/setup-go@v6` | Go `1.22` [.github/workflows/ci.yml:49-50](https://github.com/ne4u/nginx-xngin/blob/main/.github/workflows/ci.yml#L49-L50) | Prepares the Go toolchain for SDK and agent verification. |
| Rust Setup | `dtolnay/rust-toolchain@stable` | Stable Rust toolchain [.github/workflows/ci.yml:51-51](https://github.com/ne4u/nginx-xngin/blob/main/.github/workflows/ci.yml#L51-L51) | Prepares cargo and rustc for crate verification. |
| Tshark Install | `apt-get` | `sudo apt-get install -y tshark` [.github/workflows/ci.yml:54-57](https://github.com/ne4u/nginx-xngin/blob/main/.github/workflows/ci.yml#L54-L57) | Installs Wireshark CLI for `test_wireshark_xngin.py`. |
| Harness Tests | Pytest | `python3 -m pytest test/harness -q` [.github/workflows/ci.yml:58-58](https://github.com/ne4u/nginx-xngin/blob/main/.github/workflows/ci.yml#L58-L58) | Runs protocol codec unit tests. |
| Go Suite | Go toolchain | `cd agents/go && go test ./... && go vet ./... && go build ./...` [.github/workflows/ci.yml:59-59](https://github.com/ne4u/nginx-xngin/blob/main/.github/workflows/ci.yml#L59-L59) | Runs Go unit tests, static analysis (`go vet`), and build checks. |
| Rust Suite | Cargo | `cd agents/rust && cargo test` [.github/workflows/ci.yml:60-60](https://github.com/ne4u/nginx-xngin/blob/main/.github/workflows/ci.yml#L60-L60) | Runs Rust unit and integration tests. |

Sources: [.github/workflows/ci.yml:43-61](https://github.com/ne4u/nginx-xngin/blob/main/.github/workflows/ci.yml#L43-L61)

## Integration Testing Job

The `integration` job builds Nginx from source with the `ngx_http_xngin_module` dynamic module loaded, installs necessary system development libraries, builds example agents via the composite action [.github/workflows/actions/example-agents/action.yml:1-45](https://github.com/ne4u/nginx-xngin/blob/main/.github/workflows/actions/example-agents/action.yml#L1-L45), and executes end-to-end integration test scenarios using `pytest-xdist` (`-n 4`) across parallel worker slices [.github/workflows/ci.yml:62-121](https://github.com/ne4u/nginx-xngin/blob/main/.github/workflows/ci.yml#L62-L121).

```mermaid
sequenceDiagram
    participant CI as "GitHub Runner [.github/workflows/ci.yml:62-63]"
    participant OS as "Apt Packages [.github/workflows/ci.yml:81-82]"
    participant NginxSrc as "Nginx-1.31.8 Source [.github/workflows/ci.yml:85-100]"
    participant Agents as "Example Agents Action [.github/workflows/actions/example-agents/action.yml:28-36]"
    participant TestRunner as "Pytest Xdist Runner [.github/workflows/ci.yml:111-113]"

    CI->>OS: "Install libpcre2-dev, zlib1g-dev, libssl-dev"
    CI->>NginxSrc: "Download nginx-1.31.8.tar.gz and extract"
    NginxSrc->>NginxSrc: "Configure with --add-dynamic-module and HTTP modules"
    NginxSrc->>NginxSrc: "make -j$(nproc) && make install"
    CI->>Agents: "Build Rust and Go example agents"
    CI->>TestRunner: "Set XNGIN_NGINX_BIN & XNGIN_MODULE_SO"
    TestRunner->>TestRunner: "pytest test/cases -n 4 --dist load -m 'not serial'"
    TestRunner->>TestRunner: "pytest test/cases -m serial"
```
Sources: [.github/workflows/ci.yml:62-121](https://github.com/ne4u/nginx-xngin/blob/main/.github/workflows/ci.yml#L62-L121), [.github/workflows/actions/example-agents/action.yml:1-45](https://github.com/ne4u/nginx-xngin/blob/main/.github/workflows/actions/example-agents/action.yml#L1-L45)

### Build & Environment Configuration

During the `integration` job, Nginx version `1.31.8` is downloaded and configured with dynamic module support and debugging options [.github/workflows/ci.yml:85-100](https://github.com/ne4u/nginx-xngin/blob/main/.github/workflows/ci.yml#L85-L100):

```bash
curl -fsSL https://nginx.org/download/nginx-1.31.8.tar.gz | tar xz
cd nginx-1.31.8
./configure --add-dynamic-module=$GITHUB_WORKSPACE/module \
            --with-http_ssl_module --with-http_v2_module \
            --with-http_slice_module \
            --with-http_auth_request_module \
            --with-threads --with-file-aio --with-debug \
            --prefix=$PWD/../install
make -j"$(nproc)" && make install
```
Sources: [.github/workflows/ci.yml:85-100](https://github.com/ne4u/nginx-xngin/blob/main/.github/workflows/ci.yml#L85-L100)

Integration test workers partition ephemeral ports dynamically across `XNGIN_PORT_RANGE` slices (holding at least 200 ports each) to prevent port collisions [CONTRIBUTING.md:43-50](https://github.com/ne4u/nginx-xngin/blob/main/CONTRIBUTING.md#L43-L50). Failed test runs upload failure logs as workflow artifacts [.github/workflows/ci.yml:114-120](https://github.com/ne4u/nginx-xngin/blob/main/.github/workflows/ci.yml#L114-L120).

Sources: [.github/workflows/ci.yml:62-121](https://github.com/ne4u/nginx-xngin/blob/main/.github/workflows/ci.yml#L62-L121), [CONTRIBUTING.md:30-60](https://github.com/ne4u/nginx-xngin/blob/main/CONTRIBUTING.md#L30-L60)

## Integration Forks Job

The `integration-forks` job ensures binary and API compatibility across Nginx forks—specifically Angie (`Angie-1.12.6`) and freenginx (`1.30.3`)—by compiling the module against their respective source trees and executing the test suite [.github/workflows/ci.yml:122-159](https://github.com/ne4u/nginx-xngin/blob/main/.github/workflows/ci.yml#L122-L159).

Sources: [.github/workflows/ci.yml:122-159](https://github.com/ne4u/nginx-xngin/blob/main/.github/workflows/ci.yml#L122-L159)

## Coverage Job

The `coverage` job computes line, branch, and function code coverage of the `module/` source directory from the integration test suite [.github/workflows/ci.yml:60-104](https://github.com/ne4u/nginx-xngin/blob/main/.github/workflows/ci.yml#L60-L104). Nginx is compiled with `--coverage -O0 -g` flags, and execution counters are collected via `gcovr` [CONTRIBUTING.md:125-130](https://github.com/ne4u/nginx-xngin/blob/main/CONTRIBUTING.md#L125-L130). The resulting markdown summary is appended to the GitHub Actions job summary, while the HTML report is uploaded as pipeline artifacts.

Sources: [CONTRIBUTING.md:125-130](https://github.com/ne4u/nginx-xngin/blob/main/CONTRIBUTING.md#L125-L130)

## AWS-LC Build Lane

The repository includes a dedicated build and test script (`test/awslc/build.sh`) for validating compatibility with AWS-LC (Amazon's cryptographic library) [test/awslc/build.sh:1-131](https://github.com/ne4u/nginx-xngin/blob/main/test/awslc/build.sh#L1-L131). The script automatically resolves or accepts a pinned AWS-LC tag (requiring `>= v1.58.0` for required TLS ClientHello extension APIs), builds AWS-LC statically, compiles Nginx and `ngx_http_xngin_module` against it, asserts that Nginx links against AWS-LC (`nginx -V`), and executes the integration test suite [test/awslc/build.sh:1-131](https://github.com/ne4u/nginx-xngin/blob/main/test/awslc/build.sh#L1-L131).

Sources: [test/awslc/build.sh:1-131](https://github.com/ne4u/nginx-xngin/blob/main/test/awslc/build.sh#L1-L131)

