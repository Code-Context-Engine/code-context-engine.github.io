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

