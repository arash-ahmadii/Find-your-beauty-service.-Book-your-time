# Search Results Ranking and Explainability Policy

**Status:** `DECIDED` (priority order); weights `OPEN_DECISION`  
**Related ADRs:** [ADR-020](../00-governance/decision-register.md#adr-020--postgresql-search-stack-for-v1-no-external-search-engine)  
**Related:** [filters-availability-and-price-discovery-model.md](filters-availability-and-price-discovery-model.md)

## Ranking Purpose

Order discovery results so customers find **relevant, bookable** beauty-service locations—not merely the nearest pin.

Ranking must not rely on **distance alone** ([FR-MAP-022](functional-requirements-catalog.md#fr-map-022--ranking-without-distance-only)).

## Ranking Priority Order

Product priority (highest first):

| Rank | Signal | Description |
|------|--------|-------------|
| 1 | Valid bookability | Can satisfy service + branch + time context when availability filter active |
| 2 | Service/query relevance | Match to service, category, tags, text |
| 3 | Geographic relevance | Map area, distance when location known |
| 4 | Review quality and volume | Verified public reviews where available |
| 5 | Verification and publication | Published, platform-verified |
| 6 | Profile/portfolio completeness | Public profile richness |
| 7 | Price relevance | **Only** when user applies price intent or price filter |

Exact weights: `OPEN_DECISION` — [OQ-MAP-006](map-search-open-decisions.md#oq-map-006--exact-ranking-weights).

## Ranking Input Categories

| Category | Source |
|----------|--------|
| Query relevance | Search index |
| Filter satisfaction | Active filters |
| Distance | PostGIS from user or map centre |
| Availability match | Availability domain — future |
| Review aggregate | Reviews module |
| Verification state | Provider verification |
| Profile completeness | Organisation/branch/media |
| Price band match | Service catalogue |

## Valid Bookability Relevance

When **Available today** or **this week** filter active, providers without matching slots rank lower or exclude per filter rules—not hidden from default browse.

When no availability filter: bookability does not exclude high-quality providers without immediate slots ([FR-MAP-021](functional-requirements-catalog.md#fr-map-021--discover-without-immediate-availability)).

## Service Relevance

Strong match on requested service/category ranks above weak text match. Must not promote provider lacking requested service in catalogue.

## Geographic Relevance

| Context | Geographic signal |
|---------|-------------------|
| Map viewport search | Inside bounds ranked higher |
| Near me | Distance ascending as tie-breaker |
| City search | Inside city boundary |

Distance is never sole signal.

## Review-Quality Relevance

| Rule | Detail |
|------|--------|
| Use verified public reviews only | `DECIDED` |
| Volume and rating aggregate | `DECIDED` |
| Exact scoring formula | `OPEN_DECISION` — [OQ-MAP-007](map-search-open-decisions.md#oq-map-007--review-quality-scoring-formula) |
| New providers without reviews | Not penalised beyond neutral — `ASSUMPTION` |

## Provider Verification Relevance

Verified Published providers rank above unverifiable states; non-Published excluded entirely.

## Profile Completeness Relevance

Complete public profile (description, services, hours, portfolio) modest boost; must not outweigh relevance and bookability.

## Price Relevance

Applied **only** when price intent or price-range filter active. Platform never invents price for ranking.

## Result Diversity Considerations

| Rule | Direction |
|------|-----------|
| Avoid single-org domination of viewport | `OPEN_DECISION` — [OQ-MAP-008](map-search-open-decisions.md#oq-map-008--ranking-diversity-policy) |
| Same address duplicate results | Forbidden |
| Professional + branch duplicate pins | Forbidden |

## Anti-Gaming Principles

| Principle | Detail |
|-----------|--------|
| No paid placement V1 | `OUT_OF_SCOPE` |
| Review manipulation detection | Operations moderation — future |
| Keyword stuffing in tags | Moderation + ranking cap — `ASSUMPTION` |
| Fake completeness (empty portfolio) | Quality signals weighted down |

## No Undisclosed Paid Ranking

Sponsored placement: `OUT_OF_SCOPE` V1 — [INNOV-MAP-012](future-discovery-innovation-backlog.md#innov-map-012--sponsored-placement-with-transparency).

## Internal Explainability Requirements

For each result in operations tooling, internal record must support:

| Field | Purpose |
|-------|---------|
| Result identifier | Audit |
| Rank position | Debug |
| Signal contributions (qualitative) | Explain why ranked |
| Exclusion reasons | Debug filtered-out providers |
| Query and filter snapshot | Reproduce |

Numeric breakdown optional until weights decided.

## Ranking Tuning Boundaries

| Allowed | Forbidden |
|---------|-----------|
| Adjust weights within same priority order | Distance-only ranking |
| Boost verified providers modestly | Boost suspended providers |
| Tune synonym tables | Per-provider secret deals |

## Ranking Experimentation Boundaries

A/B tests: `FUTURE_PHASE` with ethics review. V1: manual weight tuning by operations with audit.

## Bias and Fairness Risks

| Risk | Mitigation |
|------|------------|
| Bias toward established high-review salons | Neutral prior for new providers — [RISK-MAP-007](map-search-risk-register.md#risk-map-007--ranking-bias-toward-established-providers) |
| Geographic bias excluding edge neighbourhoods | Viewport + expand area recovery |
| Language bias non-Persian queries | Best-effort only |

## Low-Supply Ranking Behaviour

When few results: relax non-critical signals before showing empty; honest count displayed.

## Ranking Signal Table

| Signal | Affects default browse | Affects filtered search | Customer visible |
|--------|------------------------|-------------------------|------------------|
| Published state | Gate (exclude) | Gate | No |
| Service match | Yes | Yes | Via relevance |
| Distance | Tie-break | Yes if near me | Distance shown |
| Available today | No (unless filter) | Yes | Filter label |
| Reviews | Yes | Yes | Rating shown |
| Price | No | If price filter | Price shown |
| Paid boost | No | No | N/A |

## Ranking Exclusion Table

| Condition | Excluded |
|-----------|----------|
| Not Published | Always |
| Private location | Always |
| Suspended/paused/archived | Always |
| Fails active hard filter | Yes |
| Lacks requested service (strict intent) | Yes |
| Duplicate of same branch | Yes |

## Ranking Decision Flow

```mermaid
flowchart TD
    A[Candidate Published locations] --> B{Hard filters pass?}
    B -->|No| X[Exclude]
    B -->|Yes| C[Score bookability if availability filter]
    C --> D[Score service relevance]
    D --> E[Score geographic relevance]
    E --> F[Score reviews + verification + completeness]
    F --> G{Price intent active?}
    G -->|Yes| H[Score price relevance]
    G -->|No| I[Skip price signal]
    H --> J[Sort composite score]
    I --> J
    J --> K[Apply diversity rules if any]
    K --> L[Return ranked list]
```

## Anti-Gaming Safeguards

- Review moderation pipeline — future
- Sudden rating spike flagging — `ASSUMPTION`
- Tag approval for public tags — `ASSUMPTION`
- Manual ranking override by operations: audit only, exceptional

## Internal Explainability Record Requirements

Operations console view (future): query ID, timestamp, top N results with signal tags (e.g., `HIGH_SERVICE_MATCH`, `NEARBY`, `AVAIL_TODAY`).

## Related Requirements

- [FR-MAP-022](functional-requirements-catalog.md#fr-map-022--ranking-without-distance-only)
- [SCN-MAP-029](scenario-and-acceptance-catalog.md#scn-map-029--operations-ranking-explanation)
