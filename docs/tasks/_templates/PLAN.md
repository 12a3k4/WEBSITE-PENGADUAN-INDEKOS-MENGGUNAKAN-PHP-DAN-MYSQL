# Technical Plan — `<TASK-ID>: <Short Title>`

- **Status:** `DRAFT` <!-- DRAFT | APPROVED | CHANGE_PENDING_APPROVAL -->
- **Human PIC:** `<PIC>`
- **Branch / Worktree:** `<PIC>_<what-is-done>` *(branched from `dev`; hotfix `<PIC>_hotfix-<slug>` from `main`)*
- **Spec & Contract Ref:** `SPEC.md` (APPROVED), `CONTRACT.md` v1 (APPROVED)
- **Extra Reviews Required (L/XL):** Design `[ ]` · Architecture `[ ]` · Security `[ ]` · Performance `[ ]`
- **Human Approval:** `<PENDING | APPROVED by <PIC> on YYYY-MM-DD>`

---

## 1. Architecture & Component Reuse
- Existing helpers/modules reused (Ponytail Rung 2–4):
- New files/symbols (strictly minimal):

## 2. DB, API & Security Design
- Query / prepared-statement plan:
- Trust-boundary validation, escaping, CSRF, authz:
- Scalability & performance notes:

## 3. Multi-Agent Concurrency & Conflict Controls (8 Controls)

| Control | Assignment / Value |
| :--- | :--- |
| 1. Task ownership | Human PIC: `<PIC>` |
| 2. Module ownership | `<module -> owner>` |
| 3. Impact surface | `<exact file paths, endpoints, DB tables>` |
| 4. Dependencies | Tagged `[parallel-safe]` / `[depends-on: #N]` below |
| 5. Shared resources | `<e.g., api/koneksi.php, api/layanan_pengaduan.sql, session>` |
| 6. Conflict detection | Overlapping active branches checked: `<result>` |
| 7. Integration owner | `<owner>` |
| 8. Handoff coordination | Shared records protocol via `HANDOFF.md` |

## 4. Ordered Implementation Waves

1. **[Wave 1 — `#1` `[parallel-safe]`]:** `<exact file/symbol>` — Proving test: `<test command/case>`
2. **[Wave 2 — `#2` `[depends-on: #1]`]:** `<exact file/symbol>` — Proving test: `<test command/case>`

## 5. Testing & Mandatory Playwright E2E Strategy
- **Unit / Integration Tests:**
- **Mandatory Playwright E2E Critical Workflows:** *(Required for auth, authz, core complaints, approvals, data mutations, FE/BE flows, RBAC)*
  - Positive scenarios:
  - Negative / unauthorized scenarios:
  - Roles & test data isolation:
  - Blocking criteria:

## 6. Database Migration (Expand-and-Contract), Deployment & Rollback Plan
- **Expand Phase (backward-compatible):**
- **Migrate / Dual-write Phase:**
- **Contract Phase (separate approved step, never destructive unapproved):**
- **Deployment Order:** DB -> Backend -> Frontend (and Merge != Production Deployment)
- **Backup & Rollback Plan (scaled to risk):**
  - Pre-deploy backup command/checkpoint:
  - Rollback trigger & step-by-step revert:
