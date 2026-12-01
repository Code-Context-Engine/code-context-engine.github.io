# Code Context Engine (CCE) — `git diff` for Cloud API Calls

> Catch new AWS, GCP, and Azure SDK calls on pull requests before `AccessDenied` hits staging, and protect cold disaster-recovery code paths from blind 30-day CloudTrail IAM pruning.

- **Live PR #1 Cloud API Diff (`+4 / -0` when `requirements.txt` has `0` diff)**: <https://github.com/Code-Context-Engine/esbom-reference-demo/pull/1>
- **Live Reference Demo Repository**: <https://github.com/Code-Context-Engine/esbom-reference-demo>
- **GitHub Marketplace (`stackgenhq/cce-action@v1`)**: <https://github.com/marketplace/actions/stackgen-cce-scan>
- **CNCF TAG Security Whitepaper Proposal & Deep Dive**: <https://productionnotes.dev/blog/static-code-to-cloud-entitlement-sbom-esbom-cncf-tag-security/>
- **CCE Action Developer Guide**: <https://stackgenhq.github.io/cce-action/>
- **CCE CLI Documentation**: <https://appcd-dev.github.io/cce/>

## What CCE Actually Solves (And What It Doesn't Pretend to Do)

1. **Catch new Cloud API calls in PR review (before `AccessDenied` in staging)**: Because services already import `boto3` or `aws-sdk-go-v2`, adding `secretsmanager.get_secret_value()` or `sts.assume_role()` changes zero lines in `requirements.txt` / `go.mod` and passes mocked unit tests. CCE flags the new SDK call sites on the PR so you update the IAM role before merging.
2. **Protect cold failover paths from blind CloudTrail-only IAM pruning**: Runtime CIEM tools recommend deleting permissions that haven't executed in 30–90 days—breaking disaster-recovery failover functions during the next outage. Diffing CloudTrail against CCE's AST inventory separates truly dead permissions from cold failover paths still wired in code.
3. **Honest static boundaries**: CCE gives you deterministic `file:line` call-site receipts and candidate IAM actions in seconds with zero code exfiltration. It does **not** pretend to know runtime resource ARNs injected via environment variables or implicit downstream wire calls (such as KMS checks behind an encrypted S3 bucket)—your team still scopes resource ARNs and validates roles in deployment.

## What's New in `cce v0.0.58` & `stackgenhq/cce-action@v1`

- **100% Self-Contained `esbom.json` & `scan.json` Rows:** Every row carries `mapping_source` (`catalog_mapped`, `custom_lens`, `sdk_inferred`), `commit`, and `lens_file_sha256` directly, so OPA and Kyverno policies never need to join against `cce-access-request.json`.
- **Polyglot Kubernetes API Client Catalog + `--format k8s-rbac`:** Maps Go (`client-go`, `controller-runtime`), Python (`kubernetes`), Java (OpenAPI, Fabric8), and JavaScript/TypeScript (`@kubernetes/client-node`) calls to `("KUBERNETES", "<plural-resource>", "<verb>")` and exports strict `rbac.authorization.k8s.io/v1` `Role` manifests.
- **First-Class `cce reconcile` Subcommand:** Reconciles Static E-SBOM (`--esbom`), Granted IAM/RBAC (`--granted`), and Runtime Audit Logs (`--runtime`) natively without Python scripts (`cce reconcile --esbom esbom.json --granted granted-iam.json --runtime cloudtrail.json -o triad-verdict.json`).
- **OpenSSF Gemara Layer 4 Evaluation Logs (`--format gemara-log`):** Emits machine-readable Layer 4 `EvaluationLog` documents powered by [`github.com/gemaraproj/go-gemara`](https://github.com/gemaraproj/go-gemara) for `CNSC-ESBOM-01.1` through `CNSC-ESBOM-05.1`.

