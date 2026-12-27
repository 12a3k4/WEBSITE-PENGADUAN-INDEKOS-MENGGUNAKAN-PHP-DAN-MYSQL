# Specification — `<TASK-ID>: <Short Title>`

- **Status:** `DRAFT` <!-- DRAFT | APPROVED | CHANGE_PENDING_APPROVAL -->
- **Human PIC:** `<PIC>` *(mandatory; never AI)*
- **Role Execution Mode:** `Different Agents/PICs (Stage Handoff)` <!-- or: Same-Agent Subagent Squad -->
- **Task Classification (Stage 0):** `<XS | S | M | L | XL>`
- **Mandatory Risk Override Triggered?** `<YES | NO>`
  - [ ] Authentication
  - [ ] Authorization / RBAC
  - [ ] Sensitive Data / PII / Secrets
  - [ ] Financial Transactions
  - [ ] Database Migrations / Schema Changes
  *(Any checked item disqualifies task from XS and requires extra approval & verification.)*
- **BA / Requirements Confirmation:** `<Name / Date>`
- **Human PIC Approval:** `<PENDING | APPROVED by <PIC> on YYYY-MM-DD>`

---

## 1. Business Objectives & Context
- **Problem Statement:**
- **Goal / Success Metric:**

## 2. Functional Requirements (FR)
- **FR-1:**
- **FR-2:**

## 3. Non-Functional Requirements (NFR)
- **Security:**
- **Data Integrity & Privacy:**
- **Performance & Reliability:**
- **Accessibility (a11y) & Usability:**
- **Constraints / Compatibility (PHP 8.2, MariaDB 10.11, Docker, Vercel):**

## 4. Business Rules
- **BR-1:**

## 5. Acceptance Criteria (EARS Format — `WHEN` / `IF` / `SHALL`)
- **AC-1:** WHEN `<trigger/event>`, THE SYSTEM SHALL `<expected behavior>`.
- **AC-2:** IF `<precondition/invalid input>`, THEN THE SYSTEM SHALL `<error/guard behavior>`.

## 6. Non-Goals (Explicitly Out of Scope)
- ...

## 7. Preservation Invariants (Must NOT Break)
- **INV-1:** Existing behavior that must remain intact...

## 8. Assumptions & Open Questions
- **Assumptions:**
- **Open Questions (must resolve before `APPROVED`):**

## 9. Traceability Matrix

| Req ID | Acceptance Criteria | Contract Section | Planned Test / E2E Case |
| :--- | :--- | :--- | :--- |
| FR-1 | AC-1 | `CONTRACT.md#...` | `tests/...` |
