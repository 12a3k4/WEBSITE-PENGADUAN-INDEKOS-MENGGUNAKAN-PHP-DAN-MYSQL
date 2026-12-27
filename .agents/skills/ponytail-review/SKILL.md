---
name: ponytail-review
description: >-
  Stage 5 mandatory fresh-context code review skill. Use after Stage 4 CI is
  green to inspect all 9 required review areas across 6 priority axes,
  classify findings into Blocking/Advisory/Optional, and follow the unified
  R1-R4 escalation schedule.
---

# Ponytail Review — Stage 5 Fresh-Context 9-Area Review

**Iron Law:** *Review like the senior dev who gets paged when it breaks — trace callers and trust boundaries before judging, and NEVER approve or merge on behalf of humans.*

## Fresh-Context Definition
Fresh context means **independence from the implementation agent's conversation history and unsupported claims** — NOT restricted access to technical codebase evidence. Inspect the real files, callers, tests, configs, and CI artifacts directly.

## 9 Mandatory Review Areas (+ Ledgers)
1. **Requirements / Contracts:** `SPEC.md`, EARS ACs, `CONTRACT.md`, schemas
2. **Design / Changes:** `PLAN.md`, architecture notes, full `git diff`
3. **Existing Code:** Related source and reusable modules
4. **Callers / Dependencies:** Upstream & downstream callers/links/forms
5. **Configuration:** App, env vars, Docker, Vercel, Apache rules
6. **Database:** Schemas, SQL queries, prepared statements, migrations, indexes
7. **Security:** Auth, authz/RBAC, input validation, XSS/SQLi/CSRF, upload safety, secrets
8. **Testing:** Existing, new & mandatory Playwright E2E coverage and evidence
9. **CI/CD:** Build, lint, security scans, deploy/rollback config
- **Plus Ledgers:** Run `ponytail-debt` (`shortcut:` ledger) + verify Decisions ledger.

## 6 Priority Axes & Mandatory Finding Format
Rank strictly by: **(1) Bug**, **(2) Risk (auth/secrets/data-loss)**, **(3) Scale (races/N+1)**, **(4) Missing Tests**, **(5) Speed/Cost**, **(6) Lean Code**.

Format every finding as:
> **[Blocking | Advisory | Optional] `file:line`** — **What this is:** ... · **Problem:** ... · **Fix:** ... · **If we skip it:** ...

## Unified Escalation Schedule (R1–R4)
- **Rounds 1–2:** AI resolves actionable **Blocking** findings (with fresh Stage 4 CI re-verification). Avoid stylistic churn on Optional items.
- **Round 3:** Reassess recurring findings, underlying requirements, and technical design.
- **Round 4:** Escalate unresolved Blocking issues to Human PIC / Tech Lead.
- **Repeated identical finding:** Stop automated loop immediately and request human intervention.
- **Requirement / architecture conflict:** Suspend fixes immediately and trigger **Formal Contract Change Control** (`CHANGE_PENDING_APPROVAL`).

## Expected Output
- Authoritative review verdict recorded on the Pull Request (`CLEAN` = 0 Blocking, or actionable findings) + linked in `HANDOFF.md` + 1–2 line skipped/risk footer.
