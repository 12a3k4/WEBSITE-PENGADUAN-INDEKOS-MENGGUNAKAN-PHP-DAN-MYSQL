---
name: verification-before-completion
description: >-
  Stage 4 mandatory verification discipline. Use before claiming any task,
  fix, or stage is complete to run exact verification commands fresh, inspect
  full outputs and exit codes, verify authoritative GitHub Actions CI gates on
  the merge candidate SHA, and record links in HANDOFF.md.
---

# Verification Before Completion (Stage 4)

**Iron Law:** *NO COMPLETION CLAIMS WITHOUT FRESH EVIDENCE.*

## Mandatory Evidence Discipline

1. **Identify Exact Commands:** List every verification command required by task size & risk (e.g., `php -l`, unit/integration tests, Playwright E2E, Docker build, hook/config checks, GitHub Actions CI run).
2. **Run Fresh After Last Code/Config Edit:** Never cite stale test output from before your last edit. Any code/config commit marks Stage 4 `STALE` until re-verified.
3. **Read Full Output & Exit Code:** Confirm exit code `0`, zero skipped critical assertions, and zero masked warnings/errors.
4. **Verify Authoritative CI Pipeline:**
   - Local runs provide fast feedback; **GitHub Actions CI on the merge candidate SHA** is the authoritative source of truth for verified SHA/build, test reports, and security artifacts (Gitleaks, Semgrep, Trivy, Playwright).
   - Record links ONLY in `docs/tasks/<id>/HANDOFF.md` (committing `HANDOFF.md` notes alone must never invalidate verified code).
5. **No Speculative Claims:** If a check could not run (e.g., CI not yet pushed, Docker daemon stopped), state it explicitly in the output and mandatory Ponytail reply footer.

## Expected Output
- Verified fresh local outputs + green authoritative GitHub Actions CI pipeline + test/E2E/security artifacts + updated `HANDOFF.md` evidence links.
