---
name: writing-plans
description: >-
  Stage 2 technical planning skill for M/L/XL tasks. Use after SPEC.md and
  CONTRACT.md are APPROVED to author docs/tasks/<id>/PLAN.md with exact file
  maps, 8 concurrency controls, dependency-ordered waves, proving tests,
  Expand-and-Contract DB migrations, and a rollback plan.
---

# Writing Plans — Stage 2 Technical Planning

**Iron Law:** *Write a plan an engineer who has never seen this codebase can execute verbatim (DRY, YAGNI, TDD, frequent atomic commits).*

## Entry Gate
- `docs/tasks/<id>/SPEC.md` and `CONTRACT.md` v1 are **`APPROVED`** by Human PIC.

## Required Plan Sections (`docs/tasks/<id>/PLAN.md`)

1. **Architecture & Reuse:** Map existing files/helpers to reuse (Ponytail ladder) and exact new files/symbols.
2. **DB, API & Security Design:** Prepared statements, auth/RBAC boundaries, CSRF, escaping, upload validation, scalability.
3. **8 Multi-Agent Concurrency Controls:**
   - Task ownership (Human PIC), Module ownership, Impact surface (exact files/endpoints/tables), Dependencies, Shared resources, Overlapping-branch conflict check, Single integration owner, Handoff coordination.
4. **Ordered Implementation Waves:**
   - Bite-sized steps mapped to exact file paths/symbols/owners.
   - Tag every step `[parallel-safe]` or `[depends-on: #N]`.
   - Define the proving test/verification command for each step.
5. **Testing & Mandatory Playwright E2E Strategy:**
   - Unit/integration tests + Mandatory Playwright E2E covering positive & negative scenarios, roles, test data, and blocking criteria for critical workflows.
6. **Expand-and-Contract DB Migration, Deployment Order & Rollback:**
   - Backward-compatible Expand -> Migrate -> separate approved Contract phases.
   - Deployment order (`DB -> Backend -> Frontend`), backup checkpoint, and risk-scaled rollback plan.

## Exit Gate
- Locked `docs/tasks/<id>/PLAN.md` marked **`APPROVED`** by Human PIC (+ Design/Arch/Sec/Perf reviews for L/XL tasks) and isolated branch/worktree verified.
