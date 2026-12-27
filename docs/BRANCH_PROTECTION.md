# Layer 3 Setup — GitHub Branch Protection & Quality Gates

Local Git hooks (`.githooks/`) are **Layer 2** early feedback only (developers can bypass them with `--no-verify`). **Layer 3** on GitHub enforces branch protection, required CI checks, and human PR approvals at the server level.

---

## 1. One-Time Bootstrap Push (Run Manually by Human PIC)

After reviewing the local branches created in this repository:

```bash
# 1) Push clean 'dev' branch matching 'origin/main' (one-time bootstrap allowed by pre-push hook)
git push -u origin dev

# 2) Push the governance setup branch and open a PR into 'dev'
git push -u origin Ali_setup-ai-governance
```

---

## 2. Configure GitHub Branch Protection Rules (Both `main` and `dev`)

Open GitHub -> **Settings -> Branches -> Add branch protection rule** (or **Rules -> Rulesets**):

### Rule A — `dev` (Active Development Integration)
- **Branch name pattern:** `dev`
- [x] **Require a pull request before merging**
  - [x] Require approvals (`1` minimum — Human PIC / Reviewer; bots never approve)
  - [x] Dismiss stale pull request approvals when new commits are pushed
- [x] **Require status checks to pass before merging**
  - [x] Require branches to be up to date before merging
  - Required checks (appear after first CI run):
    - `Governance & Branch Policy`
    - `PHP 8.2 Lint & Tests`
    - `Secret Scan (Gitleaks)`
    - `SAST Security Scan (Semgrep)`
    - `Container Build & Trivy Scan`
    - `Node Audit & Mandatory Playwright E2E`
- [x] **Require conversation resolution before merging**
- [x] **Do not allow bypassing the above settings** (include administrators)
- [x] **Block force pushes** & **Block deletions**

### Rule B — `main` (Production / Release Code Only)
- **Branch name pattern:** `main`
- Enable **all** protections from `dev` above, plus:
  - Only accept PRs from `dev` (release) or `<PIC>_hotfix-<slug>` (enforced automatically by the `Governance & Branch Policy` CI check).
  - Treat **Merge** and **Production Deployment** as separate activities; tag releases (`vX.Y.Z`) manually after release readiness & backup verification.
  - After any hotfix PR is merged into `main`, perform the **mandatory back-merge** `main` -> `dev`.

---

## 3. Additional Risk-Based Layer 3 Gates (L / XL & Pre-Release)

Per the 11 CI/CD Quality Gates specification, add/run these risk-based gates on staging/pre-release for **L / XL** or **Risk Override** changes:
- **DAST (OWASP ZAP):** Runtime web/API vulnerability scan against staging/Docker deployment.
- **SCA (OWASP Dependency-Check / Composer Audit):** Third-party PHP/JS dependency CVE scan once `composer.json` / `package-lock.json` dependencies are added.
- **Performance (k6):** Load, scale, and stability verification before major releases.

---

## 4. Historical Secret Rotation Notice

Commit `af5ec3c` on `main` historically stored database credentials (`sql12.freesqldatabase.com` / `sql12721715`) inside `api/koneksi.php`. Ensure those legacy external database credentials have been rotated or decommissioned, and never re-introduce hardcoded credentials.
