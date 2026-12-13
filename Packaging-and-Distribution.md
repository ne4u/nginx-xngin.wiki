# Packaging & Distribution

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/workflows/dist.yml](https://github.com/ne4u/nginx-xngin/blob/main/github/workflows/dist.yml)
- [.gitignore](https://github.com/ne4u/nginx-xngin/blob/main/gitignore)
- [docs/packaging.md](https://github.com/ne4u/nginx-xngin/blob/main/docs/packaging.md)
- [packaging/build.sh](https://github.com/ne4u/nginx-xngin/blob/main/packaging/build.sh)
- [packaging/keys/mdounin.key](https://github.com/ne4u/nginx-xngin/blob/main/packaging/keys/mdounin.key)
- [packaging/resolve-version.sh](https://github.com/ne4u/nginx-xngin/blob/main/packaging/resolve-version.sh)
- [packaging/smoke.sh](https://github.com/ne4u/nginx-xngin/blob/main/packaging/smoke.sh)

</details>



## Purpose and Scope

This document specifies the packaging and distribution pipeline for the `ne4u/nginx-xngin` codebase. The pipeline compiles dynamic Nginx modules (`ngx_http_xngin.so`, `ngx_http_ssl_fingerprint.so`, and `ngx_stream_ssl_fingerprint_preread.so`), bundles native OS packages (`.deb`, `.rpm`, `.apk`), enforces binary compatibility and version floors, runs automated container smoke tests, and executes supply-chain provenance attestation. 

The pipeline is coordinated by `.github/workflows/dist.yml` [,.github/workflows/dist.yml:1-124] and driven by the core container script `packaging/build.sh` [packaging/build.sh:1-30].

Sources: `docs/packaging.md:1-15`, `packaging/build.sh:1-30`, `.github/workflows/dist.yml:1-25`.

---

## Packaging Pipeline Architecture & Lanes (`packaging/build.sh`)

The entry point `packaging/build.sh` executes inside container environments matching target distributions. It defines three distinct build lanes (`distro`, `mainline`, `stable`) to satisfy different deployment constraints:

1. **`distro` lane**: Replays the target distribution's exact Nginx configure arguments (`nginx -V`) so that the resulting module signature matches the stock system package (`apt`, `dnf`, `apk`). If feature probes fail due to missing container headers, it falls back to canonical compatibility flags (`--with-compat`).
2. **`mainline` lane**: Compiles against the newest upstream `nginx.org` mainline release using `--with-compat`.
3. **`stable` lane**: Compiles against the newest upstream `nginx.org` stable release using `--with-compat` (deb/rpm only, as `nginx.org` does not publish Alpine APK repositories).

### Mutual Exclusivity and Signature Verification
The Nginx modules `ngx_http_xngin` and the `ssl-fingerprint` pair (`ngx_http_ssl_fingerprint` and `ngx_stream_ssl_fingerprint_preread`) are mutually exclusive. Both modules claim Nginx SSL `app_data` slot 0 for per-connection hello state and install the single per-ctx `SSL_CTX_set_msg_callback`. Co-loading them causes worker segmentation faults (`SIGSEGV`) due to type confusion. Generated packages declare family-level conflicts (`Conflicts:` on deb/rpm, `!` dependency on apk).

Diagram: packaging/build.sh Execution Flow
```mermaid
graph TD
    Start["main"] --> Detect["detect_family()"]
    Detect --> Deps["install_deps()"]
    Deps --> Info["distro_nginx_info()"]
    Info --> Fetch["fetch_nginx()"]
    Fetch --> BuildDistro["Build Distro Lane"]
    Fetch --> BuildOrg["Build Mainline/Stable Lanes"]
    BuildDistro --> Smoke["packaging/smoke.sh"]
    BuildOrg --> Smoke
```

Sources: `packaging/build.sh:1-152`, `docs/packaging.md:16-73`.

---

## Version Resolution & Floor Enforcement (`packaging/resolve-version.sh`)

Version discovery for upstream Nginx releases is managed by `packaging/resolve-version.sh` [packaging/resolve-version.sh:1-74]. The script queries upstream package repositories to determine available package versions (`resolve_org_version`) [packaging/resolve-version.sh:22-64]:

- **Debian/Ubuntu**: Inspects `Packages.xz` or `Packages.gz` from `https://nginx.org/packages/...` via `xz -dc` / `zcat` [packaging/resolve-version.sh:29-30].
- **AlmaLinux/RHEL/CentOS**: Inspects RPM metadata via `primary.xml.gz` and `repomd.xml` [packaging/resolve-version.sh:41-52].

### Version Floors
Integer representation via `ver_num()` [packaging/resolve-version.sh:67-73] allows direct numeric comparison against compile floors defined in `packaging/build.sh` [packaging/build.sh:42-44]:
- `XNGIN_FLOOR`: `1029000` ($\ge$ 1.29.x mainline / $\ge$ 1.30.x stable). Requires `ngx_http_top_early_hints_filter` and `headers_out.proxy_authenticate`.
- `STREAMFP_FLOOR`: `1025000` (requires `ngx_stream_ssl_srv_conf_t`).

Sources: `packaging/resolve-version.sh:1-74`, `packaging/build.sh:42-44`.

---

## Validation & Smoke Testing (`packaging/smoke.sh`)

Post-build validation is handled by `packaging/smoke.sh` [packaging/smoke.sh:1-142]. It verifies module loadability and runtime correctness inside the distro container.

Diagram: packaging/smoke.sh Validation Pipeline
```mermaid
graph TD
    ParseArgs["Parse Arguments --nginx --so"] --> CheckMutual["Verify Family Mutual Exclusivity"]
    CheckMutual --> GenCert["Generate Self-Signed PEM"]
    GenCert --> GenConf["Write nginx.conf with load_module"]
    GenConf --> TestNginx["Execute nginx -t"]
    TestNginx --> StartNginx["Start Nginx Daemon"]
    StartNginx --> CurlTest["Execute curl -k https://127.0.0.1/"]
    CurlTest --> NegControl["Check --expect-fail Negative Control"]
```

The script executes three validation phases [packaging/smoke.sh:8-15]:
1. **Module Load Test**: Executes `nginx -t` with every specified `.so` loaded via `load_module` [packaging/smoke.sh:46-48].
2. **Runtime Integration Test**: Starts Nginx, queries the local HTTPS endpoint via `curl`, and asserts that `$http_ssl_ja4` or `$xngin_ja4` are populated [packaging/smoke.sh:102-122].
3. **Negative Control**: Verifies that loading a mismatched binary signature via `--expect-fail` correctly causes `nginx -t` to exit with an error [packaging/smoke.sh:124-139].

Sources: `packaging/smoke.sh:1-142`, `docs/packaging.md:52-73`.

---

## CI Matrix & Distribution Workflow (`.github/workflows/dist.yml`)

The GitHub Actions workflow `.github/workflows/dist.yml` orchestrates cross-architecture containerized builds [.github/workflows/dist.yml:1-124].

### Matrix Definitions
The workflow runs across `amd64` and `arm64` runners (`ubuntu-24.04` and `ubuntu-24.04-arm`) covering Debian (12, 13), Ubuntu (22.04, 24.04, 26.04, 26.10), AlmaLinux (9, 10), and Alpine Linux (3.22, 3.23, 3.24) [.github/workflows/dist.yml:38-58].

### Attestation and Release
1. **Provenance Attestation**: Each built artifact in `$RUNNER_TEMP/dist/*` is cryptographically attested using GitHub's `actions/attest@v4` action [.github/workflows/dist.yml:80-84].
2. **Release Upload**: On pushes to `v*` tags, the `release` job downloads all matrix artifacts, generates a unified `SHA256SUMS` manifest, and creates or updates a GitHub Release using `gh release` [.github/workflows/dist.yml:93-124].

Sources: `.github/workflows/dist.yml:1-124`, `docs/packaging.md:74-105`.

