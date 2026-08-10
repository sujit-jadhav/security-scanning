# Per-Repo Security Workflow Templates

These templates are meant to be copied into individual OpenCHAMI repositories
that need **PR-level security gating** (block PRs with known vulnerabilities).

## Files

| File | Purpose | When It Runs |
|------|---------|-------------|
| `.github/dependabot.yml` | Auto-PRs for vulnerable deps, base images, Actions | Weekly |
| `.github/workflows/security-scan.yml` | govulncheck + CodeQL + Trivy FS | Every PR + push to main + weekly |
| `.github/workflows/container-scan.yml` | Trivy image scan on ghcr.io | After release + weekly |

## How to Add to a Repo

```bash
# From the target repo root
cp -r /path/to/security-scanning/per-repo-templates/.github .
git add .github/dependabot.yml .github/workflows/security-scan.yml .github/workflows/container-scan.yml
git commit -s -m "ci: add security scanning workflows"
```

## Target Repositories

These templates should be added to all Go repositories that produce container images:

- `cloud-init`
- `opaal`
- `bss`
- `smd`
- `coresmd`
- `ochami` (CLI — skip container-scan.yml)
- `local-ca`

## Notes

- **govulncheck** will fail the PR if any called code has a known CVE
- **CodeQL** results appear in the Security tab but don't block PRs by default
  (configure branch protection rules to require it)
- **Trivy image scan** only fails on CRITICAL severity; HIGH/MEDIUM are advisory
- All SARIF results aggregate at https://github.com/orgs/OpenCHAMI/security/overview
