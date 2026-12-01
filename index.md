# Code Context Engine (CCE) — Static Code-to-Cloud Entitlement SBOMs (E-SBOMs)

> Turn Go, Python, Java, and JavaScript source code into deterministic Cloud API evidence, Static Code-to-Cloud Entitlement SBOMs (E-SBOMs), pull-request diffs, SHA-256-pinned lenses, and Three-Plane IAM verification inside GitHub Actions.

- **Live Reference Demo Repository**: <https://github.com/Code-Context-Engine/esbom-reference-demo>
- **Live PR #1 Cloud API Diff (`+4 / -0` with `0` Package SBOM Diff)**: <https://github.com/Code-Context-Engine/esbom-reference-demo/pull/1>
- **GitHub Marketplace (`stackgenhq/cce-action@v1`)**: <https://github.com/marketplace/actions/stackgen-cce-scan>
- **CNCF TAG Security Whitepaper Proposal & Deep Dive**: <https://productionnotes.dev/blog/static-code-to-cloud-entitlement-sbom-esbom-cncf-tag-security/>
- **CCE Action Developer Guide**: <https://stackgenhq.github.io/cce-action/>
- **CCE CLI Documentation**: <https://appcd-dev.github.io/cce/>

## What the Reference Demo Proves

In [`Code-Context-Engine/esbom-reference-demo`](https://github.com/Code-Context-Engine/esbom-reference-demo):

1. **Static Code-to-Cloud E-SBOM & Strict Policy Derivation**: Scans [`src/payments_service.py`](https://github.com/Code-Context-Engine/esbom-reference-demo/blob/main/src/payments_service.py) and generates `scan.json`, `esbom.json`, and `aws-iam.json` without executing code or requiring cloud credentials.
2. **SHA-256 Content-Pinned Custom Lenses**: Hashes [`.cce/platform-lens.yaml`](https://github.com/Code-Context-Engine/esbom-reference-demo/blob/main/.cce/platform-lens.yaml) and verifies `lens-required: true`.
3. **CNCF TAG Security Three-Plane Entitlement Triad**: Reconciles **Plane A (Static E-SBOM)** against **Plane B (Granted IaC Policy)** and **Plane C (Runtime CloudTrail Window)** via [`scripts/reconcile-three-planes.py`](https://github.com/Code-Context-Engine/esbom-reference-demo/blob/main/scripts/reconcile-three-planes.py).
4. **Commit-Pinned Access Requests & Quickstart Bundle**: Emits `cce-access-request/v1` and a first-run Cloud API BOM, HTML report, SARIF, and lens lockfile.
5. **Lens Gate 0 & Pull-Request Cloud API Diffs**: Verifies [`testdata/lens-fixture`](https://github.com/Code-Context-Engine/esbom-reference-demo/tree/main/testdata/lens-fixture) with zero regressions and posts the sticky Cloud API diff comment on [Pull Request #1](https://github.com/Code-Context-Engine/esbom-reference-demo/pull/1).
