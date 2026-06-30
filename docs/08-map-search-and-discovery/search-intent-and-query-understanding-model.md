# Search Intent and Query Understanding Model

**Status:** `DECIDED`  
**Related ADRs:** [ADR-020](../00-governance/decision-register.md#adr-020--postgresql-search-stack-for-v1-no-external-search-engine)  
**Related:** [filters-availability-and-price-discovery-model.md](filters-availability-and-price-discovery-model.md)

## Three Discovery Modes

| Mode | Description | V1 |
|------|-------------|-----|
| **Exact search** | Match on known indexed terms | `DECIDED` |
| **Intent-aware search** | Parse natural Persian into structured intents | `DECIDED` |
| **Structured filtered discovery** | Filters without text query | `DECIDED` |

Modes may combine in one discovery context.

## Exact Search

Indexed exact or near-exact match on:

| Category | Examples |
|----------|----------|
| Provider Organisation name | Salon brand |
| Branch / studio name | Branch display name |
| Professional name | Stylist name |
| Service name | From catalogue — future domain 09 |
| Service category | Hair, nails, makeup |
| City | تهران |
| Neighbourhood | سعادت‌آباد |
| Region | شرق تهران |
| Public tag | Provider-defined public tags — `ASSUMPTION` |

Implementation direction: PostgreSQL FTS, trigram, structured filters ([ADR-020](../00-governance/decision-register.md#adr-020--postgresql-search-stack-for-v1-no-external-search-engine)).

## Intent-Aware Search

V1 supports natural Persian queries **without AI chatbot behaviour**. Structured query parsing identifies intents:

| Intent type | Example signal |
|-------------|----------------|
| Service intent | فید, میکاپ عروس, کوتاهی بچه, ناخن, کراتینه |
| Location intent | نزدیک من, سعادت‌آباد, شرق تهران |
| Availability intent | وقت امروز, این هفته |
| Price intent | قیمت مناسب, ارزان |
| Client eligibility intent | بچه, آقایان, خانم‌ها |
| Provider type intent | سالن, استودیو |

### Supported Query Examples

| Query (Persian) | Parsed intents (conceptual) |
|-----------------|----------------------------|
| فید نزدیک سعادت‌آباد با وقت امروز | service=فید; location=سعادت‌آباد; availability=today |
| میکاپ عروس شرق تهران | service=میکاپ عروس; location=شرق تهران |
| کوتاهی بچه نزدیک من | service=کوتاهی; eligibility=children; location=near_me |
| ناخن کار خوب با قیمت مناسب | service=ناخن; price_intent=affordable; quality=reviews — implicit |
| کراتینه با وقت این هفته | service=کراتینه; availability=this_week |

## Persian Query Understanding Goals

| Goal | Status |
|------|--------|
| Handle colloquial service terms | `DECIDED` |
| Map synonyms to catalogue concepts | `DECIDED` — governance `OPEN_DECISION` |
| Normalise Persian and Latin characters | `DECIDED` — policy `OPEN_DECISION` |
| Do not over-promise unsupported interpretation | `DECIDED` |
| No conversational follow-up in V1 | `OUT_OF_SCOPE` |

## Searchable Concept Categories

Service, category, provider, branch, professional, location (city/neighbourhood/region/viewport), tag, eligibility, provider type, availability window, price band (when defined).

## Synonym and Normalisation Policy

| Topic | Direction |
|-------|-----------|
| Synonym source | Curated list + catalogue terms — [OQ-MAP-009](map-search-open-decisions.md#oq-map-009--search-synonym-governance) |
| Colloquial → canonical service | e.g., فید → women's haircut category |
| Persian character variants | ی/ي, ک/ك normalisation — [OQ-MAP-010](map-search-open-decisions.md#oq-map-010--persian-text-normalisation-policy) |
| Latin brand names | Case-insensitive match |
| Diacritics | Ignored for matching — `ASSUMPTION` |

## Location Parsing

| Input | Resolution |
|-------|------------|
| نزدیک من | User location + distance if permission; else prompt city or use default |
| Named neighbourhood | Geocode/neighbourhood index |
| Named city | City boundary filter |
| Region phrase | Region polygon or keyword — `ASSUMPTION` |
| Map viewport | After "Search this area" |

## Availability Parsing

| Phrase | Filter mapping |
|--------|----------------|
| وقت امروز / امروز | Available today |
| این هفته | Available this week |
| الان | `FUTURE_PHASE` bookable now |

Exact freshness window: `OPEN_DECISION` — [OQ-MAP-012](map-search-open-decisions.md#oq-map-012--availability-freshness-window).

## Price-Intent Parsing

| Phrase | Behaviour |
|--------|-------------|
| قیمت مناسب / ارزان | Apply affordable price band or sort by price relevance — buckets `OPEN_DECISION` |
| No price phrase | Price not a ranking signal unless filter set |

Platform must not invent prices.

## Client-Eligibility Parsing

| Phrase | Filter |
|--------|--------|
| بچه / کودک | Children eligibility |
| آقایان / مرد | Men |
| خانم‌ها / بانوان | Women |

## Provider-Type Parsing

| Phrase | Filter |
|--------|--------|
| سالن | Salon |
| استودیو | Studio |
| independent signals | Independent professional — `ASSUMPTION` on phrases |

## Ambiguity Handling

| Situation | Behaviour |
|-----------|-----------|
| Multiple service matches | Prefer highest-confidence; show disambiguation in results breadth — not chat |
| Unknown service term | Fall back to text search + related suggestions |
| Location ambiguous | Broader area or ask city selection |
| Conflicting intents | Apply precedence rules — [filters document](filters-availability-and-price-discovery-model.md) |

## Fallback Behaviour

1. Structured intent parse attempt
2. If low confidence → exact/trigram text search on query
3. If no results → [no-result recovery](no-result-low-supply-and-recovery-model.md)
4. Never return results that violate filters or eligibility

## Query Interpretation Confidence

| Confidence | Behaviour |
|------------|-----------|
| High | Apply parsed intents as filters |
| Medium | Apply partial intents; widen search |
| Low | Text search only; do not claim intent understood |

Search must not promise interpretation that indexed data cannot support.

## Search Privacy Constraints

| Rule | Detail |
|------|--------|
| Search queries not exposed to providers | `DECIDED` |
| Individual query log retention | `OPEN_DECISION` — OQ-MAP-017 |
| Aggregated supply-gap analytics allowed | `DECIDED` |
| No PII in search indexes | `DECIDED` |

## Search Analytics Principles

| Metric | Use |
|--------|-----|
| Zero-result queries | Supply gap detection |
| Intent parse failures | Synonym improvement |
| Filter combinations | Product tuning |
| Per-user query sale to third parties | `OUT_OF_SCOPE` |

## Future Query-Learning Boundaries

Personalised re-ranking from history: `FUTURE_PHASE` — [INNOV-MAP-004](future-discovery-innovation-backlog.md#innov-map-004--personalised-re-ranking). No ML chatbot V1.

## Query Understanding Pipeline

```mermaid
flowchart LR
    Q[User Query] --> N[Normalise Persian/Latin]
    N --> P[Intent Parser]
    P --> I{Confidence}
    I -->|High/Medium| F[Structured Filters + Text]
    I -->|Low| T[FTS + Trigram Search]
    F --> G[PostGIS + Catalogue Index]
    T --> G
    G --> R[Ranking Layer]
    R --> OUT[Results]
```

## Query Intent Taxonomy

| ID | Intent | V1 |
|----|--------|-----|
| INT-SVC | Service | Yes |
| INT-LOC | Location | Yes |
| INT-AVL | Availability | Yes |
| INT-PRC | Price | Yes |
| INT-ELG | Client eligibility | Yes |
| INT-PTYPE | Provider type | Yes |
| INT-PRO | Professional name | Yes |
| INT-ORG | Provider name | Yes |
| INT-CHAT | Conversational | No |

## Ambiguous Query Handling Table

| Query pattern | Ambiguity | Resolution |
|---------------|-----------|------------|
| "ناخن" near generic area | Service only | Service filter + area |
| "علی" | Name vs common word | Prefer professional index if match |
| "نزدیک من" without GPS | Location | Prompt city or default city |
| "ارزان" without price data | Price intent | Rank/filter only where prices exist |

## Unsupported Query Response Policy

| Case | Response |
|------|----------|
| AI/chat style ("چی پیشنهاد میدی؟") | Treat as browse; no chatbot — suggest filters |
| Unsupported language | Best-effort Latin; no guarantee |
| Offensive content | No results; moderation `FUTURE_PHASE` |

## Related Requirements

- [FR-MAP-012](functional-requirements-catalog.md#fr-map-012--search-by-provider) through [FR-MAP-016](functional-requirements-catalog.md#fr-map-016--intent-query-parsing)
- [SCN-MAP-009](scenario-and-acceptance-catalog.md#scn-map-009--persian-intent-query), [SCN-MAP-010](scenario-and-acceptance-catalog.md#scn-map-010--ambiguous-service-wording)
