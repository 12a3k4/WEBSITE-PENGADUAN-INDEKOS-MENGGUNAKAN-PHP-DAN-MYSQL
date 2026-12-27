---
name: ponytail-audit
description: >-
  Periodic read-only whole-repository risk and simplification audit skill. Use
  when asked to audit the entire codebase without modifying any files, tracing
  inputs, auth, data writes, and shared state across 6 priority axes into one
  ranked executive report.
---

# Ponytail Audit — Periodic Read-Only Whole-Repository Audit

**Iron Law:** *Read-only whole-repository audit — edit ZERO files, rank highest-cost risks first, and explicitly name any unread areas.*

## Workflow

1. **Strict Read-Only Constraint:** Do NOT modify, create, or delete repository source/config files during an audit run.
2. **End-to-End Risk Mapping:** Trace every entry point across the repository:
   - Untrusted inputs (`$_GET`, `$_POST`, `$_FILES`, env/config)
   - Authentication & authorization/RBAC flows
   - Database reads/writes & schema integrity (`api/layanan_pengaduan.sql`)
   - File storage (`api/gambar/`), Docker/Apache/Vercel configs, and CI/CD pipelines
   - Shared state (`$_SESSION`, global `$koneksi`, shared templates)
3. **Rank Across 6 Priority Axes:**
   1. **Bugs** (broken behavior, logic flaws)
   2. **Security / Data-Loss Risk** (SQLi, XSS, missing authz, weak hashes, unrestricted uploads, exposed secrets)
   3. **Scale / Concurrency** (races, unindexed queries, N+1)
   4. **Missing Tests** (unit, integration, mandatory Playwright E2E gaps)
   5. **Speed / Cost** (redundant queries, unoptimized assets)
   6. **Lean Code / Bloat** (dead code, duplication, untracked `shortcut:` debt)
4. **Explicit Coverage Disclosure:** Name every file/directory/runtime behavior that was NOT read or executed.

## Expected Output
- Single ranked executive risk & simplification report (with `file:line` citations, severity, and recommended task sizing/Risk Override classification) and zero file modifications.
