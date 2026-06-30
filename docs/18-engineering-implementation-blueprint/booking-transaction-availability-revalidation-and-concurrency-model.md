# Booking Transaction, Availability Revalidation and Concurrency Model

**Status:** `DECIDED`  
**Related:** [Domain 10](../10-availability-booking-scheduling-cancellation-and-waitlist-model/)

## Booking Confirmation Authority

Only **Core Backend atomic transaction** may confirm a Booking — `DECIDED`. Availability View is indicative until successful confirmation — `DECIDED`.

## Booking Confirmation Sequence

```mermaid
sequenceDiagram
    participant Client as Customer App
    participant API as Core Backend API
    participant DB as PostgreSQL
    participant Outbox as Outbox Table
    Client->>API: Confirm Booking (idempotency key)
    API->>API: Validate actor and scope
    API->>DB: BEGIN transaction
    API->>DB: Revalidate availability and rules
    alt Valid
        API->>DB: Create Booking + snapshots
        API->>DB: Write Audit Event
        API->>DB: Write Outbox event
        API->>DB: COMMIT
        API-->>Client: Confirmed outcome
    else Stale or conflict
        API->>DB: ROLLBACK
        API-->>Client: 409 stale/conflict error
    end
```

## Validation Checklist (Final Revalidation)

| Check | Required |
|-------|----------|
| Provider Organisation status | Yes |
| Branch status | Yes |
| Professional capability / assignment | Yes |
| Service and Add-on validity | Yes |
| Client eligibility | Yes |
| Current price and duration | Yes |
| Booking mode, horizon, lead time | Yes |
| Schedule, leave, blocked time | Yes |
| Existing booking conflicts | Yes |

## Concurrency Protection Table

| Mechanism | Role |
|-----------|------|
| PostgreSQL transaction | Authoritative |
| DB conflict constraints / locks | Authoritative — strategy `OPEN_DECISION` |
| Redis lock | Optimisation only; not final authority — `DECIDED` |

## Prohibited Booking Patterns

1. Read availability then insert outside single transaction
2. Client-side confirmed state before server ack
3. Redis lock as sole booking authority
4. Silent slot substitution on confirm

## Related Requirements

- [FR-ENG-014](functional-requirements-catalog.md) through [FR-ENG-017](functional-requirements-catalog.md)
