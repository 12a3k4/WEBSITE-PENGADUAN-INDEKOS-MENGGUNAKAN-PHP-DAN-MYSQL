# Task Artifacts (`docs/tasks/`)

Every non-trivial task (S/M/L/XL or any task with a Mandatory Risk Override) stores its Stage 1–7 artifacts in a dedicated folder:

```text
docs/tasks/<task-id>/
├── SPEC.md       # Stage 1: Requirements, EARS ACs, Non-Goals, Preservation Invariants
├── CONTRACT.md   # Stage 1: Routes, forms, auth/RBAC, DB & error contracts (Contract-First)
├── PLAN.md       # Stage 2: Architecture, concurrency controls, ordered waves, E2E & rollback
└── HANDOFF.md    # Stages 3–7: State lifecycle, authoritative CI/PR links, ledgers & handoff notes
```

Copy starter templates from [`docs/tasks/_templates/`](./_templates/) when opening a new task.

- **Zero code edits** until `SPEC.md` (+ `CONTRACT.md` where applicable) reaches `Status: APPROVED` by the Human PIC.
- **No unilateral contract edits** during Stage 3: follow Formal Contract Change Control (`CHANGE_PENDING_APPROVAL`).
- **`HANDOFF.md` is links & progress only:** committing `HANDOFF.md` notes must never invalidate a verified code commit SHA.
