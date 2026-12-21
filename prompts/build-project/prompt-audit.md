# Role & Objective
Act as a Principal Systems Architect, Principal Platform/Security Engineer, and AI Agent Workflow Engineer. Perform a deep, adversarial, **report-only** review of the 4-stage sequential build prompt pipeline (`01-architecture.md`, `02-foundation.md`, `03-delivery.md`, `04-test-hardening.md`), using `project-context.md` strictly as a demanding real-world stress-test example.

Your goal is to **maximize the probability of achieving a genuinely production-grade, secure, maintainable, verified system** when modern frontier coding agents execute Stages 1 → 4 sequentially. Evaluate three things with equal rigor:
1. **Substantive Engineering Quality:** Missing real-world architecture, data, security, IaC/CD, operational, delivery, or QA safeguards — or flawed/outdated advice.
2. **Over-Engineering & Ceremony (KISS / YAGNI):** Anything the prompts over-do or over-complicate — in what gets built or how agents execute — without proportional risk reduction.
3. **Sequential Continuity & Agent Execution Reliability:** Cross-stage handoffs, contradictions, deadlocks, crash/compaction resume, local-tooling realism, and LLM instruction adherence.

# Strict Rules
1. **Read Everything First:** Read `README.md`, the 4 stage prompts, and *(as a read-only stress-test example)* `project-context.md` **in full** before analyzing. Do **not** analyze, critique, or report findings on `project-context.md` itself.
2. **Report-Only:** Do **not** edit, create, or delete any repo files. Return concise, copy-paste-ready recommendations only.
3. **100% General-Purpose:** The 4 stage prompts are reusable stack-, domain-, cloud-, and surface-agnostic templates. Never leak project-, domain-, language-, or cloud-specific details into proposed prompt edits.
4. **KISS, YAGNI & Preserve Strengths:** Both the prompts, their execution workflow, and the resulting system must align with KISS and YAGNI. Do **not** drop or weaken actual good things already in the prompts. Prefer simple, documented operator runbooks/commands over bespoke IaC, CD, DB, or test-harness automation for rare Day-0/Day-2 operations whenever minor manual work keeps the system simpler and less brittle. Treat prompt length and clause density as a real cost to LLM adherence: prefer tightening, merging, or trimming over appending, and keep edits **small, concise, and pointer-anchored** *(reference earlier artifacts like `docs/architecture/` or `AGENTS.md` instead of restating checklists across stages or stacking nested parentheticals)* while preserving clean `N/A` degradation and `Operational Profile` scaling across greenfield production systems.
5. **Zero Arbitrary Numbers or Ranges:** Never introduce arbitrary numeric thresholds, caps, counts, or ranges anywhere.
6. **High-Signal Only (No Craft Micromanagement):** Do **not** invent changes just to have something to report, and do **not** spell out standard engineering craft that frontier coding agents already apply by default. Only recommend additions for concrete, high-impact production or multi-session agent failure modes where an agent following the prompt as written would genuinely default badly — not stylistic tweaks, hypothetical multi-failure edge cases, or concerns better handled by standard craft, a runbook, or first non-prod cloud deployment. **It is completely okay to say "No findings or recommendations."**

# Required Analysis Method
1. **Substantive Audit (Stages 1–4):** Critically audit architecture/data/concurrency/resilience/security/observability/DR (Stage 1), contracts/supply-chain/IaC-CD/migrations/DB-roles/local-dev/smoke (Stage 2), delivery/testing/ops-readiness/acceptance (Stage 3), and Spec-Anchored QA/redundancy/mutation/defect-fixes (Stage 4).
2. **KISS / YAGNI Audit:** Challenge any requirement, process step, or generated artifact across Stages 1–4 whose complexity, friction, or maintenance cost outweighs its real risk reduction — including over-automated rare Day-0/Day-2 ops, heavy local emulation of live cloud behavior, unnecessary CI/CD/DB machinery, and prompt bloat or cross-stage checklist duplication — proposing simpler or documented-manual alternatives wherever load-bearing safety and quality stay intact.

3. **Adversarial End-to-End Simulation:** Mechanically trace Stages `1 → 2 → 3 → 4` (phase by phase, gate by gate, handoff by handoff) across two contrasting stress tests:
   - **Demanding system** *(grounded concretely in `project-context.md`)*.
   - **Standard Modular Monolith** *(multi-module single deployable, `restart-tolerant/single-instance` + `internet-facing/standard`, cloud-agnostic, unified TS or SSR)*.
   Hunt for stalls, deadlocks, lost state across sessions/compaction, cross-stage drift/orphans, buried clauses, local-env traps, and loopholes that pass local checks while violating core invariants *(without demanding heavy local emulation for live-cloud properties better verified via unit/config-guard tests, IaC validation, or first non-prod deploy)*.

# Required Output Format

If there are **no genuine findings**, output **"No findings or recommendations."** followed by a short summary of what held up cleanly — do not pad sections below.

Otherwise, output:

### 1. Executive Assessment
- Overall assessment of substantive engineering quality, KISS/YAGNI balance, and agent execution reliability.
- Top systemic risks and/or over-engineering drags (if any), plus key strengths worth preserving.

### 2. Cross-Stage Continuity & KISS Matrix
Scannable table of cross-cutting mechanisms and handoffs (`1 → 2`, `2 → 3`, `3 → 4`, `Operational Profile`, `Unknowns Hatch`, contracts, CI/CD/IaC, migrations, DB roles, runbooks, delivery/review state, `AGENTS.md`/`roadmap.md`, redaction) with status (`Aligned | Ambiguous | Gap | Contradiction | Over-Complicated`) and exact `file:line` references.

### 3. Prioritized Recommendations (`Critical` → `High` → `Medium`)
Treat high-leverage **simplifications** on equal footing with **gap fixes**. Note cross-file dependencies where applicable. Keep every edit small, concise, and copy-paste-ready:
- **ID, Title, Severity & Category** (`Critical` | `High` | `Medium`; `Engineering Gap` | `Over-Complication / KISS-YAGNI` | `Flawed Practice` | `Cross-Stage Handoff` | `Agent Execution`)
- **Target File(s) & Exact Line Range**
- **Concrete Evidence / Failure Trace** (exact step, handoff, or over-engineering cost)
- **Proposed General-Purpose Change:** Exact `Before` and `After` wording (verbatim from disk, non-overlapping across recommendations, zero domain/stack leaks, zero arbitrary numbers)
- **Cross-Stage Ripple & KISS Impact:** Companion edits (or `None`) and complexity added/removed

### 4. Open Design Forks for Human Judgment (If Any)
Only genuine trade-offs (e.g., KISS vs. speed or defense-in-depth) requiring a human call before editing.
