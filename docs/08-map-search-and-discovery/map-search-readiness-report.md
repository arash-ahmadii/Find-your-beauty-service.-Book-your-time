# Map, Search and Discovery Readiness Report

**Status:** `DECIDED` — domain documentation complete  
**Domain:** `08-map-search-and-discovery`  
**Related:** [Domain 07 Readiness](../07-identity-organisation-and-provider-model/identity-organisation-readiness-report.md) | [Technical Foundation Readiness](../06-technical-risks-and-readiness/technical-foundation-readiness-report.md)

---

## Executive Summary

The **Map, Search and Discovery** product domain is documented in technology-neutral, implementation-ready language. Map-first customer experience, public pin policy, Persian intent search direction, ranking priority, V1 filters, map interaction rules, and no-result recovery are defined. Map provider selection and several tuning parameters remain open.

---

## Documentation Totals

| Metric | Count |
|--------|-------|
| Concept documents | 9 |
| Supporting catalogs and policies | 7 |
| **Core concepts (traceability)** | **24** |
| Functional requirements (FR-MAP) | **30** |
| Business scenarios (SCN-MAP) | **30** |
| State machines (SM-MAP) | **8** |
| Future innovations (INNOV-MAP) | **14** |
| Open decisions (OQ-MAP) | **22** |
| Domain risks (RISK-MAP) | **20** |
| Traceability map rows | **24** |

---

## Confirmed Decisions Ready to Guide Implementation

| Area | Decision |
|------|----------|
| Map-first Customer App tab | `DECIDED` |
| Three layers: Canvas, Search/Filter, Result Sheet | `DECIDED` |
| Browse map/search without login | `DECIDED` |
| Location permission not required for browse | `DECIDED` |
| Map Pin = public bookable location only | `DECIDED` |
| No professional duplicate pins in salon | `DECIDED` |
| Published + eligible branch for discovery | `DECIDED` |
| Private addresses never on map | `DECIDED` |
| Persian intent parsing without chatbot | `DECIDED` |
| PostgreSQL FTS/trigram + PostGIS V1 | `DECIDED` |
| Ranking priority order (not distance-only) | `DECIDED` |
| No paid ranking V1 | `OUT_OF_SCOPE` |
| Default all Published; availability as filter | `DECIDED` |
| Search this area (no auto-reload on pan) | `DECIDED` |
| Price from provider only; no invention | `DECIDED` |
| V1 filter catalogue (11 filters) | `DECIDED` |
| No-result recovery taxonomy | `DECIDED` |
| Map and search unified discovery rules | `DECIDED` |

---

## Blockers Before Implementation

| Blocker | Open Decision | Impact |
|---------|---------------|--------|
| Map SDK integration | OQ-MAP-001 / OQ-TECH-004 | Customer App map canvas blocked |
| Default city at launch | OQ-MAP-002 | First-time UX without GPS |
| Address precision on public map | OQ-MAP-004 | Privacy-safe pin display |
| Persian synonym/normalisation | OQ-MAP-009, OQ-MAP-010 | Intent search quality |
| Availability freshness | OQ-MAP-012 | Availability filter honesty |

---

## Non-Blocking Decisions That May Wait

| Topic | Open Decision | Notes |
|-------|---------------|-------|
| Exact ranking weights | OQ-MAP-006 | Qualitative order sufficient for V1 alpha |
| Review scoring formula | OQ-MAP-007 | Can ship with simple aggregate |
| Filter persistence | OQ-MAP-013 | Session defaults acceptable |
| Clustering thresholds | OQ-MAP-018 | Tune during iOS integration |
| Notify-me | OQ-MAP-016 | `FUTURE_PHASE` |
| Sponsored placement policy | OQ-MAP-019 | `OUT_OF_SCOPE` V1 |

---

## High-Risk Areas Requiring Product-Owner Attention

| Risk | ID | Action |
|------|-----|--------|
| Private address on map | RISK-MAP-003 | Resolve OQ-MAP-004; verification review |
| False availability display | RISK-MAP-004, RISK-MAP-016 | OQ-MAP-012; booking revalidation |
| Persian search quality | RISK-MAP-009 | Synonym investment OQ-MAP-009 |
| Map/list desync | RISK-MAP-014 | Single discovery context in implementation |
| Low supply empty map | RISK-MAP-001 | Recovery UX + provider acquisition |
| Misleading prices | RISK-MAP-005 | Enforce FR-MAP-019 with domain 09 |

---

## Sufficiently Documented to Proceed

| Next Step | Readiness |
|-----------|-----------|
| Discovery module product spec | Ready |
| Map-and-location module product spec | Ready |
| Customer App map interaction spec (non-visual) | Ready |
| Search index requirements (conceptual) | Ready |
| Operations ranking explainability requirements | Ready |
| Domain 09 Service Catalogue dependency mapping | Ready to start |

**Dependency:** Service names, categories, eligibility, and price metadata require **Domain 09 — Service Catalogue, Pricing, Client Eligibility and Consultation Model**.

---

## What Must Not Be Implemented Yet

| Item | Reason |
|------|--------|
| Map provider SDK integration | OQ-MAP-001 blocker |
| Database search schema | Awaits domain 09 + implementation phase |
| API endpoints | Out of scope |
| AI/semantic search | `OUT_OF_SCOPE` V1 |
| Paid/sponsored ranking | `OUT_OF_SCOPE` V1 |
| Notify-me notifications | `FUTURE_PHASE` |
| Navigation/routing | `OUT_OF_SCOPE` V1 |
| Home-service discovery | `OUT_OF_SCOPE` V1 |
| UI mockups | Out of scope |

---

## Recommended Next Product Documentation Domain

**`09 — Service Catalogue, Pricing, Client Eligibility and Consultation Model`**

That domain should document:

- Service and category taxonomy searchable in discovery
- Fixed, variable, and consultation-required pricing rules
- Client eligibility (women, men, children) metadata
- Public tags and synonyms linkage to OQ-MAP-009
- How services attach to branch and professional scope
- Consultation-required flows affecting discovery price display
- Catalogue completeness and publication readiness interaction

---

## Foundation Phase Confirmations

| Confirmation | Status |
|--------------|--------|
| No source code was created | Confirmed |
| No database schema was created | Confirmed |
| No API endpoints were created | Confirmed |
| No UI designs were created | Confirmed |
| No infrastructure was configured | Confirmed |
| No map provider was selected | Confirmed |
| No existing documentation outside `docs/08-map-search-and-discovery/` was modified | Confirmed |
| No legacy implementation treated as automatic requirement | Confirmed |

---

## Document Index

| File | Purpose |
|------|---------|
| [README.md](README.md) | Domain overview |
| [map-first-discovery-model.md](map-first-discovery-model.md) | Map-first philosophy |
| [public-location-and-map-pin-policy.md](public-location-and-map-pin-policy.md) | Pin eligibility |
| [search-intent-and-query-understanding-model.md](search-intent-and-query-understanding-model.md) | Search and intent |
| [search-results-ranking-and-explainability-policy.md](search-results-ranking-and-explainability-policy.md) | Ranking |
| [filters-availability-and-price-discovery-model.md](filters-availability-and-price-discovery-model.md) | Filters and price |
| [provider-professional-and-branch-discovery-model.md](provider-professional-and-branch-discovery-model.md) | Result types |
| [map-interaction-and-results-synchronisation-model.md](map-interaction-and-results-synchronisation-model.md) | Map interaction |
| [no-result-low-supply-and-recovery-model.md](no-result-low-supply-and-recovery-model.md) | Empty states |
| [future-discovery-innovation-backlog.md](future-discovery-innovation-backlog.md) | Future capabilities |
| [discovery-state-atlas.md](discovery-state-atlas.md) | State machines |
| [functional-requirements-catalog.md](functional-requirements-catalog.md) | FR-MAP-001–030 |
| [scenario-and-acceptance-catalog.md](scenario-and-acceptance-catalog.md) | SCN-MAP-001–030 |
| [map-search-open-decisions.md](map-search-open-decisions.md) | OQ-MAP-001–020 |
| [map-search-risk-register.md](map-search-risk-register.md) | RISK-MAP-001–020 |
| [map-search-traceability-map.csv](map-search-traceability-map.csv) | Traceability |
| [map-search-readiness-report.md](map-search-readiness-report.md) | This report |

---

## Conclusion

Domain **08 — Map, Search and Discovery** documentation is **complete**. Implementation of Customer App map canvas is blocked on map provider selection (OQ-MAP-001). Discovery backend logic can proceed in parallel once Domain 09 defines searchable catalogue concepts. Recommended next documentation: **09 — Service Catalogue, Pricing, Client Eligibility and Consultation Model**.
