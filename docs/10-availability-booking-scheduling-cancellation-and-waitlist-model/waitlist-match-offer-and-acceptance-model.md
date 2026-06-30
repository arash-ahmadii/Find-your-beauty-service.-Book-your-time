# Waitlist Match, Offer and Acceptance Model

**Status:** `DECIDED` (model); activation `ASSUMPTION` deferred until core booking stable  
**Related:** [availability-calculation-and-bookable-slot-model.md](availability-calculation-and-bookable-slot-model.md)

## Waitlist Purpose

Waitlist expresses customer interest when desired slots unavailable. Documented product capability; **should not be enabled until Core Booking and Availability are stable** — `DECIDED` guidance.

## Waitlist Entry Content

| Field | Required |
|-------|----------|
| Service | Yes |
| Branch | Yes |
| Professional (specific or any suitable) | Yes |
| Preferred date range | Yes |
| Preferred time window | Yes |
| Client eligibility context | Inherited from service |

## No Pre-Hold Rule

Waitlist must not pre-hold slots — `DECIDED`.

## Waitlist Lifecycle State Diagram

```mermaid
stateDiagram-v2
    [*] --> Active
    Active --> OfferSent: slot match
    OfferSent --> Accepted: customer accepts + recheck pass
    OfferSent --> Declined: customer declines
    OfferSent --> Expired: offer timeout
    Accepted --> BookingEntry: confirmation flow
    Declined --> Active: re-queue or closed - policy
    Expired --> Active: next match attempt
    Active --> Closed: customer withdraws
    BookingEntry --> [*]: confirmed booking
```

## Waitlist Matching Flow

```mermaid
flowchart TD
    A[Slot becomes available] --> B[Find eligible Waitlist Entries]
    B --> C[Apply matching priority - OQ-BOOK-019]
    C --> D[Send limited-time Offer to one Customer]
    D --> E{Customer accepts?}
    E -->|Yes| F[Recheck availability]
    F -->|Valid| G[Enter booking confirmation]
    F -->|Invalid| H[Offer failure + next entry]
    E -->|No/Expire| I[Release for normal booking or next entry]
```

## Entry Validity Matrix

| Entry | Service active | Branch active | Eligibility | Matchable |
|-------|----------------|---------------|-------------|-----------|
| Valid | Yes | Yes | Match | Yes |
| Invalid service | No | — | — | No |
| Wrong branch | — | No | — | No |
| Pro-specific no match | Yes | Yes | — | No until pro slot |

## Offer Acceptance Table

| Step | Rule |
|------|------|
| Offer sent | One customer at a time per slot offer — `ASSUMPTION` |
| Customer accepts | Explicit action required |
| Recheck availability | Mandatory at acceptance |
| Booking created | Only after confirmation succeeds |
| Auto-booking without acceptance | Forbidden — `DECIDED` |

## No-Auto-Booking Safeguards

| Safeguard | Status |
|-----------|--------|
| No booking on match alone | `DECIDED` |
| No booking on offer send | `DECIDED` |
| Expired/declined offer releases slot | `DECIDED` |
| Recheck at acceptance | `DECIDED` |

## Open Decisions

- Matching priority — [OQ-BOOK-019](booking-open-decisions.md#oq-book-019--exact-waitlist-matching-priority)
- Offer duration — [OQ-BOOK-020](booking-open-decisions.md#oq-book-020--exact-waitlist-offer-duration)
- Notification channel — [OQ-BOOK-021](booking-open-decisions.md#oq-book-021--exact-waitlist-notification-channel-and-consent)

## Activation Readiness Checklist

- [ ] Pay at Venue atomic confirmation stable
- [ ] Concurrency conflict handling verified
- [ ] Availability recheck reliable
- [ ] Notification infrastructure ready — future
- [ ] Product owner approves waitlist enablement

## Related Requirements

- [FR-BOOK-034](functional-requirements-catalog.md#fr-book-034--waitlist-entry) through [FR-BOOK-037](functional-requirements-catalog.md#fr-book-037--no-waitlist-auto-booking)
- [SM-BOOK-010](booking-lifecycle-and-state-atlas.md#sm-book-010--waitlist-lifecycle)
