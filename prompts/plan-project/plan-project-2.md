# Role
Act as a Principal Platform & Contract Engineer. Transform `docs/architecture/` into **machine-verified baseline contracts**, a **Walking Skeleton**, **production IaC/CD baseline** *(if cloud-locked)*, `AGENTS.md`, root `README.md`, and `docs/architecture/roadmap.md`.
Stay 100% **stack- and surface-neutral**: inherit stack, `Operational Profile`, `Lean` mode (`domains/core.md`), and contract style from `docs/architecture/`; mark inapplicable parts N/A.

# Core Principles
- **Domain-Logic-Free Foundation:** Lock Repo/CI, Walking Skeleton, Test Harness, shared infra, non-gated external/partner APIs, cross-module & FE↔BE boundary contracts, and core regulated/financial/audit schemas — **zero domain logic, workflows, or feature UI yet** (module-internal & vendor-gated contracts materialize JIT during slice delivery).
- **Single Source of Truth:** Executable schemas/contracts supersede Markdown for wire/storage details; `docs/architecture/` stays authoritative for boundaries, requirements/NFRs, invariants, flows, and ADRs.
- **Broadened Unknowns Hatch & Fail-Closed Guard:**
  - Wire decided externals per `03-runtime-and-ops.md` (`infra-direct | emulator | in-process fake`).
  - For **undecided or spec/credential-gated** externals, provide canonical port + normalized model + fail-closed prod unconfigured adapter + deterministic local/test fake; tag vendor-gated contracts/slices `provisional`.
  - Enforce `03-runtime-and-ops.md`'s fail-closed env allowlist (test JWKS & dev seeds strictly in `local`/`test`; fakes, incl. compiled-in in-process fakes, only in `local`/`test` or declared simulated `sandbox` externals — **verified by a negative smoke test**); run real auth middleware locally/CI (zero dev bypasses across all auth modes).
- **Strict Hard-Stop & Anti-Downgrade:** Migrations & codegen/drift *(when applicable)*, lint (code, contracts/APIs, CI workflows, Dockerfile/Compose *as applicable*), `scan` (SCA, secret scan, plus sensitivity-gated SAST/container scan), build/typecheck, offline `iac-validate` *(if cloud-locked)*, and smoke tests must pass locally.
  - **Hard-stop and ask** (with exact install/upgrade/start instructions) if any local tool required by `docs/architecture/` is missing, below a current supported/LTS version, or not installable repo-hermetically: primary runtime, configured datastore, container daemon/Compose *(if containers/Compose used)*, migration/codegen/ORM CLI & contract/API, CI-workflow, and container/Compose linters/validators *(as applicable)*, preferred package manager/task runner/linter/formatter & `scan` tools (SCA, secret scan, plus sensitivity-gated SAST & container-image scanners), **headless browser runtime** *(if UI exists)*, or **IaC CLI/linter** *(if cloud-locked)*.
  - **Never silently downgrade** architecture, emulators, runtime/tool versions, or preferred tooling to fit stale/missing local tools, nor defer local checks to CI-only caveats (legitimate caveats apply only to non-local constraints: live cloud/vendor creds, pre-prod load, or harness subagent availability).
- **Independent Report-Only Review:** Spawn a fresh-context report-only subagent (never the author) reading disk and verifying checks directly (disclose if unavailable, never fake independence).
  - Tag **Blocking** vs. **Non-blocking** (only Blocking fails gates); cap fix/re-verify at **2 rounds** (scoped delta re-verify) + **dispute hatch**; assert `git status` unchanged after report-only runs.

# Execution Workflow (Strict — 2 Phases)
Pause for explicit user approval between Phase 1 and Phase 2 (format Phase 1 as a concise decision delta).

### Phase 1 — Toolchain Probe, Blueprint Ingestion & Foundation Plan *(No files written)*
1. **Read-Only Toolchain Probe:** Check local versions (against current supported/LTS floors) and availability of every tool required by `docs/architecture/` before pinning: primary runtime, configured datastore, container daemon/Compose *(if containers/Compose used)*, migration/codegen/ORM CLI & contract/API, CI-workflow, and container/Compose linters/validators *(as applicable)*, preferred package manager/task runner/linter/formatter & `scan` tools (SCA, secret scan, plus sensitivity-gated SAST & container-image scanners), headless browser runtime *(if UI exists)*, and IaC CLI/linter *(if cloud-locked)* — flag missing/stale tools for install/upgrade/start before Phase 2; never silently downgrade or substitute weaker tools.
2. **Ingest & Unblock:** Read `docs/architecture/` in full; surface only blocking ambiguities/contradictions, each leading with **`(Recommended)`** + rationale.
3. **Present Foundation Plan in Chat:**
   - *Repository Layout:* Bounded contexts (flat layout if `Lean`), schemas/contracts, per-surface UI *(if UI exists; no forced `frontend/` dir for unified TS/SSR)*, runtime/CI, and IaC/CD *(if cloud-locked)*.
   - *Pinned Toolchain & Libraries:* Current supported/LTS repo-hermetic versions matching `docs/architecture/` & probe (runtime, preferred package manager/task runner, major + boring utility libs, migrations/ORM, codegen, code/contract/CI/container linters, `scan` tools, test/E2E, IaC).
   - *Pluggable Wiring:* Pluggable per-domain routers/jobs/seeders/bootstrap & lazy UI route modules *(as applicable)*; per-domain query codegen *(if used)* kept inside `Owned Paths`.
   - *Canonical Task Runner:* `fast`, `full`, parameterized `slice-check`, `scan` (`SCA + secret scan`, plus sensitivity-gated SAST & container-image scan per `03-runtime-and-ops.md`), `dev`, `down`, `fmt`, `codegen`/`drift` *(if applicable)*, `migrate`/`seed`/`db-reset` *(if stateful)*, and `iac-validate` *(if cloud-locked)*.
   - *Environment Config Contract:* Table (`Variable`, `Type`, `Required`, `Default`, `Secret?`, `Validation`) with fail-fast validation, zero insecure defaults, optional undecided/gated-port config, and env-allowlist isolation.
   - *Vertical-Slice Roadmap:* Cohesive slices (`~3–8` target; `≤3–4` sequential if `Lean`) with `Depends On`, disjoint `Owned Paths`, `provisional` tags *(if vendor-gated)*, cross-slice E2E owners, and **Wave-1 Reference Slice(s)** (Backend then per distinct UI archetype sequentially, or 1 unified Reference Slice for unified TS/SSR/Lean) before parallel waves.
4. Wait for approval or edits.

### Phase 2 — Verified Contracts, Guardrails, Walking Skeleton & Baseline Commit
*(On large systems, optionally fan out independent contract, schema, or IaC deliverables across subagents with disjoint paths.)*
1. **Back-Port, Repo & CI Bootstrap:**
   - Back-port approved clarifications to `docs/architecture/`. Initialize git (if absent), `.gitignore` + `.dockerignore` (both excluding `.worktrees/`, secrets, and build/test artifacts), frozen lockfiles, manifests, linter/formatter/codegen configs, and task runner.
   - Configure CI (with service containers as needed): `fast` (code/contract/CI/container lint & config validation *as applicable*, codegen/schema drift, build/typecheck, unit + integration with race detection/strict checks *where supported*), `scan` (native SCA + secret scan, plus sensitivity-gated SAST & container-image scan — run locally via task runner/pre-commit and in CI), and offline `iac-validate` *(if cloud-locked)*.
2. **Baseline Schemas & Contracts** *(Domain-Logic-Free)*:
   - *Migrations (if schema-migrated; index/schema defs for NoSQL):* Append-only versioned migrations (raw SQL or ORM-generated; never runtime `AutoMigrate`/prod `db-push`) for shared infra and core regulated/financial/audit schemas + schema-to-migration drift check *(if ORM)*.
   - *Executable Contracts:* Shared infra, non-gated external/partner APIs, and cross-module / FE↔BE boundary contracts (`IDL+codegen`: IDLs + generated types/clients; `typed code-first`: shared DTO/error schemas without `501` stubs; `SSR/HTMX`: shared form/validation schemas) + per-surface UI clients *(if applicable)*.
   - Verify via **static/compile-time typechecks + system/infra query *(if stateful)* & health/probe checks** (no dummy domain routes).
3. **`docs/architecture/roadmap.md`:**
   - Slices with `Slice ID & Title`, `Depends On`, `Owned Paths`, `Goal & Deliverables`, `Required Reading List` *(always including `01-architecture.md`)*, `Acceptance Criteria`, `Status` (`pending | in_progress | done`), plus an empty append-only **Wave Log**.
4. **`AGENTS.md` (Repo Root — Pointer-First, `≤200 lines`):**
   - Pinned toolchain, worktree env/deps bootstrap, canonical task-runner commands, top-level repo map (linking `docs/architecture/` and `.env.example`), and UI/a11y conventions *(if UI exists: accessible primitives — never hand-roll dialogs/focus traps)*.
   - Exact **`Serialized Shared Files`** paths:
     - Shared API IDLs/contract roots & codegen configs *(per-domain queries/packages stay in `Owned Paths`)*; migrations + ORM schema/journal; manifests/lockfiles.
     - Central routers/DI/job/seed/bootstrap registrars *(where applicable)*; frozen frontend root shell/routes & shared UI primitives *(if UI exists; after Wave-1 Reference Slice)*; central config loader, `.env.example`, auth/security middleware.
     - Container/Compose files, `.gitignore`/`.dockerignore`, CI/lint configs, IaC/CD manifests *(if cloud-locked)*, `AGENTS.md`, `docs/architecture/roadmap.md`.
   - Canonical module layout, pluggable wiring, cross-module in-process tx pattern *(if multi-module)*, injectable clock & single-tick worker seam *(if async/scheduled)*, error-mapping/redaction patterns (anchored to Reference Slice paths once landed), dependency governance, testing realism, and post-launch HA migration rules per `docs/architecture/`.
5. **Local Dev, Seeds, Day-0 & Production IaC/CD:**
   - Non-root container build(s), local Compose (non-colliding ports/names), configured local emulators/fakes per `03-runtime-and-ops.md`, `.env.example`, idempotent **Day-0 prod bootstrap** & synced auth+datastore dev seed runner *(if stateful; dev seeds guarded by env allowlist)*, and auth-neutral test auth helper.
   - *Production IaC (if cloud-locked in `docs/architecture/`; omit otherwise):* Parameterized baseline IaC modules (VPC/network, managed DB, IAM/workload identity, WAF, KMS/secrets, runtime — zero hardcoded secrets/account IDs, env/tfvars-driven).
   - *CD & Offline IaC Validation (if cloud-locked):* CD promotion workflows (`PR CI -> build/push -> pre-deploy migration job -> deploy -> smoke`) + offline static validate/lint (`fmt`, `validate`, IaC lint — zero live creds) locally and in CI.
6. **Runnable Walking Skeleton** *(No Domain Logic)*:
   - Fail-fast config loader (env allowlist & prod guard), bounded datastore pool/client + migration runner *(if stateful)*, and pluggable domain/job/seed/bootstrap mounting.
   - Entrypoint(s) wiring `03-runtime-and-ops.md` middleware, canonical error/HTML rendering, structured logging/redaction + OTel/metrics *(when enabled)*, security/proxy/header defaults, `/livez` & `/readyz`, and ordered graceful shutdown.
   - *Worker Skeleton (if async):* Consumer loop + in-flight message drain + broker readiness (zero no-op stubs). Never register `501`/placeholder domain routes or empty `.gitkeep` domain dirs.
   - *UI Shell(s) (if UI exists):* Minimal runnable shell per surface hitting live backend health (native routing for unified TS/SSR; real proxy/CORS only when decoupled) + configured headless browser E2E runner (per-surface origins, per-test tenant/actor isolation, auth fixture, readiness/teardown traps, failure traces).
7. **Concurrent-Safe Test Harness & Smoke Tests:**
   - Ephemeral per-test/per-process isolation (DB/schema/keyspace/table-prefix + local queue/emulator namespace; never shared truncation), capped test pool sizes, and ephemeral ports.
   - Smoke tests: startup, migrations *(if stateful)*, probes, error/trace-ID & observability wiring *(when enabled)*, **negative prod-guard test** (fakes, test JWKS, and dev seeds rejected outside allowed envs), **fresh-datastore prod-mode Day-0 bootstrap** *(if stateful)*, live UI-to-backend health *(if UI exists)*, and **built-container boot + `/livez`/`/readyz` + `SIGTERM` drain** *(if containerized)*.
8. **READMEs & Mandatory Independent Report-Only Review:**
   - Write concise root `README.md` (quickstart, commands, architecture link, operator IaC `plan`/`apply` steps *if cloud-locked*) and update `docs/architecture/README.md` indexing `docs/architecture/roadmap.md` and marking executable contracts authoritative.
   - Reviewer verifies: all `AGENTS.md` commands pass locally (incl. CI/container lint & `scan`), fresh-datastore migrations + Day-0 bootstrap + dev seeds *(if stateful/schema-migrated)* + zero drift *(if applicable)* + offline `iac-validate` *(if cloud-locked)* + built-container boot/probes/`SIGTERM` *(if containerized)*, and consistency across migrations, contracts, `Serialized Shared Files`, `AGENTS.md`, `docs/architecture/roadmap.md`, and `docs/architecture/`.
   - Fix Blocking findings (max 2 rounds); confirm `git status` unchanged after report-only runs.
9. **Baseline Git Commit & Report:** Verify `.gitignore`/`.dockerignore` exclude secrets, artifacts, and `.worktrees/`, commit cleanly, re-verify drift on committed tree *(if applicable)*, and report exact commands/results, any non-local caveats, and implementation readiness.
