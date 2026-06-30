# Backend Architecture Baseline

**Status:** `DECIDED`  
**Related ADRs:** [ADR-005](../00-governance/decision-register.md#adr-005--nestjs-modular-monolith-backend), [ADR-011](../00-governance/decision-register.md#adr-011--separate-api-and-background-worker-runtime), [ADR-019](../00-governance/decision-register.md#adr-019--no-microservices-in-v1)  
**Related:** [System Context](system-context.md) | [Data and Storage Baseline](data-and-storage-baseline.md) | [Background Jobs and Eventing](background-jobs-and-eventing.md)

## Modular Monolith Rationale

A modular monolith was selected because:

- The domain (bookings, payments, discovery, provider lifecycle) requires strong transactional consistency within a single request
- Team and operational capacity do not justify distributed system complexity at launch
- NestJS module system provides enforceable boundaries without network overhead
- API and Worker can share domain modules while deploying as separate processes

Microservices are not selected initially ([ADR-019](../00-governance/decision-register.md#adr-019--no-microservices-in-v1)). Premature service extraction would increase deployment complexity, weaken transaction boundaries, and slow validation of product-market fit ([RISK-TECH-001](../06-technical-risks-and-readiness/technical-risk-register.md#risk-tech-001--building-too-much-before-validating-supply-and-demand)).

## Process Responsibilities

### API Service

| Responsibility | Detail |
|----------------|--------|
| HTTP request handling | REST JSON endpoints for all clients |
| Authentication and authorization | Session validation, role checks |
| Synchronous domain operations | Booking creation, discovery queries, profile updates |
| Job enqueueing | Push work to BullMQ; never execute long jobs inline |
| Adapter orchestration | Call external providers through adapter interfaces |
| OpenAPI contract | Serve documented API surface |

### Worker Service

| Responsibility | Detail |
|----------------|--------|
| Queue consumption | Process BullMQ jobs |
| Scheduled tasks | Reminders, expiries, cleanup, reports |
| Retry handling | SMS, email, notification retries |
| Media processing | Thumbnails, validation (where applicable) |
| No HTTP client surface | Health check endpoint only |

## Architecture Rules

### Module Boundary Rules

1. Each module owns a bounded set of domain concepts
2. Modules expose a public interface (service exports); internal implementation is private
3. Cross-module interaction goes through exported services or domain events—not direct repository access
4. No module may import another module's internal repository or entity layer

### Dependency Direction Rules

```
Infrastructure adapters → Domain modules → Shared kernel (minimal)
```

- Domain modules must not depend on HTTP controllers or queue processors directly
- Adapters (SMS, email, storage, maps, payment) sit at infrastructure edge
- Shared kernel limited to truly cross-cutting types (IDs, timestamps, base errors)—not business logic

### Domain Event Direction

- Modules may emit domain events for side effects in other modules
- Event handlers must be idempotent
- Events must not replace synchronous validation for invariants within a single aggregate mutation
- Event payload carries identifiers, not full entity graphs

### Transaction Boundary Rules

- A single user-facing mutation that must succeed or fail atomically runs in one database transaction
- Cross-module operations requiring atomicity use orchestration in the initiating module's application service with explicit transaction scope
- Do not distribute transactions across queues—use outbox or idempotent job pattern for eventual consistency

### Idempotency Requirements

High-risk mutations require idempotency keys:

- Booking creation and cancellation
- Payment and booking credit mutations
- Provider approval state changes
- Refund initiation

### Auditability Requirements

These actions must produce audit events:

- Provider approval/rejection
- Booking status changes
- Payment and credit ledger entries
- Permission changes
- Verification document access
- Staff operations on customer/provider data

### Retry Safety Requirements

- All Worker jobs must be safe to retry or explicitly marked non-retryable with dead-letter handling
- External provider calls from Worker use adapter retry policies
- No duplicate side effects on retry (idempotency keys or deduplication)

### Module Ownership Rules

- Each module has a designated owning engineer or team at implementation
- Schema migrations for a module's tables are owned by that module
- Cross-module database foreign keys require explicit ADR if they create coupling

### Cross-Module Database Write Prohibition

**No module may write directly to another module's tables.** All cross-module state changes go through the owning module's service interface.

---

## Module Definitions

### identity

| Attribute | Value |
|-----------|-------|
| **Purpose** | Account creation, OTP authentication, linked identities (Apple, email), session management |
| **Owned concepts** | User accounts, credentials, sessions, linked identity providers |
| **Allowed dependencies** | notifications (for OTP delivery) |
| **Forbidden dependencies** | bookings, payments (direct) |
| **Future API responsibility** | Auth endpoints, session management, linked identity |
| **Future Worker responsibility** | Session cleanup, expired OTP cleanup |
| **Status** | `DECIDED` |

### customers

| Attribute | Value |
|-----------|-------|
| **Purpose** | Customer profile, preferences, favourites |
| **Owned concepts** | Customer profile, favourites, customer preferences |
| **Allowed dependencies** | identity |
| **Forbidden dependencies** | finance (direct ledger access) |
| **Future API responsibility** | Customer profile CRUD, favourites |
| **Future Worker responsibility** | — |
| **Status** | `DECIDED` |

### organisations

| Attribute | Value |
|-----------|-------|
| **Purpose** | Business entities owning branches and professionals |
| **Owned concepts** | Organisation, business profile, business settings |
| **Allowed dependencies** | identity, roles-and-permissions |
| **Forbidden dependencies** | bookings (direct mutation) |
| **Future API responsibility** | Organisation management for providers |
| **Future Worker responsibility** | — |
| **Status** | `DECIDED` |

### branches

| Attribute | Value |
|-----------|-------|
| **Purpose** | Physical locations, fixed bookable sites, branch-level settings |
| **Owned concepts** | Branch, location coordinates, branch visibility state |
| **Allowed dependencies** | organisations, map-and-location |
| **Forbidden dependencies** | payments |
| **Future API responsibility** | Branch CRUD, location management |
| **Future Worker responsibility** | — |
| **Status** | `DECIDED` |

### professionals

| Attribute | Value |
|-----------|-------|
| **Purpose** | Individual service providers within organisations |
| **Owned concepts** | Professional profile, specialisations, professional-branch assignment |
| **Allowed dependencies** | organisations, branches, service-catalogue |
| **Forbidden dependencies** | finance |
| **Future API responsibility** | Professional profile management |
| **Future Worker responsibility** | — |
| **Status** | `DECIDED` |

### roles-and-permissions

| Attribute | Value |
|-----------|-------|
| **Purpose** | Role definitions, permission checks for providers and staff |
| **Owned concepts** | Roles, permissions, role assignments |
| **Allowed dependencies** | identity |
| **Forbidden dependencies** | — (other modules depend on this) |
| **Future API responsibility** | Permission enforcement middleware, role management |
| **Future Worker responsibility** | — |
| **Status** | `DECIDED` |

### provider-verification

| Attribute | Value |
|-----------|-------|
| **Purpose** | Verification document submission, review state, approval workflow |
| **Owned concepts** | Verification submissions, review status, approval history |
| **Allowed dependencies** | organisations, professionals, media, operations |
| **Forbidden dependencies** | discovery (direct visibility toggle) |
| **Future API responsibility** | Verification upload, status queries |
| **Future Worker responsibility** | Verification follow-up reminders |
| **Status** | `DECIDED` |

### service-catalogue

| Attribute | Value |
|-----------|-------|
| **Purpose** | Services offered, categories, pricing, duration |
| **Owned concepts** | Service definitions, categories, pricing rules |
| **Allowed dependencies** | organisations, professionals |
| **Forbidden dependencies** | bookings (direct) |
| **Future API responsibility** | Catalogue CRUD, public catalogue queries |
| **Future Worker responsibility** | — |
| **Status** | `DECIDED` |

### discovery

| Attribute | Value |
|-----------|-------|
| **Purpose** | Search, filter, and list providers and services for marketplace |
| **Owned concepts** | Search indexes (PostgreSQL FTS/trigram), discovery queries |
| **Allowed dependencies** | branches, professionals, service-catalogue, provider-verification, map-and-location |
| **Forbidden dependencies** | payments, identity (beyond auth check) |
| **Future API responsibility** | Public and authenticated discovery endpoints |
| **Future Worker responsibility** | Search index maintenance |
| **Status** | `DECIDED` |

### map-and-location

| Attribute | Value |
|-----------|-------|
| **Purpose** | Geospatial queries, map bounds, proximity, distance filtering |
| **Owned concepts** | Spatial query logic, map adapter interface |
| **Allowed dependencies** | branches (for location data) |
| **Forbidden dependencies** | bookings |
| **Future API responsibility** | Map pin queries, nearby discovery |
| **Future Worker responsibility** | — |
| **Status** | `DECIDED` |

### availability

| Attribute | Value |
|-----------|-------|
| **Purpose** | Provider schedules, slot generation, availability rules |
| **Owned concepts** | Schedules, availability rules, slot inventory |
| **Allowed dependencies** | professionals, branches, service-catalogue |
| **Forbidden dependencies** | payments |
| **Future API responsibility** | Availability queries, schedule management |
| **Future Worker responsibility** | Empty-slot notification campaigns |
| **Status** | `DECIDED` |

### bookings

| Attribute | Value |
|-----------|-------|
| **Purpose** | Booking lifecycle, holds, confirmations, cancellations |
| **Owned concepts** | Bookings, booking status, booking snapshots |
| **Allowed dependencies** | availability, customers, professionals, service-catalogue, payments, notifications |
| **Forbidden dependencies** | — (central orchestration module) |
| **Future API responsibility** | Booking CRUD, status transitions |
| **Future Worker responsibility** | Hold expiry, appointment reminders |
| **Status** | `DECIDED` |

### payments

| Attribute | Value |
|-----------|-------|
| **Purpose** | Payment method handling, booking credit ledger, pay-at-venue recording |
| **Owned concepts** | Payment records, booking credit ledger entries, payment adapter interface |
| **Allowed dependencies** | bookings, finance |
| **Forbidden dependencies** | discovery |
| **Future API responsibility** | Payment initiation, credit balance queries |
| **Future Worker responsibility** | Payment callback reconciliation |
| **Status** | `DECIDED` |

### notifications

| Attribute | Value |
|-----------|-------|
| **Purpose** | Notification dispatch orchestration across channels |
| **Owned concepts** | Notification records, delivery status, channel routing |
| **Allowed dependencies** | identity (for device tokens) |
| **Forbidden dependencies** | Domain business logic from other modules |
| **Future API responsibility** | Notification preferences |
| **Future Worker responsibility** | SMS, email, push delivery and retries |
| **Status** | `DECIDED` |

### media

| Attribute | Value |
|-----------|-------|
| **Purpose** | Upload orchestration, access control, portfolio and consultation media |
| **Owned concepts** | Media metadata, access policies, storage references |
| **Allowed dependencies** | — (storage adapter at infrastructure edge) |
| **Forbidden dependencies** | Direct public URL generation for sensitive media |
| **Future API responsibility** | Upload initiation, controlled access URLs |
| **Future Worker responsibility** | Media processing |
| **Status** | `DECIDED` |

### reviews

| Attribute | Value |
|-----------|-------|
| **Purpose** | Customer reviews of providers and services |
| **Owned concepts** | Reviews, ratings, review visibility |
| **Allowed dependencies** | bookings, customers, professionals |
| **Forbidden dependencies** | payments |
| **Future API responsibility** | Review submission, public review queries |
| **Future Worker responsibility** | Review reminders |
| **Status** | `DECIDED` |

### complaints-and-support

| Attribute | Value |
|-----------|-------|
| **Purpose** | Customer complaints, support tickets, dispute initiation |
| **Owned concepts** | Complaints, support cases, case status |
| **Allowed dependencies** | bookings, customers, operations |
| **Forbidden dependencies** | finance (direct settlement) |
| **Future API responsibility** | Complaint submission, case tracking |
| **Future Worker responsibility** | — |
| **Status** | `DECIDED` |

### finance

| Attribute | Value |
|-----------|-------|
| **Purpose** | Provider settlement, platform revenue, financial reporting |
| **Owned concepts** | Settlement records, revenue entries, financial reports |
| **Allowed dependencies** | payments, bookings, organisations |
| **Forbidden dependencies** | discovery, media |
| **Future API responsibility** | Settlement queries (staff), financial reports |
| **Future Worker responsibility** | Scheduled financial reports |
| **Status** | `DECIDED` |

### operations

| Attribute | Value |
|-----------|-------|
| **Purpose** | Internal staff workflows—provider approval, support escalation, platform config |
| **Owned concepts** | Operational actions, staff workflows, platform settings |
| **Allowed dependencies** | provider-verification, complaints-and-support, roles-and-permissions, audit |
| **Forbidden dependencies** | Direct bypass of module services |
| **Future API responsibility** | Staff-facing operational endpoints |
| **Future Worker responsibility** | Scheduled reports for operations |
| **Status** | `DECIDED` |

### audit

| Attribute | Value |
|-----------|-------|
| **Purpose** | Immutable audit log for high-risk actions |
| **Owned concepts** | Audit events, audit query indexes |
| **Allowed dependencies** | — (all modules write to audit via service) |
| **Forbidden dependencies** | — |
| **Future API responsibility** | Audit log queries (staff only) |
| **Future Worker responsibility** | Audit integrity checks |
| **Status** | `DECIDED` |

---

## Module Dependency Overview

```mermaid
flowchart TD
    identity --> notifications
    customers --> identity
    organisations --> identity
    organisations --> roles-and-permissions
    branches --> organisations
    branches --> map-and-location
    professionals --> organisations
    professionals --> branches
    professionals --> service-catalogue
    provider-verification --> organisations
    provider-verification --> professionals
    provider-verification --> media
    provider-verification --> operations
    discovery --> branches
    discovery --> professionals
    discovery --> service-catalogue
    discovery --> provider-verification
    discovery --> map-and-location
    availability --> professionals
    availability --> branches
    availability --> service-catalogue
    bookings --> availability
    bookings --> customers
    bookings --> professionals
    bookings --> service-catalogue
    bookings --> payments
    bookings --> notifications
    payments --> bookings
    payments --> finance
    reviews --> bookings
    reviews --> customers
    reviews --> professionals
    complaints --> bookings
    complaints --> customers
    complaints --> operations
    finance --> payments
    finance --> bookings
    finance --> organisations
    operations --> provider-verification
    operations --> complaints-and-support
    operations --> roles-and-permissions
    operations --> audit
```

---

## Related Open Questions

- [OQ-TECH-025](../00-governance/open-questions.md#oq-tech-025--session-and-token-format) — Session storage in identity module
- [OQ-TECH-011](../00-governance/open-questions.md#oq-tech-011--provider-settlement-model) — Finance module settlement rules
