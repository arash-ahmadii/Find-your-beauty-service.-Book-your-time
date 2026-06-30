# Data and Storage Baseline

**Status:** `DECIDED`  
**Related ADRs:** [ADR-006](../00-governance/decision-register.md#adr-006--postgresql-with-postgis-as-primary-data-store), [ADR-008](../00-governance/decision-register.md#adr-008--s3-compatible-object-storage-for-media), [ADR-017](../00-governance/decision-register.md#adr-017--booking-credit-is-not-a-general-purpose-wallet), [ADR-022](../00-governance/decision-register.md#adr-022--backup-and-restore-baseline)  
**Related:** [Backend Architecture Baseline](backend-architecture-baseline.md) | [Security and Privacy Baseline](../03-data-security-and-privacy/security-and-privacy-baseline.md)

## PostgreSQL as Source of Truth

PostgreSQL is the authoritative store for all relational domain data because:

- Booking and payment operations require ACID transactions
- Provider, customer, and financial data require referential integrity
- PostGIS provides native spatial indexing within the same transaction boundary
- Full-text and trigram search avoid a separate search cluster for V1

No other datastore holds authoritative business state.

## PostGIS Requirement

PostGIS is required because the product is location-first:

- Proximity discovery (nearby providers)
- Map-bound search (visible area)
- Distance filtering
- Spatial indexing of fixed bookable locations

Private addresses and home-service locations must not appear in public spatial indexes.

## Relational Data Principles

1. Each module owns its tables; cross-module references use foreign keys only where ownership is clear
2. Normalised storage for mutable operational data
3. Denormalised snapshots only where historical accuracy requires it (see snapshot principle)
4. Soft delete vs hard delete per data classification — retention policy `OPEN_DECISION` ([OQ-TECH-019](../00-governance/open-questions.md#oq-tech-019--platform-wide-data-retention-periods))

## Transaction Principles

- Booking creation that reserves a slot and records payment intent must be atomic
- Ledger entries are append-only within a transaction; balance is derived or cached
- Failed transactions roll back completely; no partial booking state
- Long-running operations use eventual consistency via Worker, not long DB transactions

## Booking Consistency Principle

A booking slot cannot be double-booked. Availability checks and booking creation occur within a single transaction with appropriate locking strategy (implementation detail). Booking hold expiry is enforced by Worker ([background-jobs-and-eventing.md](background-jobs-and-eventing.md)).

## Spatial Data Principle

- Public map pins represent only approved, fixed, bookable locations
- Coordinates stored in consistent CRS (WGS 84 / EPSG:4326 assumed; confirm at implementation)
- Distance calculations use PostGIS, not client-side approximations for authoritative filtering

## Media Storage Boundary

| Stored in PostgreSQL | Stored in Object Storage |
|---------------------|-------------------------|
| Media metadata (ID, type, owner, access policy) | Image and document bytes |
| Storage key reference | Portfolio images |
| Upload status | Verification documents |
| Consent flags | Consultation uploads |

Images, documents, portfolio media, and consultation uploads must not be stored directly inside PostgreSQL.

## Cache Boundary

Redis caches:

- Rate limit counters
- Session-adjacent data (if decided in OQ-TECH-025)
- Expensive read query results (optional, later)
- BullMQ queue state

Redis is not authoritative. Cache miss must fall back to PostgreSQL without correctness loss.

## Queue Boundary

BullMQ in Redis handles:

- Job scheduling and retries
- Delayed execution
- Dead-letter for failed jobs

Queue messages carry job identifiers and parameters, not full entity state. Worker loads authoritative state from PostgreSQL.

## Immutable Ledger Principle

Booking credit and future financial transactions use an append-only ledger:

- Each credit load, spend, refund, or adjustment is an immutable entry
- Balance is computed from ledger or maintained as cache with ledger as source of truth
- No in-place mutation of historical financial entries
- Corrections are new compensating entries

See [ADR-017](../00-governance/decision-register.md#adr-017--booking-credit-is-not-a-general-purpose-wallet).

## Snapshot Principle

Historical booking records preserve point-in-time details:

- Service name and description at booking time
- Price at booking time
- Duration at booking time
- Provider/branch identity at booking time

Catalogue changes must not retroactively alter historical booking records.

## Audit Event Principle

High-risk actions produce append-only audit events:

- Actor identity
- Action type
- Target resource
- Timestamp
- Before/after state summary (where applicable)

Audit data is classified separately and subject to retention policy.

## Data Ownership Principle

| Module | Owns Data For |
|--------|--------------|
| identity | Accounts, sessions |
| customers | Customer profiles, favourites |
| organisations | Business entities |
| branches | Locations |
| professionals | Professional profiles |
| bookings | Booking records and snapshots |
| payments | Payment records, credit ledger |
| finance | Settlement and revenue records |
| media | Media metadata |
| audit | Audit events |

Cross-module reads go through service interfaces. Cross-module writes go through owning module only.

## Data Classification Categories

### Public Marketplace Data

| Examples | Access |
|----------|--------|
| Approved provider listings, public services, public reviews, map pins | Unauthenticated browse allowed |
| **Status** | `DECIDED` |

### Operational Data

| Examples | Access |
|----------|--------|
| Provider schedules, booking statuses, internal workflow state | Provider staff and platform staff only |
| **Status** | `DECIDED` |

### Customer Personal Data

| Examples | Access |
|----------|--------|
| Name, phone, booking history, favourites | Customer and authorised staff |
| **Status** | `DECIDED` |

### Provider Verification Data

| Examples | Access |
|----------|--------|
| Business licence documents, identity verification | Provider, verification staff only |
| **Status** | `DECIDED` |

### Sensitive Consultation Media

| Examples | Access |
|----------|--------|
| Pre-consultation images uploaded by customers | Customer, assigned provider, authorised staff |
| **Status** | `DECIDED` — retention `OPEN_DECISION` ([OQ-TECH-027](../00-governance/open-questions.md#oq-tech-027--consultation-media-retention-period)) |

### Finance-Sensitive Data

| Examples | Access |
|----------|--------|
| Ledger entries, settlement records, revenue reports | Finance role and restricted staff |
| **Status** | `DECIDED` |

### Audit Data

| Examples | Access |
|----------|--------|
| Audit log entries | Restricted staff; tamper-evident |
| **Status** | `DECIDED` |

## Conceptual Data Flow

```mermaid
flowchart LR
    subgraph clients [Clients]
        APP[Mobile Apps]
        OC[Operations Console]
    end

    subgraph api [Core Backend API]
        AUTH[Auth Layer]
        DOM[Domain Modules]
    end

    subgraph persistence [Persistence]
        PG[(PostgreSQL + PostGIS<br/>Source of Truth)]
        RD[(Redis<br/>Cache + Queues)]
        OS[(Object Storage<br/>Media Bytes)]
    end

    subgraph worker [Background Worker]
        JOBS[Job Processors]
    end

    APP --> AUTH --> DOM
    OC --> AUTH --> DOM
    DOM --> PG
    DOM --> RD
    DOM -->|metadata + signed URL| OS
    DOM -->|enqueue| RD
    RD --> JOBS
    JOBS --> PG
    JOBS --> OS
    JOBS -->|adapters| EXT[External Providers]
```

## Backup Requirements

| Data Store | Backup Policy |
|------------|---------------|
| PostgreSQL | Encrypted daily backups, PITR planning, monthly restore tests |
| Object storage | Separate backup policy per [backup-disaster-recovery-baseline.md](../04-infrastructure-and-operations/backup-disaster-recovery-baseline.md) |
| Redis | `ASSUMPTION` — rebuild from PostgreSQL and re-enqueue; persistence config at implementation |
| Secrets | Separate backup policy; never in Git |

See [ADR-022](../00-governance/decision-register.md#adr-022--backup-and-restore-baseline).

## Retention Policy Gaps

The following remain `OPEN_DECISION`:

| Topic | Open Question |
|-------|---------------|
| Platform-wide retention | [OQ-TECH-019](../00-governance/open-questions.md#oq-tech-019--platform-wide-data-retention-periods) |
| Account deletion scope | [OQ-TECH-020](../00-governance/open-questions.md#oq-tech-020--account-deletion-scope-and-timeline) |
| Consultation media retention | [OQ-TECH-027](../00-governance/open-questions.md#oq-tech-027--consultation-media-retention-period) |
| Portfolio consent | [OQ-TECH-028](../00-governance/open-questions.md#oq-tech-028--portfolio-consent-workflow) |

Cleanup and retention Worker jobs cannot be fully specified until these are resolved.

## Related Risks

- [RISK-TECH-003](../06-technical-risks-and-readiness/technical-risk-register.md#risk-tech-003--booking-concurrency) — Booking concurrency
- [RISK-TECH-011](../06-technical-risks-and-readiness/technical-risk-register.md#risk-tech-011--data-loss-without-restore-tests) — Data loss
- [RISK-TECH-017](../06-technical-risks-and-readiness/technical-risk-register.md#risk-tech-017--accidental-public-media-access) — Media access
- [RISK-TECH-018](../06-technical-risks-and-readiness/technical-risk-register.md#risk-tech-018--financial-ledger-inconsistency) — Ledger consistency
