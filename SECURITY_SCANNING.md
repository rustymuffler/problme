# probl.me — Security Scanning Instructions

> **File:** `SECURITY_SCANNING.md`
> **Purpose:** Instructs Claude agents on when and how to run each security tool during development of the probl.me static site.
> **Authority:** Read alongside `DEVELOPMENT_STANDARDS.md` and `AGENTS.md` at the start of every code session.
> **Last updated:** June 2026

---

## Overview

probl.me uses a layered, defense-in-depth security stack — the same philosophy as the Celly project, adapted for a static site. Although probl.me has no database, no authentication, and no user data, the security stack serves two important purposes:

1. **Project protection** — keeps the repository, CI/CD pipeline, and npm dependencies clean
2. **Content marketing** — the security workflow is real and can be written about authentically, providing credible technical content for the blog

Each tool covers a distinct threat category. They are **not redundant** — do not skip a layer because another tool ran.

### The Stack at a Glance

| Layer | Tool | Threat Category | When |
|---|---|---|---|
| 1 | Aikido (MCP plugin) | SAST — code you write, real-time | Every file write/edit |
| 2 | Semgrep CE | SAST — pattern-based rules | Every file write/edit + pre-PR |
| 3 | `/security-review` | Deep logic & integration flaws | On demand / before security-sensitive changes |
| 4 | rl-protect-skills (Claude Code plugin) | Supply chain malware | Before any new npm dependency |
| 5 | Trivy | Dependency CVEs (SCA) | After package installs / CI |
| 6 | Gitleaks | Hardcoded secrets | Pre-commit hook + CI |
| 7 | Checkov | IaC misconfigurations | When GitHub Actions workflows are written |
| 8 | OpenSSF Scorecard | Supply-chain hygiene (pinning, token permissions, dangerous workflow patterns, dependency update tooling) | Weekly + on push to `main` + branch protection rule change |
| 9 | `@stackone/defender` | Prompt injection in externally-fetched content (advisory, not a hard gate) | Before the Research Agent's findings are written to `research-brief.md` |
| 10 | Claude Security plugin (GitHub Action) | Deep logic and integration flaws in a pull request's changes, multi-agent with suggested fixes | On every PR that changes anything besides article content (advisory, see section 11) |

---

## Tool-by-Tool Rules

### 1. Aikido Security — Real-Time SAST

> Configure via Claude Code marketplace: `/plugin marketplace add aikido`

**When to run:**
- Automatically after every file write or significant modification
- After completing any feature that touches: GitHub Actions workflows, API integrations, or third-party script additions

**What it catches:**
- SAST vulnerabilities in TypeScript/JavaScript (XSS, injection, insecure deserialization)
- Hardcoded secrets in generated code
- IaC misconfigurations in GitHub Actions YAML files

**Behavior:**
- If Aikido flags a **BLOCK-severity** finding, stop and fix it before writing more code
- **WARN-severity** findings must be addressed before the session ends
- Do not dismiss findings without understanding them. If a finding appears to be a false positive, annotate with a comment and log it

**Static site note:** Aikido's SSRF checks may flag Astro's content fetching or image optimization calls. These are almost always false positives on a static site — annotate them with an explanation and log in the Accepted Risk section at the bottom of this file.

---

### 2. Semgrep CE — Deterministic SAST Baseline

**Install MCP:** `/plugin marketplace add semgrep/mcp-marketplace`
**Install CLI:** `pip install semgrep`

**When to run:**
- After every file write or edit
- Before any pull request or commit

**Scan modes:**
- Use `"important only"` / `--severity ERROR` during active coding for speed
- Use `"run all"` / `auto` mode before PR merge

**Run locally:**
```bash
# During coding — fast, high-confidence only
semgrep --config auto --severity ERROR .

# Before PR — full ruleset
semgrep --config auto .
```

**probl.me-specific focus areas:**
- XSS in Astro components (`set:html`, unescaped user-controlled strings)
- SSRF if any server-side API calls are added in the future
- Insecure GitHub Actions patterns (third-party actions without pinned versions)

**Suppressing false positives:**
```typescript
// nosemgrep: rule-id — explanation of why this is a false positive
```

---

### 3. `/security-review` — Deep Logic & Integration Review

**Command:** Built into Claude Code, no install required.

**When to run — always run before merging any change that involves:**
- Adding new GitHub Actions workflows or modifying existing ones
- Adding any third-party script or external service integration
- Adding API calls or webhooks (e.g., if a contact form or newsletter signup is added in the future)
- Any significant refactor of the Astro configuration

**What it catches (beyond Semgrep/Aikido):**
- Logic flaws that pattern-matching tools miss
- Supply chain risk in GitHub Actions (untrusted actions, unpinned action versions)
- Privilege escalation via GitHub Actions `permissions`

**Static site context:** For a purely static site, `/security-review` is less critical than for Celly (no auth, no DB), but it becomes important as the site grows and integrations are added.

---

### 4. ReversingLabs rl-protect-skills — Supply Chain Malware

**Plugin:** `ReversingLabs/rl-protect-skills` (Claude Code marketplace plugin)

**When to run — MANDATORY before adding any new npm dependency:**
- Before every `npm install <package>`
- When updating a dependency to a new major version
- When reviewing a PR that adds or updates `package.json` dependencies

**Decision rule:**
- **Do not install any package that RL flags as malicious or compromised**, regardless of how well-known it appears
- For WARN-level findings, assess the specific finding and document the decision in `DECISIONS.md` before proceeding

**What this catches:**
- Active malware injected into legitimate packages
- Maintainer account takeover attacks
- Typosquatting and dependency confusion

**CI job (added 2026-11-18, advisory):** the `rl-protect` job in `.github/workflows/security.yml` runs `reversinglabs/gh-action-rl-protect-scan` (pinned to a full commit SHA) with the `baseline` profile against `package.json`. It is **non-blocking** (`continue-on-error`) because the baseline profile fails any version published within the last few days, which would turn fresh Dependabot PRs red. Read the findings in the run log and job summary. Limits: the CLI rejects `package-lock.json` ("unsupported manifest file"), so only direct dependencies are scanned; it needs the `RL_TOKEN` secret set under both Actions secrets and Dependabot secrets. Revisit making it blocking once a custom profile without the recency rule exists.

---

### 5. Trivy — Dependency CVE Scanning (SCA)

**Install:** See [aquasecurity.github.io/trivy](https://aquasecurity.github.io/trivy/latest/getting-started/installation/)

**When to run:**
- After any `npm install` or lockfile change
- CI: runs on every push and pull request (hard gate)
- Before any significant release

**Run locally:**
```bash
trivy fs . --severity HIGH,CRITICAL
```

**Severity thresholds:**
- **CRITICAL:** Block immediately. Do not proceed until resolved or risk documented.
- **HIGH:** Must be addressed within the current session or next work session.
- **MEDIUM/LOW:** Log and track; address in scheduled dependency maintenance.

**Suppressing false positives:**
```
# .trivyignore
# CVE-2024-XXXXX — false positive; only affects a code path probl.me does not use
CVE-2024-XXXXX
```

---

### 6. Gitleaks — Hardcoded Secrets Detection

**Install:** See [github.com/gitleaks/gitleaks/releases](https://github.com/gitleaks/gitleaks/releases)

**When to run:**
- **Automatically on every commit** via the pre-commit hook (install at `.git/hooks/pre-commit`)
- Manually before any push: `gitleaks detect --source . -v`
- When writing any configuration, environment file, or GitHub Actions YAML that references secrets

**What it catches:**
- API keys, tokens, and passwords accidentally written to source files
- Secrets in config files, comments, or GitHub Actions YAML

**Rules:**
- **Never write API keys or tokens directly into source files** — always use `process.env.MY_SECRET` or GitHub Secrets
- In examples or docs, use obviously fake placeholders: `ghp_XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX`
- `.env*` files must be in `.gitignore` — verify before first commit

**Pre-commit hook install:**
```bash
# Create the hook
cat > .git/hooks/pre-commit << 'EOF'
#!/bin/sh
gitleaks protect --staged --redact -v
EOF
chmod +x .git/hooks/pre-commit
```

**Never bypass with `git commit --no-verify`** without Richard's explicit approval.

---

### 7. Checkov — Infrastructure-as-Code Security

**Install:** `pip install checkov`

**When to run — whenever you write or modify:**
- `.github/workflows/` — GitHub Actions workflows (high priority — all CI/CD lives here)
- `Dockerfile` or `docker-compose.yml` (if ever added)

**Run locally:**
```bash
# GitHub Actions workflows
checkov -d .github/ --quiet

# All IaC
checkov -d . --quiet
```

**probl.me-specific focus:**
- GitHub Actions workflow security is the primary concern. Every workflow must be scanned.
- Use `permissions: read-all` at the workflow level and only escalate permissions for the specific job that needs them (e.g., `pages: write` only for the deploy job).

**Correction (2026-07-12):** an earlier version of this section claimed Checkov enforces SHA-pinning of third-party Actions (`uses: actions/checkout@v4` is a tag and can be compromised; the pinned SHA form is required). That was inaccurate. Checkov's actual GitHub Actions checks (`CKV_GHA_1`–`CKV_GHA_7`, `CKV2_GHA_1`) cover unsecure commands, shell injection, curl-with-secrets, netcat usage, cosign attestation, and build parameter isolation, none of them check SHA-pinning. There is an open, stale, never-shipped Checkov feature request for this exact check ([bridgecrewio/checkov#7057](https://github.com/bridgecrewio/checkov/issues/7057)). All Actions in this repo are still pinned to a full commit SHA, that practice is real and verified, it just isn't enforced by Checkov. See Section 8 (OpenSSF Scorecard) for the tool that actually checks this.

**Suppressing false positives:**
```yaml
# checkov:skip=CKV_GHA_1 — reason why this is acceptable
```

---

### 8. OpenSSF Scorecard — Supply-Chain Hygiene

**Workflow:** `.github/workflows/scorecard.yml`

**When to run:**
- Automatically: weekly (Saturdays), on every push to `main`, and on branch protection rule changes
- No local install needed for CI; can be run locally via the official Docker image for ad hoc checks: `docker run --rm -e GITHUB_AUTH_TOKEN="$(gh auth token)" gcr.io/openssf/scorecard:stable --repo=github.com/rustymuffler/problme --format=json`

**What it catches (that other tools in this stack don't):**
- Whether third-party Actions are actually pinned to a commit SHA (Checkov does not check this, see the correction in Section 7)
- Branch protection status, token permission scoping, dangerous workflow patterns, whether a dependency update tool is present, and several other supply-chain hygiene signals across ~18 checks total

**Results handling:** results are uploaded as SARIF to this repo's own Security tab (code scanning alerts) only. `publish_results` is set to `false`, results are **not** published to the public OpenSSF/deps.dev database or exposed as a public badge. This was a deliberate choice (2026-07-12): several Scorecard checks (Code-Review, Contributors, CII-Best-Practices, Fuzzing) score near-zero for a solo-maintainer static site for structural reasons unrelated to actual risk, and publishing before the genuinely actionable gaps are addressed would be a misleading public signal. See `SCORECARD_IMPROVEMENTS.md` for the current score breakdown and what's actually worth fixing before flipping `publish_results` to `true`.

**Static site context:** this is the tool that actually validates the SHA-pinning practice this repo already follows. It complements Checkov (which covers different IaC concerns) rather than replacing it, consistent with the "not redundant" philosophy at the top of this document.

---

### 9. `@stackone/defender` — Prompt Injection in Fetched Content

**Package:** `@stackone/defender` (npm, devDependency), plus its optional peer dependencies `@huggingface/transformers`, `onnxruntime-node`, `fasttext.wasm` — all three are required for the ML classification tier to actually run; without them the tool silently degrades to pattern-matching only. Added 2026-07-16, see Decision 13 in `DECISIONS.md` for why this tool specifically, and why two other well-known options (LLM Guard, Rebuff) were ruled out (both archived/dead).

**When to run:**
- After the Research Agent returns its findings, before that text is written to `research-brief.md` — this is the trust boundary established in Decision 12

**Run locally:**
```bash
node scripts/scan-untrusted-content.mjs <file> [sourceLabel]
```

**What it catches:**
- Tier 1 (~1ms, pattern-based): hidden role markers (`SYSTEM:`, `<system>`), instruction-override phrasing, encoded payloads, structural anomalies
- Tier 2 (~10ms, ML classifier): sentence-level risk scoring, F1 ≈ 0.91 per the vendor's published benchmark

**Advisory, not a hard gate:** the script always exits 0 and prints the full result; it never blocks the pipeline on its own (`blockHighRisk: false`). Tier 3 (an LLM adjudicator for ambiguous Tier-2 scores) is not wired up, since it requires supplying our own LLM classifier callback. Without it, a "high"/"critical" risk level from Tier 2 alone, with zero Tier 1 detections, is a weak signal — **verified during setup**: it false-positived on this repo's own already-published, human-reviewed `pin-github-actions-dependabot/research-brief.md`, flagging a sentence that was just discussing Checkov policy check IDs. Treat a Tier 1 pattern detection as a strong signal worth stopping for. Treat a Tier-2-only "high"/"critical" as a prompt to read the flagged sentence yourself, not an automatic block.

**probl.me-specific focus:**
- This tool only runs against content the Research Agent fetches for content-pipeline articles. It has no role in the code security stack (layers 1-8 above).

**Suppressing false positives:**
There's no suppression file — this is advisory output reviewed inline by whoever runs the pipeline (currently: the orchestrating Claude Code session, escalating to Richard if a flag can't be resolved as a false positive).

---

### 10. Content Pipeline Workflows (GitHub Actions)

The content pipeline runs a model with a subscription token on a public repository, so its workflows (`pipeline.yml`, `draft.yml`, `.github/pipeline/*`) are security-sensitive code. Any change to them goes through the code workflow with the full scan stack, Checkov, and an independent security review.

| Control | How |
|---|---|
| Who can start it | Owner-only gate on the issue author and the event sender, checked at the caller and again in every job of the reusable workflow |
| What the model sees | A thread file built from the owner's comments and the workflow's own marked comments; everyone else is dropped |
| What the model can do | Path-scoped file read and write only; no shell, no GitHub tools; `/proc`, `/etc`, `.git` and `.github` denied; the research job alone has web tools and a read-only token |
| Untrusted content | Research output is sanitised (HTML, images, hidden and control characters), credential-scanned and run through `scripts/scan-untrusted-content.mjs`; a detection or a scan failure stops the pipeline |
| What reaches the build | Drafts must pass the lint: only the Callout component, no expressions, scripts or event handlers; links only to hosts in the research brief |
| Commits and PRs | Plain steps validate the file list, then commit from a pristine repository with hooks disabled |
| Merge | Richard only; `main` requires PRs and eleven checks, no bypass |
| Repository settings | See DECISIONS.md Decision 18 |

Open items: the injection scanner's behaviour on the Actions runner is unproven until the full test run.

---

### 11. Claude Security Plugin — PR Review (GitHub Action)

**Status: drafted, not live (Decision 20).** It does nothing until the setup steps below are done and the PR that adds it has had an independent review.

**What it is:** `.github/workflows/claude-security.yml` runs Anthropic's Claude Security plugin on pull requests. A multi-agent scan reads the PR's changes, posts one review comment (never an approval or request for changes), and a second job later posts suggested fixes you can commit. It targets what the pattern-based tools (Semgrep, Checkov) miss: logic and integration flaws, for example a workflow that hands a write token to a job that reads untrusted text. It is the automated form of layer 3 (`/security-review`), aimed at the pipeline's own security-sensitive code (section 10).

**Scope:** a `scope` job skips the paid scan when a PR changes only article content (`src/content/posts/<slug>/` and `public/assets/posts/<slug>/`, content file types only). Those PRs already face the content lint, the path guard and the review agents. Anything unexpected scans: a fork, an empty diff, a script inside an article folder, a code file renamed into one. The classifier is inline in the workflow so a PR cannot change the rule that decides whether it is scanned.

**One-time setup (Richard):**

1. Create a **standalone workspace** in the Claude Console for this job alone, with a **monthly spend limit**, and an API key **scoped to that workspace** (an unscoped key fails with HTTP 400). Save it as the repository secret `ANTHROPIC_API_KEY`. The job cannot use a Claude subscription token, so this is a separate bill from the content pipeline's quota. Federation (no stored secret) is the guide's recommended upgrade.
2. Add `anthropics/claude-plugins-official@*` to the Allowed Actions list (Decision 18). Its nested actions are `anthropics/claude-code-action` and `actions/upload-artifact`, both already allowed; full-SHA pinning is already required.
3. Leave "Send write tokens to workflows from pull requests" and "Send secrets to workflows from pull requests" **off**, and keep fork PR approval at "all external contributors".

**Rules that must hold** (from the plugin's CI guide):

- Pinned to a full commit (v0.13.0). It runs with `sudo` and nothing warns of a newer release, so check the plugin's page when bumping and treat a bump like any dependency change.
- No unrelated steps or jobs in this workflow. No `pull_request_target`, `uses: ./...`, `services:`, merge queue or push trigger. Every checkout sets `persist-credentials: false`.
- Fork PRs fail the scan by default. Never set `dangerously_scan_external_branches`.
- Do not skip the scan job for any other reason on fork branches: a skipped job counts as passing.

**Known limits:**

- **Public repository.** A review comment, job summary or report artifact can disclose a live vulnerability. Findings on an unmerged PR are low risk, but a finding in code already on `main` could be posted publicly. A whole-repository scheduled scan is therefore deliberately **not** included (its report goes to the public job summary and can take hours). Scan `main` locally with `/claude-security` instead.
- **Dependabot PRs and draft PRs pass with no scan.** Review dependency bumps by hand (Trivy, rl-protect and the infra-only PR rule still apply). Draft PRs are scanned when marked ready for review.
- **Model-set severity.** Severity and confidence are set by agents and can change between runs. A clean review is not proof of absence. It supplements the other layers, it does not replace them.
- **Secrets in code.** Masking in comments is a model's best effort. Gitleaks remains the secrets control.

**Promotion to a required check:** run it advisory first and record the false-positive rate here. Then add the `Claude Security scan` check to the `Main` ruleset (a twelfth check). The guide's cautions apply: keep `schedule:` and `workflow_dispatch:` out of this workflow, do not re-run an older run after a base-branch change, and run only one copy of the job per PR. Update Decision 18 and the "eleven checks" references (AGENTS.md, section 10, Decision 18) in the same PR.

---

## Scanning Triggers — Quick Reference

```
Writing or editing code?
  → Run: Aikido (auto, once configured) + Semgrep (auto)

Adding or updating a dependency?
  → Run: rl-protect-scan FIRST — malware check
  → Then: npm install (only after rl-protect passes)
  → Then: Trivy — CVE check

Writing or modifying .github/workflows/?
  → Run: Checkov immediately
  → Run: /security-review before merging

Committing code?
  → Gitleaks fires automatically via pre-commit hook

Before any PR merge?
  → Semgrep (full / auto mode) + Trivy + Gitleaks confirmation
  → Checkov if .github/ files changed

Content pipeline PR touches site code (not just src/content/posts/)?
  → Run: Aikido + Semgrep on the changed files before the PR opens
  → Applies even to minor-looking changes (e.g. a CSS fix) — see Decision 12

Research Agent returns fetched content?
  → Run: node scripts/scan-untrusted-content.mjs before writing research-brief.md
  → Advisory — review the result yourself, see Section 9 above
```

---

## CI/CD Integration

Security scans run as GitHub Actions on every push and pull request.

```yaml
name: Security

on: [push, pull_request]

jobs:
  gitleaks:
    name: Gitleaks — Secrets Scan
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - name: Run Gitleaks
        uses: gitleaks/gitleaks-action@v2
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}

  semgrep:
    name: Semgrep — SAST
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@v4
      - name: Run Semgrep
        uses: semgrep/semgrep-action@v1
        with:
          config: auto
        env:
          SEMGREP_APP_TOKEN: ${{ secrets.SEMGREP_APP_TOKEN }}

  trivy:
    name: Trivy — Dependency CVE Scan
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@v4
      - name: Run Trivy filesystem scan
        uses: aquasecurity/trivy-action@0.31.0
        with:
          scan-type: 'fs'
          scan-ref: '.'
          severity: 'HIGH,CRITICAL'
          exit-code: '1'
          ignore-unfixed: false

  checkov:
    name: Checkov — IaC Scan
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@v4
      - name: Get changed files
        id: changed-files
        uses: tj-actions/changed-files@v44
        with:
          files: |
            .github/**
            Dockerfile
      - name: Run Checkov
        if: steps.changed-files.outputs.any_changed == 'true'
        uses: bridgecrewio/checkov-action@v12
        with:
          directory: .
          quiet: true
          soft_fail: false
```

---

## Handling Findings

### Severity Decision Matrix

| Severity | Aikido / Semgrep | Trivy / Checkov | Action |
|---|---|---|---|
| BLOCK / CRITICAL | Stop. Fix before writing more code. | Block. Fix immediately. | Mandatory fix before merge |
| WARN / HIGH | Fix before the session ends. | Fix within the next work session. | Required fix |
| INFO / MEDIUM | Log and review at session end. | Track in backlog. | Scheduled fix |
| LOW | Note for future maintenance. | Note for future maintenance. | Optional |

### Suppressing False Positives

All suppressions require a comment explaining why the finding is a false positive. Suppressions without explanations will be rejected in code review.

| Tool | Suppression method |
|---|---|
| Gitleaks | Add allowlist entry to `.gitleaks.toml` with explanation |
| Semgrep | Inline `// nosemgrep: rule-id — explanation` |
| Trivy | Add CVE ID to `.trivyignore` with comment |
| Checkov | Inline `# checkov:skip=CKV_... — explanation` |
| Aikido | Annotate with comment explaining why + log in Accepted Risk table below |

---

## Accepted Risk Log

Findings reviewed and accepted as out-of-scope or not actionable for a static site. Each entry requires a reason and compensating controls.

| Date | Tool | Finding | Severity | Reason | Compensating Controls |
|---|---|---|---|---|---|
| 2026-06-24 | Gitleaks | `linkedin-client-id` match on `richardmuffler` in commit `204e4aca` (`_config.yml`, 2019 Jekyll era) | WARN | False positive. `richardmuffler` is a public LinkedIn profile handle, not a secret client ID. The file is no longer in the working tree and pre-dates the Astro project. | Suppressed in `.gitleaks.toml` allowlist with explanation. No real secret exposed. |
| 2026-06-24 | rl-protect-skills | npm install performed without rl-protect-scan (tool not yet configured) | INFO | rl-protect-skills was not yet installed in this first code session. Packages installed: `astro@7.0.2`, `@astrojs/mdx@7.0.0`, `tailwindcss@4.1.x`, `@tailwindcss/vite@4.1.x` — all official, well-known packages from trusted maintainers. | npm audit run immediately after install: 0 vulnerabilities. Trivy scan required before next dependency change. rl-protect-skills must be configured before any additional packages are installed. |
| 2026-06-24 | rl-protect-skills | `yargs@17.7.3` GOVERNANCE FAIL — version published 6 days ago (recency gate) | GOVERNANCE | Transitive dependency of `@astrojs/check@0.9.9`. All seven security checks passed (no malware, no tampering, no CVEs, no secrets). `yargs` is a top-50 npm package (~50M weekly downloads). The FAIL is the recency gate only. Richard explicitly acknowledged and approved the install. | Dev-only toolchain dependency — not shipped to users. Will re-scan in ~2 weeks; recency gate will clear automatically once the package has been out long enough. |
| 2026-06-24 | npm audit | `yaml@2.0.0-2.8.2` Stack Overflow via deeply nested YAML collections (GHSA-48c2-rrv3-qjmp) — 5 MODERATE findings in the `yaml → yaml-language-server → volar-service-yaml → @astrojs/language-server → @astrojs/check` chain | MODERATE | Dev-only type-checking tool. No user-controlled YAML flows through `@astrojs/check` — the tool consumes only project source files. Attack surface is zero in normal use. The npm-suggested fix (`--force`) would downgrade to `@astrojs/check@0.9.2`, which is a breaking change and not worth it for a MODERATE in a dev tool. | Track in scheduled dependency maintenance. Re-evaluate if `@astrojs/check` releases a non-breaking patch that resolves the chain. |
| 2026-06-25 | rl-protect-skills | `@playwright/test@1.61.1`, `@axe-core/playwright@4.12.1`, `playwright-core@1.61.1`, `playwright@1.61.1` GOVERNANCE FAIL — all versions published 1 day ago (recency gate) | GOVERNANCE | Transitive cluster: `@playwright/test` and `@axe-core/playwright` both pull `playwright-core@1.61.1`. All seven security checks passed on every package — no malware, no tampering, no CVEs, no secrets. Playwright is a Microsoft-maintained testing framework (top-100 npm, ~25M weekly downloads). Installed prior stable versions (`@playwright/test@1.61.0`, `@axe-core/playwright@4.11.3`) to minimize exposure; `playwright-core@1.61.1` pulled in transitively by `@axe-core/playwright@4.11.3`. Richard explicitly acknowledged and approved. | Dev-only test tooling — never shipped to users, runs only in CI. Recency gate will clear automatically within the standard window. |
| 2026-06-25 | rl-protect-skills | `@lhci/cli@0.15.1` — 1 HIGH severity vulnerability; `debug@4.4.3` — 1 component with malware history (historical, not active in 4.4.3); `tmp@0.1.0` — 1 LOW vulnerability; `uuid@8.3.2` — 1 MEDIUM vulnerability | WARN | All four are transitive dependencies of `@lhci/cli`. No FAILs in the scan — WARNs only. `debug@4.4.3` passes the malware check cleanly; the "malware history" flag refers to a past compromised version, not 4.4.3. All packages are dev-only CI tools with zero production attack surface. Richard explicitly acknowledged and approved. | Dev-only tooling. Monitor for `@lhci/cli` patch releases that resolve the HIGH finding. Re-scan on next dependency update session. |
| 2026-06-26 | rl-protect-skills | `@astrojs/rss@4.0.18` — WARN: 1 undesirable develop dependency | GOVERNANCE | Official Astro RSS integration. All 7 security checks passed (no malware, no tampering, no CVEs, no secrets). WARN is the dev-dependency governance gate only. All 3 transitive deps (piccolore, fast-xml-parser, zod) pass cleanly. Richard explicitly acknowledged and approved. | Production dependency — ships to users as RSS feed generation. Risk is negligible: governance gate flags a dev dep in the package, not a runtime issue. |
| 2026-06-26 | rl-protect-skills | `@astrojs/sitemap@3.7.3` — WARN: 1 undesirable develop dependency | GOVERNANCE | Official Astro sitemap integration. All 7 security checks passed (no malware, no tampering, no CVEs, no secrets). WARN is the dev-dependency governance gate only. All 3 transitive deps (stream-replace-string, sitemap, zod) pass cleanly. Richard explicitly acknowledged and approved. | Production dependency — ships to users as sitemap generation. Risk is negligible: governance gate flags a dev dep in the package, not a runtime issue. |
| 2026-06-25 | Semgrep | 8 findings in `design_handoff_blog_site/support.js`: 4× `wildcard-postmessage-configuration` (BLOCKING), 1× `prototype-pollution-loop` (BLOCKING), 1× `insufficient-postmessage-origin-validation` (BLOCKING), 2× `unsafe-formatstring` (BLOCKING) | BLOCKING (in vendor file) | `design_handoff_blog_site/` is a Claude Design handoff package — static design-preview HTML files with a custom rendering runtime (`support.js`). This directory is not compiled into the Astro build (`astro.config.mjs` only processes `src/`), is not deployed to production, and is not importable from any `src/` file. All 8 findings are in the preview runtime's internal IPC and logging code. Semgrep scan of `src/` and `.github/` returned 0 findings. | `design_handoff_blog_site/` could be added to a `.semgrepignore` file to suppress these in future CI runs. Add `.semgrepignore` ignoring `design_handoff_blog_site/` before next code session to keep CI output clean. |
| 2026-07-16 | rl-protect-skills | `onnxruntime-node@1.27.0` (transitive dep of `@stackone/defender`) — 2 debugging symbols found, 2 reduced-effectiveness mitigations, 1 suspicious application behavior | WARN | Native compiled binary (Microsoft's ONNX Runtime Node bindings) bundled for local ML inference. All 13 explicit policy checks passed; 0 vulnerabilities, 0 malware, 0 tampering evidence beyond the generic "suspicious behavior" flag common to compiled native addons. Same class of finding already accepted for Playwright's native binaries in this log. Richard explicitly acknowledged and approved. | Dev-only content-pipeline tooling — never shipped to the static site output. |
| 2026-07-16 | rl-protect-skills | `tar@7.5.20` (transitive dep of `onnxruntime-node@1.21.0`, pinned to match `@huggingface/transformers`'s exact peer requirement) GOVERNANCE FAIL — version published 5 days ago (recency gate) | GOVERNANCE | All six substantive checks passed (no malware, no tampering, no CVEs, no secrets, no license issues, no hardening issues). The FAIL is the recency gate only, same pattern as the `yargs` and `@playwright/test` entries above. Richard explicitly acknowledged and approved. | Dev-only content-pipeline tooling — never shipped to the static site output. Recency gate will clear automatically. |
| 2026-07-22 | rl-protect-skills | `fast-xml-parser@5.10.1` (fix for CVE-2026-59869-adjacent Trivy HIGH finding on the previously-installed `5.9.3`, transitive dep of `@astrojs/rss@4.0.19`) GOVERNANCE FAIL — version published 6 days ago (recency gate); transitive deps `xml-naming@0.3.0` and `is-unsafe@2.0.0` also FAIL the same recency gate | GOVERNANCE | All six substantive checks passed on every package (no malware, no tampering, no CVEs, no secrets, no license issues, no hardening issues). The FAIL is the recency gate only, same pattern as `yargs`, `@playwright/test`, and `tar` above. The two transitive deps flagged (`xml-naming`, `is-unsafe`) are already present under the currently-installed `5.9.3` with identical governance flags, so this override introduces no new dependency, only a version bump of ones already in the tree. Applied alongside clean, non-blocked bumps of `sharp@0.35.0` and `svgo@4.0.2` (also Trivy HIGH fixes) in the same change. Richard explicitly acknowledged and approved. | Production dependency — `fast-xml-parser` ships as part of `@astrojs/rss`'s feed generation. Risk is negligible: governance gate flags recency only, not a real finding, and the flagged transitive deps were already in the tree pre-bump. Recency gate will clear automatically. |
| 2026-08-17 | rl-protect-skills | `puppeteer-core@25.7.0` GOVERNANCE FAIL — version published 3 days ago (recency gate); `@puppeteer/browsers@3.2.0` GOVERNANCE FAIL — version published 5 days ago (recency gate); fix for GHSA-jmr9-qjv8-65gv / CVE-2026-56876 (HIGH, extract-zip symlink path traversal, GitHub Dependabot alert #92) | GOVERNANCE | `extract-zip` is a transitive dep of `@lhci/cli` → `lighthouse@12.6.1` → `puppeteer-core` → `@puppeteer/browsers`, has no patched release (last commit 2021, package effectively abandoned), and is only reachable at all if `@puppeteer/browsers` needs to download and extract its own Chromium build (`chrome-launcher` finds system Chrome first in this project's actual usage, so the vulnerable code path was likely never hit in practice — but the vulnerable package was still present in the tree). Fix: `overrides` forces `puppeteer-core` to `25.7.0`, which pulls `@puppeteer/browsers@3.2.0` — a version that dropped `extract-zip` entirely for a different extraction library, `modern-tar@0.8.4` (scanned clean, full APPROVE). Both new packages pass every substantive check (no malware, no tampering beyond the note below, no CVEs, no secrets, no license issues, no hardening issues); the FAILs are the recency gate only, same pattern as `yargs`/`@playwright/test`/`tar`/`fast-xml-parser` above. Both also roll up a WARN for "1 component with malware history," which traces to `debug@4.4.3` — already the resolved top-level `debug` version in this project before this fix (not newly introduced), and the identical finding already logged and accepted in this table on 2026-06-25 for the same package/version. The one real compatibility risk (`lighthouse@12.6.1` declares `puppeteer-core: ^24.10.0`, so this override goes outside its declared range) was verified empirically, not assumed: a full local Lighthouse audit ran end-to-end successfully via `lhci collect`, and the actual `@puppeteer/browsers`-driven Chrome download/extraction path (the literal code that replaced `extract-zip`) was exercised directly and confirmed working — a real Chrome build was downloaded and extracted correctly. An independent second review (per the Infra-only PR rule in `AGENTS.md`) re-ran all of the above from scratch and confirmed every claim. Richard explicitly acknowledged and approved. | Dev-only tooling (`npm run test:lhci`, `.github/workflows/lighthouse.yml`) — never shipped to the static site output. `npm audit` reports 0 vulnerabilities after the fix; `extract-zip` confirmed fully removed from the dependency tree. Recency gates on `puppeteer-core`/`@puppeteer/browsers` will clear automatically. |

---

## What These Tools Do NOT Cover

Gaps to be aware of:

- **DAST (Dynamic testing):** No tools test the running site dynamically. For a static site this is a minimal risk, but if dynamic features are added (forms, API calls), OWASP ZAP should be considered.
- **Content security:** These tools do not validate article accuracy, copyright compliance, or content policy. That is the responsibility of the human review step (Richard's PR review).
- **Runtime protection:** All tools here are pre-deploy. If the site grows to include server-side functionality, runtime monitoring should be added.

---

## Setup Status

| Tool | Status |
|---|---|
| Aikido | ✅ Operational 2026-06-26 — installed via `/plugin install aikido@claude-plugins-official`; authenticated via `/aikido:setup`. Account-level — active across all Claude Code projects. |
| Semgrep | ✅ Operational 2026-06-25 — installed via pip (`semgrep@1.168.0`); full `auto` scan run on `feat/astro-foundation` pre-PR: 0 findings in `src/` and `.github/`; 8 findings in `design_handoff_blog_site/support.js` (vendor design-preview runtime, not shipped to production — see Semgrep note in Accepted Risk) |
| rl-protect-skills | ✅ Operational 2026-06-24 — used to scan `@astrojs/check@0.9.9` + `typescript@6.0.3` before install; one GOVERNANCE FAIL acknowledged by Richard (see Accepted Risk Log) |
| Gitleaks (pre-commit) | ✅ Installed 2026-06-24 — `.git/hooks/pre-commit` using Gitleaks 8.30.1; `.gitleaks.toml` with allowlist |
| Trivy | ✅ Operational 2026-06-25 — installed via winget (`trivy@0.71.2`); filesystem scan of `feat/astro-foundation` at HIGH,CRITICAL: 0 vulnerabilities found in `package-lock.json` (dev deps excluded by default) |
| Checkov | ✅ Operational 2026-06-25 — installed via pip; run on `.github/workflows/` for `feat/astro-foundation` pre-PR: 180 checks passed, 0 failed (re-verified this session); 200 checks passed, 0 failed after `scorecard.yml` added 2026-07-12 |
| OpenSSF Scorecard | ✅ Operational 2026-07-12 — `.github/workflows/scorecard.yml` added, weekly + push-to-main + branch-protection-rule triggers, results private (`publish_results: false`). Initial live score: 6.1/10 — see `SCORECARD_IMPROVEMENTS.md` |
| `@stackone/defender` | ✅ Operational 2026-07-16 — installed via npm (`0.7.2`) with ML peer deps pinned (`@huggingface/transformers@^3.0.0`, `onnxruntime-node@1.21.0`, `fasttext.wasm@^1.0.0`); `scripts/scan-untrusted-content.mjs` tested against a real file, both tiers confirmed running (Tier 2 latency ~1.4s on a full research brief). Advisory only, `blockHighRisk: false` — see Section 9 and Decision 13 |

Update this table as tools are configured during setup.

---

## Maintaining This File

Update this file when:
- A new tool is added to or removed from the probl.me security stack
- A tool is successfully configured (update the status table)
- The tech stack changes in ways that affect threat categories (e.g., a server-side feature is added)

---

*Last updated: June 2026 — Collaboratively defined by Richard and Claude (Cowork).*
