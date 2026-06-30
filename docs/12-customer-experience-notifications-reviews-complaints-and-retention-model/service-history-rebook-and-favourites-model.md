# Service History, Rebook and Favourites Model

**Status:** `DECIDED`  
**Related:** [Domain 10 — Rebook rules](../10-availability-booking-scheduling-cancellation-and-waitlist-model/) | [Domain 08 — Public discovery](../08-map-search-and-discovery/)

## Service History Purpose

Preserve completed and relevant historical appointment context for customer reference and Rebook — `DECIDED`.

## History Eligibility

| Appointment outcome | In history | Rebook candidate |
|--------------------|------------|------------------|
| Completed | Yes | Yes |
| Cancelled | Yes | Context only |
| No-show | Yes | Context only — policy |
| Confirmed future | Next Appointment, not history | N/A |

## Rebook Purpose

Customer convenience flow — **not** a blind clone of old booking — `DECIDED`.

## Rebook Validation Flow

```mermaid
flowchart TD
    A[Customer initiates Rebook] --> B[Load historical context]
    B --> C{Provider Published?}
    C -->|No| D[Offer alternatives or stop]
    C -->|Yes| E{Branch active public?}
    E -->|No| D
    E -->|Yes| F{Professional capable?}
    F -->|No| G[Offer valid alternatives - no silent replace]
    F -->|Yes| H{Service active + mode valid?}
    H -->|No| D
    H -->|Yes| I[Show current price duration availability]
    I --> J[Customer confirms new booking flow]
```

## Rebook Context Matrix

| Element | Reconstruct | Revalidate |
|---------|-------------|------------|
| Provider Organisation | Yes | Published status |
| Branch | Yes | Active, public |
| Professional | Yes | Capability, assignment |
| Service Offering | Yes | Activation, booking mode |
| Add-ons | Yes | Compatibility |
| Price | Display historical | Current price only |
| Duration | Display historical | Current duration |
| Availability | No from history | Fresh calculation — Domain 10 |

## Historical Versus Current Booking Data

| Data | Historical display | Used for new booking |
|------|-------------------|----------------------|
| Price | Shown as past context | Current price only |
| Professional | Shown | Must revalidate |
| Slot time | Shown | New slot selection |
| Availability | Not reused | Recalculated |

## No Silent Substitution Rule

If original Professional, Branch or Service unavailable: offer valid alternatives; **must not** silently substitute — `DECIDED`.

Recommendation logic: `OPEN_DECISION` — [OQ-CX-003](customer-experience-open-decisions.md#oq-cx-003--exact-rebook-recommendation-logic).

## Alternative Offer and Recovery Table

| Unavailable | Customer outcome |
|-------------|------------------|
| Professional | Choose another pro or time; explicit consent |
| Branch | Choose another branch or provider |
| Service retired | Suggest similar under template — ASSUMPTION |
| Provider paused | Clear message; favourites link |

## Favourites Model

Customers may favourite: Provider Organisation, public Branch, publicly discoverable Professional — `DECIDED`.

## Favourite Eligibility Matrix

| Entity | Favouritable | Blocked |
|--------|--------------|---------|
| Published Provider Organisation | Yes | Draft/private |
| Public active Branch | Yes | Private address |
| Public Professional at published branch | Yes | Non-public record |
| Archived unavailable context | No | As active favourite |

## Favourite Uses V1

Quick return, customer convenience. V1 must not use favourites for undisclosed paid ranking — `DECIDED`. Future: availability alerts, saved-search — `FUTURE_PHASE`.

## Privacy Constraints

Favourites must not expose private professional relationships or hidden branch assignments — `DECIDED`.

## Forbidden Rebook Outcomes

1. Confirm booking at historical price without showing current price
2. Assign different professional without customer selection
3. Book consultation-required service via instant rebook path
4. Skip eligibility or client eligibility checks

## Related Requirements

- [FR-CX-006](functional-requirements-catalog.md#fr-cx-006--historical-service-visibility) through [FR-CX-013](functional-requirements-catalog.md#fr-cx-013--favourite-visibility-validation)
- [SM-CX-003](customer-experience-state-atlas.md#sm-cx-003--rebook-request-lifecycle), [SM-CX-004](customer-experience-state-atlas.md#sm-cx-004--favourite-lifecycle)
