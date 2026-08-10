# OpenCHAMI Security Scanning

Centralized security scanning for all repositories in the [OpenCHAMI](https://github.com/OpenCHAMI) organization.

## What This Repo Does

This repository runs **weekly automated security scans** across all 73+ OpenCHAMI repositories and their container images on `ghcr.io/openchami`.

### Scan Coverage

| Scanner | What It Catches | Scope |
|---------|-----------------|-------|
| **govulncheck** | Known Go vulnerability database (CVEs where vulnerable code is actually called) | All repos with `go.mod` |
| **Trivy FS** | CVEs in dependencies, Dockerfile misconfigurations, embedded secrets | All repos with `go.mod` |
| **Trivy Image** | OS package CVEs, library vulnerabilities in built container images | All images on `ghcr.io/openchami` |
| **CodeQL** | SAST: SQL injection, XSS, auth bypass, hardcoded secrets (via org default setup) | All repos (org-level) |
| **Dependabot** | Known CVEs in dependencies with auto-fix PRs (via org-level setting) | All repos (org-level) |
| **Secret Scanning** | Leaked API keys, tokens, private keys (via org-level setting) | All repos (org-level) |

### Results

All scan results are aggregated at:
**https://github.com/orgs/OpenCHAMI/security/overview**

## Setup

### Prerequisites

1. **Org-level PAT** (`ORG_SCAN_TOKEN`): Create a fine-grained PAT with:
   - `repo` (read) — to checkout all org repos
   - `read:packages` — to pull container images from GHCR
   - Store as an org-level secret: Settings → Secrets → Actions → `ORG_SCAN_TOKEN`

2. **Org security settings** (one-time, by org admin):
   Go to `https://github.com/organizations/OpenCHAMI/settings/security_analysis` and enable:
   - ✅ Dependency graph (all repos)
   - ✅ Dependabot alerts (all repos)
   - ✅ Dependabot security updates (all repos)
   - ✅ Code scanning default setup (all repos)
   - ✅ Secret scanning (all repos)
   - ✅ Secret scanning push protection (all repos)

### Running

- **Automatic**: Runs every Monday at 2am UTC
- **Manual**: Go to Actions → "Org-Wide Security Scan" → "Run workflow"

## Per-Repo Security Workflows

For repositories that need PR-level scanning (block PRs with vulnerabilities), add the per-repo workflow files from the `per-repo-templates/` directory. See the README in that directory for details.

## Architecture

```
Weekly schedule / Manual trigger
        │
        ▼
┌─── discover ───┐
│ List all repos │
│ Classify (Go?) │
└───────┬────────┘
        │
   ┌────┴────┐
   ▼         ▼
govulncheck  discover-images
(all Go      (list GHCR
 repos)       packages)
   │              │
   │         container-scan
   │         (Trivy image
   │          scan each)
   │              │
   └──────┬───────┘
          ▼
   Upload SARIF → GitHub Security
          │
          ▼
   Org Security Overview
   github.com/orgs/OpenCHAMI/security/overview
```
