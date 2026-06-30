# Customer `خدمات` — Map, Search, Discovery and Booking Entry Model

**Status:** `DECIDED`  
**Related:** [Domain 08 — Map/Search](../08-map-search-and-discovery/)

## Purpose of `خدمات`

Owns **map-first** Customer service discovery — not a generic catalogue disconnected from location, availability and Provider context — `DECIDED`.

## Discovery Flow

```mermaid
flowchart LR
    ENTRY[خدمات tab] --> MAP[Map Canvas]
    MAP --> SEARCH[Search Bar]
    SEARCH --> FILTER[Quick and Advanced Filters]
    FILTER --> SHEET[Results Bottom Sheet]
    MAP --> PIN[Map Pin Preview]
    SHEET --> DETAIL[Provider Branch Professional Detail]
    DETAIL --> BOOK[Instant Booking or Consultation Entry]
```

## Search and Filter Matrix

| Mode | Responsibility |
|------|----------------|
| Service search | Find offerings by category and text |
| Provider search | Organisation discovery |
| Professional search | Professional discovery |
| Branch / location search | Public bookable locations |
| Quick filters | Fast refinement on map area |
| Advanced filters | Deeper criteria — persistence OQ-IAUX-004 |
| Search this area | Map viewport scoped search — Domain 08 |

## Results Bottom Sheet

Key comparison and selection surface — `DECIDED`. Customer must not be forced to inspect individual pins one-by-one to compare options — `DECIDED`.

## Location Permission Recovery

| State | Behaviour |
|-------|-------------|
| Permission granted | Map centres on customer location per policy |
| Permission denied | Fallback to last selected or default city — Domain 08 |
| Permission unavailable | City-based discovery continues |

## No-Result and Low-Supply Recovery

| State | Recovery |
|-------|----------|
| No results | Adjust filters, change area, change category |
| Low supply | Widen area or filters; no dead end — RISK-IAUX-019 |
| Unavailable service | Clear unavailability; no false bookability |
| Unpublished entity | Hidden from discovery — `DECIDED` |

## Prohibited Discovery Behaviours

1. Standalone Map tab outside `خدمات`
2. Paid ranking in V1 — `OUT_OF_SCOPE` per Domain 08
3. Home-service scope — `OUT_OF_SCOPE`
4. Unpublished, suspended or invalid entities in results

## Related Requirements

- [FR-IAUX-003](functional-requirements-catalog.md#fr-iaux-003--services-tab-map-first-discovery-ownership) through [FR-IAUX-008](functional-requirements-catalog.md#fr-iaux-008--customer-booking-context-persistence)
