# <Project Name> — Project Context

## 1. Purpose & Scope
- **What it does:** <1–2 sentences on the core problem and users>
- **Primary users / actors:** <e.g., internal ops, B2B customers, end-consumers, external API partners>
- **Explicit non-goals (out of scope for v1):**
  - <e.g., billing, native mobile app, multi-currency>

## 2. Operational Profile & Constraints
- **Availability / Scale:** `<restart-tolerant/MVP | HA N >= 2>` — <expected users/req/s/data growth over 1–3y>
- **Exposure / Data Sensitivity:** `<internal/low | internet-facing / PII / regulated>` — <key compliance, residency, or retention rules if any>
- **Target Cloud:** `<locked: AWS / GCP / Azure (region) | none / cloud-agnostic>` *(locking a cloud enables cloud-managed services + production IaC/CD)*
- **Environments:** `<e.g., local, staging, prod>` *(note if a deployed `sandbox` requires simulated externals)*
- **Stack / Tooling Overrides:** `<use defaults | e.g., Go + Postgres + ko, unified TypeScript/Next.js, Python/FastAPI>`

## 3. Surfaces, Tenancy & Auth
- **Tenancy:** `<single-tenant | multi-tenant B2B (org_id) | per-user>`
- **Surfaces & Roles:**
  | Surface | Audience / Roles | Notes (UI/API, embedding/iframe, desktop/mobile) |
  | --- | --- | --- |
  | `<e.g., Web App>` | `<admin, member>` | `<responsive desktop+mobile>` |
  | `<e.g., Partner API>` | `<API key>` | `<webhooks / REST>` |
- **Auth preference:** `<corporate IdP | cloud IdP | managed OIDC | vetted in-app auth | API keys only | open>`

## 4. Core Domain, Invariants & Flows
- **Core concepts / entities:** <3–6 bullet list of main domain concepts>
- **Non-negotiable invariants & rules:**
  - <e.g., exact minor-unit money, strict tenant isolation, idempotent writes, state transition rules, PII redaction/purge rules>
- **Top workflows (sync & async/scheduled):**
  1. <e.g., User creates X -> background job sends Y -> webhook notifies Z>
  2. <e.g., Daily scheduled reconciliation / cleanup>

## 5. External Dependencies
| External / Vendor | Purpose | Status (`ready` / `spec-or-cred-gated` / `undecided`) |
| --- | --- | --- |
| `<e.g., Email provider>` | `<transactional emails>` | `<undecided>` |
| `<e.g., Partner API>` | `<settlements>` | `<spec-or-cred-gated>` |

## 6. Open Decisions *(for Phase 1 Discovery)*
- <Optional: 1–3 unresolved product/domain forks you want the architect to challenge and help lock>