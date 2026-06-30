# Technology Baseline

**Status:** `DECIDED`  
**Related:** [Decision Register](../00-governance/decision-register.md) | [Backend Architecture Baseline](backend-architecture-baseline.md)

This document defines the approved technology stack. Package versions and installation procedures are intentionally excluded from the foundation phase.

---

## Backend Technologies

### TypeScript

| Attribute | Value |
|-----------|-------|
| **Role** | Primary language for Core Backend API and Background Worker |
| **Why selected** | Strong typing for complex domain logic; shared language across API and Worker; large ecosystem |
| **Must not be used for** | iOS client code; infrastructure shell scripts as primary implementation language |
| **Alternatives deferred or rejected** | JavaScript without types (rejected); Go/Rust (deferred) |
| **Operational implications** | Requires build/transpile step; strict TypeScript configuration recommended at implementation |
| **Status** | `DECIDED` |
| **Related ADRs** | ADR-005 |

### Node.js LTS

| Attribute | Value |
|-----------|-------|
| **Role** | Runtime for Core Backend API and Background Worker |
| **Why selected** | Mature runtime for TypeScript/NestJS; aligns with team direction |
| **Must not be used for** | CPU-intensive media transcoding without Worker isolation and resource limits |
| **Alternatives deferred or rejected** | Deno/Bun (deferred — ecosystem maturity for NestJS) |
| **Operational implications** | LTS version pinning required at implementation; memory limits relevant on 6 GB server |
| **Status** | `DECIDED` |
| **Related ADRs** | ADR-005 |

### NestJS

| Attribute | Value |
|-----------|-------|
| **Role** | Backend framework providing modular structure, DI, and lifecycle management |
| **Why selected** | Module system aligns with domain module boundaries; supports separate API and Worker entry points |
| **Must not be used for** | Client-side logic; ad hoc cron scheduling inside HTTP handlers |
| **Alternatives deferred or rejected** | Express alone (rejected); Fastify standalone (rejected) |
| **Operational implications** | Modular monolith structure enforced by NestJS module imports |
| **Status** | `DECIDED` |
| **Related ADRs** | ADR-005, ADR-011 |

### PostgreSQL

| Attribute | Value |
|-----------|-------|
| **Role** | Primary relational database and system of record |
| **Why selected** | ACID transactions for bookings and payments; mature full-text and trigram search; PostGIS integration |
| **Must not be used for** | Media file storage; primary job queue |
| **Alternatives deferred or rejected** | MySQL (rejected — PostGIS integration); MongoDB (rejected — transactional domain) |
| **Operational implications** | Backup, PITR, and connection pooling required; primary memory consumer on constrained server |
| **Status** | `DECIDED` |
| **Related ADRs** | ADR-006, ADR-020, ADR-022 |

### PostGIS

| Attribute | Value |
|-----------|-------|
| **Role** | Geospatial extension for proximity queries, map bounds, and location indexing |
| **Why selected** | Location-first product requires native spatial indexing within primary database |
| **Must not be used for** | Routing, navigation, or ETA (V1 `OUT_OF_SCOPE`) |
| **Alternatives deferred or rejected** | Application-level distance calculation (rejected — scale and index concerns) |
| **Operational implications** | Spatial index maintenance; coordinate reference system consistency required |
| **Status** | `DECIDED` |
| **Related ADRs** | ADR-006, ADR-012 |

### Redis

| Attribute | Value |
|-----------|-------|
| **Role** | Cache, rate-limit store, BullMQ queue backing |
| **Why selected** | Low-latency in-memory operations; BullMQ native integration |
| **Must not be used for** | Authoritative persistent business state |
| **Alternatives deferred or rejected** | Memcached (rejected — BullMQ requires Redis); database-backed queue (rejected) |
| **Operational implications** | Persistence configuration decision required at implementation; memory sizing on constrained server |
| **Status** | `DECIDED` |
| **Related ADRs** | ADR-007 |

### BullMQ

| Attribute | Value |
|-----------|-------|
| **Role** | Background job queue framework for Worker process |
| **Why selected** | Retry, delay, priority, and dead-letter support on Redis |
| **Must not be used for** | Synchronous request handling; replacing PostgreSQL transactions |
| **Alternatives deferred or rejected** | node-cron in API process (rejected); Agenda (rejected) |
| **Operational implications** | Queue monitoring required; failed job visibility in operations |
| **Status** | `DECIDED` |
| **Related ADRs** | ADR-007, ADR-011 |

### S3-Compatible Object Storage

| Attribute | Value |
|-----------|-------|
| **Role** | Media, document, and upload file storage |
| **Why selected** | Standard API; scalable; separates blob storage from relational data |
| **Must not be used for** | Structured queryable business data; public permanent URLs for sensitive media |
| **Alternatives deferred or rejected** | PostgreSQL large objects (rejected); local filesystem in production (rejected) |
| **Operational implications** | Provider selection open ([OQ-TECH-013](../00-governance/open-questions.md#oq-tech-013--s3-compatible-object-storage-provider)); backup policy separate from database |
| **Status** | `DECIDED` (pattern); provider `OPEN_DECISION` |
| **Related ADRs** | ADR-008 |

### Docker

| Attribute | Value |
|-----------|-------|
| **Role** | Container runtime for consistent deployment across environments |
| **Why selected** | Reproducible environments; isolates API, Worker, PostgreSQL, Redis |
| **Must not be used for** | Local development requirement if team prefers native tools (Docker recommended) |
| **Alternatives deferred or rejected** | Bare-metal without containers (rejected for staging/production) |
| **Operational implications** | Container resource limits critical on 6 GB server; orchestration approach open |
| **Status** | `DECIDED` |
| **Related ADRs** | ADR-010 |

### GitHub Private Repositories

| Attribute | Value |
|-----------|-------|
| **Role** | Source code hosting and collaboration |
| **Why selected** | Confirmed product decision for all platform repositories |
| **Must not be used for** | Secret storage; production configuration with credentials |
| **Alternatives deferred or rejected** | — |
| **Operational implications** | Branch protection and review policies to be defined at implementation |
| **Status** | `DECIDED` |
| **Related ADRs** | ADR-004 |

---

## iOS Client Technologies

### Swift

| Attribute | Value |
|-----------|-------|
| **Role** | Primary language for Customer and Provider iPhone apps |
| **Why selected** | Native iOS performance; required for SwiftUI; App Store standard |
| **Must not be used for** | Backend logic duplication that belongs in API |
| **Alternatives deferred or rejected** | Cross-platform frameworks (`OUT_OF_SCOPE` for V1) |
| **Operational implications** | Separate repositories; no shared Swift package yet |
| **Status** | `DECIDED` |
| **Related ADRs** | ADR-001, ADR-003 |

### SwiftUI

| Attribute | Value |
|-----------|-------|
| **Role** | Primary UI framework for both iPhone apps |
| **Why selected** | Modern declarative UI; aligned with iOS 18+ target |
| **Must not be used for** | Scenarios where required SDK mandates UIKit without adapter |
| **Alternatives deferred or rejected** | UIKit-primary (rejected) |
| **Operational implications** | UIKit bridges documented when introduced |
| **Status** | `DECIDED` |
| **Related ADRs** | ADR-003 |

### UIKit Compatibility Boundary

| Attribute | Value |
|-----------|-------|
| **Role** | Escape hatch for SDK integration and advanced native capabilities |
| **Why selected** | Some third-party SDKs (e.g., map providers) may require UIKit hosting |
| **Must not be used for** | Default UI implementation without documented justification |
| **Alternatives deferred or rejected** | — |
| **Operational implications** | Each UIKit usage requires comment linking to SDK constraint |
| **Status** | `DECIDED` |
| **Related ADRs** | ADR-003 |

---

## Operations Console Technology

### Next.js

| Attribute | Value |
|-----------|-------|
| **Role** | Internal Operations Console web application |
| **Why selected** | Existing Next.js application reserved for operations; API consumer only |
| **Must not be used for** | Core business logic; direct database access; customer-facing marketplace |
| **Alternatives deferred or rejected** | Embedding admin in backend (rejected) |
| **Operational implications** | Deployed separately; consumes same REST API as mobile clients |
| **Status** | `DECIDED` |
| **Related ADRs** | ADR-024 |

---

## Explicitly Deferred or Out of Scope

| Technology | Status | Notes |
|------------|--------|-------|
| GraphQL | `OUT_OF_SCOPE` V1 | ADR-009 |
| Elasticsearch / OpenSearch | `FUTURE_PHASE` | ADR-020 |
| Microservices framework | `OUT_OF_SCOPE` V1 | ADR-019 |
| React Native / Flutter | `OUT_OF_SCOPE` V1 | ADR-025 |
| Shared Swift package | `FUTURE_PHASE` | ADR-004 |

---

## Related Risks

- [RISK-TECH-002](../06-technical-risks-and-readiness/technical-risk-register.md#risk-tech-002--server-capacity-limits) — Server capacity for full stack
- [RISK-TECH-015](../06-technical-risks-and-readiness/technical-risk-register.md#risk-tech-015--app-and-backend-contract-drift) — Contract drift across repos
