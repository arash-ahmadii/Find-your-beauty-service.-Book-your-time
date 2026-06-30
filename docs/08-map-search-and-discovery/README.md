# Map, Search and Discovery

**Status:** `DECIDED` — product domain documentation  
**Domain ID:** `08-map-search-and-discovery`

## Purpose

This domain defines how customers **discover** public beauty-service locations, **search** for providers and professionals, **filter** results, **compare** options, understand **availability** and **price context**, and move toward a valid **booking journey**.

The Customer App is **map-first**. Map is a core product surface for useful discovery—not decorative location display.

**This is not a UI mockup, map-provider selection document, API specification, or database schema.**

## Relationship to Other Domains

| Domain | Relationship |
|--------|--------------|
| [07 — Identity, Organisation and Provider Model](../07-identity-organisation-and-provider-model/) | Map Pin = public bookable Branch/location; Published state gates; Professional within branch—not separate pin |
| **09 — Service Catalogue, Pricing, Client Eligibility** (next) | Searchable services, price display rules, eligibility filters |
| **Availability** (future) | Availability filter source of truth; freshness windows |
| **Booking** (future) | Entry from provider/branch page; bookability validation |
| Technical foundation | [ADR-012](../00-governance/decision-register.md#adr-012--map-provider-adapter-boundary), [ADR-013](../00-governance/decision-register.md#adr-013--public-browse-before-login), [ADR-020](../00-governance/decision-register.md#adr-020--postgresql-search-stack-for-v1-no-external-search-engine) |

## What This Domain Defines

| Topic | Document |
|-------|----------|
| Map-first philosophy and layers | [map-first-discovery-model.md](map-first-discovery-model.md) |
| Map pin eligibility and lifecycle | [public-location-and-map-pin-policy.md](public-location-and-map-pin-policy.md) |
| Search and query understanding | [search-intent-and-query-understanding-model.md](search-intent-and-query-understanding-model.md) |
| Ranking and explainability | [search-results-ranking-and-explainability-policy.md](search-results-ranking-and-explainability-policy.md) |
| Filters, availability, price | [filters-availability-and-price-discovery-model.md](filters-availability-and-price-discovery-model.md) |
| Provider, branch, professional discovery | [provider-professional-and-branch-discovery-model.md](provider-professional-and-branch-discovery-model.md) |
| Map interaction and sync | [map-interaction-and-results-synchronisation-model.md](map-interaction-and-results-synchronisation-model.md) |
| No-result and recovery | [no-result-low-supply-and-recovery-model.md](no-result-low-supply-and-recovery-model.md) |
| Future capabilities | [future-discovery-innovation-backlog.md](future-discovery-innovation-backlog.md) |
| State machines | [discovery-state-atlas.md](discovery-state-atlas.md) |
| Requirements | [functional-requirements-catalog.md](functional-requirements-catalog.md) |
| Scenarios | [scenario-and-acceptance-catalog.md](scenario-and-acceptance-catalog.md) |
| Open decisions | [map-search-open-decisions.md](map-search-open-decisions.md) |
| Risks | [map-search-risk-register.md](map-search-risk-register.md) |
| Traceability | [map-search-traceability-map.csv](map-search-traceability-map.csv) |
| Readiness | [map-search-readiness-report.md](map-search-readiness-report.md) |

## What This Domain Intentionally Does Not Define

| Excluded | Owner |
|----------|-------|
| Map SDK, tile provider, clustering implementation | Implementation; provider `OPEN_DECISION` |
| Screen layouts, component specs, visual design | Product design phase |
| REST endpoints, request/response schemas | API specification phase |
| Database tables, indexes, ORM models | Schema design phase |
| Availability slot calculation algorithms | Availability domain |
| Booking hold and confirmation | Booking domain |
| Service catalogue structure | Domain 09 |
| Navigation, routing, ETA | `OUT_OF_SCOPE` V1 |
| Home-service discovery | `OUT_OF_SCOPE` V1 |
| AI chatbot search | `OUT_OF_SCOPE` V1 |
| Paid/sponsored ranking | `OUT_OF_SCOPE` V1 |

## How to Use This Folder

**Product designers** — Use discovery flow, empty states, and scenarios before visual design. Do not design screens that violate pin or privacy rules.

**iOS engineers** — Use map interaction state model and sync rules; integrate map via adapter per ADR-012 without embedding discovery logic only on client.

**Backend engineers** — Use FRs, ranking policy, and filter catalogue to design discovery and map-and-location modules. Respect Published state from domain 07.

**Operations** — Use ranking explainability and supply-gap analytics principles for tuning and provider acquisition.

**QA** — Scenarios SCN-MAP-001–030 are acceptance criteria; verify map/search consistency.

## Decision Status Summary

| Area | Status |
|------|--------|
| Map-first Customer App tab | `DECIDED` |
| Three layers: Canvas, Search/Filter, Result Sheet | `DECIDED` |
| Browse without login | `DECIDED` |
| Map Pin = public bookable location | `DECIDED` |
| Professional not duplicate pin in salon | `DECIDED` |
| Published + bookable for public discovery | `DECIDED` |
| Intent-aware Persian search (not chatbot) | `DECIDED` |
| PostgreSQL FTS/trigram + PostGIS V1 | `DECIDED` |
| Ranking priority order (not distance-only) | `DECIDED` |
| Default show all Published; availability as filter | `DECIDED` |
| Search this area (no auto-reload on pan) | `DECIDED` |
| Map provider selection | `OPEN_DECISION` |
| Exact ranking weights | `OPEN_DECISION` |
| Notify-me V1 | `FUTURE_PHASE` (documented, not built) |

## Key Concept Distinctions

| Concept | Is | Is Not |
|---------|-----|--------|
| Map Pin | Public bookable branch/location | A professional person |
| Search result (primary) | Location-first bookable place | Always a person |
| Professional search hit | Discoverable profile with clear booking location | A second map pin at same salon |
| Published | Public discovery eligible (with branch rules) | Same as Approved |
| Available today filter | Optional narrowing | Default visibility requirement |
| Intent query | Parsed structured intents | AI chatbot conversation |

## Foundation References

- [ADR-012](../00-governance/decision-register.md#adr-012--map-provider-adapter-boundary) — Map adapter, public pins only
- [ADR-013](../00-governance/decision-register.md#adr-013--public-browse-before-login) — Public browse
- [ADR-018](../00-governance/decision-register.md#adr-018--no-home-service-in-v1) — No home service
- [ADR-020](../00-governance/decision-register.md#adr-020--postgresql-search-stack-for-v1-no-external-search-engine) — Search stack
- [OQ-TECH-004](../00-governance/open-questions.md#oq-tech-004--map-provider-selection) — Map provider
- [FR-IDORG-002](../07-identity-organisation-and-provider-model/functional-requirements-catalog.md#fr-idorg-002--public-browse-without-login), [FR-IDORG-013](../07-identity-organisation-and-provider-model/functional-requirements-catalog.md#fr-idorg-013--branch-public-visibility)
