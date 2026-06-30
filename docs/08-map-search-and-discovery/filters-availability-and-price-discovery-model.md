# Filters, Availability and Price Discovery Model

**Status:** `DECIDED`  
**Related:** [search-intent-and-query-understanding-model.md](search-intent-and-query-understanding-model.md) | [search-results-ranking-and-explainability-policy.md](search-results-ranking-and-explainability-policy.md)

## V1 Filter Catalogue

| Filter | Purpose | Status |
|--------|---------|--------|
| Service category | Narrow by beauty category | `DECIDED` |
| Client eligibility: women, men, children, mixed | Match service/client rules | `DECIDED` |
| Provider type: salon, studio, independent professional | Organisation type | `DECIDED` |
| Distance | From user or map centre | `DECIDED` |
| Available today | Slots today — future availability source | `DECIDED` |
| Available this week | Slots within week | `DECIDED` |
| Rating | Minimum public rating | `DECIDED` |
| Price range | Band on defined prices only | `DECIDED` |
| Verified only | Platform-verified providers | `DECIDED` |
| Portfolio available | Public portfolio exists | `DECIDED` |

V1 avoids excessive low-value filters that reduce conversion.

## Filter Purpose and Dependencies

| Filter | Depends on |
|--------|------------|
| Distance | User location or map centre |
| Available today / this week | Availability index — future domain |
| Price range | Catalogue prices defined by provider |
| Service category | Catalogue taxonomy — domain 09 |
| Client eligibility | Service eligibility metadata — domain 09 |

## Filter Combinations

| Rule | Detail |
|------|--------|
| AND logic between filter types | `DECIDED` |
| OR within multi-select same type | `ASSUMPTION` — e.g., multiple categories |
| Conflicting filters | See conflict table below |

## Filter Precedence

When query intent conflicts with manual filter: **manual filter wins** (user explicit choice).

When intent parses availability and user toggles different availability: user toggle wins.

## Filter Persistence

| Scope | Persistence |
|-------|-------------|
| Session | `ASSUMPTION` |
| Cross-session | `OPEN_DECISION` — [OQ-MAP-013](map-search-open-decisions.md#oq-map-013--filter-persistence-rules) |
| After login | Favourites separate |

## Price Display Rules

| Service pricing type | Display |
|---------------------|---------|
| Fixed price | Exact defined price |
| Variable price | "From" minimum when provider defined |
| Consultation required | Consultation-required label; no numeric price |
| Undefined price | No price shown; not invented |

Platform must not invent or estimate prices ([FR-MAP-019](functional-requirements-catalog.md#fr-map-019--price-handling-no-invention)).

## Price Range Behaviour

| Rule | Detail |
|------|--------|
| Filter applies only where price exists | `DECIDED` |
| Variable-price services | Match on "from" price if defined |
| Consultation-required | Excluded from numeric price range or separate handling — `ASSUMPTION` |
| Bucket boundaries | `OPEN_DECISION` — [OQ-MAP-011](map-search-open-decisions.md#oq-map-011--price-range-buckets) |

## Fixed vs Variable vs Consultation-Required

See price display table. Search results must not imply price certainty for variable services.

## Availability Discovery Rules

| Mode | Behaviour |
|------|-----------|
| **Default browse** | All Published providers in area shown | `DECIDED` |
| **Availability filter active** | Narrow to providers with matching slots | `DECIDED` |
| **Earliest availability on card** | Shown when data available and fresh — `ASSUMPTION` |
| **Bookable now** | `FUTURE_PHASE` |

Default must not hide quality providers without immediate slots ([FR-MAP-021](functional-requirements-catalog.md#fr-map-021--discover-without-immediate-availability)).

## Quick Availability Filters

| Filter | Meaning |
|--------|---------|
| Available today | ≥1 bookable slot today per rules |
| Available this week | ≥1 slot in current calendar week |
| Bookable now | Future — immediate window |

Freshness window: `OPEN_DECISION` — [OQ-MAP-012](map-search-open-decisions.md#oq-map-012--availability-freshness-window).

## Verified-Only Logic

| Rule | Detail |
|------|--------|
| Verified = platform verification complete for Published provider | `DECIDED` |
| Filter excludes unverified Published | `ASSUMPTION` — only verified pass |

## Portfolio-Available Logic

| Rule | Detail |
|------|--------|
| At least one public portfolio item for branch or featured professional | `DECIDED` |
| Consultation private images not counted | `DECIDED` |

## Client Eligibility Filtering

| Value | Filters services/providers serving |
|-------|-----------------------------------|
| Women | Women-eligible offerings |
| Men | Men-eligible offerings |
| Children | Children-eligible offerings |
| Mixed | Providers explicitly serving multiple — taxonomy domain 09 |

## Provider-Type Filtering

Maps to Provider Organisation type from domain 07: Independent Professional, Salon, Studio, Multi-Branch (as salon/studio filter grouping — `ASSUMPTION`).

## Accessibility and Clarity

| Principle | Detail |
|-----------|--------|
| Filter labels in Persian | `DECIDED` |
| Active filter count visible | `ASSUMPTION` |
| Clear reset all | `DECIDED` |

## Filter Conflict Behaviour

| Conflict | Resolution |
|----------|------------|
| Available today + Available this week | Both active = today (stricter) — `ASSUMPTION` |
| Price range + consultation-only services | Consultation services shown without price or excluded per product — `OPEN_DECISION` |
| Distance + city outside range | Empty state with expand suggestion |
| Verified only + no verified in area | Honest empty state |

## No-Result Recovery After Filters

See [no-result-low-supply-and-recovery-model.md](no-result-low-supply-and-recovery-model.md): suggest removing filters, expand area, related services.

## V1 Filter Matrix

| Filter | Map | Search list | Login required |
|--------|-----|-------------|----------------|
| Service category | Yes | Yes | No |
| Client eligibility | Yes | Yes | No |
| Provider type | Yes | Yes | No |
| Distance | Yes | Yes | No |
| Available today | Yes | Yes | No |
| Available this week | Yes | Yes | No |
| Rating | Yes | Yes | No |
| Price range | Yes | Yes | No |
| Verified only | Yes | Yes | No |
| Portfolio available | Yes | Yes | No |
| Favourites only | Yes | Yes | Yes |

## Price Display Decision Table

| Catalogue state | Result card | Detail page |
|-----------------|-------------|-------------|
| Fixed 500,000 IRR | 500,000 IRR | Same |
| From 300,000 IRR | From 300,000 IRR | Range if defined |
| Consultation required | Label only | Label + CTA |
| No price set | — | — |

## Availability Discovery Decision Table

| User action | Providers shown |
|-------------|-----------------|
| Open map default | All Published in viewport |
| Toggle Available today | Subset with today slots |
| Intent "وقت امروز" | Same as toggle |
| No slot but Published | Visible unless availability filter on |

## Filter-Conflict Rules

Documented in Filter Conflict Behaviour section.

## Future Filter Backlog

- Bookable now
- Open now (hours)
- Specific professional
- Accessibility features
- Language spoken
- Payment method accepted

Status: `FUTURE_PHASE`

## Related Requirements

- [FR-MAP-017](functional-requirements-catalog.md#fr-map-017--structured-filtering) through [FR-MAP-021](functional-requirements-catalog.md#fr-map-021--discover-without-immediate-availability)
- [SCN-MAP-005](scenario-and-acceptance-catalog.md#scn-map-005--available-today-filter) through [SCN-MAP-014](scenario-and-acceptance-catalog.md#scn-map-014--verified-filter)
