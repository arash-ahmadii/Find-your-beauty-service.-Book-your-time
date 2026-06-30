# No-show, Check-in, Completion and Walk-in Model

**Status:** `DECIDED`  
**Related:** [reservation-attendance-payment-and-consultation-state-separation.md](reservation-attendance-payment-and-consultation-state-separation.md)

## Attendance State Diagram

```mermaid
stateDiagram-v2
    [*] --> Expected: booking confirmed
    Expected --> CheckedIn: provider check-in
    CheckedIn --> InService: service started
    InService --> Completed: provider completes
    Expected --> CustomerNoShow: customer no-show recorded
    Expected --> ProviderNoShow: provider no-show recorded
    CheckedIn --> CustomerNoShow: rare edge - policy
    Completed --> [*]
    CustomerNoShow --> [*]
    ProviderNoShow --> [*]
```

## Provider-Side Authority Matrix

| Action | Owner | Manager | Professional |
|--------|-------|---------|--------------|
| Check-in | Yes | Yes | Own appointments — ASSUMPTION |
| Mark In Service | Yes | Yes | Own — ASSUMPTION |
| Mark Completed | Yes | Yes | Own — ASSUMPTION |
| Customer No-show | Yes | Yes | Escalation — ASSUMPTION |
| Provider No-show | Manager+ | Yes | No self-mark — ASSUMPTION |

## No-show Decision Table

| Situation | Status | V1 penalty |
|-----------|--------|------------|
| Customer absent at window | Customer No-show | None automatic |
| Provider unavailable | Provider No-show | None automatic |
| Disputed no-show | Support escalation | OQ-BOOK-013 |

Customer No-show and Provider No-show remain **separate** — `DECIDED`.

## No-show Evidence and Dispute Boundary

No-show records for support, operations, future policy, analytics — `DECIDED`. No-show confirmation and dispute process: `OPEN_DECISION` — [OQ-BOOK-013](booking-open-decisions.md#oq-book-013--exact-no-show-confirmation-and-dispute-process).

## No Automatic Penalty Rule V1

`OUT_OF_SCOPE` V1: automatic customer penalties, public no-show scoring, blacklist, automatic provider ranking penalties.

## Payment and Completion Independence

Completed attendance with Pay at Venue Due remains valid — `DECIDED`. Payment confirmation separate — Domain 11.

## Review Eligibility Boundary

Review after completion: `OPEN_DECISION` — [OQ-BOOK-025](booking-open-decisions.md#oq-book-025--exact-review-eligibility-timing-after-completion). Referenced to future Reviews domain.

## Walk-in Appointment Model

| Rule | Detail |
|------|--------|
| Authorised provider roles may create walk-ins | `DECIDED` |
| Same availability, capability, scheduling rules | `DECIDED` |
| Reserves real operational capacity | `DECIDED` |
| Distinct source indicator from customer self-booking | `DECIDED` |
| Must not bypass audit or allow hidden overbooking | `DECIDED` |

## Walk-in Validity Checklist

- [ ] Professional capable of services
- [ ] Branch active and operational
- [ ] Slot does not overlap existing booking/hold
- [ ] Duration fits available window
- [ ] Walk-in source flag set
- [ ] Customer identification per policy — OQ-BOOK-014

Walk-in customer identification: `OPEN_DECISION` — [OQ-BOOK-014](booking-open-decisions.md#oq-book-014--exact-walk-in-customer-identification-requirements).

## Review Eligibility Matrix

| Attendance end state | Review eligible |
|--------------------|-----------------|
| Completed | Per OQ-BOOK-025 |
| Customer No-show | Per OQ-BOOK-025 — default no |
| Provider No-show | Per OQ-BOOK-025 — default no |
| Cancelled before visit | No |

## Related Requirements

- [FR-BOOK-023](functional-requirements-catalog.md#fr-book-023--no-show-recording) through [FR-BOOK-026](functional-requirements-catalog.md#fr-book-026--walk-in-creation)
- [SM-BOOK-004](booking-lifecycle-and-state-atlas.md#sm-book-004--attendance-lifecycle), [SM-BOOK-009](booking-lifecycle-and-state-atlas.md#sm-book-009--walk-in-lifecycle)
