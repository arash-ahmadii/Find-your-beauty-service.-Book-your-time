# Slot Hold, Expiry and Payment-Pending Model

**Status:** `DECIDED`  
**Related:** [booking-composition-confirmation-and-concurrency-model.md](booking-composition-confirmation-and-concurrency-model.md) | Domain 11 — future

## Browsing and Selection Without Hold

| Action | Creates hold? |
|--------|---------------|
| Browsing available slots | No — `DECIDED` |
| Selecting date in calendar | No — `DECIDED` |
| Selecting time slot in UI | No — `DECIDED` |
| Pay at Venue final confirmation | No general hold; atomic confirm — `DECIDED` |

Broad slot hold during ordinary flow: `OUT_OF_SCOPE` V1.

## Future Payment-Related Temporary Holds

Created only for future payment-pending flows:

- Web checkout
- Booking credit
- Deposit
- Online payment

Native in-app payment V1: `OUT_OF_SCOPE`.

## Hold Creation Conditions

| Condition | Hold allowed |
|-----------|--------------|
| Customer entered payment-pending flow | Yes — future phase |
| Pay at Venue confirmation | No hold; atomic booking |
| Browsing / slot selection | No |
| Waitlist | No pre-hold — `DECIDED` |

## Hold Lifecycle State Diagram

```mermaid
stateDiagram-v2
    [*] --> NoHold
    NoHold --> ActiveHold: payment flow starts
    ActiveHold --> ConfirmedBooking: payment success + confirm
    ActiveHold --> Released: payment failed
    ActiveHold --> Expired: timeout
    Released --> NoHold
    Expired --> NoHold
    ConfirmedBooking --> [*]
```

Hold duration: `OPEN_DECISION` — [OQ-BOOK-016](booking-open-decisions.md#oq-book-016--exact-temporary-hold-duration).

## Hold Versus Booking Comparison Table

| Attribute | Slot Hold | Confirmed Booking |
|-----------|-----------|-------------------|
| Purpose | Reserve capacity during payment | Committed appointment |
| Created on browse | No | No |
| Expires | Yes | No (until cancel) |
| Reservation status | Not Confirmed | Confirmed |
| Pay at Venue V1 | Not used | Direct atomic |

## Release Condition Table

| Event | Hold action |
|-------|-------------|
| Payment success | Convert to confirmation attempt |
| Payment failure | Release immediately |
| Hold timeout | Release automatically |
| Customer abandons flow | Release on timeout |
| Confirmation succeeds | Hold consumed / released |

## Failure and Recovery Matrix

| Failure | System behaviour |
|---------|------------------|
| Hold not released after expiry | Worker releases; RISK-BOOK-005 |
| Expired hold still blocks slot | Detection alert; RISK-BOOK-006 |
| Orphan hold | Prevention + cleanup job — `ASSUMPTION` |
| Payment success but confirm fails | Escalation; idempotent retry — FR-BOOK-011 |

## Hold Visibility

Hold visibility to customer/provider: `OPEN_DECISION` — [OQ-BOOK-017](booking-open-decisions.md#oq-book-017--exact-hold-visibility).

## Worker Responsibility Boundary

Background worker responsible for hold expiry release and observability — `ASSUMPTION` per ADR worker patterns.

## Audit and Observability

Log hold create, extend, release, expire with slot and actor context.

## Future Credit/Deposit Integration Boundary

Booking Credit ledger immutable model — Domain 11. Holds reference credit reservation states without conflating reservation status.

## Related Requirements

- [FR-BOOK-012](functional-requirements-catalog.md#fr-book-012--payment-related-temporary-hold)
- [FR-BOOK-013](functional-requirements-catalog.md#fr-book-013--hold-expiry-and-release)
- [SM-BOOK-002](booking-lifecycle-and-state-atlas.md#sm-book-002--slot-hold-lifecycle)
