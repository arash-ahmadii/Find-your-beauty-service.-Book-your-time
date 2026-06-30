# Reservation, Attendance, Payment and Consultation State Separation

**Status:** `DECIDED`  
**Related:** [Domain 09 — Consultation](../09-service-catalogue-pricing-client-eligibility-and-consultation-model/structured-consultation-and-private-media-model.md)

## Purpose of Separation

Reservation, Attendance, Payment, Consultation and Waitlist are **separate product state models**. Conflation causes incorrect customer communication, finance errors, and reporting corruption.

## Reservation Status Model

| Status | Meaning |
|--------|---------|
| **Confirmed** | Valid booking exists after atomic confirmation |
| **Cancelled** | Booking terminated; history preserved |
| **Expired** | Reservation process failed (e.g. payment hold expired) |

Pay at Venue direct booking → Confirmed only after atomic validation. Cancelled retains actor, reason, timestamp, policy context.

Cancellation reason taxonomy: `OPEN_DECISION` — [OQ-BOOK-010](booking-open-decisions.md#oq-book-010--exact-cancellation-reason-taxonomy).

## Attendance and Service Delivery Status Model

| Status | Meaning |
|--------|---------|
| **Expected** | Confirmed booking awaiting appointment |
| **Checked In** | Customer arrived per provider action |
| **In Service** | Service delivery started |
| **Completed** | Service finished per authorised role |
| **Customer No-show** | Customer did not attend |
| **Provider No-show** | Provider/professional did not deliver |

Separate from reservation and payment. V1: no automatic penalties or public ranking impact from no-show — `OUT_OF_SCOPE` V1.

## Payment Status Boundary Model

Product boundaries only — detail in Domain 11.

| Example status | Meaning |
|----------------|---------|
| Pay at Venue Due | Payment expected at venue |
| Credit Reserved | Future booking credit hold |
| Credit Debited | Credit applied |
| Paid | Payment confirmed |
| Payment Failed | Payment attempt failed |
| Partially Refunded | Finance boundary |
| Refunded | Finance boundary |

Payment state must not be used as Booking status — `DECIDED`. Completed service may have Pay at Venue Due until later confirmation — `DECIDED`.

## Consultation Status Model

Governed by Domain 09 (Draft → Submitted → Proposal Sent → Accepted, etc.). This domain defines **conversion boundary**: Accepted consultation enters booking flow; Confirmed reservation created only after booking confirmation completes.

## Waitlist Status Model

Separate from booking. States documented in [waitlist-match-offer-and-acceptance-model.md](waitlist-match-offer-and-acceptance-model.md). Waitlist must not be treated as Booking state — `DECIDED`.

## Status Separation Matrix

| Question | Reservation | Attendance | Payment | Consultation | Waitlist |
|----------|-------------|------------|---------|--------------|----------|
| Is appointment booked? | Confirmed | — | — | Not until conversion | No |
| Did customer arrive? | — | Checked In | — | — | — |
| Is money settled? | — | — | Paid/Due | — | — |
| Is consultation resolved? | — | — | — | Accepted/Declined | — |
| Is customer waiting for slot? | — | — | — | — | Active entry |

## State Ownership Table

| Model | Primary owner actor | System events |
|-------|---------------------|---------------|
| Reservation | Customer, Provider, System (expire) | Atomic confirm, cancel |
| Attendance | Authorised provider roles | Check-in, complete, no-show |
| Payment | Finance flows — Domain 11 | Payment confirm, fail |
| Consultation | Customer, Provider — Domain 09 | Accept → booking entry |
| Waitlist | Customer, System | Offer, accept, expire |

## Valid State Combinations (Examples)

| Reservation | Attendance | Payment | Valid |
|-------------|------------|---------|-------|
| Confirmed | Expected | Pay at Venue Due | Yes |
| Confirmed | Completed | Pay at Venue Due | Yes |
| Confirmed | Customer No-show | Pay at Venue Due | Yes |
| Cancelled | Expected | — | Yes (cancelled before visit) |
| Confirmed | Completed | Paid | Yes |

## Invalid State Combinations (Examples)

| Combination | Why invalid |
|-------------|-------------|
| Payment Failed as Reservation status | Conflation — RISK-BOOK-007 |
| Completed as Reservation status | Conflation — RISK-BOOK-008 |
| Confirmed reservation without ever passing confirmation | Integrity violation |
| Waitlist Active treated as Confirmed booking | Conflation |

## Cross-State Consistency Principles

1. Cancellation of reservation does not imply automatic refund — Domain 11
2. Attendance completion does not imply payment received
3. Consultation acceptance does not imply Confirmed reservation until booking confirms
4. Expired hold does not create Confirmed reservation

## Customer and Provider Visibility

| State model | Customer sees | Provider sees |
|-------------|---------------|---------------|
| Reservation | Confirmed/Cancelled/Expired | Full + audit |
| Attendance | Relevant delivery status | Full workflow |
| Payment | Due/Paid labels per policy | Per finance rules |
| Consultation | Own consultation status | Assigned consultations |
| Waitlist | Own waitlist status | Queue per policy |

## Audit Requirements

All reservation cancellations, attendance transitions, and assignment changes auditable. Payment audit — Domain 11.

## Related Requirements

- [FR-BOOK-014](functional-requirements-catalog.md#fr-book-014--separate-reservation-status) through [FR-BOOK-018](functional-requirements-catalog.md#fr-book-018--separate-waitlist-status)
- [SM-BOOK-003](booking-lifecycle-and-state-atlas.md#sm-book-003--reservation-lifecycle) through [SM-BOOK-005](booking-lifecycle-and-state-atlas.md#sm-book-005--payment-boundary-lifecycle)
