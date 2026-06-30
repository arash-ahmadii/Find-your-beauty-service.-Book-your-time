# System Context

**Status:** `DECIDED`  
**Related ADRs:** [ADR-004](../00-governance/decision-register.md#adr-004--separate-private-github-repositories-per-client), [ADR-011](../00-governance/decision-register.md#adr-011--separate-api-and-background-worker-runtime), [ADR-024](../00-governance/decision-register.md#adr-024--operations-console-as-api-consumer)  
**Related documents:** [Technology Baseline](technology-baseline.md) | [Backend Architecture Baseline](backend-architecture-baseline.md)

## Purpose

This document defines technology-neutral system boundaries, responsibilities, and communication patterns for **beauty-marketplace-platform**. It is the authoritative map of what exists, what owns what data, and what must not cross boundaries.

## System Context Diagram

```mermaid
flowchart TB
    subgraph clients [Client Surfaces]
        CA[Customer iPhone App<br/>Swift / SwiftUI]
        PA[Provider iPhone App<br/>Swift / SwiftUI]
        OC[Internal Operations Console<br/>Next.js]
        PW[Public Company Website]
        WC[Future Web Checkout<br/>FUTURE_PHASE]
    end

    subgraph platform [Platform - This Repository]
        API[Core Backend API<br/>NestJS Modular Monolith]
        WK[Background Worker<br/>BullMQ Consumer]
    end

    subgraph data [Data and Infrastructure]
        PG[(PostgreSQL + PostGIS)]
        RD[(Redis)]
        OS[(S3-Compatible<br/>Object Storage)]
    end

    subgraph adapters [Third-Party Adapters - OPEN_DECISION]
        MAP[Map Provider]
        SMS[SMS Provider]
        EMAIL[Email Provider]
        PAY[Payment Provider]
        PUSH[Push Notification Provider]
    end

    subgraph actors [External Actors]
        CUST[Customers]
        PROV[Providers]
        STAFF[Internal Staff]
    end

    CUST --> CA
    PROV --> PA
    STAFF --> OC
    CUST -.-> PW
    CUST -.-> WC

    CA -->|REST JSON| API
    PA -->|REST JSON| API
    OC -->|REST JSON| API
    WC -.->|REST JSON| API
    PW -.->|Static / Marketing| PW

    API --> PG
    API --> RD
    API --> OS
    WK --> PG
    WK --> RD
    WK --> OS

    API --> MAP
    API --> SMS
    API --> EMAIL
    API --> PAY
    WK --> SMS
    WK --> EMAIL
    WK --> PUSH

    CA --> MAP
```

Solid lines: in-scope V1 integration. Dotted lines: future phase or non-primary surface.

## System Inventory

### Customer iPhone App

| Attribute | Value |
|-----------|-------|
| **Status** | `DECIDED` — separate repository |
| **Technology** | Swift, SwiftUI-first, iOS 18+ |
| **Responsibility** | Map-first marketplace discovery, provider browsing, booking, favourites, reviews, consultation uploads, account management |
| **Owns** | Local UI state, device session tokens, cached public content (limited, later) |
| **Must not own** | Business rules, booking availability truth, payment ledger, provider approval state |
| **Communicates via** | Versioned REST JSON API to Core Backend API; Map Provider SDK via adapter boundary |

### Provider iPhone App

| Attribute | Value |
|-----------|-------|
| **Status** | `DECIDED` — separate repository |
| **Technology** | Swift, SwiftUI-first, iOS 18+ |
| **Responsibility** | Business profile management, availability, booking management, verification submission, pay-at-venue confirmation |
| **Owns** | Local UI state, device session tokens |
| **Must not own** | Public visibility approval, verification document storage policy, settlement calculations |
| **Communicates via** | Versioned REST JSON API to Core Backend API |

### Core Backend API

| Attribute | Value |
|-----------|-------|
| **Status** | `DECIDED` — this repository |
| **Technology** | TypeScript, NestJS, Node.js LTS |
| **Responsibility** | All business logic, authorization, data persistence orchestration, API contract enforcement |
| **Owns** | Domain state in PostgreSQL, job enqueueing, media access control metadata |
| **Must not own** | Long-running job execution, direct third-party SDK calls without adapter, client UI logic |
| **Communicates via** | REST JSON to clients; PostgreSQL, Redis, object storage; adapter interfaces to third parties |

### Background Worker

| Attribute | Value |
|-----------|-------|
| **Status** | `DECIDED` — this repository, separate process |
| **Technology** | TypeScript, NestJS, BullMQ |
| **Responsibility** | Scheduled jobs, retries, reminders, media processing, cleanup, notification delivery |
| **Owns** | Job execution state in Redis |
| **Must not own** | HTTP API surface for clients, synchronous request handling |
| **Communicates via** | BullMQ queues; PostgreSQL, Redis, object storage; adapter interfaces |

### PostgreSQL / PostGIS

| Attribute | Value |
|-----------|-------|
| **Status** | `DECIDED` |
| **Responsibility** | System of record for relational and spatial data |
| **Owns** | All transactional domain data |
| **Must not own** | Media file bytes, session tokens (unless decided in OQ-TECH-025), job queue state |

### Redis

| Attribute | Value |
|-----------|-------|
| **Status** | `DECIDED` |
| **Responsibility** | Cache, rate-limit counters, BullMQ queue backing |
| **Owns** | Ephemeral and queue data |
| **Must not own** | Authoritative business state |

### Object Storage

| Attribute | Value |
|-----------|-------|
| **Status** | `DECIDED` — provider `OPEN_DECISION` |
| **Responsibility** | Images, documents, portfolio media, consultation uploads |
| **Owns** | Media file bytes |
| **Must not own** | Access control decisions ( enforced by API using metadata in PostgreSQL) |

### Internal Operations Console

| Attribute | Value |
|-----------|-------|
| **Status** | `DECIDED` — separate deployment, Next.js |
| **Responsibility** | Provider approval, verification review, support operations, platform administration |
| **Owns** | Staff UI state only |
| **Must not own** | Business logic, direct database access |
| **Communicates via** | REST JSON API to Core Backend API |

### Public Company Website

| Attribute | Value |
|-----------|-------|
| **Status** | `ASSUMPTION` — exists but not primary operational interface |
| **Responsibility** | Company information, marketing, potential SEO landing |
| **Must not own** | Booking logic, account management, provider operations |

### Future Web Checkout

| Attribute | Value |
|-----------|-------|
| **Status** | `FUTURE_PHASE` |
| **Responsibility** | Booking credit top-up via web payment flow |
| **Must not own** | Payment ledger (owned by payments/finance modules in backend) |

### Third-Party Adapters

| Attribute | Value |
|-----------|-------|
| **Status** | `OPEN_DECISION` for provider selection |
| **Responsibility** | Isolate external service SDKs and APIs from domain logic |
| **Categories** | Maps, SMS, email, payment, storage, push, analytics, crash reporting, identity providers |
| **Policy** | See [external-provider-adapter-policy.md](../05-integration-boundaries/external-provider-adapter-policy.md) |

## Data Ownership Boundaries

| Data Category | System of Record | Access Control Enforced By |
|---------------|-----------------|---------------------------|
| Public marketplace listings | PostgreSQL | Core Backend API |
| Customer personal data | PostgreSQL | Core Backend API (identity, customers modules) |
| Provider verification documents | Object storage + PostgreSQL metadata | Core Backend API (provider-verification module) |
| Consultation media | Object storage + PostgreSQL metadata | Core Backend API (media module) |
| Booking credit ledger | PostgreSQL | Core Backend API (payments, finance modules) |
| Audit events | PostgreSQL | Core Backend API (audit module) |
| Media file bytes | Object storage | Core Backend API via signed URL or controlled access |

## Communication Patterns

| From | To | Protocol | Auth |
|------|----|----------|------|
| Mobile apps | Core Backend API | HTTPS REST JSON | Session token (design: OQ-TECH-025) |
| Operations Console | Core Backend API | HTTPS REST JSON | Staff session (design: OQ-TECH-026) |
| Core Backend API | PostgreSQL | TCP (driver) | Connection credentials |
| Core Backend API | Redis | TCP | Connection credentials |
| Core Backend API | Object storage | HTTPS S3 API | Access keys |
| Core Backend API | Worker | Redis/BullMQ enqueue | Internal |
| Worker | External providers | HTTPS (via adapters) | Provider credentials |

## Scope: Now vs Future Phase

| System / Capability | V1 Scope | Future Phase |
|---------------------|----------|--------------|
| Customer iPhone App | `DECIDED` | — |
| Provider iPhone App | `DECIDED` | — |
| Core Backend API | `DECIDED` | — |
| Background Worker | `DECIDED` | — |
| Operations Console | `DECIDED` | — |
| Web checkout for booking credit | Partial (`DECIDED` capability) | Full UX TBD |
| Android apps | `OUT_OF_SCOPE` | `FUTURE_PHASE` |
| iPad apps | `OUT_OF_SCOPE` | `FUTURE_PHASE` |
| Home service logistics | `OUT_OF_SCOPE` | `FUTURE_PHASE` |
| Native in-app payment | `OUT_OF_SCOPE` | `FUTURE_PHASE` |
| External search engine | `OUT_OF_SCOPE` | `FUTURE_PHASE` |
| Map routing/navigation | `OUT_OF_SCOPE` | `FUTURE_PHASE` |

## Internal Team Operational Boundary

Internal staff interact with the platform exclusively through the Operations Console (and infrastructure tools). Staff must not:

- Access production databases directly without audited break-glass procedure
- Bypass authorization by embedding admin logic in the console frontend
- Copy production data to staging without anonymisation ([ADR-021](../00-governance/decision-register.md#adr-021--production-and-staging-logical-isolation))

## External Customer and Provider Boundary

Customers and providers interact through their respective iPhone apps (and future web checkout for credit). They must not:

- Access other users' private data
- See unapproved providers in public discovery
- See private home addresses or non-public locations on the map
- Mutate financial ledger state without server-side validation

## Related Open Questions

- [OQ-TECH-004](../00-governance/open-questions.md#oq-tech-004--map-provider-selection) — Map provider
- [OQ-TECH-025](../00-governance/open-questions.md#oq-tech-025--session-and-token-format) — Session design
- [OQ-TECH-013](../00-governance/open-questions.md#oq-tech-013--s3-compatible-object-storage-provider) — Storage provider
