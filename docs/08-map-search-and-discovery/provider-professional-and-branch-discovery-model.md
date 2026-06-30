# Provider, Professional and Branch Discovery Model

**Status:** `DECIDED`  
**Related:** [Domain 07](../07-identity-organisation-and-provider-model/provider-organisation-and-branch-model.md) | [public-location-and-map-pin-policy.md](public-location-and-map-pin-policy.md)

## Location-First Result Model

Primary search and map results represent a **public bookable branch, studio, or eligible independent professional location**—not an abstract organisation without a place.

| Result type | Primary anchor |
|-------------|----------------|
| Map pin | Branch/location |
| Map/list card | Branch/location with organisation context |
| Professional search hit | Professional profile + **mandatory booking location** |

## Provider Organisation Visibility

| State | Public discovery |
|-------|------------------|
| Published | Visible via branches |
| Not Published | Not visible |
| Organisation name on cards | Yes |
| Organisation without eligible branch | Not in map results |

## Branch Visibility

Branch is the **bookable place**. Card shows branch name where distinct from organisation name.

## Professional Discoverability

| Surface | Rule |
|---------|------|
| Map pin | Never for salon professional individually |
| Branch page | Professionals assigned to branch |
| Professional search | Allowed when validly assigned to public bookable location |
| Search result | Must show branch/location name for booking clarity |

## Professional Search Result Rules

| Rule | Detail |
|------|--------|
| PRO-DISC-001 | Professional may appear in search results | `DECIDED` |
| PRO-DISC-002 | Must not create duplicate map pin at salon | `DECIDED` |
| PRO-DISC-003 | Result shows organisation + branch + professional | `DECIDED` |
| PRO-DISC-004 | Services shown only in professional scope at branch | `DECIDED` |
| PRO-DISC-005 | Deactivated professional excluded from discovery | `DECIDED` |

## Professional Booking-Context Requirements

Customer must understand **where** appointment occurs before booking. Professional-only result without location context is forbidden.

## Independent Professional Discoverability

| Model | Discovery |
|-------|-----------|
| Independent org with public studio | Location result on map |
| Owner-professional solo | Same pin; professional on org/branch page |
| Search by professional name | Allowed with studio location |

## Service-Offering Context

Result cards show matching services/categories from active query or filters. Full catalogue on provider/branch page — domain 09.

## Provider Profile Entry Rules

| Entry path | Lands on |
|------------|----------|
| Organisation-centric card | Organisation page with branch list |
| Branch-centric card | Branch page |
| Professional search | Professional profile within branch context |

## Branch Page Entry Rules

From map pin preview → branch page (or organisation page with branch focus — product choice `ASSUMPTION`).

## Customer Comparison Principles

| Principle | Detail |
|-----------|--------|
| Compare without leaving map | Bottom sheet list | `DECIDED` |
| Key comparison fields | Name, distance, rating, service match, earliest availability, price where defined | `DECIDED` |
| Sponsored sort | `OUT_OF_SCOPE` V1 |

## Portfolio Discovery Principles

| Rule | Detail |
|------|--------|
| Portfolio on public profile when exists | `DECIDED` |
| Portfolio-available filter | `DECIDED` |
| Consultation private images never in discovery | `DECIDED` |

## Review Context Rules

| Rule | Detail |
|------|--------|
| Aggregate rating on card when reviews exist | `DECIDED` |
| Review count shown | `ASSUMPTION` |
| Individual reviews on detail page | `DECIDED` |
| Claim "best" without criteria | Forbidden |

## Favourite Relationship

| Rule | Detail |
|------|--------|
| Favourite requires login | `DECIDED` |
| Favourite target | Provider organisation or branch — `OPEN_DECISION` [OQ-MAP-014](map-search-open-decisions.md#oq-map-014--favourite-target-granularity) |
| Map shortcut to favourites | Optional filter or personal area — [SCN-MAP-028](scenario-and-acceptance-catalog.md#scn-map-028--favourite-shortcut-on-map) |
| Retention policy | `OPEN_DECISION` — [OQ-MAP-015](map-search-open-decisions.md#oq-map-015--favourite-retention-policy) |

## Professional Privacy Boundaries

| Never expose | Reason |
|--------------|--------|
| Private employment history | Privacy |
| Other organisations professional works for | Unless in public profile — `OPEN_DECISION` OQ-IDORG-014 |
| Private contact details | Booking through platform |
| Home address | Safety |

## Multi-Branch Professional Behaviour

Professional assigned to multiple branches: search shows correct branch context per assignment; customer selects branch when booking.

## Future Direct-Professional Booking Boundaries

Booking always resolves to branch + professional + service; home service `FUTURE_PHASE`.

## Discovery Relationship Diagram

```mermaid
flowchart TB
    PO[Provider Organisation Published]
    PO --> B1[Branch A - Map Pin]
    PO --> B2[Branch B - Map Pin]
    B1 --> P1[Professional assignments]
    B1 --> SVC1[Services at branch]
    P1 --> PROF[Professional Person]
    PROF -->|search hit| SR[Search Result with Branch context]
    B1 -->|map pin tap| MP[Map Preview Card]
```

## Result-Type Matrix

| Trigger | Primary result type | Map pin | Shows professional |
|---------|---------------------|---------|-------------------|
| Map browse | Location | Yes | On detail only |
| Search salon name | Location/org | If matches | Optional |
| Search professional name | Professional+location | No new pin | Yes |
| Search service | Location (matching service) | Yes | If relevant |
| Filter only | Location list | Yes | On detail |

## Professional Visibility Matrix

| Professional state | Map pin | Search | Branch page |
|--------------------|---------|--------|-------------|
| Active assignment, Published org | No | Yes | Yes |
| On leave | No | No | No |
| Deactivated | No | No | History only on past bookings |
| Org not Published | No | No | No |

## Customer Navigation Flow

```
Map/Search → Result card or preview → Provider or Branch page → Service/professional selection → Booking (login)
```

## Forbidden Result States

| Forbidden state | Reason |
|-----------------|--------|
| Pin per professional in same salon | PIN-009 |
| Professional result without branch | PRO-DISC-003 |
| Duplicate cards same branch | Dedup |
| Private address in any result | Privacy |
| Price shown when undefined | Price rules |
| "Available" without slot data when filter on | Availability honesty |
| Paused provider in results | Lifecycle |

## Related Requirements

- [FR-MAP-010](functional-requirements-catalog.md#fr-map-010--no-duplicate-professional-pins) through [FR-MAP-011](functional-requirements-catalog.md#fr-map-011--professional-search-with-location-context)
- [SCN-MAP-018](scenario-and-acceptance-catalog.md#scn-map-018--salon-professional-search-no-duplicate-pin), [SCN-MAP-019](scenario-and-acceptance-catalog.md#scn-map-019--independent-professional-on-map)
