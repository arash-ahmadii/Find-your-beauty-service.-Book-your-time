# Provider Calendar, Booking Context and Operational Visibility Model

**Status:** `DECIDED`  
**Related:** [Domain 10 — Booking](../10-availability-booking-scheduling-cancellation-and-waitlist-model/booking-reservation-and-attendance-state-model.md)

## Provider Calendar Purpose

Operational source of truth representation — not merely a visual schedule — `DECIDED`.

## Calendar Context Relationship

```mermaid
flowchart LR
    CAL[Provider Calendar]
    CAL --> APPT[Appointment Context]
    APPT --> RES[Reservation Status]
    APPT --> ATT[Attendance Status]
    APPT --> PAY[Payment Summary]
    APPT --> CON[Consultation Status]
    APPT --> FLAGS[Conflict Flags]
    TODAY[Today Operations] --> CAL
    WALK[Walk-in] --> CAL
    SCHED[Schedule Change] --> FLAGS
```

## Appointment Operational Context

May include: Organisation, Branch, Professional, Customer, services, add-ons, duration, booking source, Reservation Status, Attendance Status, payment summary where authorised, customer-facing change status, conflict flags — `DECIDED`.

## Role-Based Calendar Visibility

| Role | Default visibility |
|------|-------------------|
| Professional | Own calendar only |
| Reception | Branch bookings where authorised |
| Manager | Authorised Branch/Org |
| Owner | Authorised Org/Branch |
| Finance Access | No calendar by default |

## State Separation

Reservation, Attendance, Payment and Consultation states remain separate — Domains 09, 10, 11 — `DECIDED`.

## Internal vs Customer-Facing State

| Internal | Customer-visible |
|----------|------------------|
| Conflict flags | Confirmed time/date |
| Operational notes | Change events |
| No-show review pending | Cancellation status |
| Invalid assignment flag | — |

## Jalali Display Reference

Date and time display consistent with platform locale rules — Domain 01 technical foundation — `ASSUMPTION`.

## Calendar Change Rules

Material changes follow [confirmed-booking-change-and-customer-commitment-policy.md](confirmed-booking-change-and-customer-commitment-policy.md). Existing confirmed bookings protected from future schedule changes — `DECIDED`.

## Invalid Calendar Access Examples

1. Professional views colleague full calendar without delegation
2. Calendar edit silently changes Professional on confirmed booking
3. Payment ledger embedded in calendar cell
4. Cross-provider customer history in appointment drawer

## Related Requirements

- [FR-PROVOPS-015](functional-requirements-catalog.md#fr-provops-015--role-based-calendar-visibility) through [FR-PROVOPS-016](functional-requirements-catalog.md#fr-provops-016--appointment-operational-context)
