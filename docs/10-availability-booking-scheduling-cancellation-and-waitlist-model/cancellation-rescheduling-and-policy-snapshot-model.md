# Cancellation, Rescheduling and Policy Snapshot Model

**Status:** `DECIDED`  
**Related:** Domain 11 — refund boundary

## Platform Policy Boundary

Platform defines allowed cancellation and rescheduling policy boundaries. Provider Organisations configure values **only within platform limits** — `DECIDED`.

## Policy Disclosure and Snapshot

| Rule | Status |
|------|--------|
| Applicable policy disclosed before customer confirmation | `DECIDED` |
| Policy applying to booking preserved as historical snapshot | `DECIDED` |
| Policy change does not alter snapshot on existing bookings | `DECIDED` |

Cutoff values: `OPEN_DECISION` — [OQ-BOOK-008](booking-open-decisions.md#oq-book-008--exact-cancellation-cutoff-options), [OQ-BOOK-009](booking-open-decisions.md#oq-book-009--exact-reschedule-cutoff-options).

## Customer Cancellation

Customer may self-cancel only before applicable policy cutoff — `DECIDED`. After cutoff: blocked or requires provider/support — `ASSUMPTION`.

## Customer Self-Reschedule

| Rule | Detail |
|------|--------|
| One self-reschedule before cutoff | `DECIDED` |
| Second customer-initiated reschedule | Requires new booking journey, authorised provider action, or future exception — `DECIDED` |

## Provider Cancellation

Requires: authorised actor, recorded reason, audit event, customer notification — `DECIDED`. Must not silently remove booking.

Provider recovery route (alternatives, rebooking priority): `OPEN_DECISION` — [OQ-BOOK-011](booking-open-decisions.md#oq-book-011--exact-provider-cancellation-recovery-policy).

## Cancellation and Rescheduling State Diagram

```mermaid
stateDiagram-v2
    [*] --> Confirmed
    Confirmed --> Cancelled: customer before cutoff
    Confirmed --> Cancelled: provider with reason
    Confirmed --> Rescheduled: customer once before cutoff
    Rescheduled --> Confirmed: new slot confirmed
    Rescheduled --> Cancelled: cancel after reschedule
    Confirmed --> BlockedSecondReschedule: customer second attempt
    BlockedSecondReschedule --> Confirmed: no change
```

## Actor / Action Matrix

| Action | Customer | Provider Owner/Manager | Platform |
|--------|----------|------------------------|----------|
| Cancel before cutoff | Yes | — | Support escalation |
| Cancel after cutoff | Blocked self | Yes with reason | — |
| Reschedule once | Yes before cutoff | Yes | — |
| Second reschedule | Blocked self | Yes | — |
| Policy configure | No | Within limits | Sets limits |

## Reschedule Limit Table

| Attempt | Before cutoff | After cutoff |
|---------|---------------|--------------|
| First self-reschedule | Allowed | Blocked self |
| Second self-reschedule | Blocked | Blocked self |
| Provider-initiated reschedule | Allowed with audit | Allowed with audit |

## Customer Recovery Matrix

| Event | Recovery |
|-------|----------|
| Customer cancel before cutoff | Slot released; confirmation |
| Provider cancel | Notification + recovery route — OQ-BOOK-010 |
| Reschedule success | Updated snapshot time; audit |
| Reschedule conflict | Alternative slots |

## Payment and Refund Boundary

Cancellation must not automatically assume refund — `DECIDED`. Refund/credit consequences — Domain 11 — [OQ-BOOK-012](booking-open-decisions.md#oq-book-012--exact-refund-and-booking-credit-consequence-policy).

## Cancellation History Preservation

Cancelled bookings not deleted; full audit trail retained — `DECIDED`.

## Abuse Prevention and Fairness

Excessive rescheduling limited by one self-reschedule rule. Provider cannot silently alter confirmed bookings — [SCN-BOOK-020](scenario-and-acceptance-catalog.md#scn-book-020--provider-silent-cancel-blocked).

## Related Requirements

- [FR-BOOK-019](functional-requirements-catalog.md#fr-book-019--customer-cancellation-before-cutoff) through [FR-BOOK-022](functional-requirements-catalog.md#fr-book-022--policy-snapshot-preservation)
- [SM-BOOK-006](booking-lifecycle-and-state-atlas.md#sm-book-006--cancellation-lifecycle), [SM-BOOK-007](booking-lifecycle-and-state-atlas.md#sm-book-007--rescheduling-lifecycle)
