# Audit, Domain Events, Transactional Outbox and Worker Model

**Status:** `DECIDED`  
**Related:** [Domain 15](../15-trust-safety-privacy-abuse-prevention-and-platform-governance-model/)

## Transaction and Outbox Sequence

```mermaid
sequenceDiagram
    participant API as API Process
    participant DB as PostgreSQL
    participant Worker as Worker Process
    API->>DB: Business change + Audit + Outbox (one transaction)
    API->>DB: COMMIT
    Worker->>DB: Poll / claim Outbox row
    Worker->>Worker: Idempotent handler
    Worker->>DB: Mark processed / schedule retry
```

## Event Classification Table

| Type | Mutability | Purpose |
|------|------------|---------|
| Current state records | Mutable via controlled transitions | Operational truth |
| Audit Event | Append-only | Compliance, investigation |
| Domain Event record | Append-only | History, integration |
| Outbox event | Processed with idempotent consumer | Async delivery trigger |

## High-Risk Audit-Event Table

| Action | Audit required |
|--------|----------------|
| Booking confirmation | Yes |
| Provider suspension | Yes |
| Role assignment change | Yes |
| Moderation outcome | Yes |
| Break-glass access | Yes |
| Controlled finance action | Yes |
| Account deletion approval | Yes |

## Prohibited Event-Processing Behaviours

1. Notification sent as proof transaction succeeded before commit
2. Worker duplicate side effects without idempotency
3. Sensitive evidence in public domain event payloads
4. Outbox write outside business transaction

## Related Requirements

- [FR-ENG-018](functional-requirements-catalog.md) through [FR-ENG-021](functional-requirements-catalog.md)
