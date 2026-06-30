# Map, Search and Discovery Open Decisions

**Status:** `OPEN_DECISION` (register)  
**Related:** [Open Questions — Technical](../00-governance/open-questions.md) | [Domain 07](../07-identity-organisation-and-provider-model/identity-organisation-open-decisions.md)

Domain-specific open decisions use prefix `OQ-MAP-NNN`.

---

## OQ-MAP-001 — Map Provider Selection

| Field | Value |
|-------|-------|
| **Question** | Which map provider powers Customer App map canvas and supports Iran? |
| **Why it matters** | Blocks iOS map implementation; clustering and tiles depend on SDK |
| **Affected systems** | Customer iPhone App, map-and-location module, discovery module |
| **Blocking level** | `BLOCKER` for map UI implementation |
| **Decision owner** | Product / iOS lead / Backend lead |
| **Information required** | Iran availability, licensing, iOS 18 SDK, cost, adapter fit |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-MAP-001, FR-MAP-020 |
| **Related scenarios** | SCN-MAP-001 |
| **Foundation reference** | [OQ-TECH-004](../00-governance/open-questions.md#oq-tech-004--map-provider-selection) |

---

## OQ-MAP-002 — Exact Default City

| Field | Value |
|-------|-------|
| **Question** | What is the platform default city when no location permission and no last city? |
| **Why it matters** | First-time discovery centre for Iran launch |
| **Affected systems** | Customer App, discovery module |
| **Blocking level** | High |
| **Decision owner** | Product |
| **Information required** | Launch city strategy (e.g., Tehran) |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-MAP-003, FR-MAP-004 |
| **Related scenarios** | SCN-MAP-002 |

---

## OQ-MAP-003 — City Selection UX and Persistence

| Field | Value |
|-------|-------|
| **Question** | How does customer change city, and how long is last city persisted? |
| **Why it matters** | Discovery context without GPS |
| **Affected systems** | Customer App |
| **Blocking level** | Medium |
| **Decision owner** | Product / Design |
| **Information required** | City list source; cross-session persistence |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-MAP-004 |
| **Related scenarios** | SCN-MAP-003 |

---

## OQ-MAP-004 — Address Precision Policy

| Field | Value |
|-------|-------|
| **Question** | What address precision is shown on map pin, preview, and public page vs stored for verification? |
| **Why it matters** | Privacy vs findability; residential leak risk |
| **Affected systems** | discovery module, branches module, Customer App |
| **Blocking level** | High |
| **Decision owner** | Product / Legal / Security |
| **Information required** | Privacy review; neighbourhood vs street level |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-MAP-005, FR-MAP-009 |
| **Related scenarios** | SCN-MAP-020 |
| **Related risks** | RISK-MAP-003 |

---

## OQ-MAP-005 — Distance Calculation and Display Policy

| Field | Value |
|-------|-------|
| **Question** | How is distance calculated (straight-line vs route) and displayed (metres, km, minutes)? |
| **Why it matters** | Customer expectation; no routing V1 |
| **Affected systems** | discovery module, map-and-location module |
| **Blocking level** | Medium |
| **Decision owner** | Product |
| **Information required** | Straight-line PostGIS distance acceptable for V1 — ASSUMPTION pending confirm |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-MAP-002, FR-MAP-022 |
| **Related scenarios** | SCN-MAP-001 |

---

## OQ-MAP-006 — Exact Ranking Weights

| Field | Value |
|-------|-------|
| **Question** | What are numeric weights for ranking signals within priority order? |
| **Why it matters** | Tuning search quality; explainability |
| **Affected systems** | discovery module |
| **Blocking level** | Medium (defaults can ship with qualitative order) |
| **Decision owner** | Product / Data |
| **Information required** | Offline evaluation with sample data |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-MAP-022 |
| **Related scenarios** | SCN-MAP-029 |
| **Related risks** | RISK-MAP-007 |

---

## OQ-MAP-007 — Review Quality Scoring Formula

| Field | Value |
|-------|-------|
| **Question** | How are rating and review volume combined for ranking? |
| **Why it matters** | Fairness for new providers |
| **Affected systems** | discovery module, reviews module |
| **Blocking level** | Medium |
| **Decision owner** | Product |
| **Information required** | Minimum review threshold; Bayesian average — ASSUMPTION candidates |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-MAP-022 |
| **Related scenarios** | SCN-MAP-029 |
| **Related risks** | RISK-MAP-007, RISK-MAP-008 |

---

## OQ-MAP-008 — Ranking Diversity Policy

| Field | Value |
|-------|-------|
| **Question** | Should ranking deduplicate or diversify multiple branches of same org in viewport? |
| **Why it matters** | Map usability vs org fairness |
| **Affected systems** | discovery module |
| **Blocking level** | Low |
| **Decision owner** | Product |
| **Information required** | UX research |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-MAP-022 |
| **Related scenarios** | SCN-MAP-004 |

---

## OQ-MAP-009 — Search Synonym Governance

| Field | Value |
|-------|-------|
| **Question** | Who maintains service synonym dictionary and update process? |
| **Why it matters** | Persian intent search quality |
| **Affected systems** | discovery module, operations |
| **Blocking level** | High |
| **Decision owner** | Product / Operations |
| **Information required** | Initial synonym list; catalogue alignment domain 09 |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-MAP-016 |
| **Related scenarios** | SCN-MAP-009, SCN-MAP-010 |
| **Related risks** | RISK-MAP-009 |

---

## OQ-MAP-010 — Persian Text Normalisation Policy

| Field | Value |
|-------|-------|
| **Question** | What normalisation rules apply for Persian and Latin characters in search? |
| **Why it matters** | Match quality for FTS/trigram |
| **Affected systems** | discovery module |
| **Blocking level** | High |
| **Decision owner** | Backend lead / Product |
| **Information required** | Unicode normalisation spec; ی/ك variants |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-MAP-016 |
| **Related scenarios** | SCN-MAP-009 |
| **Related risks** | RISK-MAP-009 |

---

## OQ-MAP-011 — Price Range Buckets

| Field | Value |
|-------|-------|
| **Question** | What are V1 price range filter buckets for Iranian market? |
| **Why it matters** | Price filter and affordable intent |
| **Affected systems** | discovery module, service catalogue |
| **Blocking level** | Medium |
| **Decision owner** | Product / Finance |
| **Information required** | Market price research; currency rules OQ-TECH-024 |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-MAP-019 |
| **Related scenarios** | SCN-MAP-013 |

---

## OQ-MAP-012 — Availability Freshness Window

| Field | Value |
|-------|-------|
| **Question** | How stale can availability data be in discovery before refresh or disclaimer? |
| **Why it matters** | False availability claims — RISK-MAP-004 |
| **Affected systems** | discovery module, availability module |
| **Blocking level** | High |
| **Decision owner** | Product / Backend lead |
| **Information required** | Availability index refresh cadence |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-MAP-018 |
| **Related scenarios** | SCN-MAP-005, SCN-MAP-025 |
| **Related risks** | RISK-MAP-004, RISK-MAP-016 |

---

## OQ-MAP-013 — Filter Persistence Rules

| Field | Value |
|-------|-------|
| **Question** | Are filters persisted across sessions and app restarts? |
| **Why it matters** | UX continuity |
| **Affected systems** | Customer App |
| **Blocking level** | Low |
| **Decision owner** | Product |
| **Information required** | Session vs persistent storage |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-MAP-017 |
| **Related scenarios** | SCN-MAP-024 |

---

## OQ-MAP-014 — Favourite Target Granularity

| Field | Value |
|-------|-------|
| **Question** | Does customer favourite organisation, branch, or professional? |
| **Why it matters** | Favourites data model and map filter |
| **Affected systems** | customers module, discovery module |
| **Blocking level** | Medium |
| **Decision owner** | Product |
| **Information required** | UX preference |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-MAP-026 |
| **Related scenarios** | SCN-MAP-027 |
| **Foundation reference** | Domain 07 favourites |

---

## OQ-MAP-015 — Favourite Retention Policy

| Field | Value |
|-------|-------|
| **Question** | When are favourites removed (provider archived, customer deletion)? |
| **Why it matters** | Data hygiene |
| **Affected systems** | customers module |
| **Blocking level** | Low |
| **Decision owner** | Product |
| **Information required** | Archival behaviour |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-MAP-026 |
| **Related scenarios** | SCN-MAP-028 |

---

## OQ-MAP-021 — Low-Supply Threshold

| Field | Value |
|-------|-------|
| **Question** | What result count defines low-supply area for messaging? |
| **Why it matters** | LOW-001 detection |
| **Affected systems** | discovery module |
| **Blocking level** | Low |
| **Decision owner** | Product |
| **Information required** | Analytics baseline |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-MAP-023 |
| **Related scenarios** | SCN-MAP-023 |

---

## OQ-MAP-016 — Notify-Me Consent and Notification Policy

| Field | Value |
|-------|-------|
| **Question** | What consent and notification rules apply to future notify-me for service/area? |
| **Why it matters** | Marketing compliance; customer trust |
| **Affected systems** | customers module, notifications module |
| **Blocking level** | Low for V1 (future) |
| **Decision owner** | Legal / Product |
| **Information required** | Consent copy; frequency caps |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-MAP-025 |
| **Related scenarios** | SCN-MAP-030 |

---

## OQ-MAP-017 — Search Analytics Retention Policy

| Field | Value |
|-------|-------|
| **Question** | How long are search queries and zero-result events retained? |
| **Why it matters** | Privacy vs supply analytics |
| **Affected systems** | discovery module, operations analytics |
| **Blocking level** | Medium |
| **Decision owner** | Legal / Product |
| **Information required** | Retention schedule; anonymisation |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-MAP-028 |
| **Related scenarios** | SCN-MAP-023, SCN-MAP-029 |
| **Related risks** | RISK-MAP-018 |

---

## OQ-MAP-018 — Map Clustering Thresholds

| Field | Value |
|-------|-------|
| **Question** | At what pin density does clustering activate and how does cluster tap behave? |
| **Why it matters** | Map usability in dense cities |
| **Affected systems** | Customer App (via map adapter) |
| **Blocking level** | Medium |
| **Decision owner** | iOS lead / Product |
| **Information required** | SDK capabilities; Tehran density testing |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-MAP-020 |
| **Related scenarios** | SCN-MAP-016 |

---

## OQ-MAP-019 — Future Sponsored Placement Policy

| Field | Value |
|-------|-------|
| **Question** | If sponsored placement is introduced, what transparency and labelling rules apply? |
| **Why it matters** | Trust; INNOV-MAP-013 |
| **Affected systems** | discovery module, finance |
| **Blocking level** | Low (V1 out of scope) |
| **Decision owner** | Product / Legal |
| **Information required** | Commercial model |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-MAP-022 |
| **Related scenarios** | — |
| **Related risks** | RISK-MAP-011 |

---

## OQ-MAP-020 — Future Public Provider Web Profile Policy

| Field | Value |
|-------|-------|
| **Question** | Will providers have public SEO web profiles linked from app discovery? |
| **Why it matters** | Discovery surface expansion |
| **Affected systems** | Public website, discovery API |
| **Blocking level** | Low |
| **Decision owner** | Product / Marketing |
| **Information required** | SEO strategy |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | — |
| **Related scenarios** | — |
| **Foundation reference** | future-compatibility-boundaries.md |

---

## Summary

| Blocking level | Count |
|----------------|-------|
| `BLOCKER` | 1 |
| High | 7 |
| Medium | 9 |
| Low | 4 |
| **Total** | **22** |
