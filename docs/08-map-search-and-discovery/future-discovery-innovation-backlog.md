# Future Discovery Innovation Backlog

**Status:** `FUTURE_PHASE` (items); register format `DECIDED`  
**Related:** [search-results-ranking-and-explainability-policy.md](search-results-ranking-and-explainability-policy.md)

Non-V1 discovery capabilities documented to preserve product direction without V1 scope creep.

---

## INNOV-MAP-001 — Saved Searches

| Field | Value |
|-------|-------|
| **Problem solved** | Customer repeats same service/area query |
| **Dependency** | Account, notification preferences |
| **Reason not in V1** | Complexity; validate core search first |
| **Future trigger** | Repeat query analytics threshold |
| **Risk** | Notification fatigue |
| **Status** | `FUTURE_PHASE` |

---

## INNOV-MAP-002 — Service and Area Alerts

| Field | Value |
|-------|-------|
| **Problem solved** | Customer wants alert when new provider or slot appears |
| **Dependency** | Notify-me infrastructure, push notifications |
| **Reason not in V1** | Supply validation priority |
| **Future trigger** | Low-supply areas with engaged users |
| **Risk** | Over-notification |
| **Status** | `FUTURE_PHASE` |

---

## INNOV-MAP-003 — Notify-Me for Low-Supply Areas

| Field | Value |
|-------|-------|
| **Problem solved** | EMPTY-001 retention |
| **Dependency** | INNOV-MAP-002, consent policy OQ-MAP-016 |
| **Reason not in V1** | Documented only in V1 |
| **Future trigger** | Product decision post-launch |
| **Risk** | Weak follow-through damages trust |
| **Status** | `FUTURE_PHASE` |

---

## INNOV-MAP-004 — Personalised Re-Ranking Using Favourites and History

| Field | Value |
|-------|-------|
| **Problem solved** | Faster return to preferred providers |
| **Dependency** | Customer history, privacy consent |
| **Reason not in V1** | Fairness and cold-start concerns |
| **Future trigger** | Sufficient usage data |
| **Risk** | Filter bubble; new provider visibility |
| **Status** | `FUTURE_PHASE` |

---

## INNOV-MAP-005 — Beauty Routine-Based Discovery

| Field | Value |
|-------|-------|
| **Problem solved** | Proactive reminders tied to services (e.g., colour touch-up) |
| **Dependency** | Booking history, routine preferences |
| **Reason not in V1** | Requires booking domain maturity |
| **Future trigger** | Routine feature product decision |
| **Risk** | Privacy |
| **Status** | `FUTURE_PHASE` |

---

## INNOV-MAP-006 — Availability-Based Empty-Slot Recommendations

| Field | Value |
|-------|-------|
| **Problem solved** | Fill provider empty slots; customer deals |
| **Dependency** | Availability module campaigns |
| **Reason not in V1** | Provider campaign scope |
| **Future trigger** | Provider demand for fill rate |
| **Risk** | Perceived spam |
| **Status** | `FUTURE_PHASE` |

---

## INNOV-MAP-007 — Portfolio-Based Recommendations

| Field | Value |
|-------|-------|
| **Problem solved** | Visual style matching |
| **Dependency** | Media tagging, search index |
| **Reason not in V1** | No visual search V1 |
| **Future trigger** | Portfolio volume and tagging |
| **Risk** | Bias toward image-heavy providers |
| **Status** | `FUTURE_PHASE` |

---

## INNOV-MAP-008 — Inspiration Boards Without Public Feed

| Field | Value |
|-------|-------|
| **Problem solved** | Save looks privately without social feed |
| **Dependency** | Customer account, media |
| **Reason not in V1** | Public feed explicitly out of scope |
| **Future trigger** | Customer research shows demand |
| **Risk** | Scope creep into social |
| **Status** | `FUTURE_PHASE` |

---

## INNOV-MAP-009 — Routing and Navigation

| Field | Value |
|-------|-------|
| **Problem solved** | Directions to branch |
| **Dependency** | Map provider navigation SDK |
| **Reason not in V1** | ADR scope exclusion |
| **Future trigger** | Customer feedback |
| **Risk** | Map provider licensing |
| **Status** | `OUT_OF_SCOPE` V1 |

---

## INNOV-MAP-010 — Home-Service Discovery

| Field | Value |
|-------|-------|
| **Problem solved** | Discover providers who travel to customer |
| **Dependency** | Home service product model |
| **Reason not in V1** | ADR-018 |
| **Future trigger** | Product and legal approval |
| **Risk** | Private address handling |
| **Status** | `OUT_OF_SCOPE` V1 |

---

## INNOV-MAP-011 — Advanced Search Engine

| Field | Value |
|-------|-------|
| **Problem solved** | Scale and relevance beyond PostgreSQL |
| **Dependency** | Elasticsearch/OpenSearch ops |
| **Reason not in V1** | ADR-020 |
| **Future trigger** | Search latency or relevance failure |
| **Risk** | Operational cost |
| **Status** | `FUTURE_PHASE` |

---

## INNOV-MAP-012 — Semantic or AI-Assisted Search

| Field | Value |
|-------|-------|
| **Problem solved** | Complex conversational queries |
| **Dependency** | ML infrastructure |
| **Reason not in V1** | Explicitly out of scope |
| **Future trigger** | Intent parser limits reached |
| **Risk** | Hallucinated results |
| **Status** | `OUT_OF_SCOPE` V1 |

---

## INNOV-MAP-013 — Sponsored Placement With Transparency Policy

| Field | Value |
|-------|-------|
| **Problem solved** | Provider marketing revenue |
| **Dependency** | Ads product, legal labelling |
| **Reason not in V1** | Trust at launch |
| **Future trigger** | Marketplace maturity + policy OQ-MAP-019 |
| **Risk** | RISK-MAP-011 paid placement trust |
| **Status** | `FUTURE_PHASE` |

---

## INNOV-MAP-014 — Accessibility-Oriented Discovery Enhancements

| Field | Value |
|-------|-------|
| **Problem solved** | Inclusive discovery for disabilities |
| **Dependency** | Accessibility audit, data fields |
| **Reason not in V1** | Baseline accessibility only V1 |
| **Future trigger** | Accessibility review findings |
| **Risk** | Incomplete data |
| **Status** | `FUTURE_PHASE` |

---

## Summary

| Status | Count |
|--------|-------|
| `FUTURE_PHASE` | 11 |
| `OUT_OF_SCOPE` V1 | 3 |
