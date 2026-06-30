# Availability Calculation and Bookable Slot Model

**Status:** `DECIDED`  
**Related:** [Domain 09 — Bookable Service Option](../09-service-catalogue-pricing-client-eligibility-and-consultation-model/service-template-provider-offering-and-bookable-option-model.md) | [Domain 08 — Availability freshness](../08-map-search-and-discovery/filters-availability-and-price-discovery-model.md)

## Availability as a Calculated Result

**Availability** is a calculated product outcome, not a manually typed field. A branch appearing open does not imply every service or professional is bookable.

The **Booking and Availability source of truth** validates actual slot validity at confirmation. Discovery may show indicative availability; booking must always recheck.

## Required Availability Inputs

| Input | Source domain |
|-------|---------------|
| Branch operational hours | Domain 07 / this domain |
| Professional working schedule | This domain |
| Professional capability for selected services | Domain 09 |
| Provider Organisation state (Published, Paused) | Domain 07 |
| Branch state (Active, Paused) | Domain 07 |
| Service Offering state and booking mode | Domain 09 |
| Selected services and add-ons | Domain 09 |
| Total service duration (incl. add-ons) | Domain 09 |
| Configured booking horizon | This domain |
| Minimum lead time | This domain |
| Existing confirmed bookings | This domain |
| Active slot holds (payment-related) | This domain |
| Schedule exceptions | This domain |
| Approved leave or blocked time | This domain |
| Client eligibility match | Domain 09 |

## Conceptual Availability Calculation Diagram

```mermaid
flowchart TB
    subgraph inputs [Availability Inputs]
        BH[Branch Hours]
        PS[Professional Schedule]
        CAP[Capability + Service State]
        DUR[Total Duration]
        BK[Existing Bookings]
        HOLD[Active Holds]
        EXC[Exceptions / Leave / Blocked]
        HOR[Horizon + Lead Time]
    end

    subgraph calc [Calculation Layer]
        CALC[Slot Validity Evaluation]
    end

    subgraph outputs [Outputs]
        SLOTS[Bookable Slots]
        IND[Indicative Discovery Signal]
    end

    inputs --> CALC
    CALC --> SLOTS
    CALC --> IND
```

Exact slot-generation algorithm: `OPEN_DECISION` — [OQ-BOOK-001](booking-open-decisions.md#oq-book-001--exact-slot-duration-increment), [OQ-BOOK-002](booking-open-decisions.md#oq-book-002--exact-buffer-time-policy).

## Input Dependency Table

| Input missing or invalid | Slot outcome |
|--------------------------|--------------|
| Branch closed for interval | No slots in interval |
| Professional not scheduled | No slots for that professional |
| Professional not capable | No slots for service/pro pair |
| Service Temporarily Unavailable | No new slots |
| Duration undefined | No instant-book slots |
| Inside minimum lead time | Slot excluded |
| Beyond booking horizon | Slot excluded |
| Overlapping confirmed booking | Slot excluded |
| Overlapping active hold | Slot excluded |
| Blocked time / leave | Slot excluded |

## Indicative Versus Final Availability

| Surface | Type | Recheck at confirmation |
|---------|------|-------------------------|
| Map / Search card | Indicative | Yes — mandatory |
| Provider page slot list | Near-final | Yes — mandatory |
| Booking confirmation step | Final | Source of truth |

Availability must not silently contradict Map, Search, Provider Profile or Booking Entry. Stale indicative display: [RISK-BOOK-002](booking-risk-register.md#risk-book-002--stale-availability-in-search-or-map).

Freshness threshold: `OPEN_DECISION` — [OQ-BOOK-022](booking-open-decisions.md#oq-book-022--exact-slot-availability-freshness-threshold).

## Future Capacity Rule Boundary

Branch-level simultaneous capacity and multi-chair rules: `OPEN_DECISION` — [OQ-BOOK-003](booking-open-decisions.md#oq-book-003--exact-branch-capacity-policy), [OQ-BOOK-004](booking-open-decisions.md#oq-book-004--exact-simultaneous-service-capacity-policy). V1 default: one booking block consumes one professional's continuous capacity.

## Prevention of False Availability

| Rule | Status |
|------|--------|
| Service must not appear bookable because branch is open only | `DECIDED` |
| Professional must not appear bookable because assigned to branch only | `DECIDED` |
| Discovery indicative ≠ guaranteed slot | `DECIDED` |
| Confirmation recheck mandatory | `DECIDED` |

## Invalid Availability Examples

1. Showing slots for professional on approved leave without exception handling
2. Showing instant-book slots when service is Consultation Required
3. Slots shorter than total duration including add-ons
4. Slots inside minimum lead-time window
5. Slots for paused provider organisation

## Source-of-Truth Rules

| Event | Authority |
|-------|-----------|
| Customer browsing | Indicative calculation |
| Customer confirms Pay at Venue booking | Atomic final validation |
| Customer accepts waitlist offer | Final validation at acceptance |
| Walk-in created | Real-time capacity check |

## Customer Trust Implications

False availability damages trust and causes concurrent conflict outcomes. Clear messaging when slots disappear before confirmation — [SCN-BOOK-010](scenario-and-acceptance-catalog.md#scn-book-010--slot-unavailable-before-confirmation).

## Operational Visibility Requirements

Authorised provider roles must see why slots are unavailable (leave, conflict, service pause) — `ASSUMPTION` for provider console.

## Related Requirements

- [FR-BOOK-001](functional-requirements-catalog.md#fr-book-001--calculated-availability)
- [FR-BOOK-002](functional-requirements-catalog.md#fr-book-002--final-availability-recheck)
- [SM-BOOK-001](booking-lifecycle-and-state-atlas.md#sm-book-001--availability-context-lifecycle)
