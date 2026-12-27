# Contract v1 — `<TASK-ID>: <Short Title>`

- **Status:** `DRAFT` <!-- DRAFT | APPROVED | CHANGE_PENDING_APPROVAL -->
- **Version:** `v1.0`
- **Human PIC:** `<PIC>`
- **Approval:** `<PENDING | APPROVED by <PIC> on YYYY-MM-DD>`

> **Formal Contract Change Control:** AI must NEVER alter this contract unilaterally after approval. Any required modification must trigger `CHANGE_PENDING_APPROVAL`, impact analysis (BE/FE/DB/integration/AC), Human PIC re-approval, and updates to `SPEC.md`, `CONTRACT.md`, and `PLAN.md`.

---

## 1. HTTP Routes, Forms & Endpoints

| Endpoint | Method | Auth / Role Required | Request Parameters / Payload | Success Response / Redirect | Error Response / Status |
| :--- | :---: | :--- | :--- | :--- | :--- |
| `/api/...` | `POST` | `admin` / public | `...` | `...` | `...` |

## 2. Authentication, Session & RBAC Contract
- Session keys & lifecycle:
- CSRF / trust-boundary checks:
- Unauthorized / forbidden behavior:

## 3. Database Schema & Data Invariants
- Affected tables/columns (`laporan`, `login`, etc.):
- Backward compatibility / Expand-and-Contract notes:
- Constraints, indexes & collation (`utf8mb4`):

## 4. File Upload / Media Contract *(if applicable)*
- Allowed MIME types & extensions:
- Max file size:
- Storage naming & path safety:

## 5. Contract Change Log

| Version | Date | Trigger / Justification | Impact (BE/FE/DB/AC) | Approved By |
| :---: | :---: | :--- | :--- | :--- |
| v1.0 | YYYY-MM-DD | Initial approved contract | — | `<PIC>` |
