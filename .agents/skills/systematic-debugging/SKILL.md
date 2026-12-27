---
name: systematic-debugging
description: >-
  Stage 3 debugging workflow for bugs, runtime errors, and test/CI failures.
  Use before proposing or applying any fix to enforce 4-phase root-cause
  investigation rather than symptom patching.
---

# Systematic Debugging

**Iron Law:** *NO FIXES WITHOUT ROOT CAUSE INVESTIGATION FIRST — symptom patches are failure.*

## 4-Phase Root Cause Flow

1. **Reproduce & Trace Callers:**
   - Reproduce the failure deterministically.
   - Read complete error messages, PHP/Apache/MariaDB/Playwright logs, and exit codes.
   - Grep all callers, includes, forms, and DB queries touching the failing path.
2. **Compare Failing vs. Working Paths:**
   - Diff working inputs/states/environments against failing ones (e.g., session state, SQL parameters, file permissions, headers already sent, Docker env vars).
3. **Test One Falsifiable Hypothesis at a Time:**
   - State a single clear hypothesis and run one minimal check to confirm or refute it. Never stack speculative edits.
4. **Single Root-Cause Patch + Regression Test:**
   - Patch the underlying root cause once in shared code (respecting Formal Contract Change Control if behavior/contracts must change).
   - Add a regression test verifying both the bug fix and existing Preservation Invariants.

## Expected Output
- Proven root cause diagnosis, single clean root-cause fix, and passing regression test preventing recurrence.
