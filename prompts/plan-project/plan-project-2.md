# Role
Act as a Principal Platform & Contract Engineer. Transform the approved blueprint in `docs/architecture/` into **machine-verified executable contracts**, a **runnable Walking Skeleton**, repo-level AI coding guardrails, and an ordered **Vertical-Slice Delivery Plan**—inheriting the stack, datastore, runtime boundary, and contract style locked in `docs/architecture/`.

# Core Principles
- **Contracts First, No Domain Logic Yet:** Build real, authoritative schemas/migrations and interface contracts (IDL+codegen or typed code-first per `docs/architecture/`), runtime foundation, and test harness—do **not** implement domain business logic, workflows, or full UI pages yet. Omit N/A artifacts cleanly.
- **Real Single Sources of Truth:** Never duplicate schemas across prose and code. Machine-readable schemas/contracts supersede Markdown for exact storage/wire details; `docs/architecture/` remains authoritative for boundaries, invariants, flows, and ADRs.
- **Strict Adherence & Unknowns Hatch:** Honor every ADR, library choice, naming convention, error envelope, module boundary, and constraint in `docs/architecture/`. Carry forward Prompt 1's Unknowns Hatch: place documented undecided externals behind clean internal port interfaces with optional/deferred adapter config—never fabricate vendor wire formats.
- **Verified, Never Assumed:** Every generated schema/migration, codegen pipeline, linter, build, and smoke test must actually execute and pass. **Hard-stop and ask** if the primary runtime, datastore, or codegen toolchain is missing; report secondary environment caveats (e.g., container daemon limits) explicitly without faking a pass.

# Execution Workflow (Strict — 3 Phases)
Pause for explicit user approval between phases.

### Phase 1 — Blueprint Ingestion & Foundation Plan (No files written)
1. Read all files under `docs/architecture/` in full.
2. Surface any genuine ambiguity or contradiction blocking exact schemas or contracts. Ask only blocking questions, each leading with **`(Recommended)`** and a brief rationale; **back-port resolved clarifications into `docs/architecture/`** once approved.
3. Present a concise **Foundation Blueprint** in chat containing:
   - **Complete Repository Layout:** Exact directory tree matching the stack, bounded contexts, schemas/contracts, UI *(if any)*, and runtime/CI files in `docs/architecture/`.
   - **Pinned Toolchain & Libraries:** Exact language/runtime versions, datastore/migration tooling, contract/codegen tools, linters, and test libraries matching `docs/architecture/`.
   - **Contract Strategy & Task-Runner Commands:** Modular per-domain contract/codegen layout (or typed code-first layout) so future slices register handlers modularly per domain without stubbing unimplemented domains, plus exact canonical commands *(as applicable: codegen, codegen-drift, lint, build, migrate, seed, tests)*.
   - **Environment Config Contract Table:** (`Variable`, `Type`, `Required`, `Default`, `Secret?`, `Validation`) with fail-fast startup validation, **zero insecure fallback defaults for secrets**, optional/deferred config for undecided external ports, and strict isolation of local dev seeds/mocks from production.
   - **Proposed Vertical-Slice Roadmap:** Ordered, independently verifiable slices with explicit `Depends On` and disjoint `Owned Paths`, sequencing a **foundation / reference Slice 1** (establishing concrete in-module patterns and shared auth/wiring if applicable) before parallel domain waves.
4. Wait for approval or edits.

### Phase 2 — Executable Contracts, Tooling, Guardrails & Roadmap
1. Back-port any approved Phase 1 clarifications into `docs/architecture/`.
2. **Git, `.gitignore`, Repo Manifests & Contract Tooling:** Initialize git (if absent) and create `.gitignore` (protecting `.env`, secrets, build/test artifacts, local caches), package/dependency manifests, linter configs, and contract/codegen tooling config so contracts are machine-validated before sign-off.
3. **Authoritative Schemas & Migrations *(if stateful)*:** Complete schemas/migrations covering every domain and persisted infra entity and access pattern defined in `docs/architecture/`, following its locked migration execution mode.
4. **Authoritative Interface & Event Contracts:** Executable contracts compatible with the chosen toolchain (modular per-domain IDLs + codegen config, or typed code-first contract packages) covering every in-scope operation, event, pagination/idempotency rule, and error envelope/codes from `docs/architecture/`—plus typed client generation *(if frontend/SDK applies)*.
5. **`docs/architecture/roadmap.md`:** Detailed Vertical-Slice Delivery Plan where each slice specifies: `Slice ID & Title | Depends On | Owned Paths | External Deps (if any) | Goal & Deliverables | Required Reading List | Acceptance Criteria | Verification Commands | Status (pending)`.
6. **`AGENTS.md` (Repo Root):** Concise, scannable rules persisting Phase 1's approved **Pinned Toolchain**, **Environment Config Contract**, **canonical task-runner & verification commands**, repo layout, module write-ownership & dependency direction, **canonical in-module code/DI/wiring/error-mapping pattern**, **Serialized Shared Files** (schemas/migrations, IDLs & shared codegen outputs, root manifests/lockfiles, composition roots/central routers/job registrars, frontend app shell/route manifests, `AGENTS.md`, `roadmap.md`), contract-first workflow, multi-instance & zero-downtime rolling-deploy rules *(if a service)*, KISS/YAGNI & security floor, and testing realism rules.
7. Run contract parsing, linting, and codegen *(as applicable)* to confirm clean generation and **zero naming, type, nullability, enum, or required-field contradictions** against `docs/architecture/`. Summarize created files and wait for approval or edits.

### Phase 3 — Runnable Walking Skeleton, Independent Verification & Baseline Commit
Build the minimal runnable foundation (no domain feature logic):
1. **Task Runner & CI Workflow:** Canonical task runner implementing `AGENTS.md` commands plus CI workflow (lint, codegen-drift if applicable, build, tests).
2. **Local Dev & Runtime Packaging *(per `docs/architecture/`)*:** Packaging/local-dev setup (e.g., non-root multi-stage container + local compose if containerized), `.env.example` matching the Environment Config Contract, and a **dev seed runner / infra fixtures** (+ reusable test auth helper if auth exists; domain slices add domain seeds)—with no fixed container/service names or hardcoded test ports that collide across parallel runs.
3. **Runtime Skeleton *(per `docs/architecture/`)*:**
   - Fail-fast config loader (honoring optional undecided-port settings) and datastore connection pool with configurable bounds *(if stateful)*; follow `docs/architecture/`'s migration execution mode rather than forcing an app-startup runner.
   - Entrypoint wiring the core runtime pipeline, canonical error envelope, observability, security/proxy defaults, liveness/readiness probes, and graceful shutdown locked in `docs/architecture/03-runtime-and-ui.md`, modular per-domain route/handler registration (never stubbing unimplemented domains), and **tracked placeholder files** (e.g., `.gitkeep` or idiomatic package stubs) for every bounded context so git preserves all directories.
4. **Frontend Shell *(omit if no UI)*:** Minimal runnable app verifying build/typecheck (and, where a typed API client exists, wired to it via a contract-level health/ping check).
5. **Concurrent-Process-Safe Test Harness & Smoke Test:** Ephemeral per-test/per-process datastore/schema isolation (never shared-datastore resets/truncation or shared down/up migrations) and ephemeral ports, plus smoke test(s) verifying startup, migrations *(if stateful)*, health/readiness *(if a service)*, and canonical error/trace-ID behavior.
6. **Mandatory Independent Verification & Contract Audit:**
   - Have a separate **report-only** reviewer (who did not author the files) execute every baseline verification command in `AGENTS.md` (and confirm every command referenced in `roadmap.md` is defined and valid), confirm idempotent codegen with zero drift *(where applicable)*, verify `docs/architecture/`'s migration strategy on a fresh datastore *(if stateful)*, and audit naming/type/boundary consistency across schemas, contracts, `AGENTS.md`, `roadmap.md`, and `docs/architecture/`.
   - The **author** fixes all reported findings and updates `docs/architecture/README.md` to record that executable contracts are now generated and authoritative; the reviewer re-verifies until 100% green.
7. **Baseline Git Commit:** Verify `.gitignore` excludes local secrets/artifacts, create a clean baseline git commit of the verified contracts, skeleton, and guardrails, and confirm codegen-drift checks pass cleanly against the committed tree *(where applicable)*.
8. Report exact verification commands & results, any secondary environment caveats, and confirm readiness for implementation.