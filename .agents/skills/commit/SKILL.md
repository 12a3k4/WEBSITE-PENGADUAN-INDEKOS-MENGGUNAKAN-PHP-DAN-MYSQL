---
name: commit
description: >-
  Stage 3 git commit standard enforced on every commit. Use before staging and
  committing changes to guarantee branch protection (never main/dev), atomic
  scopes, zero PII/secrets, and strict Conventional Commits v1.0.0 formatting
  mappable to SemVer 2.0.0.
---

# Commit — Conventional Commits v1.0.0 & Branch Guard

**Iron Law:** *Commit one coherent, reviewable change on a non-protected branch with zero PII or secrets.*

## Mandatory Pre-Commit Checks

1. **Protected Branch Guard (Overrides Upstream `main`/`master` Wording):**
   - Strictly forbidden to commit or push directly to `main` or `dev`.
   - Active branch MUST be `<PIC>_<what-is-done>` (from `dev`) or `<PIC>_hotfix-<slug>` (from `main`).
   - Never force-push.
2. **Privacy & Secret Hygiene:**
   - Inspect `git diff --cached` before committing.
   - Confirm zero `.env` files, DB passwords, API keys, private keys, or customer PII exist in staged files or commit messages.
3. **Conventional Commits v1.0.0 Format:**
   - Structure: `<type>[optional (scope)][optional !]: <imperative subject>`
   - Allowed 11 standard types ONLY:
     `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`.
   - Keep subject concise (imperative mood, <= 72 chars, no trailing period).
   - Add `BREAKING CHANGE: <reason>` footer (or `!` after type/scope) for breaking changes.
4. **SemVer 2.0.0 Mapping (Advisory Only):**
   - `!` / `BREAKING CHANGE` -> **MAJOR** · `feat:` -> **MINOR** · `fix:` -> **PATCH**.
   - Record bump recommendation in `HANDOFF.md` / PR description; **humans create `vX.Y.Z` tags manually**.
5. **Stage 4/5 Stale Rule:**
   - Any code or config commit resets Stages 4–5 to `STALE` and requires fresh verification. Updating `HANDOFF.md` notes alone does NOT invalidate verified code.

## Expected Output
- Atomic, clean Conventional Commits v1.0.0 history directly mappable to SemVer 2.0.0 bumps.
