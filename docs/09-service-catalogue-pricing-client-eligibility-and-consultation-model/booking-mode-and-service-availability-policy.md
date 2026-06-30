# Booking Mode and Service Availability Policy

**Status:** `DECIDED`  
**Related:** [service-template-provider-offering-and-bookable-option-model.md](service-template-provider-offering-and-bookable-option-model.md) | Domain 10 — future

## V1 Booking Modes

| Mode | Customer meaning |
|------|------------------|
| **Instant Booking** | Proceed to availability selection when all conditions satisfied |
| **Consultation Required** | Submit structured consultation before real appointment booking |
| **Temporarily Unavailable** | Visible where appropriate; no new booking requests |

Generic "Request Only" mode: `OUT_OF_SCOPE` V1.

## Instant Booking

| Rule | Detail |
|------|--------|
| Requires valid price (fixed, from, package) | `DECIDED` |
| Requires duration disclosure | `DECIDED` |
| Requires availability slot — Domain 10 | Future |
| Must not appear when conditions fail | `DECIDED` |

## Consultation Required

| Rule | Detail |
|------|--------|
| No direct slot booking | `DECIDED` |
| Consultation workflow required | `DECIDED` |
| Mode visible before customer action | `DECIDED` |
| Provider may change mode within policy | `DECIDED` |

## Temporarily Unavailable

| Rule | Detail |
|------|--------|
| Service may remain visible | `DECIDED` |
| New bookings blocked | `DECIDED` |
| Clear unavailable label | `DECIDED` |
| Pause reason policy | `OPEN_DECISION` — OQ-SVC-020 |

## Visibility Versus Bookability

| Mode | Discoverable | Bookable instant | Consultation path |
|------|--------------|------------------|-------------------|
| Instant Booking | If published | If all valid | No |
| Consultation Required | Yes | No | Yes |
| Temporarily Unavailable | Optional | No | No |

## Booking Mode State Diagram

```mermaid
stateDiagram-v2
    [*] --> InstantBooking: configured
    [*] --> ConsultationRequired: template or provider policy
    [*] --> TemporarilyUnavailable: provider pause

    InstantBooking --> ConsultationRequired: provider or policy change
    ConsultationRequired --> InstantBooking: approved policy change
    InstantBooking --> TemporarilyUnavailable: pause
    ConsultationRequired --> TemporarilyUnavailable: pause
    TemporarilyUnavailable --> InstantBooking: resume
    TemporarilyUnavailable --> ConsultationRequired: resume with mode
```

## Booking-Mode Comparison Table

| Attribute | Instant | Consultation | Temp Unavailable |
|-----------|---------|--------------|------------------|
| Price required upfront | Yes (per model) | After response | — |
| Duration required upfront | Yes | After response | — |
| Slot selection | Yes | After acceptance | No |
| Customer CTA | Book | Request consultation | Unavailable |
| Audit on change | Yes | Yes | Yes |

## Service Visibility and Booking Eligibility Matrix

| Org state | Branch state | Offering | Mode | Visible | Book |
|-----------|--------------|----------|------|---------|------|
| Published | Active public | Active | Instant | Yes | If valid |
| Published | Active public | Active | Consultation | Yes | Consult only |
| Published | Active public | Active | Temp Unavail | Yes* | No |
| Published | Private | Active | Instant | No public | No |
| Draft | — | — | — | No | No |
| Paused org | — | — | — | No | No |

*Visibility when appropriate — provider may hide paused offerings — `ASSUMPTION`.

## Transition Rules

| Transition | Permitted actor | Audit | Customer effect |
|------------|-----------------|-------|-----------------|
| Instant → Consultation | Owner / Manager | Yes | Remove instant CTA |
| Consultation → Instant | Owner with policy check | Yes | Enable instant if valid |
| Any → Temp Unavailable | Owner / Manager | Yes | Block bookings |
| Temp → prior mode | Owner / Manager | Yes | Restore prior behaviour |

In-flight consultations: `OPEN_DECISION` — OQ-SVC-014.

## Provider Responsibilities

- Set booking mode accurately
- Do not leave consultation-required services appearing instant-bookable
- Resume or pause with customer-visible labels

## Customer Disclosure Requirements

Booking mode label shown before irreversible booking action ([FR-SVC-013](functional-requirements-catalog.md#fr-svc-013--booking-mode-disclosure)).

## Future Availability Dependency

Slot validity is Domain 10. This domain defines **eligibility to enter** booking flow, not slot existence.

## Paused Provider and Branch Implications

| Entity paused | Service effect |
|---------------|----------------|
| Provider Organisation | All offerings not publicly bookable |
| Branch | Branch offerings not discoverable/bookable |
| Professional capability | That professional not bookable for service |
| Service offering pause | That offering temp unavailable |

## Professional-Specific Temporary Unavailability

Capability pause at professional level — service may remain instant for other professionals at branch.

## Booking Mode Audit Expectations

All mode changes logged: actor, timestamp, prior mode, new mode, offering context.

## Invalid or Misleading Booking States

| State | Classification |
|-------|----------------|
| Consultation service with Book Now | Invalid — RISK-SVC-008 |
| No duration on instant book | Invalid |
| Temp unavailable with active book CTA | Invalid |

## Migration from Consultation Response to Booking Entry

1. Customer accepts provider proposal
2. System validates proposal not expired
3. Price, duration, conditions locked per acceptance
4. Customer enters Domain 10 booking flow with consultation context
5. Snapshot consultation terms linked to booking

See [structured-consultation-and-private-media-model.md](structured-consultation-and-private-media-model.md).

## Customer Recovery When Mode Changes

| Scenario | Behaviour |
|----------|-----------|
| Mode changes during browse | Refresh eligibility; show new mode |
| Instant → unavailable mid-flow | Block with message |
| Consultation in flight; mode changes | Complete consultation per policy — OQ-SVC-014 |

## Related Requirements

- [FR-SVC-013](functional-requirements-catalog.md#fr-svc-013--booking-mode-disclosure) through [FR-SVC-016](functional-requirements-catalog.md#fr-svc-016--temporarily-unavailable)
- [SM-SVC-005](service-lifecycle-and-state-atlas.md#sm-svc-005--booking-mode-lifecycle)
