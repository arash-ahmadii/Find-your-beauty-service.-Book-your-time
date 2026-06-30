# Availability, Booking, Scheduling, Cancellation and Waitlist Model

**Status:** `DECIDED` — product domain documentation  
**Domain ID:** `10-availability-booking-scheduling-cancellation-and-waitlist-model`

## Purpose

This domain defines how **bookable availability** is calculated, how **V1 bookings** are composed and confirmed safely, how **professional assignment** works, how **slot conflicts and concurrency** are prevented, and how **reservation, attendance, payment, consultation and waitlist** states remain separate.

It is the authoritative product reference for the booking and availability layer that connects service catalogue rules (Domain 09) to customer appointment outcomes.

**This is not a database schema, API contract, calendar UI design, or payment-provider implementation document.**

## Core Concept Relationships

```
Availability Inputs (schedules, duration, bookings, holds, state)
  └── Calculated Bookable Slots (source of truth at confirmation)
        └── Booking Composition (one org, branch, pro, recipient, continuous block)
              └── Confirmation (atomic for Pay at Venue; hold for future payment flows)
                    ├── Reservation Status (Confirmed / Cancelled / Expired)
                    ├── Attendance Status (Expected → Completed / No-show)
                    ├── Payment Status (separate boundary — Domain 11)
                    ├── Consultation Status (Domain 09 — conversion boundary here)
                    └── Waitlist Status (documented; activation deferred)
```

| Concept | Role |
|---------|------|
| **Calculated Availability** | Product outcome from valid inputs — not a manually typed field |
| **Bookable Slot** | Time block valid for booking when all constraints satisfied |
| **Slot Hold** | Temporary payment-related reservation — not browsing/selection |
| **Booking** | Confirmed appointment with real assigned Professional |
| **Reservation Status** | Confirmed, Cancelled, Expired — not payment or attendance |
| **Attendance Status** | Service delivery lifecycle — separate from reservation |
| **Payment Status** | Pay at Venue / future credit — separate from booking state |
| **Waitlist Entry** | Interest signal — not a booking; no pre-hold |

## Connection to Other Domains

| Domain | Relationship |
|--------|--------------|
| [07 — Identity, Organisation and Provider](../07-identity-organisation-and-provider-model/) | Branch, Professional, Appointment Recipient, roles |
| [08 — Map, Search and Discovery](../08-map-search-and-discovery/) | Indicative availability display; final recheck at booking |
| [09 — Service Catalogue](../09-service-catalogue-pricing-client-eligibility-and-consultation-model/) | Duration, add-ons, booking mode, consultation conversion, snapshots |
| **11 — Payments and Finance** (next) | Refunds, credit ledger, settlement — out of scope here |
| Notifications (future) | Customer/provider alerts referenced as boundaries |
| Reviews (future) | Eligibility after completion — boundary reference |

## What This Domain Defines

| Topic | Document |
|-------|----------|
| Availability calculation | [availability-calculation-and-bookable-slot-model.md](availability-calculation-and-bookable-slot-model.md) |
| Professional selection and assignment | [professional-selection-assignment-and-capacity-model.md](professional-selection-assignment-and-capacity-model.md) |
| Booking composition and concurrency | [booking-composition-confirmation-and-concurrency-model.md](booking-composition-confirmation-and-concurrency-model.md) |
| State separation | [reservation-attendance-payment-and-consultation-state-separation.md](reservation-attendance-payment-and-consultation-state-separation.md) |
| Slot holds | [slot-hold-expiry-and-payment-pending-model.md](slot-hold-expiry-and-payment-pending-model.md) |
| Cancellation and rescheduling | [cancellation-rescheduling-and-policy-snapshot-model.md](cancellation-rescheduling-and-policy-snapshot-model.md) |
| Schedule conflicts | [schedule-change-leave-and-operational-conflict-model.md](schedule-change-leave-and-operational-conflict-model.md) |
| Attendance, no-show, walk-in | [no-show-check-in-completion-and-walk-in-model.md](no-show-check-in-completion-and-walk-in-model.md) |
| Time, horizon, Jalali | [booking-horizon-lead-time-timezone-and-jalali-calendar-model.md](booking-horizon-lead-time-timezone-and-jalali-calendar-model.md) |
| Waitlist | [waitlist-match-offer-and-acceptance-model.md](waitlist-match-offer-and-acceptance-model.md) |
| State machines | [booking-lifecycle-and-state-atlas.md](booking-lifecycle-and-state-atlas.md) |
| Requirements | [functional-requirements-catalog.md](functional-requirements-catalog.md) |
| Scenarios | [scenario-and-acceptance-catalog.md](scenario-and-acceptance-catalog.md) |
| Open decisions | [booking-open-decisions.md](booking-open-decisions.md) |
| Risks | [booking-risk-register.md](booking-risk-register.md) |
| Traceability | [booking-traceability-map.csv](booking-traceability-map.csv) |
| Readiness | [booking-readiness-report.md](booking-readiness-report.md) |

## What This Domain Intentionally Does Not Define

| Excluded | Owner |
|----------|-------|
| Payment provider integration, refunds, settlement | Domain 11 |
| Database schema, API routes | Implementation phase |
| Calendar UI, date-picker screens | Design phase |
| Slot-generation algorithm code | Implementation phase |
| Multi-professional, group, cross-branch booking | `OUT_OF_SCOPE` V1 |
| Home-service scheduling | `OUT_OF_SCOPE` V1 |
| Automatic no-show penalties | `OUT_OF_SCOPE` V1 |
| Native in-app payment V1 | `OUT_OF_SCOPE` V1 |
| Waitlist product activation timing | Documented; activation when core booking stable |
| Exact buffer, horizon, hold duration values | `OPEN_DECISION` |

## How to Use This Folder

**Product designers** — Use state separation, policy disclosure, and concurrency outcomes before UX design.

**Backend engineers** — Use FRs, state machines, and atomic confirmation rules to design availability and booking module boundaries.

**iOS engineers** — Use Jalali/time rules, professional assignment disclosure, and conflict recovery behaviour.

**Operations** — Use schedule conflict, walk-in, and cancellation audit requirements.

**QA** — SCN-BOOK-001–038 are acceptance criteria.

## Decision Status Summary

| Area | Status |
|------|--------|
| Availability as calculated outcome | `DECIDED` |
| Booking/availability source of truth at confirmation | `DECIDED` |
| V1 one org, branch, pro, recipient, continuous block | `DECIDED` |
| Real Professional assignment required | `DECIDED` |
| No broad slot hold on browse/select | `DECIDED` |
| Pay at Venue atomic confirmation | `DECIDED` |
| Separate reservation, attendance, payment, consultation, waitlist | `DECIDED` |
| One customer self-reschedule before cutoff | `DECIDED` |
| UTC storage, Branch timezone, Jalali display | `DECIDED` |
| Waitlist no auto-booking | `DECIDED` |
| Exact slot increment, buffers, hold duration | `OPEN_DECISION` |
| Cancellation cutoff values | `OPEN_DECISION` |
| Waitlist activation timing | Documented; `ASSUMPTION` deferred until core stable |

## Key Distinctions

| Must not conflate | With |
|-------------------|------|
| Reservation Status | Payment Status |
| Attendance Status | Reservation Status |
| Slot Hold | Confirmed Booking |
| Indicative discovery availability | Final bookable slot |
| Waitlist Entry | Booking |
| Jalali display | Canonical UTC storage |
| Branch open | Professional bookable |
| Consultation accepted | Booking confirmed (until conversion completes) |
