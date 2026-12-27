---
name: test-driven-development
description: >-
  Stage 3 implementation discipline for non-trivial logic. Use when adding or
  modifying business logic, validation, auth, database queries, or bug fixes to
  follow strict RED -> GREEN -> REFACTOR cycles. Skip only for low-risk XS
  documentation or purely cosmetic edits.
---

# Test-Driven Development (TDD)

**Iron Law:** *Write the test first. Watch it fail for the right reason. Write minimal code to pass.*

## Cycle (`RED -> GREEN -> REFACTOR`)

1. **RED:** Write a focused failing test (PHPUnit / PHP CLI assertion test / Playwright E2E spec) proving the requirement or reproducing the bug. Run it and verify it fails for the expected reason (not a syntax/setup typo).
2. **GREEN:** Apply the Ponytail 6-Rung Decision Ladder to write the smallest complete production code that makes the test pass without cutting any of the 6 Never-Cut Guardrails.
3. **REFACTOR:** Remove duplication and tighten clarity while keeping all tests green with zero regressions.

## Scope & Exceptions
- **Required:** All non-trivial logic, security/auth/RBAC rules, input validation, DB query logic, upload handling, and bug fixes.
- **Permitted skip:** Low-risk `XS` documentation or purely cosmetic edits (with zero Risk Override triggers) — explicitly state the skip in the mandatory Ponytail reply footer.

## Expected Output
- Behavior-proving automated tests committed alongside minimal, clean implementation code.
