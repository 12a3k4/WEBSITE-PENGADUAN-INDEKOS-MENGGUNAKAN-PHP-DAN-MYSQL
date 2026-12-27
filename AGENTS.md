# Repository AI Engineering Constitution (`AGENTS.md`)

> Authoritative Layer 1 ruleset for **Website Pengaduan Indekos (PHP & MySQL)**, adapted from the *AI Development Rules & Skill Playbook (HTID v2.0)*.
> Keep this file lean: activate **only** skills relevant to this repository's actual stack.

## 1. Repository Profile & Active Stack

- **Backend:** PHP 8.2 (procedural + `mysqli`), Apache (`Dockerfile`) / Vercel PHP runtime (`vercel.json`).
- **Database:** MySQL / MariaDB 10.11 (`api/layanan_pengaduan.sql` — tables `laporan`, `login`).
- **Frontend:** Server-rendered HTML5, Bootstrap 5 (CDN), Bootstrap Icons, CSS/JS inside `api/*.php`.
- **DevOps / Hosting:** Docker (`Dockerfile`, `docker-compose.yml`), GitHub (`origin`), GitHub Actions (`.github/workflows/ci.yml`).
- **Default Human PIC:** `Ali` (always confirm/ask Human PIC at Stage 1 of every new task; **AI is NEVER `<PIC>`**).
- **Default Role Execution Mode:** Different Agents / PICs via Stage Handoff (`HANDOFF.md`) for M/L/XL tasks (confirm at Stage 1; Same-Agent Subagent Squad is opt-in).

---

## 2. Conflict Precedence Order (1 = Highest Authority)

When two instructions conflict, resolve strictly in this order:

| Priority | Authority Layer | Governs & Override Rule |
| :---: | :--- | :--- |
| **1** | **Hard Boundaries & Formal Change Control** | Protected `main`/`dev`/hotfix isolation, Formal Contract Change Control, human approvals/merge/deploy, secrets & skill supply-chain guard. **NEVER overridden.** |
| **2** | **Approved Spec, Contract, Plan & Repo Conventions** | Human-approved `SPEC.md`, `CONTRACT.md`, locked `PLAN.md`, and repo conventions (Conventional Commits v1.0.0 & `main`/`dev` branch rules override generic skill defaults). |
| **3** | **Always-On Ponytail Discipline** | Minimal reusable changes, zero unrequested abstractions, never cut safety/validation/a11y. Low-risk XS cosmetic/docs tweaks may skip heavy TDD overhead. |
| **4** | **Phase & Repo-Relevant Stack Skills** | Stage-gated skills in `.agents/skills/`. Activate **only** repo-relevant skills; skip Superpowers review/PR skills and omitted non-repo stack skills. |

---

## 3. Hard Boundaries & Safety Guards (Priority 1 — Non-Negotiable)

1. **Protected Branches (2):** `main` (release/production code only) and `dev` (active development integration). Direct commits or pushes to `main` or `dev` are **strictly forbidden** — approved Pull Requests are mandatory. (Overrides any upstream skill wording mentioning `main`/`master`.)
2. **Standardized Branching & Release Flow:**
   - **Development:** branch `<PIC>_<what-is-done>` from `dev` -> PR to `dev`.
   - **Release:** manual PR `dev` -> `main` + manual `vX.Y.Z` SemVer tag. **Merge != Production Deployment** (treat as separate activities).
   - **Hotfix:** branch `<PIC>_hotfix-<slug>` from `main` -> approved PR to `main` + **mandatory back-merge to `dev`**.
3. **Human PIC & Manual Gates:** Always confirm Human PIC upfront (never AI). Automated reviewers/bots **never** approve or merge on behalf of humans. Humans own Stages 0, 1, 2, 6 approvals and tags.
4. **Git & Secret Safety:** **Never** force-push. **Never** commit `.env`, credentials, API keys, private keys, customer PII, or unapproved destructive DB migrations.
5. **Formal Contract Change Control (Zero Unilateral AI Edits):** AI must **NEVER** independently change approved requirements, contracts, or significant technical decisions. When implementation uncovers a required change:
   1. Identify and justify the change.
   2. Assess Backend, Frontend, DB, integration, and Acceptance Criteria impact.
   3. Suspend affected work and set state to `CHANGE_PENDING_APPROVAL`.
   4. Obtain Human PIC / technical-owner re-approval.
   5. Update `SPEC.md`, `CONTRACT.md`, and `PLAN.md`.
   6. Notify affected contributors and repeat affected stages.
6. **Skill & CI Supply-Chain Guard:** Ban `npx skills find`, ban fetching live external rules at runtime (e.g., `web-design-guidelines` MUST use the locally pinned checklist), and ban executing unverified remote scripts. In `.github/workflows/*.yml`, pin every `uses:` action to an immutable 40-char commit SHA (`# vX.Y.Z`), pass `${{ github.* }}` values exclusively via step `env:` (never direct interpolation in `run:`), and pin security CLI versions.

---

## 4. Always-On Coding Discipline (`ponytail`)

Apply on **every** stage (full detail in [`.agents/skills/ponytail/SKILL.md`](.agents/skills/ponytail/SKILL.md)):

- **Read Before Write:** Before editing a single line, read the target and trace every caller, test, fixture, config, and export affected; identify what could break or expose user data.
- **6-Rung Decision Ladder** (stop at the first rung that fully works):
  1. Does it need to exist? (skip unrequested features)
  2. Already in this codebase? (reuse helper/component/query)
  3. Stdlib or native platform feature? (PHP built-ins, `mysqli`, native HTML/CSS/Git)
  4. Already-installed dependency?
  5. Readable one-liner?
  6. Minimum working code + 1 small logic test/assert.
- **6 Never-Cut Guardrails:** (1) trust-boundary validation, (2) error handling preventing data loss, (3) security, (4) accessibility (a11y), (5) real hardware/environment calibration, (6) explicit user requirements.
- **Deliberate Debt:** Mark intentional shortcuts inline with `shortcut: <limit>, <when to upgrade>` and track them in the Decisions/`shortcut:` ledger.
- **Mandatory Reply Footer:** End every implementation/review/task reply with a concise 1–2 line footer stating what was skipped/not checked + remaining risks.

---

## 5. 8-Stage Lifecycle (Stages 0–7) & Gates

| Stage | Owner | Core Focus & Mandatory Gates | Authoritative Artifact / Exit |
| :---: | :--- | :--- | :--- |
| **0. Classify** | PM / Tech Lead | Risk-based sizing (**XS–XL**, never line count alone) + **Mandatory Risk Override** (Auth, Authorization, Sensitive Data, Financial Transactions, DB Migrations -> **disqualified from XS**, requires extra approval & verification). | Locked size & workflow |
| **1. Spec & Contract** | BA / AI | **Zero source code written.** Ask upfront: **(1) Human PIC** & **(2) Role Execution Mode** (Stage Handoff vs. Subagent Squad). Document objectives, FR/NFR, business rules, data/sec/perf reqs, constraints, EARS ACs (`WHEN`/`IF`/`SHALL`), Non-Goals, Preservation Invariants, contracts, assumptions, open questions & traceability. | `docs/tasks/<id>/SPEC.md` + `CONTRACT.md` v1 (`APPROVED`) |
| **2. Tech Plan** | Dev / Tech Lead | Architecture, reuse, DB/API design, 8 concurrency controls, overlapping-branch conflict check, ordered steps tagged `[parallel-safe]` / `[depends-on: #N]`, test & mandatory E2E strategy, Expand-and-Contract DB migration, backup & rollback plan. Isolate workspace (`<PIC>_<what-is-done>` from `dev`). | Isolated branch/worktree + `docs/tasks/<id>/PLAN.md` (`APPROVED`; + Design/Arch/Sec/Perf for L/XL) |
| **3. Implement** | Dev / AI | Ponytail + TDD (`RED -> GREEN -> REFACTOR`) + Systematic Debugging + Formal Change Control + PHP/MySQL/Docker/Web-Design skills + Conventional Commits v1.0.0. Code/config commits reset Stages 4–5 to `STALE`. | Atomic commits pushed + `HANDOFF.md` updated |
| **4. Verify & CI** | QA / CI / AI | Fresh evidence (`verification-before-completion`), risk-based CI/CD gates green on merge candidate SHA, **Mandatory Playwright E2E** on critical workflows (auth, authz, core complaints, approvals, data changes, FE/BE flows, RBAC). | Green GitHub Actions CI + test/E2E/security artifacts + `HANDOFF.md` links |
| **5. Review** | Reviewer / TL | Fresh-context **9-area review** (Reqs/Contracts, Design/Changes, Existing Code, Callers/Deps, Config, DB, Security, Testing, CI/CD + `shortcut:` & Decisions ledger). On solo repos, run Stage 5 in a fresh session/subagent posting verdict on PR (never auto-approve/merge). Separate Blocking / Advisory / Optional. Unified **R1–R4 escalation** (R1–2 fix & re-verify, R3 reassess, R4 escalate to Human PIC; stop on repeated identical finding; Change Control on req/arch conflict). | PR review verdict CLEAN (0 Blocking) |
| **6. Merge & Release** | Human PIC / Release Owner | Separate Merge vs. Production Deployment. Readiness, backup, DB migration, BE->FE order, rollback plan, deploy approval. Manual PR merge + manual `vX.Y.Z` tag. | Manual Merge + Deploy Approval + Tag |
| **7. Post-Release** | DevOps / QA | Critical smoke tests, availability/health/DB checks, logs/error/perf monitoring, rollback trigger if needed, record outcome. | Recorded production validation outcome |

### Task Sizing Workflows
- **XS** *(only if ZERO Risk Override triggers)*: Implement -> Verify -> Review -> Merge.
- **S**: Brief Specification -> Implement -> Verify -> Review -> Merge.
- **M**: Full development workflow (Stages 0–7).
- **L**: Full workflow + Technical Design Review.
- **XL**: Full workflow + Architecture, Security & Performance Reviews.

### Task State Lifecycle
`PENDING` -> `IN_PROGRESS` -> `DONE` -> `STALE` *(triggered by new code/config commit — **NOT** `HANDOFF.md`-only edits)* | `CHANGES_REQUESTED` | `BLOCKED` | `CHANGE_PENDING_APPROVAL`.

---

## 6. Authoritative Sources of Truth & Concurrency Controls

### Authoritative Sources of Truth (Resolves `HANDOFF.md` vs. Commit SHA Conflict)
Committing `HANDOFF.md` notes after recording a verified SHA creates a new HEAD and must **never** invalidate verified code. Merge eligibility is governed by successful verification of the applicable merge candidate:

| Information | Authoritative Source | Information | Authoritative Source |
| :--- | :--- | :--- | :--- |
| Verified SHA & build | GitHub Actions CI pipeline | Review results | Pull Request |
| Test & E2E results | CI test/Playwright reports | Requirements & design | `SPEC.md` / `CONTRACT.md` / `PLAN.md` |
| Security results | CI security artifacts | Progress & handoff | `HANDOFF.md` (links only) |

### Multi-Agent Concurrency & Conflict Management (8 Controls)
Git worktrees isolate directories, **not** logical conflicts across shared files, endpoints, or DB schemas. Every concurrent/multi-step task enforces:
1. **Task ownership** (Human PIC, never AI) · 2. **Module ownership** · 3. **Impact surface** (exact files/endpoints/tables) · 4. **Dependencies** (`[parallel-safe]` / `[depends-on: #N]`) · 5. **Shared resources** (shared `koneksi.php`, schema, session, UI layout) · 6. **Conflict detection** (check active branches) · 7. **Integration owner** (single owner) · 8. **Handoff coordination** (prevent conflicting edits to shared records).

---

## 7. Commits, SemVer 2.0.0 & 3-Layer Enforcement

- **Conventional Commits v1.0.0** — format `<type>[scope][!]: <imperative subject>` using strictly the 11 standard types: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`. Validated on both commit subjects and PR titles (protects Squash & Merge history). Zero PII/secrets in commit messages.
- **SemVer 2.0.0 Mapping:** `!` / `BREAKING CHANGE` -> **MAJOR**, `feat:` -> **MINOR**, `fix:` -> **PATCH**. AI recommends version bump only; humans create `vX.Y.Z` tags manually.
- **3-Layer Enforcement:**
  - **Layer 1:** `AGENTS.md` + `.agents/skills/*/SKILL.md` (guides AI/dev behavior).
  - **Layer 2:** `.githooks/` (`pre-commit`, `commit-msg`, `pre-push`) — activate with `git config core.hooksPath .githooks`. Early local feedback only (bypassable via `--no-verify`; **NOT** final compliance authority).
  - **Layer 3 (Authoritative):** GitHub Actions (`.github/workflows/ci.yml`) + GitHub Repository Rulesets on `main` & `dev` (see `docs/BRANCH_PROTECTION.md`).

---

## 8. Repo-Relevant Skill Activation Map

Activate skills from `.agents/skills/<name>/SKILL.md` only in their designated stage:

| Stage | Skill | Activation Scope |
| :---: | :--- | :--- |
| **All** | [`ponytail`](.agents/skills/ponytail/SKILL.md) | Always-on coding discipline |
| **1–2** | [`brainstorming`](.agents/skills/brainstorming/SKILL.md) | L/XL specification & trade-off exploration |
| **2–3** | [`using-git-worktrees`](.agents/skills/using-git-worktrees/SKILL.md) | Before any edit — branch/worktree isolation & conflict check |
| **2** | [`writing-plans`](.agents/skills/writing-plans/SKILL.md) | L/XL `docs/tasks/<id>/PLAN.md` authoring |
| **3** | [`test-driven-development`](.agents/skills/test-driven-development/SKILL.md) | Non-trivial logic (skip only for low-risk XS docs/cosmetic edits) |
| **3** | [`systematic-debugging`](.agents/skills/systematic-debugging/SKILL.md) | Bugs, regressions & verification failures |
| **3** | [`commit`](.agents/skills/commit/SKILL.md) | Every git commit (Conventional Commits v1.0.0 + `main`/`dev` guard) |
| **3** | [`php-mysql-docker-standards`](.agents/skills/php-mysql-docker-standards/SKILL.md) | PHP 8.2, MySQL/MariaDB, Docker & security/migration rules |
| **3** | [`web-design-guidelines`](.agents/skills/web-design-guidelines/SKILL.md) | HTML/Bootstrap/CSS/JS UI & a11y (locally pinned; zero live fetches) |
| **4** | [`verification-before-completion`](.agents/skills/verification-before-completion/SKILL.md) | Mandatory fresh evidence & CI gate verification |
| **4** | [`webapp-testing`](.agents/skills/webapp-testing/SKILL.md) | Mandatory Playwright E2E for critical workflows |
| **5** | [`ponytail-review`](.agents/skills/ponytail-review/SKILL.md) | Mandatory fresh-context 9-area review & R1–R4 escalation |
| **5** | [`ponytail-debt`](.agents/skills/ponytail-debt/SKILL.md) | Mandatory `shortcut:` debt ledger audit |
| **5** | [`audit-context-building`](.agents/skills/audit-context-building/SKILL.md) | Security trust-boundary & invariant audit on sensitive BE/CI code |
| **Periodic** | [`ponytail-audit`](.agents/skills/ponytail-audit/SKILL.md) | Read-only whole-repo risk & simplification audit (zero edits) |

**Explicitly Omitted Skills (Do NOT activate in this repo):**
- `supabase-postgres-best-practices` (repo uses MySQL/MariaDB, not PostgreSQL)
- `vercel-react-best-practices` & `vercel-composition-patterns` (repo uses PHP/HTML/Bootstrap, not React/Next.js)
- `ponytail-task-to-pr` and Superpowers review/PR skills (superseded by `ponytail-review` and human-gated PR policy)
