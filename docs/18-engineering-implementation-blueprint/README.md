# Engineering Implementation Blueprint — Data Model, API Contracts, Domain Events, Permissions and Integration Plan

**Status:** `DECIDED` — engineering domain documentation  
**Domain ID:** `18-engineering-implementation-blueprint`

## Purpose

This domain converts approved product, operations, trust, safety, booking and UX decisions (Domains 07–15, 17) into a **technology-neutral but implementation-ready engineering blueprint**. Future implementation must not require inventing core marketplace rules during coding.

**This is not executable architecture, database schema, API implementation, code generation, or external-provider selection.**

## Relationship to Prior Domains

| Domain | Blueprint use |
|--------|----------------|
| [07 — Identity](../07-identity-organisation-and-provider-model/) | Actor context, roles, Provider Organisation |
| [08 — Discovery](../08-map-search-and-discovery/) | Search, geographic context modules |
| [09 — Services](../09-service-catalogue-pricing-client-eligibility-and-consultation-model/) | Offerings, consultation |
| [10 — Booking](../10-availability-booking-scheduling-cancellation-and-waitlist-model/) | Atomic booking, concurrency |
| [11 — Payments](../11-payments-booking-credit-refunds-provider-revenue-and-finance-boundaries/) | Finance module boundaries |
| [12 — Customer Experience](../12-customer-experience-notifications-reviews-complaints-and-retention-model/) | Notifications, routines |
| [13 — Provider Ops](../13-provider-operating-system-team-workflows-and-daily-operations-model/) | Provider operational APIs |
| [14 — Platform Ops Module](../14-platform-operations-module-inside-existing-nextjs-website/) | Host integration boundary |
| [15 — Trust/Safety](../15-trust-safety-privacy-abuse-prevention-and-platform-governance-model/) | Audit, evidence, protective actions |
| [17 — IA/UX](../17-product-information-architecture-ux-flows-and-cross-app-design-foundation/) | Client surfaces and handoffs |

Domain 16 (Analytics) is `FUTURE_PHASE` — intentionally deferred.

## Core Backend and Clients

```text
Customer App ──────┐
Provider App ──────┼──► Core Backend API (process) ──► PostgreSQL (source of truth)
Host Ops Module ───┘         │
                             ├──► Redis (acceleration only)
                             └──► Worker (process) ──► Outbox / jobs / adapters
```

| Component | Role |
|-----------|------|
| **Core Backend API process** | REST `/v1/` commands and queries; authorisation; transactions |
| **Core Backend Worker process** | Outbox consumption, reminders, expiry, async follow-up |
| **PostgreSQL + PostGIS** | Authoritative marketplace state |
| **Redis + BullMQ** | Cache, locks, queues — not final truth |
| **Object storage** | Public and private media — metadata in Core Backend |
| **Customer / Provider Apps** | API clients only |
| **Existing Next.js Host Application** | Preserved; Operations Module is bounded API client |

## Modular Monolith Decision

One Core Backend codebase, separate API and Worker runtime processes — `DECIDED`. No default microservices — `DECIDED`.

## What This Domain Defines

| Topic | Document |
|-------|----------|
| Runtime boundary | [backend-modular-monolith-and-runtime-boundary.md](backend-modular-monolith-and-runtime-boundary.md) |
| Module ownership | [module-ownership-dependency-and-responsibility-map.md](module-ownership-dependency-and-responsibility-map.md) |
| Logical entities | [logical-entity-model-and-relationship-catalog.md](logical-entity-model-and-relationship-catalog.md) |
| Persistence | [persistence-source-of-truth-retention-and-archive-model.md](persistence-source-of-truth-retention-and-archive-model.md) |
| API conventions | [api-contract-conventions-versioning-and-error-model.md](api-contract-conventions-versioning-and-error-model.md) |
| API operations | [api-operation-catalog-and-client-access-boundary.md](api-operation-catalog-and-client-access-boundary.md) |
| AuthZ | [authentication-authorisation-scope-and-permission-enforcement-model.md](authentication-authorisation-scope-and-permission-enforcement-model.md) |
| Idempotency | [idempotency-command-safety-and-request-tracing-model.md](idempotency-command-safety-and-request-tracing-model.md) |
| Booking concurrency | [booking-transaction-availability-revalidation-and-concurrency-model.md](booking-transaction-availability-revalidation-and-concurrency-model.md) |
| Audit / events / outbox | [audit-domain-events-transactional-outbox-and-worker-model.md](audit-domain-events-transactional-outbox-and-worker-model.md) |
| Background jobs | [background-jobs-expiry-reminders-and-asynchronous-processing-model.md](background-jobs-expiry-reminders-and-asynchronous-processing-model.md) |
| Media | [media-upload-storage-access-and-private-public-separation-model.md](media-upload-storage-access-and-private-public-separation-model.md) |
| Adapters | [external-provider-adapter-and-integration-boundary-model.md](external-provider-adapter-and-integration-boundary-model.md) |
| Date/time/money | [date-time-money-locale-and-historical-snapshot-contract.md](date-time-money-locale-and-historical-snapshot-contract.md) |
| Migration / seed | [migration-compatibility-reference-data-and-seed-policy.md](migration-compatibility-reference-data-and-seed-policy.md) |
| Client integration | [cross-client-core-backend-integration-model.md](cross-client-core-backend-integration-model.md) |
| Build sequence | [implementation-dependency-graph-and-build-sequence.md](implementation-dependency-graph-and-build-sequence.md) |
| Requirements | [functional-requirements-catalog.md](functional-requirements-catalog.md) |
| Scenarios | [scenario-and-acceptance-catalog.md](scenario-and-acceptance-catalog.md) |
| Open decisions | [engineering-blueprint-open-decisions.md](engineering-blueprint-open-decisions.md) |
| Risks | [engineering-blueprint-risk-register.md](engineering-blueprint-risk-register.md) |
| Traceability | [engineering-blueprint-traceability-map.csv](engineering-blueprint-traceability-map.csv) |
| Readiness | [engineering-blueprint-readiness-report.md](engineering-blueprint-readiness-report.md) |

## What This Domain Intentionally Does Not Define

| Excluded | Status |
|----------|--------|
| Source code, TypeScript, NestJS implementation | `OUT_OF_SCOPE` |
| PostgreSQL DDL, SQL, ORM models, migrations | `OUT_OF_SCOPE` |
| OpenAPI YAML/JSON files | `OUT_OF_SCOPE` |
| API controllers, workers, SDKs | `OUT_OF_SCOPE` |
| External provider selection (SMS, push, payment, etc.) | `OPEN_DECISION` |
| Legal/tax/compliance conclusions | `OUT_OF_SCOPE` |
| Domain 16 analytics | `FUTURE_PHASE` |

## How Teams Should Use This Folder

| Role | Use |
|------|-----|
| **Backend engineers** | Modules, entities, transactions, events, API operation boundaries |
| **iOS engineers** | Client access matrix, error model, idempotency, no duplicated logic |
| **Next.js engineers** | Host integration boundary, internal API client rules |
| **QA** | SCN-ENG acceptance scenarios |
| **DevOps** | Runtime split, Redis scope, deployment compatibility |
| **Security** | AuthZ, media classes, audit, adapter boundaries |

## Decision Status Summary

| Area | Status |
|------|--------|
| Modular Monolith + API/Worker split | `DECIDED` |
| PostgreSQL authoritative; Redis non-authoritative | `DECIDED` |
| REST `/v1/`; OpenAPI as contract source (not created here) | `DECIDED` |
| Atomic booking + outbox + append-only audit | `DECIDED` |
| Authentication mechanism | `OPEN_DECISION` |
| Host session bridge | `OPEN_DECISION` |
| Idempotency key format | `OPEN_DECISION` |
| DB lock/constraint strategy for booking | `OPEN_DECISION` |
| Canonical money unit | `OPEN_DECISION` |

## Recommended Next Domain

**19 — Quality, Testing, Release, Monitoring and Incident Readiness Model**
