# Schedule, Leave, Availability and Operational Conflict Model

**Status:** `DECIDED`  
**Related:** [Domain 10 — Conflicts](../10-availability-booking-scheduling-cancellation-and-waitlist-model/schedule-availability-and-booking-conflict-model.md)

## Schedule Conflict Lifecycle

```mermaid
stateDiagram-v2
    [*] --> ScheduleProposed
    ScheduleProposed --> ConflictDetected: overlaps confirmed booking
    ScheduleProposed --> Applied: no conflict
    ConflictDetected --> AwaitingResolution
    AwaitingResolution --> ResolvedExplicit: authorised action
    AwaitingResolution --> Blocked: cannot auto-cancel
    ResolvedExplicit --> [*]
    Applied --> [*]
```

## Schedule Authority Matrix

| Action | Owner | Manager | Reception | Professional |
|--------|-------|---------|-----------|--------------|
| Branch operational rules | Yes | Delegated | No | No |
| Team schedules | Yes | Delegated | No | No |
| Own availability | — | — | — | Yes |
| Own leave | — | — | — | Yes — boundaries |
| Modify colleague schedule | Yes | Delegated | No default | No |

## Change Impact Table

| Change | Confirmed booking |
|--------|-------------------|
| New leave period | Must not silently cancel |
| Blocked time | Conflict record if overlap |
| Schedule reduction | Explicit resolution required |
| Future availability removal | Protect existing bookings |

Customer notification required when confirmed details change — `DECIDED`. Automated reassignment: `OUT_OF_SCOPE` V1 — `DECIDED`.

Leave approval: OQ-PROVOPS-015. Conflict resolution actions: OQ-PROVOPS-016.

## Prohibited Schedule Changes

1. Leave submission auto-cancels confirmed bookings
2. Reception changes Professional schedule by default
3. Conflict ignored without resolution record
4. Silent Professional reassignment via schedule tool

## Related Requirements

- [FR-PROVOPS-037](functional-requirements-catalog.md#fr-provops-037--schedule-management) through [FR-PROVOPS-039](functional-requirements-catalog.md#fr-provops-039--conflict-detection) · [FR-PROVOPS-029](functional-requirements-catalog.md#fr-provops-029--no-silent-schedule-caused-cancellation)
