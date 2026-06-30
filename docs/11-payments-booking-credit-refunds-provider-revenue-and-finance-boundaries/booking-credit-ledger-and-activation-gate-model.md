# Booking Credit Ledger and Activation Gate Model

**Status:** `DECIDED` (model); activation `BLOCKER` until criteria met  
**Related:** [Domain 10 — Slot holds](../10-availability-booking-scheduling-cancellation-and-waitlist-model/slot-hold-expiry-and-payment-pending-model.md)

## Booking Credit Purpose

**Booking Credit** is prepaid, platform-limited credit for eligible marketplace booking flows. It is **not** a general-purpose wallet — `DECIDED`.

## Prohibited Wallet Behaviours

| Behaviour | Status |
|-----------|--------|
| Transferable | `OUT_OF_SCOPE` |
| Withdrawable / cashable | `OUT_OF_SCOPE` |
| Peer-to-peer transfer | `OUT_OF_SCOPE` |
| Usable outside platform | `OUT_OF_SCOPE` |
| Mutable balance field only | `OUT_OF_SCOPE` |
| Provider manual credit edit | `OUT_OF_SCOPE` |

## Activation Gate

Booking Credit remains **disabled** until all criteria satisfied — `DECIDED`:

| Criterion | Status |
|-----------|--------|
| Approved payment provider | `OPEN_DECISION` — OQ-PAY-001 |
| Legal and policy review | `OPEN_DECISION` / `BLOCKER` — OQ-PAY-003 |
| Defined refund policy | OQ-PAY-006 |
| Defined accounting and tax treatment | OQ-PAY-022 |
| Defined customer terms | OQ-PAY-004 |
| Defined operational dispute process | OQ-PAY-008 |

## Immutable Ledger Principle

Balance derived from immutable ledger events — `DECIDED`. No provider may directly increase, decrease, transfer or manually edit customer credit — `DECIDED`.

## Ledger Event Types

| Event | Purpose |
|-------|---------|
| Credit Purchase | Verified purchase adds credit |
| Credit Reservation | Holds credit during payment-pending booking |
| Credit Debit | Applies credit on confirmed booking |
| Credit Release | Releases reservation without purchase refund |
| Credit Refund | Returns purchased credit per policy |
| Credit Adjustment | Controlled Operations correction |
| Credit Expiry | `FUTURE_PHASE` — only if policy enables OQ-PAY-007 |

## Booking Credit Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Disabled: default V1
    Disabled --> Active: activation gate passed
    Active --> PurchasePending: customer starts web checkout
    PurchasePending --> Purchased: verified callback
    Purchased --> Available: ledger credited
    Available --> Reserved: booking payment pending
    Reserved --> Debited: booking confirmed
    Reserved --> Released: booking failed/expired
    Debited --> Refunded: refund policy
    Available --> Adjusted: operations adjustment
```

## Ledger Event Matrix

| Event | Balance effect | Booking link |
|-------|----------------|--------------|
| Credit Purchase | Increase | — |
| Credit Reservation | Decrease available; reserve | Pending booking |
| Credit Debit | Consume reserved | Confirmed booking |
| Credit Release | Restore available | Failed/expired pending |
| Credit Refund | Increase per policy | Cancelled/refund case |
| Credit Adjustment | Per approved adjustment | Audit case |

## Credit State Transition Table

| From | To | Trigger |
|------|-----|---------|
| Disabled | Active | Platform enables after gate |
| Available | Reserved | Payment-pending booking |
| Reserved | Debited | Confirmation success |
| Reserved | Released | Hold expiry / failure |
| Debited | Refunded | Refund eligibility |

## Operations Adjustment Authority

No Operations user may manually change credit without controlled audited Adjustment process — `DECIDED`. Approval policy: OQ-PAY-008.

## Payment Callback Verification Boundary

Credit Purchase requires verified payment callback from approved provider — future implementation. Fraud risk: [RISK-PAY-013](payments-finance-risk-register.md#risk-pay-013--payment-callback-fraud-or-verification-failure).

## Refund and Release Distinction

Credit Release ≠ Credit Refund — `DECIDED`. See [refund-credit-release-and-cancellation-boundary-model.md](refund-credit-release-and-cancellation-boundary-model.md).

## Balance Integrity Rules

1. Balance = sum(ledger events) — derived only
2. No duplicate debit for same booking
3. Reservation must release on failure — RISK-PAY-011
4. All events auditable with actor and timestamp

## Activation Readiness Checklist

- [ ] Payment provider selected — OQ-PAY-001
- [ ] Legal review complete — OQ-PAY-003
- [ ] Customer terms published — OQ-PAY-004
- [ ] Refund policy defined — OQ-PAY-006
- [ ] Ledger retention policy — OQ-PAY-023
- [ ] Operations adjustment workflow — OQ-PAY-008
- [ ] Web checkout ownership — OQ-PAY-002

## Future Deposit and Direct Payment Relationship

Deposit and direct payment use same ledger and audit principles when activated — [future-payment-deposit-direct-collection-and-installment-boundaries.md](future-payment-deposit-direct-collection-and-installment-boundaries.md).

## Related Requirements

- [FR-PAY-010](functional-requirements-catalog.md#fr-pay-010--booking-credit-activation-gate) through [FR-PAY-019](functional-requirements-catalog.md#fr-pay-019--credit-refund)
- [SM-PAY-003](financial-state-atlas.md#sm-pay-003--booking-credit-ledger-event-lifecycle)
