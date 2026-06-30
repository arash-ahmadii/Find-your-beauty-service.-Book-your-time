# Map-First Discovery Model

**Status:** `DECIDED`  
**Related ADRs:** [ADR-013](../00-governance/decision-register.md#adr-013--public-browse-before-login), [ADR-012](../00-governance/decision-register.md#adr-012--map-provider-adapter-boundary)  
**Related:** [public-location-and-map-pin-policy.md](public-location-and-map-pin-policy.md) | [map-interaction-and-results-synchronisation-model.md](map-interaction-and-results-synchronisation-model.md)

## Map-First Product Philosophy

The main Customer App tab is **Map**. Map supports **useful discovery**: finding bookable beauty-service locations, comparing options, and entering provider context—not merely displaying pins on a canvas.

| Principle | Status |
|-----------|--------|
| Location-first discovery | `DECIDED` |
| Map as primary entry surface | `DECIDED` |
| Discovery without login | `DECIDED` |
| Login for transactional actions only | `DECIDED` |
| No routing/navigation/ETA V1 | `OUT_OF_SCOPE` |

## Customer Discovery Hierarchy

```
App open (Map tab)
  → Map Canvas (geographic context)
  → Search and Filter Layer (intent and narrowing)
  → Result Bottom Sheet (comparable list + pin preview)
  → Provider / Branch page (detail and booking entry)
  → Booking flow (future domain; login required)
```

## Three Product Layers

### Map Canvas

| Responsibility | Detail |
|----------------|--------|
| Geographic viewport | Shows region, pins, clusters |
| User location indicator | When permission granted |
| Pin selection | Highlights selected public location |
| Pan and zoom | User-controlled; does not auto-refresh results |

### Search and Filter Layer

| Responsibility | Detail |
|----------------|--------|
| Text search | Exact and intent-aware Persian queries |
| Filter chips / panel | V1 filter catalogue |
| City context | When location permission unavailable |
| Search this area | Confirms map viewport for discovery |

### Result Bottom Sheet

| Responsibility | Detail |
|----------------|--------|
| Location-first result list | Synchronised with map pins in viewport |
| Preview on pin tap | Summary before full page |
| Comparison | Multiple options without leaving map context |
| Entry to provider/branch page | From preview or list row |

## Browse-Without-Login Model

| Action | Login Required |
|--------|----------------|
| View map, pins, public profiles | No |
| Search and filter public discovery | No |
| Open provider/branch public page | No |
| Favourite, book, review, pay | Yes |

See [FR-MAP-001](functional-requirements-catalog.md#fr-map-001--browse-map-without-login).

## Location Permission Behaviour

| State | Map Initial Centre | User Location Shown |
|-------|-------------------|---------------------|
| Permission granted | User's current location | Yes |
| Permission denied or unavailable | Last selected city, else platform default city | No |
| Permission not yet requested | Same as denied; public browse still allowed | No |

Location permission must **not** be forced before public browsing ([FR-MAP-003](functional-requirements-catalog.md#fr-map-003--location-permission-not-required-for-browse)).

## Default City and Last-Selected City

| Rule | Status |
|------|--------|
| Platform default city | `OPEN_DECISION` — [OQ-MAP-002](map-search-open-decisions.md#oq-map-002--exact-default-city) |
| Last selected city persisted for session or longer | `OPEN_DECISION` — [OQ-MAP-003](map-search-open-decisions.md#oq-map-003--city-selection-ux-and-persistence) |
| Manual city change allowed without login | `DECIDED` |
| City change updates discovery context | `DECIDED` |

## Map Context and Discovery Context

| Context | Definition |
|---------|------------|
| **Map context** | Viewport bounds, centre, zoom, selected pin |
| **Discovery context** | Map context + active search query + active filters + confirmed area search |

Discovery results reflect **discovery context**, not map movement alone until customer confirms "Search this area".

## Location Freshness and Privacy (Product Level)

| Rule | Detail |
|------|--------|
| User precise location used for centreing and distance | When permission granted |
| User location not stored for discovery without purpose | `DECIDED` — minimisation |
| User location not shared with providers via map browse | `DECIDED` |
| Discovery analytics | Aggregated; `OPEN_DECISION` — [OQ-MAP-017](map-search-open-decisions.md#oq-map-017--search-analytics-retention-policy) |

## List Mode Relationship to Map Mode

| Aspect | Rule |
|--------|------|
| Same discovery engine | Map list and search list use identical filters and ranking |
| List without map | `ASSUMPTION` — search results may show list-first entry; map tab remains primary |
| Synchronisation | Selected result highlights pin; pin selection updates list focus |

## Discovery Flow: App Open to Provider Page

```mermaid
flowchart TD
    A[Customer opens Map tab] --> B{Location permission?}
    B -->|Granted| C[Centre on user location]
    B -->|Not granted| D[Centre on last city or default city]
    C --> E[Load Published pins in viewport]
    D --> E
    E --> F[Show Result Bottom Sheet]
    F --> G{User action}
    G -->|Search / filter| H[Update discovery context]
    G -->|Pan map| I[Pending area state]
    I --> J[User taps Search this area]
    J --> E
    G -->|Tap pin| K[Preview card]
    K --> L[Open provider or branch page]
    H --> E
    L --> M[Booking entry - login if needed]
```

## Map-First Versus List-First Responsibilities

| Concern | Map-first owner | List-first owner |
|---------|----------------|------------------|
| Geographic framing | Map Canvas | City/area label in search |
| Pin clustering | Map Canvas | N/A |
| Result comparison in place | Bottom sheet | Search results list |
| Viewport-bound discovery | Map + Search this area | Search with location intent |
| Ranking and filters | Shared discovery layer | Shared discovery layer |

## Customer Trust Principles

| Principle | Detail |
|-----------|--------|
| Honest empty states | Distinguish no supply vs filters vs availability mismatch |
| No false availability | Do not claim "available" without rule confirmation |
| No invented prices | Provider-defined only |
| No hidden paid ranking V1 | `OUT_OF_SCOPE` |
| No private addresses on map | `DECIDED` |
| Only Published public locations | `DECIDED` |

## Map-First Interaction Hierarchy

```
1. Geographic truth (where can I book?)
2. Relevance (does this match what I want?)
3. Bookability context (can I book when I want?)
4. Social proof (reviews, verification)
5. Price context (when user cares about price)
```

## Map Context Decision Table

| Input | Affects Results | Requires Login |
|-------|-----------------|----------------|
| Viewport bounds (confirmed) | Yes | No |
| Viewport bounds (unconfirmed pan) | No (pending) | No |
| User GPS | Centre, distance sort | No |
| Selected city | Centre, area filter | No |
| Text query | Yes | No |
| Filters | Yes | No |
| Favourites filter | Yes | Yes |

## Public Versus Private Discovery Data

| Data | Public discovery | Private / never in discovery |
|------|------------------|------------------------------|
| Published branch coordinates (policy precision) | Yes | — |
| Provider organisation name | Yes | — |
| Public services and categories | Yes | — |
| Public reviews aggregate | Yes | — |
| Professional name (in context) | Yes, with booking location | — |
| Private home address | — | Never |
| Unpublished/Draft providers | — | Never |
| Paused/suspended/archived locations | — | Never |
| Private employment history | — | Never |
| Verification documents | — | Never |
| Customer PII | — | Never |

## Related Documents

- [provider-professional-and-branch-discovery-model.md](provider-professional-and-branch-discovery-model.md)
- [SCN-MAP-001](scenario-and-acceptance-catalog.md#scn-map-001--first-time-customer-map-with-location-permission), [SCN-MAP-002](scenario-and-acceptance-catalog.md#scn-map-002--first-time-customer-map-without-location-permission)
