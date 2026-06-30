# Booking Domain Readiness Report

**Status:** `DECIDED` — domain documentation complete  
**Domain:** `10-availability-booking-scheduling-cancellation-and-waitlist-model`  
**Related:** [Domain 09 Readiness](../09-service-catalogue-pricing-client-eligibility-and-consultation-model/service-catalogue-readiness-report.md) | [Domain 08 Readiness](../08-map-search-and-discovery/map-search-readiness-report.md)

---

## Executive Summary

The **Availability, Booking, Scheduling, Cancellation and Waitlist Model** product domain is documented in technology-neutral, implementation-ready language. Calculated availability, V1 booking composition, professional assignment, atomic Pay at Venue confirmation, concurrency safety, separate state models, cancellation/rescheduling policy snapshots, schedule conflict handling, attendance/walk-in flows, time/Jalali rules, and waitlist boundaries are defined. Exact slot algorithms, cutoff values, hold duration, and waitlist activation timing remain open.

---

## Documentation Totals

| Metric | Count |
|--------|-------|
| Concept documents | 10 |
| Supporting catalogs and policies | 7 |
| **Core concepts (traceability)** | **27** |
| Functional requirements (FR-BOOK) | **38** |
| Business scenarios (SCN-BOOK) | **38** |
| State machines (SM-BOOK) | **11** |
| Open decisions (OQ-BOOK) | **26** |
| Domain risks (RISK-BOOK) | **25** |
| Traceability map rows | **27** |

---

## Confirmed Decisions Ready to Guide Implementation

| Area | Decision |
|------|----------|
| Availability as calculated outcome | `DECIDED` |
| Final recheck at confirmation | `DECIDED` |
| V1 one org, branch, pro, recipient, continuous block | `DECIDED` |
| Real Professional assignment required | `DECIDED` |
| Specific or any-suitable Professional selection | `DECIDED` |
| No broad slot hold on browse/select | `DECIDED` |
| Pay at Venue atomic confirmation | `DECIDED` |
| Concurrency conflict prevention | `DECIDED` |
| Idempotent confirmation | `DECIDED` |
| Separate reservation, attendance, payment, consultation, waitlist | `DECIDED` |
| V1 reservation: Confirmed, Cancelled, Expired | `DECIDED` |
| V1 attendance lifecycle including no-shows | `DECIDED` |
| No automatic no-show penalties V1 | `OUT_OF_SCOPE` V1 |
| One customer self-reschedule before cutoff | `DECIDED` |
| Provider cancel with reason, audit, notification | `DECIDED` |
| Policy snapshot on booking | `DECIDED` |
| Schedule changes protect confirmed bookings | `DECIDED` |
| Explicit operational conflict resolution | `DECIDED` |
| Walk-in consumes real capacity | `DECIDED` |
| UTC storage, Branch timezone, Jalali display | `DECIDED` |
| Asia/Tehran launch timezone | `DECIDED` |
| No immediate book-this-minute V1 | `OUT_OF_SCOPE` V1 |
| Waitlist no pre-hold, no auto-booking | `DECIDED` |
| Historical booking preservation | `DECIDED` |
| Pay at Venue V1; native in-app payment not V1 | `DECIDED` / `OUT_OF_SCOPE` |

---

## Blockers Before Implementation

| Blocker | Open Decision | Impact |
|---------|---------------|--------|
| Slot duration increment and buffers | OQ-BOOK-001, OQ-BOOK-002 | Slot generation cannot be finalised |
| Minimum lead time | OQ-BOOK-007 | Slot window rules incomplete |
| Booking horizon maximum | OQ-BOOK-005, OQ-BOOK-006 | Future booking window undefined |
| Cancellation/reschedule cutoffs | OQ-BOOK-008, OQ-BOOK-009 | Policy enforcement incomplete |
| Availability freshness for discovery | OQ-BOOK-022 | Domain 08/10 integration risk |

---

## Non-Blocking Decisions That May Wait

| Topic | Open Decision | Notes |
|-------|---------------|-------|
| Any-suitable pro ranking | OQ-BOOK-018 | Can ship with simple first-available — ASSUMPTION |
| Hold duration and visibility | OQ-BOOK-016, OQ-BOOK-017 | Pay at Venue V1 does not need holds |
| Waitlist matching and offers | OQ-BOOK-019–021 | Waitlist activation deferred |
| No-show dispute process | OQ-BOOK-013 | V1 records without penalties |
| Walk-in identification | OQ-BOOK-014 | Minimal viable rules acceptable |
| Conflict resolution actions | OQ-BOOK-015 | Manual ops acceptable in alpha |
| Review eligibility timing | OQ-BOOK-025 | Reviews domain dependency |

---

## High-Risk Areas Requiring Product-Owner Attention

| Risk | ID | Action |
|------|-----|--------|
| Double booking from concurrent confirmation | RISK-BOOK-001 | Atomic confirm + idempotency tests |
| Stale availability in Search/Map | RISK-BOOK-002 | OQ-BOOK-022; recheck at confirm |
| Booking without real Professional | RISK-BOOK-003 | Enforce FR-BOOK-008 |
| Payment/reservation state conflation | RISK-BOOK-007, RISK-BOOK-008 | Separate models in implementation |
| Schedule change silently invalidating bookings | RISK-BOOK-011 | Conflict workflow FR-BOOK-028 |
| Timezone/Jalali errors | RISK-BOOK-017, RISK-BOOK-018 | UTC canonical + branch context |
| Waitlist auto-booking | RISK-BOOK-014 | Acceptance gate FR-BOOK-037 |
| Multi-professional scope creep | RISK-BOOK-025 | Composition validation FR-BOOK-003 |

---

## Sufficiently Documented to Proceed

| Next Step | Readiness |
|-----------|-----------|
| Availability module product spec | Ready |
| Booking module product spec | Ready |
| Concurrency and idempotency requirements | Ready |
| State separation model for implementation | Ready |
| Cancellation/reschedule policy framework | Ready (values open) |
| Walk-in and attendance workflows | Ready |
| Domain 11 Payments dependency mapping | Ready to start |

**Upstream dependencies satisfied:** Domains 07 (org/branch/pro/recipient), 08 (discovery indicative availability), 09 (services, duration, consultation conversion, snapshots).

---

## What Must Not Be Implemented Yet

| Item | Reason |
|------|--------|
| Database schema for bookings | Documentation-only phase |
| API endpoints | Out of scope |
| Payment provider integration | Domain 11 |
| Native in-app payment V1 | `OUT_OF_SCOPE` V1 |
| Multi-professional/group/cross-branch booking | `OUT_OF_SCOPE` V1 |
| Home-service scheduling | `OUT_OF_SCOPE` V1 |
| Automatic no-show penalties | `OUT_OF_SCOPE` V1 |
| Waitlist product activation | Deferred until core booking stable |
| Broad browsing slot holds | `OUT_OF_SCOPE` V1 |
| Automatic reassignment V1 | `OUT_OF_SCOPE` V1 |

---

## Recommended Next Product Documentation Domain

**`11 — Payments, Booking Credit, Refunds, Provider Revenue and Finance Boundaries`**

Domain 11 must define Pay at Venue confirmation authority, Booking Credit ledger, refund/credit consequences of cancellation, payment state transitions, and finance boundaries referenced throughout Domain 10.

---

## Quality Check Confirmation

| Check | Result |
|-------|--------|
| Availability, Hold, Booking, Attendance, Payment, Consultation, Waitlist separate | Pass |
| Payment ≠ Reservation status | Pass |
| Attendance ≠ Reservation status | Pass |
| No confirmed booking without real Professional | Pass |
| No multi-pro/branch/group/recipient V1 | Pass |
| No broad holds on browse/select | Pass |
| No silent cancel from schedule change | Pass |
| No waitlist auto-booking | Pass |
| No automatic no-show penalties V1 | Pass |
| Walk-in consumes capacity | Pass |
| Historical context preserved | Pass |
| Jalali display ≠ canonical storage | Pass |
| Requirements technology-neutral | Pass |
| Critical concepts traceable | Pass |
| Only requested files created | Pass |

---

## Compliance Confirmation

| Item | Status |
|------|--------|
| No source code created | Confirmed |
| No database schema created | Confirmed |
| No API endpoints created | Confirmed |
| No UI designs created | Confirmed |
| No infrastructure configured | Confirmed |
| No payment provider selected | Confirmed |
| No existing documentation outside `docs/10-availability-booking-scheduling-cancellation-and-waitlist-model/` modified | Confirmed |
| No legacy implementation treated as automatic future requirement | Confirmed |
| NestJS not initialised | Confirmed |
| No iOS/SwiftUI projects created | Confirmed |
| No Docker files created | Confirmed |

---

## Document Index

| File | Purpose |
|------|---------|
| [README.md](README.md) | Domain overview |
| [availability-calculation-and-bookable-slot-model.md](availability-calculation-and-bookable-slot-model.md) | Availability calculation |
| [professional-selection-assignment-and-capacity-model.md](professional-selection-assignment-and-capacity-model.md) | Professional assignment |
| [booking-composition-confirmation-and-concurrency-model.md](booking-composition-confirmation-and-concurrency-model.md) | Composition and concurrency |
| [reservation-attendance-payment-and-consultation-state-separation.md](reservation-attendance-payment-and-consultation-state-separation.md) | State separation |
| [slot-hold-expiry-and-payment-pending-model.md](slot-hold-expiry-and-payment-pending-model.md) | Slot holds |
| [cancellation-rescheduling-and-policy-snapshot-model.md](cancellation-rescheduling-and-policy-snapshot-model.md) | Cancellation/reschedule |
| [schedule-change-leave-and-operational-conflict-model.md](schedule-change-leave-and-operational-conflict-model.md) | Schedule conflicts |
| [no-show-check-in-completion-and-walk-in-model.md](no-show-check-in-completion-and-walk-in-model.md) | Attendance and walk-in |
| [booking-horizon-lead-time-timezone-and-jalali-calendar-model.md](booking-horizon-lead-time-timezone-and-jalali-calendar-model.md) | Time and horizon |
| [waitlist-match-offer-and-acceptance-model.md](waitlist-match-offer-and-acceptance-model.md) | Waitlist |
| [booking-lifecycle-and-state-atlas.md](booking-lifecycle-and-state-atlas.md) | State machines |
| [functional-requirements-catalog.md](functional-requirements-catalog.md) | FR-BOOK-001–038 |
| [scenario-and-acceptance-catalog.md](scenario-and-acceptance-catalog.md) | SCN-BOOK-001–038 |
| [booking-open-decisions.md](booking-open-decisions.md) | OQ-BOOK-001–026 |
| [booking-risk-register.md](booking-risk-register.md) | RISK-BOOK-001–025 |
| [booking-traceability-map.csv](booking-traceability-map.csv) | Concept traceability |
| [booking-readiness-report.md](booking-readiness-report.md) | This report |
