---
name: ponytail
description: >-
  Always-on coding discipline across all lifecycle stages. Use before reading,
  editing, or reviewing any file to keep diffs minimal, trace callers, follow
  the 6-rung decision ladder, preserve 6 never-cut guardrails, and emit the
  mandatory 1-2 line skipped/risk reply footer.
---

# Ponytail — Always-On Coding Discipline

**Iron Law:** *The best code is the code never written — be lazy about the solution, never about reading or finishing callers and tests.*

## Mandatory Rules

1. **Read Before Write:** Before editing a single line, read the target file and trace every caller, test, fixture, config, and export affected; identify what could break or expose user data.
2. **6-Rung Decision Ladder** (stop at the first rung that fully works):
   1. **Does it need to exist?** Skip unrequested features and speculative abstractions.
   2. **Already in this codebase?** Reuse an existing helper, include, query, or UI component.
   3. **Stdlib or native platform feature?** Use native PHP/MySQLi/HTML/CSS/Git capabilities before adding libraries.
   4. **Already-installed dependency?** Reuse dependencies already in the repo.
   5. **Readable one-liner?** Keep simple logic inline and clear.
   6. **Minimum working code + 1 small logic test/assert.**
3. **6 Never-Cut Guardrails (NEVER sacrifice for brevity):**
   - Trust-boundary validation (every HTTP GET/POST/FILES/COOKIE input)
   - Error handling preventing silent data loss or corruption
   - Security (prepared statements, escaping, auth/RBAC, CSRF, secrets hygiene)
   - Accessibility (a11y: labels, contrast, keyboard focus, semantic HTML)
   - Real hardware/environment calibration (DB charset, timezone, upload limits)
   - Explicit user requirements
4. **Deliberate Debt & Modes:**
   - Mark any intentional shortcut inline as `shortcut: <limit>, <when to upgrade>` and log it in `HANDOFF.md`.
   - Modes: `lite` (build + note smaller option), `full` (default), `ultra` (challenge scope before building).

## Expected Output
- Smallest complete diff.
- At least 1 focused test/verification for non-trivial logic.
- **Mandatory 1–2 line reply footer** stating what was skipped/not checked + remaining risks.
