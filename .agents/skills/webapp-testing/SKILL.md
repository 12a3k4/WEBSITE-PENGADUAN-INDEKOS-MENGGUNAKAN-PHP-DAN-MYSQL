---
name: webapp-testing
description: >-
  Stage 4 mandatory Playwright E2E testing skill for critical web workflows.
  Use whenever a task creates or modifies authentication, authorization/RBAC,
  complaint creation/status/deletion, file uploads, data mutations, or FE/BE
  interactions to design, execute, and capture blocking E2E evidence.
---

# Mandatory Playwright E2E Webapp Testing (Stage 4 Blocking Gate)

**Iron Law:** *Automated Playwright E2E testing is MANDATORY and BLOCKING for all new or affected critical business workflows.*

## Mandatory Scope (Blocking When New or Affected)
Playwright E2E tests are required for any change touching:
- Authentication (admin/user login, logout, invalid credentials, session expiration)
- Authorization & RBAC (unauthenticated access to `admin.php`, `halstatus.php`, `status.php`, `hapus.php`)
- Core complaint workflows (submit complaint + upload evidence, view status, update status/notes, delete complaint)
- Approvals, data mutations, multi-step operations, and FE/BE interactions

*(Minor unaffected cosmetic/docs changes may skip adding new E2E tests, but missing mandatory tests for critical workflows MUST be resolved or formally excepted by Human PIC before release.)*

## Required Test Coverage
1. **Positive Scenarios:** End-to-end happy path verifying UI rendering, redirect/navigation, and persisted database state.
2. **Negative & Security Scenarios:** Invalid inputs, unauthorized direct URL/POST access, invalid upload types, empty required fields.
3. **Roles & Test Data:** Explicit role fixtures (`guest`/penghuni vs. `admin`) with clean test data isolation so tests are repeatable.
4. **Evidence & Blocking Criteria:** Run Playwright against a live app instance (e.g., Docker Compose stack `http://localhost:8080`), save HTML report/screenshots/traces as CI artifacts, and require 0 failed specs.

## Expected Output
- Passing Playwright E2E suite in `tests/e2e/` + green CI E2E job + report artifacts linked in `HANDOFF.md`.
