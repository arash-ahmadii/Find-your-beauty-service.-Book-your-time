# What Was Built — Documentation Inventory

**Project:** Find your beauty service. Book your time.  
**Repository type:** Documentation-only blueprint  
**Implementation status:** Not started (by design)

This file lists what exists in the repository so you can describe the project accurately on GitHub or in a portfolio.

---

## Executive summary

A **full-stack marketplace specification** for Iran’s beauty-services market: customer discovery and booking, provider operations, internal platform governance, payments boundaries, trust and safety, product information architecture, and an engineering implementation blueprint — **without any production code**.

---

## Layer 1 — Governance and foundation (Domains 00–06)

| Area | Contents |
|------|----------|
| **00 Governance** | Documentation protocol, decision register (ADRs), open questions |
| **01 Technical foundation** | System context, technology baseline, backend architecture, API/client rules, data/storage, background jobs |
| **02 Architecture decisions** | Future compatibility boundaries |
| **03 Data security & privacy** | Security and privacy baseline |
| **04 Infrastructure & operations** | Environment, deployment, backup/DR baselines |
| **05 Integration boundaries** | External provider adapter policy |
| **06 Technical risks** | Risk register, foundation readiness report |

**Purpose:** Shared rules before any product domain.

---

## Layer 2 — Product domains (07–15)

Each domain follows a consistent pattern where applicable:

- Domain concept documents  
- `functional-requirements-catalog.md`  
- `scenario-and-acceptance-catalog.md`  
- State machines (where relevant)  
- Open decisions and risk registers  
- Traceability CSV  
- Readiness report  

| Domain | Title | FR count | SCN count |
|--------|-------|--------|-----------|
| **07** | Identity, organisation and provider model | 30 | 24 |
| **08** | Map, search and discovery | 30 | 30 |
| **09** | Service catalogue, pricing, eligibility, consultation | 30 | 30 |
| **10** | Availability, booking, scheduling, cancellation, waitlist | 38 | 38 |
| **11** | Payments, booking credit, refunds, finance boundaries | 32 | 30 |
| **12** | Customer experience, notifications, reviews, complaints, retention | 35 | 34 |
| **13** | Provider operating system, team workflows, daily operations | 45 | 34 |
| **14** | Platform operations module inside existing Next.js website | 47 | 35 |
| **15** | Trust, safety, privacy, abuse prevention, platform governance | 33 | 35 |

**Domain 16** (Analytics, marketplace health, experimentation) — **intentionally not created** (`FUTURE_PHASE`).

---

## Layer 3 — Product IA and UX (Domain 17)

**Folder:** `docs/17-product-information-architecture-ux-flows-and-cross-app-design-foundation/`

| Deliverable | Count |
|-------------|------:|
| Files | 19 |
| Functional requirements (FR-IAUX) | 40 |
| Scenarios (SCN-IAUX) | 38 |
| Product surfaces documented | 50 |
| Cross-app journeys | 18 |
| Recovery states | 45 |
| Open decisions | 30 |
| Risks | 26 |

**Highlights:**

- Customer three-tab IA (`من`, `خدمات`, `حساب کاربری`)  
- Map-first discovery inside `خدمات`  
- Provider shared navigation with role adaptation  
- Screen responsibility atlas (not visual design)  
- Cross-app handoff boundaries  

---

## Layer 4 — Engineering blueprint (Domain 18)

**Folder:** `docs/18-engineering-implementation-blueprint/`

| Deliverable | Count |
|-------------|------:|
| Files | 24 |
| Logical modules (MOD-ENG) | 18 |
| Logical entities (ENT-ENG) | 55 |
| Functional requirements (FR-ENG) | 35 |
| Scenarios (SCN-ENG) | 35 |
| API operation groups (API-ENG) | 29 |
| Domain event categories | 10 |
| Background job categories | 12 |
| Open decisions | 25 |
| Risks | 31 |
| Build phases | 8 (PH-ENG-A through H) |

**Highlights:**

- Modular monolith, API + Worker processes  
- PostgreSQL authoritative, Redis non-authoritative  
- Atomic booking, outbox, append-only audit  
- Idempotency model, media public/private separation  
- Adapter boundaries for external providers  
- No DDL, SQL, OpenAPI files, or code  

---

## Layer 5 — Reference material

| Path | Purpose |
|------|---------|
| `reference/legacy-product-memory/` | Legacy product context (not automatic implementation requirement) |

---

## Totals (approximate)

| Artifact | Total |
|----------|------:|
| Markdown files in `docs/` | 208+ |
| Traceability CSV files | 11 |
| Functional requirements (all domains) | ~395 |
| Acceptance scenarios (all domains) | ~363 |
| Documentation domains | 17 active + foundation |

---

## What was explicitly NOT built

- NestJS / TypeScript source code  
- PostgreSQL schema, SQL, migrations, ORM models  
- Redis / Docker / infrastructure configs  
- OpenAPI YAML or JSON  
- Customer or Provider iOS projects  
- Next.js application changes  
- Wireframes, Figma, visual design system  
- Domain 16 analytics documentation  
- Third-party provider selection (SMS, payment, push, etc.)  

---

## Recommended next documentation domain (not yet created)

**19 — Quality, Testing, Release, Monitoring and Incident Readiness Model**

---

## Suggested GitHub repository description

> Complete documentation-only blueprint for a Persian-first beauty marketplace (map discovery, booking, provider ops, trust/safety). 395+ requirements, 360+ scenarios, engineering blueprint — no implementation code.
