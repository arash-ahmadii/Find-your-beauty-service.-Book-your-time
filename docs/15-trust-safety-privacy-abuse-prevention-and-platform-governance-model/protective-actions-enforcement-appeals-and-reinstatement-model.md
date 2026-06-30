# Protective Actions, Enforcement, Appeals and Reinstatement Model

**Status:** `DECIDED`  
**Related:** [Domain 14 — Suspension](../14-platform-operations-module-inside-existing-nextjs-website/provider-pause-suspension-reinstatement-and-archival-model.md) · [Domain 10 — Booking](../10-availability-booking-scheduling-cancellation-and-waitlist-model/)

## Protective Action Versus Final Enforcement

| | Protective Action | Final Enforcement Decision |
|---|-------------------|---------------------------|
| Timing | During investigation | After review |
| Purpose | Reduce credible immediate risk | Policy-defined outcome |
| Examples | Pause new bookings; temp visibility restriction; session revocation pathway | Warning, content removal, suspension, reinstatement conditions |
| Booking impact | Must not silently cancel Confirmed Bookings — `DECIDED` | Customer-protection workflow if affected |

Protective Action must be proportionate, time-bounded where appropriate, case-linked, reasoned, auditable, reviewable — `DECIDED`. Permanent suspension from one unreviewed report — prohibited — `DECIDED`.

## Protective Action and Enforcement Lifecycle

```mermaid
stateDiagram-v2
    [*] --> SafetyCaseOpen
    SafetyCaseOpen --> ProtectiveActionApplied: credible risk
    ProtectiveActionApplied --> UnderReview
    UnderReview --> ProtectiveActionExpired: time bound
    UnderReview --> EnforcementDecision
    EnforcementDecision --> NoAction
    EnforcementDecision --> Warning
    EnforcementDecision --> Restriction
    EnforcementDecision --> Suspension
    EnforcementDecision --> ReinstatementConditions
    ProtectiveActionExpired --> UnderReview
    NoAction --> AppealEligible
    Restriction --> AppealEligible
```

## Existing-Booking Protection Table

| Protective measure | New bookings | Confirmed Bookings |
|--------------------|--------------|-------------------|
| Pause new public bookings | Stopped | Protected — explicit resolution |
| Publication visibility restriction | Reduced discovery | Protected |
| Temp Portfolio removal | Public content | N/A |

## Appeal and Reinstatement Boundary

Appeal recorded and considered through controlled workflow — OQ-TRUST-011. Reinstatement conditions per Domain 14 alignment.

## Prohibited Enforcement Behaviours

1. Single report → permanent suspension
2. Protective Action silently cancels appointments — SCN-TRUST-012
3. Public allegation display
4. Automatic rating penalty from unresolved report — `OUT_OF_SCOPE` V1

## Related Requirements

- [FR-TRUST-010](functional-requirements-catalog.md#fr-trust-010--protective-action-creation) through [FR-TRUST-014](functional-requirements-catalog.md#fr-trust-014--no-automatic-permanent-punishment-from-one-report)
