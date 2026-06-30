# No-Result, Low-Supply and Recovery Model

**Status:** `DECIDED`  
**Related:** [map-first-discovery-model.md](map-first-discovery-model.md) | [filters-availability-and-price-discovery-model.md](filters-availability-and-price-discovery-model.md)

## No-Result Taxonomy

| ID | Type | Description |
|----|------|-------------|
| EMPTY-001 | No providers in area | Zero Published locations in viewport/city |
| EMPTY-002 | No providers matching filters | Supply exists but filters exclude all |
| EMPTY-003 | No providers matching service | Service intent/category unmatched |
| EMPTY-004 | Availability mismatch | Providers exist but not for requested time |
| EMPTY-005 | Location permission unavailable | "Near me" without GPS |
| EMPTY-006 | Technical search failure | System error |
| LOW-001 | Low-supply area | Very few results (below threshold — `OPEN_DECISION`) |

## No-Result Must Not Terminate Journey

Every empty state offers **recovery actions** appropriate to type.

## Recovery Strategies

| Strategy | When used |
|----------|-----------|
| Expand search area | EMPTY-001, LOW-001 |
| Nearby alternatives | EMPTY-001, LOW-001 |
| Remove or relax filters | EMPTY-002 |
| Related service suggestions | EMPTY-003 |
| Clear availability filter | EMPTY-004 |
| Select city manually | EMPTY-005 |
| Retry | EMPTY-006 |
| Future notify-me | Documented not V1 — [INNOV-MAP-003](future-discovery-innovation-backlog.md#innov-map-003--notify-me-low-supply) |

## Future Notify-Me Capability

| Attribute | Value |
|-----------|-------|
| V1 implementation | Not required |
| Documentation | Required — conceptual requirements captured |
| Trigger | Customer wants alert when service available in area |
| Consent | `OPEN_DECISION` — [OQ-MAP-016](map-search-open-decisions.md#oq-map-016--notify-me-consent-policy) |

[FR-MAP-025](functional-requirements-catalog.md#fr-map-025--future-notify-me-readiness), [SCN-MAP-030](scenario-and-acceptance-catalog.md#scn-map-030--future-notify-me-conceptual).

## Honest Messaging Principles

| Rule | Detail |
|------|--------|
| State specific cause | `DECIDED` |
| Do not claim provider unavailable unless rules confirm | `DECIDED` |
| Do not blame user | `DECIDED` |
| No fake results | `DECIDED` |

## Product Analytics for Supply Gaps

| Signal | Use |
|--------|-----|
| EMPTY-001 frequency by area | Provider acquisition |
| EMPTY-003 by service term | Catalogue expansion |
| Filter combo zero-results | Filter tuning |
| Intent parse failures | Synonym work |

Retention: `OPEN_DECISION` — OQ-MAP-017.

## Provider-Acquisition Signals

Operations dashboard (future): heatmap of zero-result queries by neighbourhood and service.

## Customer Retention Implications

Weak recovery increases bounce; expand area and related services retain exploration ([RISK-MAP-017](map-search-risk-register.md#risk-map-017--weak-no-result-recovery)).

## Empty-State Matrix

| Type | User message direction | Primary recovery | Secondary recovery |
|------|------------------------|------------------|-------------------|
| EMPTY-001 | No salons in this area | Expand area | Nearby cities — `ASSUMPTION` |
| EMPTY-002 | No matches for filters | Clear filters | Remove one filter |
| EMPTY-003 | No [service] here | Related services | Expand area |
| EMPTY-004 | None available [time] | Show all in area | Try this week |
| EMPTY-005 | Location off | Enable location or pick city | — |
| EMPTY-006 | Something went wrong | Retry | — |
| LOW-001 | Few options nearby | Widen filters | Notify-me future |

## Recovery-Action Matrix

| Action | EMPTY-001 | EMPTY-002 | EMPTY-003 | EMPTY-004 | EMPTY-005 | EMPTY-006 |
|--------|-----------|-----------|-----------|-----------|-----------|-----------|
| Expand area | Yes | — | Yes | — | — | — |
| Clear filters | — | Yes | — | Yes | — | — |
| Related services | — | — | Yes | — | — | — |
| Pick city | Yes | — | — | — | Yes | — |
| Retry | — | — | — | — | — | Yes |
| Notify-me (future) | Yes | Yes | Yes | — | — | — |

## Low-Supply Detection Principles

| Threshold | Status |
|-----------|--------|
| Result count < N in viewport | `OPEN_DECISION` — [OQ-MAP-021](map-search-open-decisions.md#oq-map-021--low-supply-threshold) |
| Behaviour | Show results + subtle widen suggestion |

## Future Notify-Me Requirements (Conceptual)

| Requirement | Detail |
|-------------|--------|
| Capture service + area intent | When user opts in |
| Authenticated identity | `ASSUMPTION` |
| Marketing consent | OQ-MAP-016 |
| Notification when supply added | Worker job — future |
| No spam | Rate limits |

## Operational Use of Supply-Demand Signals

| Audience | Use |
|----------|-----|
| Business development | Target neighbourhoods |
| Product | Prioritise categories |
| Operations | Onboard providers in gap areas |

## Related Requirements

- [FR-MAP-023](functional-requirements-catalog.md#fr-map-023--no-result-recovery) through [FR-MAP-025](functional-requirements-catalog.md#fr-map-025--future-notify-me-readiness)
- [SCN-MAP-023](scenario-and-acceptance-catalog.md#scn-map-023--no-providers-in-area) through [SCN-MAP-026](scenario-and-acceptance-catalog.md#scn-map-026--technical-search-failure)
