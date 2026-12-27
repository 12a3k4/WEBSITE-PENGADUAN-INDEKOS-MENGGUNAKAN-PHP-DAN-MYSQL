---
name: using-git-worktrees
description: >-
  Stage 2-3 workspace isolation skill. Use before making any code or config
  edits to verify branch isolation, create a properly named branch or git
  worktree from dev (or main for hotfixes), and detect overlapping active
  branches for logical conflicts.
---

# Using Git Worktrees & Branch Isolation

**Iron Law:** *Detect existing isolation first, prefer native worktree tools, then fall back to `git worktree` — NEVER work or commit directly on protected `main` or `dev`.*

## Workflow

1. **Inspect Current Git State & Active Branches:**
   - Run `git status`, `git branch -a`, and `git worktree list`.
   - Check overlapping active branches (`git log dev..<other-branch> --stat` if any exist) to detect logical conflicts across shared files (`api/koneksi.php`, `api/layanan_pengaduan.sql`, shared layouts/session).
2. **Enforce Standardized Branch Naming (Overrides Generic `main`/`master` Defaults):**
   - **Protected branches (NEVER commit/push directly):** `main` (release/production) and `dev` (active integration).
   - **Feature / Task branch:** `<PIC>_<what-is-done>` created from `dev` (e.g., `Ali_fix-auth-rbac`).
   - **Hotfix branch:** `<PIC>_hotfix-<slug>` created from `main` (requires PR to `main` + mandatory back-merge to `dev`).
   - `<PIC>` MUST be the confirmed Human PIC (never `ai`, `bot`, or `agent`).
3. **Create Isolation:**
   - For a single active task in a clean repo, checkout the isolated branch from `dev` (`git checkout -b <PIC>_<what-is-done> dev`).
   - For concurrent tasks/workstreams, create a sibling worktree (`git worktree add ../<repo>-<slug> -b <PIC>_<what-is-done> dev`).
   - Verify `.githooks` is active (`git config core.hooksPath .githooks`).

## Expected Output
- Verified non-protected isolated branch or worktree ready for atomic commits, with overlapping branch conflicts checked and documented in `PLAN.md`.
