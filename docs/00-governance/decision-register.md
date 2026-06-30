# Architecture and Platform Decision Register

**Status:** `DECIDED` (register format)  
**Related:** [Documentation Protocol](documentation-protocol.md) | [Open Questions](open-questions.md) | [Technical Risk Register](../06-technical-risks-and-readiness/technical-risk-register.md)

---

## ADR-001 — Separate Customer and Provider iPhone Apps

| Field | Value |
|-------|-------|
| **Status** | `DECIDED` |
| **Context** | The platform serves two distinct user roles with different workflows: customers discovering and booking services, and providers managing availability, bookings, and business presence. |
| **Decision** | Build separate native iPhone applications for customers and providers. Each app communicates with the same Core Backend API. |
| **Consequences** | Two iOS codebases to maintain; role-specific UX optimisation; shared API contract discipline required. |
| **Alternatives rejected or deferred** | Single app with role switching (rejected — UX and App Store positioning conflict); React Native / Flutter (deferred — see ADR-003). |
| **Affected systems** | Customer iPhone App, Provider iPhone App, Core Backend API |
| **Implementation implications** | API must serve both client types with consistent contracts; no shared Swift package in initial phase. |
| **Risks** | [RISK-TECH-015](../06-technical-risks-and-readiness/technical-risk-register.md#risk-tech-015--app-and-backend-contract-drift) |
| **Related open questions** | OQ-TECH-002 |

---

## ADR-002 — iOS 18+ Minimum Deployment Target

| Field | Value |
|-------|-------|
| **Status** | `DECIDED` |
| **Context** | Native iPhone apps require a minimum OS version balancing reach and modern API access. |
| **Decision** | Minimum deployment target is iOS 18+. iPad is not in current product scope. |
| **Consequences** | Access to latest SwiftUI and system APIs; excludes devices below iOS 18. |
| **Alternatives rejected or deferred** | iOS 17 or lower (rejected — unnecessary constraint given greenfield project); iPad support (`FUTURE_PHASE`). |
| **Affected systems** | Customer iPhone App, Provider iPhone App |
| **Implementation implications** | SwiftUI-first development; no iPad layout requirements in V1. |
| **Risks** | — |
| **Related open questions** | — |

---

## ADR-003 — SwiftUI-First iOS UI Approach

| Field | Value |
|-------|-------|
| **Status** | `DECIDED` |
| **Context** | iOS apps need a UI framework direction for consistency and maintainability. |
| **Decision** | SwiftUI-first for all UI. UIKit may be used only where a required SDK or advanced native capability makes SwiftUI insufficient. |
| **Consequences** | Modern declarative UI; occasional UIKit bridges for third-party SDKs. |
| **Alternatives rejected or deferred** | UIKit-primary (rejected); cross-platform frameworks (deferred — Android is `OUT_OF_SCOPE` for V1). |
| **Affected systems** | Customer iPhone App, Provider iPhone App |
| **Implementation implications** | Document UIKit escape hatches when introduced; map SDK integration may require adapter at UI boundary. |
| **Risks** | [RISK-TECH-007](../06-technical-risks-and-readiness/technical-risk-register.md#risk-tech-007--map-provider-dependency) |
| **Related open questions** | OQ-TECH-004 |

---

## ADR-004 — Separate Private GitHub Repositories per Client

| Field | Value |
|-------|-------|
| **Status** | `DECIDED` |
| **Context** | Multiple technology surfaces require clear ownership and deployment boundaries. |
| **Decision** | Customer App, Provider App, and Core Backend (this repo) live in separate private GitHub repositories. No shared Swift package in initial phase. |
| **Consequences** | Independent release cycles; API contract is the integration point. |
| **Alternatives rejected or deferred** | Monorepo for all surfaces (rejected — different teams, stacks, and release cadences). |
| **Affected systems** | All system surfaces |
| **Implementation implications** | OpenAPI contract discipline is mandatory integration mechanism. |
| **Risks** | [RISK-TECH-015](../06-technical-risks-and-readiness/technical-risk-register.md#risk-tech-015--app-and-backend-contract-drift) |
| **Related open questions** | — |

---

## ADR-005 — NestJS Modular Monolith Backend

| Field | Value |
|-------|-------|
| **Status** | `DECIDED` |
| **Context** | Backend must support a complex domain (bookings, payments, discovery, provider management) without premature distributed complexity. |
| **Decision** | Implement the Core Backend as a NestJS modular monolith in TypeScript on Node.js LTS. |
| **Consequences** | Single deployable codebase with enforced module boundaries; simpler local development and transactions. |
| **Alternatives rejected or deferred** | Microservices (deferred — see ADR-020); Express without framework (rejected — NestJS provides module structure aligned with domain). |
| **Affected systems** | Core Backend API, Background Worker |
| **Implementation implications** | Module boundary rules in [backend-architecture-baseline.md](../01-technical-foundation/backend-architecture-baseline.md). |
| **Risks** | [RISK-TECH-013](../06-technical-risks-and-readiness/technical-risk-register.md#risk-tech-013--overbuilding-microservices) |
| **Related open questions** | — |

---

## ADR-006 — PostgreSQL with PostGIS as Primary Data Store

| Field | Value |
|-------|-------|
| **Status** | `DECIDED` |
| **Context** | Platform is location-first; relational integrity is required for bookings, payments, and provider data. |
| **Decision** | PostgreSQL is the primary database. PostGIS extension is required for geospatial queries. |
| **Consequences** | Single source of truth for transactional data; native spatial indexing and proximity queries. |
| **Alternatives rejected or deferred** | MongoDB (rejected — weak transactional guarantees for bookings); separate geospatial database (rejected — operational complexity). |
| **Affected systems** | Core Backend API, Background Worker, discovery module, map-and-location module |
| **Implementation implications** | All domain persistence goes through module-owned repositories; no media blobs in PostgreSQL. |
| **Risks** | [RISK-TECH-003](../06-technical-risks-and-readiness/technical-risk-register.md#risk-tech-003--booking-concurrency) |
| **Related open questions** | — |

---

## ADR-007 — Redis for Cache and Queue Infrastructure

| Field | Value |
|-------|-------|
| **Status** | `DECIDED` |
| **Context** | Background jobs, session-adjacent caching, and rate limiting require fast in-memory infrastructure. |
| **Decision** | Redis serves as cache and queue backing store. BullMQ is the background job framework. |
| **Consequences** | Unified in-memory infrastructure; BullMQ provides retry, delay, and dead-letter patterns. |
| **Alternatives rejected or deferred** | RabbitMQ (deferred); database-backed job queue (rejected — poor retry and scheduling semantics). |
| **Affected systems** | Core Backend API, Background Worker, Redis |
| **Implementation implications** | No ad hoc cron in API process; all scheduled work via Worker. |
| **Risks** | [RISK-TECH-002](../06-technical-risks-and-readiness/technical-risk-register.md#risk-tech-002--server-capacity-limits) |
| **Related open questions** | — |

---

## ADR-008 — S3-Compatible Object Storage for Media

| Field | Value |
|-------|-------|
| **Status** | `DECIDED` |
| **Context** | Images, documents, portfolio media, and consultation uploads must not be stored in PostgreSQL. |
| **Decision** | All media stored in S3-compatible object storage. PostgreSQL holds metadata and access control references only. |
| **Consequences** | Scalable media storage; requires signed URL or controlled access pattern for sensitive media. |
| **Alternatives rejected or deferred** | PostgreSQL bytea storage (rejected); local filesystem in production (rejected). |
| **Affected systems** | media module, provider-verification module, Core Backend API |
| **Implementation implications** | Storage adapter abstraction required; provider selection is open. |
| **Risks** | [RISK-TECH-017](../06-technical-risks-and-readiness/technical-risk-register.md#risk-tech-017--accidental-public-media-access) |
| **Related open questions** | OQ-TECH-013 |

---

## ADR-009 — Versioned REST API with OpenAPI Contract Discipline

| Field | Value |
|-------|-------|
| **Status** | `DECIDED` |
| **Context** | Multiple client types consume the same backend; contract drift causes production defects. |
| **Decision** | Versioned REST API with JSON payloads. OpenAPI-generated documentation and contract discipline. No GraphQL in initial architecture. |
| **Consequences** | Predictable client integration; explicit versioning and deprecation policy required. |
| **Alternatives rejected or deferred** | GraphQL (rejected for V1); gRPC for mobile (deferred). |
| **Affected systems** | Core Backend API, all API clients |
| **Implementation implications** | OpenAPI spec is authoritative contract; breaking changes require version bump. |
| **Risks** | [RISK-TECH-015](../06-technical-risks-and-readiness/technical-risk-register.md#risk-tech-015--app-and-backend-contract-drift) |
| **Related open questions** | — |

---

## ADR-010 — Docker-Based Deployment

| Field | Value |
|-------|-------|
| **Status** | `DECIDED` |
| **Context** | Services must deploy consistently across local, development, staging, and production environments. |
| **Decision** | Docker-based deployment for API, Worker, PostgreSQL, Redis, and supporting services. |
| **Consequences** | Reproducible environments; container orchestration approach remains open. |
| **Alternatives rejected or deferred** | Bare-metal process management without containers (rejected). |
| **Affected systems** | All deployed backend services |
| **Implementation implications** | Dockerfiles to be created in implementation phase; no Docker files in foundation phase. |
| **Risks** | [RISK-TECH-002](../06-technical-risks-and-readiness/technical-risk-register.md#risk-tech-002--server-capacity-limits) |
| **Related open questions** | OQ-TECH-014, OQ-TECH-016 |

---

## ADR-011 — Separate API and Background Worker Runtime

| Field | Value |
|-------|-------|
| **Status** | `DECIDED` |
| **Context** | Long-running and scheduled tasks must not block API request handling. |
| **Decision** | API and Background Worker deploy as separate processes or services from the same modular monolith codebase. |
| **Consequences** | Independent scaling and restart; shared domain modules; Worker owns queue consumption. |
| **Alternatives rejected or deferred** | Single process for API and jobs (rejected — reliability and scaling concerns). |
| **Affected systems** | Core Backend API, Background Worker |
| **Implementation implications** | Module code shared; entry points differ; no cron in API process. |
| **Risks** | — |
| **Related open questions** | — |

---

## ADR-012 — Map Provider Adapter Boundary

| Field | Value |
|-------|-------|
| **Status** | `DECIDED` |
| **Context** | Map is a core product surface; map provider selection remains open. |
| **Decision** | All map functionality accessed through a Map Provider Adapter boundary. Only public, fixed, bookable locations appear as public map pins. Private addresses must never be publicly shown. |
| **Consequences** | Provider can be swapped without rewriting discovery or map modules; privacy rules enforced at adapter and domain level. |
| **Alternatives rejected or deferred** | Direct SDK coupling in domain logic (rejected). |
| **Affected systems** | map-and-location module, discovery module, Customer iPhone App |
| **Implementation implications** | Adapter interface defined before provider selection; V1 excludes routing, navigation, ETA, geofencing. |
| **Risks** | [RISK-TECH-007](../06-technical-risks-and-readiness/technical-risk-register.md#risk-tech-007--map-provider-dependency) |
| **Related open questions** | OQ-TECH-004 |

---

## ADR-013 — Public Browse Before Login

| Field | Value |
|-------|-------|
| **Status** | `DECIDED` |
| **Context** | Marketplace discovery should minimise friction for new users. |
| **Decision** | Users may browse public marketplace content without logging in. Login required for booking, favourites, reviews, payment or credit actions, consultation uploads, complaints, and private account data. |
| **Consequences** | Public API endpoints needed for discovery; authenticated endpoints for transactional actions. |
| **Alternatives rejected or deferred** | Login wall before any content (rejected). |
| **Affected systems** | discovery module, identity module, Customer iPhone App, Core Backend API |
| **Implementation implications** | Clear public vs authenticated endpoint classification; rate limiting on public endpoints. |
| **Risks** | [RISK-TECH-014](../06-technical-risks-and-readiness/technical-risk-register.md#risk-tech-014--weak-authorization-boundaries) |
| **Related open questions** | — |

---

## ADR-014 — OTP-First Authentication with Optional Linked Identities

| Field | Value |
|-------|-------|
| **Status** | `DECIDED` |
| **Context** | Primary user identity in Iran is mobile number. Social login options vary in availability. |
| **Decision** | Primary account identity is mobile number and OTP. Sign in with Apple supported as optional linked identity. Verified email may be supported as optional linked identity. Google Sign-In deferred to future phase. Sessions must be secure, revocable, and device-aware. |
| **Consequences** | SMS delivery is critical path; exact token design remains open. |
| **Alternatives rejected or deferred** | Email-first auth (rejected for Iran market); Google Sign-In (`FUTURE_PHASE`). |
| **Affected systems** | identity module, Customer App, Provider App |
| **Implementation implications** | SMS adapter required; session design documented in identity domain (future). |
| **Risks** | [RISK-TECH-008](../06-technical-risks-and-readiness/technical-risk-register.md#risk-tech-008--sms-delivery-failures) |
| **Related open questions** | OQ-TECH-005, OQ-TECH-025 |

---

## ADR-015 — Provider Manual Approval Before Public Visibility

| Field | Value |
|-------|-------|
| **Status** | `DECIDED` |
| **Context** | Provider quality and verification are trust signals for a marketplace. |
| **Decision** | Provider self-registration is allowed. Provider public visibility requires manual platform approval after required verification. Providers may remain in draft or pending-review state. |
| **Consequences** | Operations Console workflow required; discovery must filter by approval state. |
| **Alternatives rejected or deferred** | Instant public listing (rejected — fraud and quality risk). |
| **Affected systems** | provider-verification module, operations module, discovery module |
| **Implementation implications** | State machine for provider visibility; verification document storage separate from portfolio. |
| **Risks** | [RISK-TECH-006](../06-technical-risks-and-readiness/technical-risk-register.md#risk-tech-006--provider-verification-fraud) |
| **Related open questions** | OQ-TECH-021, OQ-TECH-022 |

---

## ADR-016 — V1 Payment Scope: Pay at Venue and Booking Credit

| Field | Value |
|-------|-------|
| **Status** | `DECIDED` |
| **Context** | Payment integration in Iran requires legal review; V1 must ship with viable payment paths. |
| **Decision** | V1 supports pay at venue and optional booking credit loaded through a web payment flow. Direct native in-app payment is not part of V1. Installments are not V1. |
| **Consequences** | Web checkout surface needed for credit top-up; native payment deferred. |
| **Alternatives rejected or deferred** | Native in-app payment (`FUTURE_PHASE`); installments (`FUTURE_PHASE`). |
| **Affected systems** | payments module, finance module, bookings module |
| **Implementation implications** | Payment provider adapter; web checkout integration separate from iOS apps. |
| **Risks** | [RISK-TECH-004](../06-technical-risks-and-readiness/technical-risk-register.md#risk-tech-004--payment-and-credit-legal-uncertainty), [RISK-TECH-018](../06-technical-risks-and-readiness/technical-risk-register.md#risk-tech-018--financial-ledger-inconsistency) |
| **Related open questions** | OQ-TECH-007, OQ-TECH-008, OQ-TECH-009, OQ-TECH-010, OQ-TECH-011, OQ-TECH-012, OQ-TECH-023, OQ-TECH-024 |

---

## ADR-017 — Booking Credit Is Not a General-Purpose Wallet

| Field | Value |
|-------|-------|
| **Status** | `DECIDED` |
| **Context** | Stored value products attract regulatory scrutiny; booking credit serves a narrow platform purpose. |
| **Decision** | Booking credit is non-transferable, non-withdrawable, non-cashable, usable only for defined platform booking flows, and represented by an immutable transaction ledger—not only a mutable balance value. |
| **Consequences** | Ledger-based finance modelling required; no P2P transfer or withdrawal features. |
| **Alternatives rejected or deferred** | Single mutable balance field (rejected — audit and dispute weakness); general wallet (rejected). |
| **Affected systems** | payments module, finance module |
| **Implementation implications** | Append-only ledger with balance derived or cached; idempotency on credit mutations. |
| **Risks** | [RISK-TECH-018](../06-technical-risks-and-readiness/technical-risk-register.md#risk-tech-018--financial-ledger-inconsistency) |
| **Related open questions** | OQ-TECH-009, OQ-TECH-010 |

---

## ADR-018 — No Home Service in V1

| Field | Value |
|-------|-------|
| **Status** | `DECIDED` |
| **Context** | Home service introduces logistics, privacy, and location complexity beyond fixed-location booking. |
| **Decision** | Home service is outside V1. Only public, fixed, bookable locations appear on the map. Future home service must remain possible in product modelling. |
| **Consequences** | Simpler V1 location model; domain model must not hard-code fixed-location-only assumptions irreversibly. |
| **Alternatives rejected or deferred** | Home service in V1 (rejected). |
| **Affected systems** | map-and-location module, branches module, discovery module |
| **Implementation implications** | Location types must be extensible; private addresses never public. |
| **Risks** | — |
| **Related open questions** | — |

---

## ADR-019 — No Microservices in V1

| Field | Value |
|-------|-------|
| **Status** | `DECIDED` |
| **Context** | Team size and operational maturity do not justify distributed architecture at launch. |
| **Decision** | No microservices in initial architecture. Modular monolith with clear module boundaries. Service separation revisited only if scale justifies it. |
| **Consequences** | Simpler deployment and debugging; module discipline required to preserve future separation option. |
| **Alternatives rejected or deferred** | Microservices at launch (rejected). |
| **Affected systems** | Core Backend API, Background Worker |
| **Implementation implications** | See [future-compatibility-boundaries.md](../02-architecture-decisions/future-compatibility-boundaries.md). |
| **Risks** | [RISK-TECH-013](../06-technical-risks-and-readiness/technical-risk-register.md#risk-tech-013--overbuilding-microservices) |
| **Related open questions** | — |

---

## ADR-020 — PostgreSQL Search Stack for V1 (No External Search Engine)

| Field | Value |
|-------|-------|
| **Status** | `DECIDED` |
| **Context** | Marketplace discovery requires text and location search without operational overhead of a separate search cluster. |
| **Decision** | Search V1 uses PostgreSQL Full Text Search, PostgreSQL Trigram Search, PostGIS proximity and map-bound queries, and structured filters. Elasticsearch, OpenSearch, semantic search, and AI search are not part of initial architecture. |
| **Consequences** | Search quality bounded by PostgreSQL capabilities; acceptable for V1 constrained launch. |
| **Alternatives rejected or deferred** | Elasticsearch / OpenSearch (deferred); AI/semantic search (`FUTURE_PHASE`). |
| **Affected systems** | discovery module, map-and-location module |
| **Implementation implications** | Search indexing strategy within PostgreSQL; revisit if relevance or scale insufficient. |
| **Risks** | [RISK-TECH-010](../06-technical-risks-and-readiness/technical-risk-register.md#risk-tech-010--poor-search-quality) |
| **Related open questions** | — |

---

## ADR-021 — Production and Staging Logical Isolation

| Field | Value |
|-------|-------|
| **Status** | `DECIDED` |
| **Context** | Production data leakage to non-production environments creates privacy and security incidents. |
| **Decision** | Staging and Production must be logically isolated. Production data must never be copied into staging without anonymisation. Four required environments: Local, Development, Staging, Production. |
| **Consequences** | Separate credentials, databases, and storage buckets per environment; anonymisation pipeline needed if prod-like staging data required. |
| **Alternatives rejected or deferred** | Shared database with schema prefix (rejected). |
| **Affected systems** | All environments and services |
| **Implementation implications** | Environment-specific configuration; no prod secrets in staging. |
| **Risks** | [RISK-TECH-012](../06-technical-risks-and-readiness/technical-risk-register.md#risk-tech-012--staging-and-production-contamination) |
| **Related open questions** | OQ-TECH-014 |

---

## ADR-022 — Backup and Restore Baseline

| Field | Value |
|-------|-------|
| **Status** | `DECIDED` |
| **Context** | Data loss from booking, payment, and provider platforms is unacceptable. |
| **Decision** | Encrypted daily database backups, offsite backup storage, point-in-time recovery planning, monthly restore tests, and separate backup policy for object storage and secrets. |
| **Consequences** | Operational overhead for backup monitoring and restore testing; backup is incomplete until restore testing verified. |
| **Alternatives rejected or deferred** | Backups without restore testing (rejected — unverified backups are `RISK`). |
| **Affected systems** | PostgreSQL, object storage, secrets management |
| **Implementation implications** | See [backup-disaster-recovery-baseline.md](../04-infrastructure-and-operations/backup-disaster-recovery-baseline.md). |
| **Risks** | [RISK-TECH-011](../06-technical-risks-and-readiness/technical-risk-register.md#risk-tech-011--data-loss-without-restore-tests) |
| **Related open questions** | — |

---

## ADR-023 — Iran Market and Persian Language Launch

| Field | Value |
|-------|-------|
| **Status** | `DECIDED` |
| **Context** | Product targets Iranian beauty services market. |
| **Decision** | Launch market is Iran. Launch language is Persian. Platform is internet-first; offline-first behaviour is not required. |
| **Consequences** | Localised content and SMS/OTP providers must work in Iran; multi-language deferred. |
| **Alternatives rejected or deferred** | Multi-market launch (deferred); offline-first (`OUT_OF_SCOPE`). |
| **Affected systems** | All user-facing surfaces |
| **Implementation implications** | i18n architecture may be deferred but must not block future localisation irreversibly. |
| **Risks** | [RISK-TECH-004](../06-technical-risks-and-readiness/technical-risk-register.md#risk-tech-004--payment-and-credit-legal-uncertainty) |
| **Related open questions** | OQ-TECH-023, OQ-TECH-024 |

---

## ADR-024 — Operations Console as API Consumer

| Field | Value |
|-------|-------|
| **Status** | `DECIDED` |
| **Context** | Internal staff need operational tools; business logic must not split across frontend and backend. |
| **Decision** | Next.js Internal Operations Console is an API consumer, not the Core Backend. All business rules live in the modular monolith. |
| **Consequences** | Operations Console has no direct database access; same authorization model as other clients. |
| **Alternatives rejected or deferred** | Admin logic in Next.js API routes (rejected); direct DB access from console (rejected). |
| **Affected systems** | Operations Console, operations module, Core Backend API |
| **Implementation implications** | Staff roles and permissions enforced server-side. |
| **Risks** | [RISK-TECH-014](../06-technical-risks-and-readiness/technical-risk-register.md#risk-tech-014--weak-authorization-boundaries) |
| **Related open questions** | OQ-TECH-026 |

---

## ADR-025 — Android Out of Scope with API-First Compatibility

| Field | Value |
|-------|-------|
| **Status** | `DECIDED` |
| **Context** | V1 focuses iOS engineering resources; future Android should not require backend rewrite. |
| **Decision** | Android is not in current development scope. API-first architecture must keep Android compatibility possible. |
| **Consequences** | No Android app in V1; API design must not embed iOS-specific assumptions. |
| **Alternatives rejected or deferred** | Android in V1 (`OUT_OF_SCOPE`). |
| **Affected systems** | Core Backend API, API contract |
| **Implementation implications** | OpenAPI contract is platform-neutral. |
| **Risks** | [RISK-TECH-016](../06-technical-risks-and-readiness/technical-risk-register.md#risk-tech-016--future-android-compatibility) |
| **Related open questions** | — |

---

## Summary

| Metric | Count |
|--------|-------|
| Total ADRs | 25 |
| Status `DECIDED` | 25 |
