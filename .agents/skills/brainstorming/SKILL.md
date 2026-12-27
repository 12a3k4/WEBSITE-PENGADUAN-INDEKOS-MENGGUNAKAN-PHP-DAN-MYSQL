---
name: brainstorming
description: >-
  Stage 1-2 specification and design exploration skill for M/L/XL tasks. Use
  before writing any code to audit codebase context, confirm Human PIC and Role
  Execution Mode, evaluate concrete trade-offs, and produce an unambiguous
  SPEC.md and CONTRACT.md for human approval.
---

# Brainstorming — Stage 1–2 Specification & Design Discovery

**Iron Law:** *Find out what the human actually wants and why before building — never build on thin assumptions, and write ZERO source code in Stage 1.*

## Workflow

1. **Enforce Stage 0 & Startup Questions Upfront:**
   - Confirm Stage 0 task classification (`XS`/`S`/`M`/`L`/`XL`) and **Mandatory Risk Override** (Auth, Authorization, Sensitive Data, Financial Transactions, DB Migrations -> disqualified from `XS`).
   - Always ask upfront:
     1. **Human PIC** (never AI).
     2. **Role Execution Mode:** *Different Agents/PICs (Stage Handoff)* (default for M/L/XL to avoid token exhaustion) vs. *Same-Agent Subagent Squad*.
2. **Context Audit:** Inspect relevant existing files, database schema (`api/layanan_pengaduan.sql`), routes, and configs before proposing solutions.
3. **Concrete Trade-Offs:** Present 2–3 concrete design approaches with trade-offs (security, complexity, migration risk, maintainability) and a clear recommendation.
4. **Playback & Decomposition:** Play back understanding to the user, resolve all open questions, and split independent subsystems where appropriate.
5. **Produce Stage 1 Artifacts:** Draft `docs/tasks/<id>/SPEC.md` (objectives, FR/NFR, business rules, data/sec/perf reqs, constraints, EARS ACs `WHEN`/`IF`/`SHALL`, Non-Goals, Preservation Invariants, traceability) and `docs/tasks/<id>/CONTRACT.md` v1.

## Exit Gate
- `SPEC.md` + `CONTRACT.md` v1 confirmed complete and explicitly marked **`Status: APPROVED`** by Human PIC. Zero source code modified prior to approval.
