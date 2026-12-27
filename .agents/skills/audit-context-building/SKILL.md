---
name: audit-context-building
description: >-
  Stage 5 backend security context-building skill. Use during review of
  sensitive authentication, authorization, session, SQL, file upload, or CI/CD
  code to explicitly map function assumptions, invariants, and trust boundaries
  before concluding a security review.
---

# Audit Context Building — Security Trust-Boundary Mapping (Stage 5)

**Iron Law:** *Map every attacker-controlled input, assumption, invariant, and trust boundary on sensitive backend and CI code before issuing a security verdict.*

## Workflow (In-Context Deep Dive)

1. **Identify Sensitive Surfaces:** List all touched/related endpoints and scripts handling auth (`login_proses.php`, `logout.php`), authorization (`admin.php`, `halstatus.php`, `status.php`, `hapus.php`), uploads (`proses_tambah.php`, `api/gambar/`), DB queries (`koneksi.php`, SQL migrations), secrets, or CI/CD workflows.
2. **Trace Input -> Sink Paths:** For each surface, map:
   - **Untrusted Inputs:** `$_GET`, `$_POST`, `$_FILES`, `$_COOKIE`, HTTP headers, env vars, PR titles/branches/inputs in GitHub Actions.
   - **Trust Boundaries:** Where authentication, role check, CSRF verification, input validation, parameterization, and output escaping happen (or are missing!).
   - **CI/CD Supply-Chain & Injection Invariants:** Verify every workflow `uses:` is pinned to an immutable 40-char commit SHA, zero `${{ github.* }}` expressions are interpolated inside `run:` blocks (must pass via `env:`), security CLI versions are pinned, and workflow `permissions:` are least-privilege.
   - **Assumptions & Invariants:** State what each function assumes about callers/DB state and verify whether a hostile caller can violate it.
3. **Feed Findings into Stage 5 Review:** Report broken trust boundaries or violated invariants as **Blocking** security findings in `ponytail-review` format (`What this is · Problem · Fix · If we skip it`).

## Expected Output
- Concise trust-boundary and invariant map for sensitive changes, confirming zero unmitigated security flaws or listing Blocking findings for the PR review.
