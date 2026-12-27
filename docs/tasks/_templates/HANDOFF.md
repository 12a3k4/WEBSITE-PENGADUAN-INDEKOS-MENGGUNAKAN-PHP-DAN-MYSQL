# Task Handoff & Progress — `<TASK-ID>: <Short Title>`

> **Authoritative Source Rule:** This file stores **progress, decisions, debt ledger, and links ONLY**. Authoritative verification lives in GitHub Actions CI pipelines, CI test/security artifacts, and the Pull Request. Updating `HANDOFF.md` must NEVER invalidate a verified code commit SHA.

- **Human PIC:** `<PIC>`
- **Branch:** `<PIC>_<what-is-done>`
- **Current Stage:** `Stage <0–7>`
- **Overall State:** `PENDING` <!-- PENDING | IN_PROGRESS | DONE | STALE | CHANGES_REQUESTED | BLOCKED | CHANGE_PENDING_APPROVAL -->
- **Role Execution Mode:** `Different Agents/PICs (Stage Handoff)`
- **Recommended SemVer Bump (AI advisory only; human tags manually):** `<NONE | PATCH | MINOR | MAJOR>`

---

## 1. Stage Gate Status

| Stage | State | Authoritative Link / Evidence | Notes |
| :---: | :---: | :--- | :--- |
| 0. Classify | `PENDING` | `SPEC.md` | |
| 1. Spec & Contract | `PENDING` | `SPEC.md`, `CONTRACT.md` | |
| 2. Tech Plan | `PENDING` | `PLAN.md` | |
| 3. Implement | `PENDING` | Branch / Commit SHA: `<sha>` | Code/config commit resets Stage 4–5 to `STALE` |
| 4. Verify & CI | `PENDING` | GitHub Actions Run URL + Artifact URLs | Verified Merge Candidate SHA: `<sha>` |
| 5. Review | `PENDING` | Pull Request URL (Round `R0/4`) | 0 Blocking required |
| 6. Merge & Release | `PENDING` | Merged PR URL / Tag `vX.Y.Z` / Deploy Record | Human PIC only; Merge != Deploy |
| 7. Post-Release | `PENDING` | Smoke Test & Monitoring Record | |

## 2. Review Escalation Tracker (Stage 5)
- **Current Round:** `0 / 4` *(R1–2 fix & re-verify -> R3 reassess -> R4 escalate to Human PIC)*
- **Blocking Findings:** `0`
- **Advisory / Optional Findings:** `0`

## 3. `shortcut:` Deliberate Debt Ledger

| File & Line | `shortcut:` Note (Limit & Upgrade Trigger) | Status |
| :--- | :--- | :---: |
| *None* | | |

## 4. Decisions Ledger

| Date | Decision | Rationale | Approved By |
| :---: | :--- | :--- | :--- |
| YYYY-MM-DD | | | `<PIC>` |

## 5. Next-Agent / Stage Handoff Notes
- **Completed:**
- **Skipped / Not Checked + Risks:**
- **Exact Next Action for Next Stage/Agent:**
