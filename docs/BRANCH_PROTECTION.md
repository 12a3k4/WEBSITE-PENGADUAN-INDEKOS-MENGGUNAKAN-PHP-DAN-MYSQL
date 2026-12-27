# Layer 3 Setup — GitHub Repository Rulesets & Quality Gates

Local Git hooks (`.githooks/`) are **Layer 2** early feedback only (bypassable via `--no-verify`). **Layer 3** on GitHub enforces branch protection, required CI checks, and human PR gates at the server level via **GitHub Repository Rulesets** (`Settings -> Rules -> Rulesets`).

---

## 1. Active Repository Rulesets (`main` & `dev`)

Both protected branches (`main` and lowercase `dev`) use dedicated active Repository Rulesets with **`bypass_actors: []`** (even repository admins cannot bypass direct-push/force-push blocks):

| Setting | `Protect main (Production)` | `Protect dev (Development)` |
| :--- | :---: | :---: |
| **Target Ref** | `refs/heads/main` | `refs/heads/dev` |
| **Enforcement & Bypass** | `active` · `bypass_actors: []` | `active` · `bypass_actors: []` |
| **Block Deletion & Force-Push** | Enabled (`deletion`, `non_fast_forward`) | Enabled (`deletion`, `non_fast_forward`) |
| **Require Pull Request** | Enabled · `dismiss_stale_reviews_on_push: true` · `required_review_thread_resolution: true` | Enabled · `dismiss_stale_reviews_on_push: true` · `required_review_thread_resolution: true` |
| **Required Approvals** | **Solo Mode:** `0` · **Team Mode:** `>= 1` | **Solo Mode:** `0` · **Team Mode:** `>= 1` |
| **Required Status Checks (`strict: true`)** | All 6 CI jobs below | All 6 CI jobs below |

### Required CI Status Checks (6/6)
1. `Governance & Branch Policy` *(branch flow, PR title + commits Conventional Commits v1.0.0, `.env`/key guard)*
2. `PHP 8.2 Lint & Tests`
3. `Secret Scan (Gitleaks)`
4. `SAST Security Scan (Semgrep)`
5. `Container Build & Trivy Scan`
6. `Node Audit & Mandatory Playwright E2E`

---

## 2. Solo Mode vs. Team Mode (Important Upgrade Trigger)

- **Solo Mode (Current — single owner `@12a3k4`):** GitHub does not allow a PR author to approve their own Pull Request. Keeping `required_approving_review_count: 0` with `bypass_actors: []` still strictly blocks all direct pushes, force-pushes, deletions, and failing CI checks while preventing solo merge deadlock. Stage 5 still executes in a fresh context (new session/subagent) before manual Stage 6 merge.
- **Team Mode Upgrade Trigger:** Immediately increase `required_approving_review_count` from `0` to `>= 1` on **both** `Protect main (Production)` and `Protect dev (Development)` as soon as a second human collaborator is added to the repository. Automated bots/reviewers must **never** approve or merge on behalf of humans.

---

## 3. Public vs. Private Repository Plan Requirement

- **GitHub Actions CI** works on both Public and Private repositories (GitHub Free includes 2,000 private runner minutes/month).
- **Server-Side Rulesets & Branch Protection on Private personal repositories require GitHub Pro** (or GitHub Team/Enterprise on an Organization). On a **GitHub Free** personal account, switching a repository from Public to Private **disables Layer 3 server-side Rulesets enforcement** (Layer 1 `AGENTS.md`/skills, Layer 2 `.githooks`, and GitHub Actions workflow runs remain active, but GitHub will no longer hard-block direct pushes or merges on the server).

---

## 4. Release, Hotfix & Additional Risk-Based Gates (L / XL)

- **Release (`dev` -> `main`):** Manual PR from `dev` to `main` (enforced by `Governance & Branch Policy`). Treat **Merge != Production Deployment**; create `vX.Y.Z` tags manually after release readiness & backup verification.
- **Hotfix (`<PIC>_hotfix-<slug>` -> `main`):** Approved PR to `main` + **mandatory back-merge** `main` -> `dev`.
- **Additional L/XL & Pre-Release Gates:** Run **DAST (OWASP ZAP)**, **SCA (OWASP Dependency-Check / Composer Audit)**, and **Performance (k6)** on staging before major releases.

---

## 5. Historical Secret Rotation Notice

Commit `af5ec3c` on `main` historically stored database credentials (`sql12.freesqldatabase.com` / `sql12721715`) inside `api/koneksi.php`. Ensure those legacy external database credentials have been rotated or decommissioned, and never re-introduce hardcoded credentials.
