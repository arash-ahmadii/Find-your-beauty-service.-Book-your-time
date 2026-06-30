# Persistence, Source of Truth, Retention and Archive Model

**Status:** `DECIDED`

## Source-of-Truth Matrix

| Data class | PostgreSQL | Redis | Object storage |
|------------|------------|-------|----------------|
| Booking current state | Authoritative | Cache/lock only | — |
| Payment / Booking Credit | Authoritative | — | — |
| Role assignments | Authoritative | Cache optional | — |
| Audit Event | Authoritative append-only | — | — |
| Outbox | Authoritative until processed | — | — |
| Media bytes | Metadata in PG | — | Blobs in storage |
| Session cache | — | Temporary | — |

## Mutable Versus Append-Only Table

| Append-only | Mutable with controlled transitions |
|-------------|-------------------------------------|
| Audit Event | Booking status |
| Domain Event record | Provider publication state |
| Booking Credit ledger entry | Consultation proposal |
| Idempotency outcome record | Notification read state |

## Entity Retention and Archive Matrix

| Entity | Hard-delete | Archive / revocation |
|--------|-------------|----------------------|
| Booking | Prohibited | Cancel / complete states |
| Payment Obligation | Prohibited | Refund / close |
| Complaint / Safety Case | Prohibited | Close with retention |
| Public Portfolio media | Policy delete | Unpublish |
| Private consultation media | Policy | Case-linked retention |
| Account | Deletion request workflow | Domain 15 |

## Prohibited Persistence Behaviours

1. Redis as final booking truth
2. ORM auto-sync to production
3. Ordinary hard-delete on financial records
4. Audit record update in place

## Related Requirements

- FR-ENG-003; FR-ENG-004; FR-ENG-018

