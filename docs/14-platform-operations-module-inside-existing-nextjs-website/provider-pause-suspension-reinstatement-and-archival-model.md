# Provider Pause, Suspension, Reinstatement and Archival Model

**Status:** `DECIDED`  
**Related:** [Domain 13 — Provider setup](../13-provider-operating-system-team-workflows-and-daily-operations-model/) · [Domain 10 — Booking](../10-availability-booking-scheduling-cancellation-and-waitlist-model/)

## Pause, Suspension, Reinstatement Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Active
    Active --> Paused: pause action
    Paused --> Active: unpause
    Active --> Suspended: suspension with reason
    Paused --> Suspended: escalation
    Suspended --> ReinstatementReview: appeal or review
    ReinstatementReview --> Active: reinstatement validated
    Suspended --> Archived: archival workflow
    Archived --> [*]
```

## State Impact Matrix

| State | Public discovery | New bookings | Existing confirmed bookings |
|-------|------------------|--------------|----------------------------|
| Active | Yes — if published | Yes | Honoured |
| Paused | Stopped or reduced — policy | Stopped | Protected — no silent cancel |
| Suspended | Stopped | Stopped | Protected — customer-protection case |
| Archived | No | No | Historical preservation |

Suspension must not silently delete or cancel existing confirmed bookings — `DECIDED`.

## Existing-Booking Protection Table

| Situation | Required action |
|-----------|-----------------|
| Suspension with future confirmed bookings | Customer-protection operational case — SCN-OPS-012 |
| Booking during suspension window | Block new public eligibility |
| Customer communication | Required — Domain 12 — OQ-OPS-014 |
| Provider communication | Required — OQ-OPS-014 |

## Customer Recovery Pathways

1. Explicit case resolution with customer notification
2. Policy-compliant cancellation or rebooking — not silent
3. Escalation to Support or Operations per case type

## Prohibited Suspension Behaviours

1. Suspension without authorised role, documented reason and audit
2. Automatic suspension from single complaint — `DECIDED`
3. Silent mass cancellation of confirmed bookings
4. Reinstatement without readiness revalidation — `DECIDED`

Exact suspension reason taxonomy — OQ-OPS-013. Appeal policy — OQ-OPS-014.

## Related Requirements

- [FR-OPS-019](functional-requirements-catalog.md#fr-ops-019--provider-pause) through [FR-OPS-024](functional-requirements-catalog.md#fr-ops-024--protection-of-existing-confirmed-bookings-after-suspension)
