# Schedule Change, Leave and Operational Conflict Model

**Status:** `DECIDED`  
**Related:** [availability-calculation-and-bookable-slot-model.md](availability-calculation-and-bookable-slot-model.md)

## Future Schedule Changes Only

Schedule changes, leave, blocked time, and operational-hour updates affect **future availability** only. Existing Confirmed Bookings remain protected — `DECIDED`.

## No Silent Cancellation Rule

New schedule, leave, blocked time or service-duration change must not silently invalidate existing Confirmed Booking — `DECIDED`. Automated reassignment V1: `OUT_OF_SCOPE`.

## Conflict Detection Flow

```mermaid
flowchart TD
    A[Provider proposes schedule change] --> B{Overlaps Confirmed Booking?}
    B -->|No| C[Apply to future availability]
    B -->|Yes| D[Create Operational Conflict]
    D --> E[Visible to authorised provider users]
    E --> F[Requires explicit resolution action]
    F --> G{Resolution chosen}
    G -->|Cancel booking with notify| H[Customer notified]
    G -->|Reschedule with notify| H
    G -->|Reject schedule change| I[Change not applied]
```

Resolution actions: `OPEN_DECISION` — [OQ-BOOK-015](booking-open-decisions.md#oq-book-015--exact-schedule-conflict-resolution-actions).

## Schedule Change Impact Table

| Change type | Future availability | Existing Confirmed |
|-------------|--------------------|--------------------|
| Professional leave | Slots removed forward | Protected; conflict if overlap |
| Blocked time | Slots removed | Protected; conflict if overlap |
| Branch hours reduced | Slots removed | Protected; conflict if overlap |
| Service duration increase | Future slots recalculated | Existing unchanged |
| Professional removed | No new slots | Historical preserved |

## Conflict State Matrix

| Conflict state | Provider sees | Customer impact |
|----------------|---------------|-----------------|
| Detected | Conflict queue item | None until resolution |
| Pending resolution | Action required | None until resolution |
| Resolved — booking kept | Audit closed | None or notification |
| Resolved — booking changed | Audit closed | Notification required |
| Resolved — change rejected | Schedule unchanged | None |

## Authorised Roles

| Action | Owner | Manager |
|--------|-------|---------|
| Add leave | Yes | Delegated — ASSUMPTION |
| Block time | Yes | Yes |
| Change branch hours | Yes | Delegated |
| Resolve conflict | Yes | Yes |

## Customer Notification Boundary

Customer must be notified if their booking changes due to operational resolution — `DECIDED` — [FR-BOOK-029](functional-requirements-catalog.md#fr-book-029--customer-notification-booking-changes).

## Audit Requirements

Schedule changes affecting availability or existing bookings auditable: actor, timestamp, prior/new values, conflict linkage.

## Prohibited Silent-Change Examples

1. Adding leave that overlaps confirmed booking without conflict record
2. Reducing branch hours without flagging affected bookings
3. Deleting booking record instead of explicit cancel
4. Auto-moving customer to new slot without notification V1

## Historical Schedule Context

Schedule version at booking time may be referenced in snapshot for dispute support — `ASSUMPTION`.

## Related Requirements

- [FR-BOOK-027](functional-requirements-catalog.md#fr-book-027--future-schedule-change)
- [FR-BOOK-028](functional-requirements-catalog.md#fr-book-028--conflict-detection-confirmed-bookings)
- [SM-BOOK-008](booking-lifecycle-and-state-atlas.md#sm-book-008--schedule-conflict-lifecycle)
