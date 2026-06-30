# Finance Operations, Credit Adjustment, Refund and Dispute Boundary

**Status:** `DECIDED`  
**Related:** [Domain 11 — Payments](../11-payments-booking-credit-refunds-provider-revenue-and-finance-boundaries/)

## Finance Operations Purpose

Finance Operations is **distinct from Support Agent** access — `DECIDED`. Payment, Booking Credit, refund and settlement rules remain governed by Domain 11.

## Future Finance Case Types

| Case type | V1 status |
|-----------|-----------|
| Pay at Venue dispute review | Future when enabled |
| Booking Credit adjustment review | Future |
| Credit Release review | Future |
| Credit Refund review | Future |
| Provider Settlement cases | Future |
| Platform Fee disputes | Future |

Future queues disabled until legally, commercially and technically approved — `DECIDED`.

## Finance Case Lifecycle

```mermaid
stateDiagram-v2
    [*] --> EscalatedToFinance
    EscalatedToFinance --> UnderReview
    UnderReview --> AdditionalInfoRequired
    AdditionalInfoRequired --> UnderReview
    UnderReview --> ApprovedAdjustment
    UnderReview --> Rejected
    ApprovedAdjustment --> AppliedViaAPI
    AppliedViaAPI --> Closed
    Rejected --> Closed
```

## High-Risk Financial Action Matrix

| Action | Case required | Reason | Before/after | Audit | Dual-control |
|--------|---------------|--------|--------------|-------|--------------|
| Booking Credit adjustment | Yes | Yes | Yes | Yes | OQ-OPS-020 |
| Refund approval | Yes | Yes | Yes | Yes | OQ-OPS-020 |
| Ledger correction | Yes | Yes | Yes | Yes | Future |

No uncontrolled balance editing — `DECIDED`.

## Adjustment Control Checklist

1. Authorised Finance Operations role
2. Valid open finance case
3. Documented reason
4. Before state captured
5. Proposed after state validated by Core Backend API
6. Immutable audit event on apply
7. Customer/Provider visibility per Domain 11

## Support Versus Finance Access Table

| Data / action | Support Agent | Finance Operations |
|---------------|---------------|-------------------|
| Payment dispute detail | Escalate only | Case-scoped review |
| Booking Credit balance edit | Denied | Case workflow only |
| Settlement records | Denied | Case-scoped |
| Customer PII | Case minimum | Case minimum |

## Prohibited Financial Actions

1. Change credit without case, reason and audit — SCN-OPS-021
2. Host Application local balance overwrite
3. Support Agent approves refund
4. Unaudited payment-record correction

## Related Requirements

- [FR-OPS-031](functional-requirements-catalog.md#fr-ops-031--controlled-finance-dispute-review) through [FR-OPS-033](functional-requirements-catalog.md#fr-ops-033--no-uncontrolled-balance-editing)
