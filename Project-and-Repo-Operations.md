# Project & Repo Operations

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/workflows/ci.yml](https://github.com/ne4u/nginx-xngin/blob/main/github/workflows/ci.yml)
- [CONTRIBUTING.md](https://github.com/ne4u/nginx-xngin/blob/main/CONTRIBUTING.md)
- [test/awslc/build.sh](https://github.com/ne4u/nginx-xngin/blob/main/test/awslc/build.sh)

</details>



This section provides a high-level overview of the continuous integration workflows, test matrices, contribution standards, security policies, and release operations for `nginx-xngin`. The repository uses automated GitHub Actions workflows defined in [.github/workflows/ci.yml:1-159](https://github.com/ne4u/nginx-xngin/blob/main/.github/workflows/ci.yml#L1-L159) to validate correctness across the Nginx C module, Python harness, Go SDK, and Rust SDK, alongside advanced verification lanes such as ASan/UBSan memory checks, code coverage, and AWS-LC cryptographic integrations managed via scripts like [test/awslc/build.sh:1-35](https://github.com/ne4u/nginx-xngin/blob/main/test/awslc/build.sh#L1-L35).

For full details on workflow steps, matrix testing, security disclosures, and contribution protocols, see the child pages:
- [CI Pipeline](CI-Pipeline)
- [Contributing, Security & Release Notes](Contributing-Security-and-Release-Notes)

---

## 6.1 CI Pipeline

The project relies on GitHub Actions to automate continuous integration on every push and pull request [.github/workflows/ci.yml:1-10](https://github.com/ne4u/nginx-xngin/blob/main/.github/workflows/ci.yml#L1-L10). The validation pipeline is structured into multiple parallel and sequential jobs that verify compilation, safety, and correctness across diverse configurations:
- **`unit`**: Executes Python harness tests (`pytest`), Go SDK tests (`go test`, `go vet`), and Rust crate tests (`cargo test`) [.github/workflows/ci.yml:43-61](https://github.com/ne4u/nginx-xngin/blob/main/.github/workflows/ci.yml#L43-L61).
- **`integration`**: Compiles Nginx from source with `--add-dynamic-module` and executes the end-to-end integration test suite using binaries directed by `XNGIN_NGINX_BIN` and `XNGIN_MODULE_SO` [.github/workflows/ci.yml:62-121](https://github.com/ne4u/nginx-xngin/blob/main/.github/workflows/ci.yml#L62-L121).
- **`integration-forks`**: Validates compatibility across alternative Nginx forks such as Angie and freenginx [.github/workflows/ci.yml:122-159](https://github.com/ne4u/nginx-xngin/blob/main/.github/workflows/ci.yml#L122-L159).
- **AWS-LC Lane**: Validates module compatibility against the AWS-LC cryptographic library via specialized build and test scripts [test/awslc/build.sh:1-35](https://github.com/ne4u/nginx-xngin/blob/main/test/awslc/build.sh#L1-L35).

Title: CI Pipeline Execution and Code Entities
```mermaid
graph TD
    subgraph "CI Pipeline Workflow (.github/workflows/ci.yml)"
        PushEvent["pushOrPullRequest"] --> UnitJob["job:unit"]
        PushEvent --> IntegrationJob["job:integration"]
        PushEvent --> ForksJob["job:integration-forks"]
        
        UnitJob --> PyTest["pytest test/harness"]
        UnitJob --> GoTest["go test agents/go"]
        UnitJob --> RustTest["cargo test agents/rust"]
        
        IntegrationJob --> NginxBuild["configure nginx-1.31.8"]
        NginxBuild --> PyCases["pytest test/cases"]
        
        ForksJob --> ForkBuild["build angie / freenginx"]
    end
    subgraph "Cryptographic Verification"
        AWSLC["script:test/awslc/build.sh"] --> AWSTest["aws-lc build & test"]
    end
```
Sources: [.github/workflows/ci.yml:1-159](https://github.com/ne4u/nginx-xngin/blob/main/.github/workflows/ci.yml#L1-L159), [test/awslc/build.sh:1-35](https://github.com/ne4u/nginx-xngin/blob/main/test/awslc/build.sh#L1-L35)

For details, see [CI Pipeline](CI-Pipeline).

---

## 6.2 Contributing, Security & Release Notes

Contributing to `nginx-xngin` requires strict adherence to wire-format specifications, Nginx coding standards, and rigorous local verification outlined in [CONTRIBUTING.md:1-145](https://github.com/ne4u/nginx-xngin/blob/main/CONTRIBUTING.md#L1-L145). `SPEC.md` serves as the normative reference for protocol changes; any update to wire frames requires corresponding updates across language codecs and conformance vectors generated via `python3 test/conformance/gen_vectors.py` [CONTRIBUTING.md:116-120](https://github.com/ne4u/nginx-xngin/blob/main/CONTRIBUTING.md#L116-L120).

Contributors must verify code against a local build matrix covering multiple Nginx versions, feature configurations (e.g., building without HTTP SSL or with Stream SSL modules), static linking configurations, and sanitizer builds [CONTRIBUTING.md:86-115](https://github.com/ne4u/nginx-xngin/blob/main/CONTRIBUTING.md#L86-L115). Release notes and changelogs are managed via individual fragments placed under `changelog.d/` rather than direct edits to `CHANGELOG.md`, ensuring clean merge workflows validated by CI checks [.github/workflows/ci.yml:19-42](https://github.com/ne4u/nginx-xngin/blob/main/.github/workflows/ci.yml#L19-L42), [CONTRIBUTING.md:140-145](https://github.com/ne4u/nginx-xngin/blob/main/CONTRIBUTING.md#L140-L145).

Title: Contribution Workflow and Specification Validation
```mermaid
graph TD
    subgraph "Contribution Process (CONTRIBUTING.md)"
        DevBranch["DeveloperBranch"] --> SpecUpdate["Update SPEC.md"]
        SpecUpdate --> GenVectors["python3 test/conformance/gen_vectors.py"]
        DevBranch --> BuildMatrix["Build Matrix (nginx versions & feature flags)"]
        BuildMatrix --> Sanitizers["Sanitizer Verification (-fsanitize=address,undefined)"]
        GenVectors --> PR["PullRequestSubmission"]
        Sanitizers --> PR
    end
    subgraph "Changelog Workflow"
        PR --> Fragment["Add changelog.d/<pr>.<category>.md"]
        Fragment --> CIFail["CI checks CHANGELOG.md untouched"]
    end
```
Sources: [CONTRIBUTING.md:1-145](https://github.com/ne4u/nginx-xngin/blob/main/CONTRIBUTING.md#L1-L145), [.github/workflows/ci.yml:19-42](https://github.com/ne4u/nginx-xngin/blob/main/.github/workflows/ci.yml#L19-L42)

For details, see [Contributing, Security & Release Notes](Contributing-Security-and-Release-Notes).

