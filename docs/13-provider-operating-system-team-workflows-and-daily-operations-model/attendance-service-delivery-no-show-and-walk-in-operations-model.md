# Attendance, Service Delivery, No-show and Walk-in Operations Model

**Status:** `DECIDED`  
**Related:** [Domain 10 — Attendance](../10-availability-booking-scheduling-cancellation-and-waitlist-model/booking-reservation-and-attendance-state-model.md)

## Attendance and Walk-in Flow

```mermaid
flowchart TD
    A[Appointment Scheduled] --> B{Arrival}
    B -->|Check-in| C[Checked In]
    C --> D[In Service]
    D --> E[Completed]
    B -->|No arrival| F[No-show Review]
    F -->|Owner/Manager| G[Customer No-show]
    W[Walk-in Created] --> C
```

## Authority Matrix

| Action | Owner | Manager | Reception | Professional |
|--------|-------|---------|-----------|--------------|
| Check-in | Yes | Yes | Yes | No default |
| In Service | Yes | Yes | No | Yes |
| Completed | Yes | Yes | No | Yes |
| Customer No-show finalise | Yes | Yes | No | No |
| Customer No-show flag | Yes | Yes | Yes | No |
| Provider No-show finalise | Yes | Yes | No | No |
| Walk-in create | Yes | Yes | Yes | No |

Reception must not finalise Customer No-show by default — `DECIDED`. V1 must not auto-punish Customers or Providers from No-show records — `DECIDED`.

## Walk-in Validation Checklist

| Check | Required |
|-------|----------|
| Valid Branch | Yes |
| Valid assigned Professional | Yes |
| Valid service context | Yes |
| Available capacity | Yes |
| Source = Walk-in | Yes |

Walk-in must not bypass Professional availability or cause hidden double booking — `DECIDED`. Customer identification: OQ-PROVOPS-008.

## No-show Decision Table

| Situation | Reception | Manager/Owner |
|-----------|-----------|---------------|
| Customer absent past window | Flag for review | Finalise |
| Provider cannot deliver | Escalate | Provider No-show |
| Dispute suspected | Flag | Review — Domain 12 |

Evidence requirements: OQ-PROVOPS-006, OQ-PROVOPS-007.

## Prohibited Attendance Operations

1. Reception finalises Customer No-show without policy exception
2. Check-in without auditable actor
3. Walk-in without capacity check
4. Completed without In Service when policy requires sequence — Domain 10

## Related Requirements

- [FR-PROVOPS-017](functional-requirements-catalog.md#fr-provops-017--check-in-authority) through [FR-PROVOPS-025](functional-requirements-catalog.md#fr-provops-025--walk-in-source-tracking)
