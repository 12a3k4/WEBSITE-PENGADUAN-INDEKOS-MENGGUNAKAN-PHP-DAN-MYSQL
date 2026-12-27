---
name: ponytail-debt
description: >-
  Stage 5 deliberate debt audit skill. Use during code review to scan the
  repository for `shortcut:` markers, verify every shortcut documents its
  limit and upgrade trigger, and reconcile findings with HANDOFF.md ledgers.
---

# Ponytail Debt — `shortcut:` Ledger Audit (Stage 5)

**Iron Law:** *Deliberate shortcuts are allowed ONLY when bounded, explicit, and tracked.*

## Workflow

1. **Scan Repository:** Search across the codebase for `shortcut:` markers (case-insensitive) plus any unmarked `TODO`/`FIXME`/`HACK` introduced in the PR diff.
2. **Validate Format:** Every deliberate shortcut must follow `shortcut: <limit>, <when to upgrade>`.
   - Flag any `shortcut:` missing a concrete limit or upgrade trigger as **Advisory** (or **Blocking** if it violates any of the 6 Never-Cut Guardrails: validation, data-loss handling, security, a11y, calibration, explicit user reqs).
3. **Reconcile Ledgers:** Cross-check all active shortcuts against the `shortcut:` Ledger and Decisions Ledger in `docs/tasks/<id>/HANDOFF.md`.

## Expected Output
- Up-to-date `shortcut:` ledger table flagging missing ceilings/upgrade triggers or guardrail violations, attached to the Stage 5 review summary.
