# Refund, Credit Release and Cancellation Boundary Model

**Status:** `DECIDED`  
**Related:** [Domain 10 — Cancellation](../10-availability-booking-scheduling-cancellation-and-waitlist-model/cancellation-rescheduling-and-policy-snapshot-model.md)

## Cancellation Versus Refund

| Outcome | Domain | Meaning |
|---------|--------|---------|
| **Cancellation** | Booking | Reservation terminated; history preserved |
| **Refund** | Finance | Money returned per policy and payment source |

Cancellation does not automatically mean refund due — `DECIDED`.

## Refund Eligibility Assessment

Evaluated separately using:

- Applicable cancellation policy snapshot
- Payment source (Pay at Venue, Booking Credit, future deposit/direct)
- Payment collection state
- Refund policy
- Provider or platform cancellation responsibility

## Refund Decision Flow

```mermaid
flowchart TD
    A[Booking cancelled] --> B{Platform collected funds?}
    B -->|No Pay at Venue| C[Usually no platform refund obligation]
    B -->|Yes credit/deposit/direct| D[Evaluate refund policy]
    D --> E{Eligible?}
    E -->|Yes| F[Create Refund or Credit Refund event]
    E -->|No| G[No refund; notify]
    C --> H[Customer recovery per booking policy only]
```

## Cancellation / Payment-Source Outcome Table

| Payment source | Cancelled by customer before cutoff | Provider cancel | Typical platform refund |
|----------------|-------------------------------------|-----------------|-------------------------|
| Pay at Venue | No platform refund | Recovery route — OQ-PAY-019 | No — unless credit involved |
| Booking Credit — future | Credit Release vs Refund eval | Per policy | Credit Refund if eligible |
| Deposit — future | Per policy | Per policy | Per policy |

## Credit Release Versus Credit Refund Comparison

| Aspect | Credit Release | Credit Refund |
|--------|----------------|---------------|
| Trigger | Failed/expired booking; reservation cancel | Purchased credit return per policy |
| Ledger event | Credit Release | Credit Refund |
| Returns purchase money | No | Yes when eligible |
| Affects available balance | Restores reserved amount | Increases per refund rules |

## Pay at Venue Refund Boundary

Pay at Venue usually creates **no platform refund obligation** unless platform collected credit, deposit or other funds — `DECIDED`.

## Failed Booking Confirmation Path

Must release eligible temporary credit reservation or payment-related hold — Domain 10 + [FR-PAY-018](functional-requirements-catalog.md#fr-pay-018--credit-release).

## No Manual Balance Overwrite

Refund must never be untracked manual balance overwrite — `DECIDED`. All via ledger events.

## Customer and Provider Communication Matrix

| Event | Customer | Provider |
|-------|----------|----------|
| Cancel, no refund due | Cancellation confirm | Booking cancelled notice |
| Refund eligible | Refund status | Notification per policy |
| Refund review | Case status | Ops visibility |
| Dispute | Support path | Record preserved |

## Operations Review

Refund review in Operations Console — [FR-PAY-021](functional-requirements-catalog.md#fr-pay-021--refund-eligibility-evaluation), [FR-PAY-025](functional-requirements-catalog.md#fr-pay-025--operations-finance-review-controls).

## Open Refund Policy Decisions

- Refund timing — OQ-PAY-019
- Refund destination — OQ-PAY-020
- Credit refund policy — OQ-PAY-006
- Provider cancel recovery — OQ-PAY-011
- Exception process — OQ-PAY-008

## Related Requirements

- [FR-PAY-020](functional-requirements-catalog.md#fr-pay-020--cancellation-refund-separation)
- [FR-PAY-021](functional-requirements-catalog.md#fr-pay-021--refund-eligibility-evaluation)
- [SM-PAY-007](financial-state-atlas.md#sm-pay-007--credit-refund-lifecycle), [SM-PAY-008](financial-state-atlas.md#sm-pay-008--refund-request-review-lifecycle)
