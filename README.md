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

## Security & Access Control

Vulnerability scan results contain sensitive information (CVE details, exploitable
code paths, package versions). GitHub provides **role-based access controls** to
ensure this data is only visible to authorized personnel.

### Who Can See What

| Data | Visible To | NOT Visible To |
|------|-----------|----------------|
| **Dependabot alerts** | Org owners, repo admins, users with Security Manager role | Contributors, public users |
| **Code scanning alerts (SARIF)** | Org owners, repo admins, Security Managers | Contributors, public users |
| **Secret scanning alerts** | Org owners, repo admins, Security Managers | Contributors, public users |
| **Security Overview dashboard** | Org owners, Security Managers | All other users |
| **Dependabot auto-fix PRs** | Users with repo write access | Read-only contributors (unless repo is public) |

> **Important**: Even for **public repositories**, security alerts (Dependabot,
> code scanning, secret scanning) are **private by default** and only visible to
> users with the appropriate roles listed above. Public users cannot see the
> Security tab alerts.

### Recommended Access Configuration

1. **Create a Security Manager team** in the org:
   - Go to `https://github.com/orgs/OpenCHAMI/teams` → Create team → `security-managers`
   - Add only authorized security personnel
   - Assign the **Security Manager** role at `https://github.com/organizations/OpenCHAMI/settings/security_managers`

2. **Restrict Dependabot PR visibility**:
   - Dependabot PRs reference CVE IDs and affected versions, but do **not** include
     exploit details. The fix PR itself is visible to anyone with repo write access.
   - For sensitive fixes, use **private vulnerability reporting** via GitHub Security
     Advisories (`https://github.com/<repo>/security/advisories/new`)

3. **ORG_SCAN_TOKEN permissions** (least privilege):
   - Use a **fine-grained PAT** (not classic) scoped to the OpenCHAMI org only
   - Grant **read-only** permissions: `contents: read`, `packages: read`
   - Do **not** grant `write` permissions — the scanner only reads code and images
   - Store as an **org-level secret** (not repo-level) to limit exposure
   - Rotate the token on a regular schedule (e.g., every 90 days)

4. **Workflow permissions** (already configured in the workflow files):
   ```yaml
   permissions:
     contents: read          # Read-only checkout
     security-events: write  # Upload SARIF (required by GitHub)
     packages: read          # Pull container images
   ```
   No write access to code, issues, or pull requests is granted.

5. **Audit logging**:
   - All access to security alerts is logged in the org audit log
     (`https://github.com/organizations/OpenCHAMI/settings/audit-log`)
   - Filter by `action:secret_scanning_alert` or `action:code_scanning_alert`

### What Is NOT Exposed Publicly

- Scan results (SARIF uploads) go to the **Security tab**, which is access-controlled
- `govulncheck` output appears only in the **Actions run logs**, visible to users
  with write access to this repo
- No vulnerability details are posted as PR comments or issue bodies
- No scan results are uploaded to external services — everything stays within GitHub

### Dependabot PR Privacy

Dependabot auto-fix PRs are created against the affected repository. For **public
repos**, the PR diff (showing the version bump) is publicly visible, but:
- The PR does **not** contain exploit details or proof-of-concept code
- The underlying **Dependabot alert** (with full CVE details and severity) remains
  private and visible only to repo admins and Security Managers
- If full privacy of the fix is required, use **private forks** and security
  advisories instead of Dependabot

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
