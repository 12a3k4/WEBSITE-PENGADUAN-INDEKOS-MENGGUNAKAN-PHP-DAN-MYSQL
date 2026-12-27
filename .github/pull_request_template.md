## Summary
<!-- Describe what changed and why. Reference task ID and authoritative docs below. -->

- **Task ID:** `TASK-XXX`
- **Human PIC:** `@...` *(mandatory; never AI)*
- **Stage 0 Classification:** `[ ] XS  [ ] S  [ ] M  [ ] L  [ ] XL`
- **Mandatory Risk Override Triggered?** `[ ] YES  [ ] NO` *(Auth / Authz / Sensitive Data / Financial / DB Migration)*
- **Recommended SemVer Bump (AI advisory only; human tags manually):** `[ ] NONE  [ ] PATCH  [ ] MINOR  [ ] MAJOR`

---

## Authoritative Artifacts & Evidence Links
- **SPEC:** `docs/tasks/<id>/SPEC.md` (Status: `APPROVED`)
- **CONTRACT:** `docs/tasks/<id>/CONTRACT.md` (Status: `APPROVED`)
- **PLAN:** `docs/tasks/<id>/PLAN.md` (Status: `APPROVED`)
- **HANDOFF:** `docs/tasks/<id>/HANDOFF.md`
- **GitHub Actions CI Run (Merge Candidate SHA):** `<link>`

---

## Stage 4 Verification & Mandatory E2E Checklist
- [ ] `php -l` & unit/integration checks green on merge candidate SHA
- [ ] Secret scan (Gitleaks) & SAST (Semgrep) green with 0 new Blocking findings
- [ ] Container build & Trivy scan green *(if `Dockerfile` present)*
- [ ] Mandatory Playwright E2E covering critical workflows green *(or N/A — non-critical docs/governance change)*
- [ ] No `.env`, credentials, PII, or unapproved destructive DB migrations included

---

## Stage 5 Fresh-Context 9-Area Review Checklist
- [ ] 1. Requirements / Contracts (`SPEC.md`, EARS ACs, `CONTRACT.md`)
- [ ] 2. Design / Changes (`PLAN.md`, full diff)
- [ ] 3. Existing Code & Reuse (Ponytail ladder)
- [ ] 4. Callers & Dependencies traced
- [ ] 5. Configuration (env, Docker, Vercel, Apache)
- [ ] 6. Database (prepared statements, Expand-and-Contract migration, indexes)
- [ ] 7. Security (auth, RBAC, XSS/SQLi/CSRF, upload validation, trust boundaries)
- [ ] 8. Testing & E2E evidence
- [ ] 9. CI/CD & `shortcut:` / Decisions ledgers verified
- **Blocking Findings Remaining:** `0` *(Review Round: `R1 / 4`)*

---

## Stage 6 Human Release Reminder
- Merge into `dev` / `main` is **Human PIC / Release Owner ONLY** (bots never approve/merge).
- **Merge != Production Deployment** — release tags (`vX.Y.Z`) and production deploys are separate manual actions with backup/rollback readiness.
