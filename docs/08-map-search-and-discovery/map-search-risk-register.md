# Map, Search and Discovery Risk Register

**Status:** `RISK` (living register)  
**ID Prefix:** `RISK-MAP-NNN`  
**Related:** [Technical Risk Register](../06-technical-risks-and-readiness/technical-risk-register.md)

---

## RISK-MAP-001 — Map Appears Empty Due to Low Supply

| Field | Value |
|-------|-------|
| **Description** | Geographic areas with few Published providers show empty map, causing customer bounce. |
| **Severity** | high |
| **Likelihood** | high (early launch) |
| **Affected systems** | discovery module, Customer App |
| **Prevention direction** | Expand area recovery; low-supply messaging; provider acquisition from analytics |
| **Detection direction** | EMPTY-001 rate by neighbourhood |
| **Owner** | Product / Operations |
| **Status** | `RISK` |
| **Related requirements** | FR-MAP-023 |
| **Related scenarios** | SCN-MAP-023 |
| **Related open decisions** | OQ-MAP-021 |

---

## RISK-MAP-002 — Location Permission Denial Harms Discovery

| Field | Value |
|-------|-------|
| **Description** | Customers deny location permission and receive poor default city experience. |
| **Severity** | medium |
| **Likelihood** | medium |
| **Affected systems** | Customer App |
| **Prevention direction** | Strong city selector; last city persistence; no permission gate |
| **Detection direction** | Permission grant rate; bounce after deny |
| **Owner** | Product |
| **Status** | `RISK` |
| **Related requirements** | FR-MAP-003 |
| **Related scenarios** | SCN-MAP-002 |
| **Related open decisions** | OQ-MAP-002, OQ-MAP-003 |

---

## RISK-MAP-003 — Incorrect Public Address Exposure

| Field | Value |
|-------|-------|
| **Description** | Private residential address displayed as public map pin. |
| **Severity** | critical |
| **Likelihood** | low |
| **Affected systems** | branches module, discovery module, provider-verification |
| **Prevention direction** | Verification review; address classification; precision policy OQ-MAP-004 |
| **Detection direction** | Manual audit; user reports |
| **Owner** | Security / Operations |
| **Status** | `RISK` |
| **Related requirements** | FR-MAP-009 |
| **Related scenarios** | SCN-MAP-020 |
| **Related open decisions** | OQ-MAP-004 |
| **Foundation risk** | RISK-IDORG-007 (domain 07) |

---

## RISK-MAP-004 — Stale Availability in Results

| Field | Value |
|-------|-------|
| **Description** | Discovery shows availability that no longer exists at booking time. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | discovery module, availability module |
| **Prevention direction** | Freshness window OQ-MAP-012; revalidate at booking |
| **Detection direction** | Booking failure rate after discovery |
| **Owner** | Backend lead |
| **Status** | `RISK` |
| **Related requirements** | FR-MAP-018 |
| **Related scenarios** | SCN-MAP-005, SCN-MAP-025 |
| **Related open decisions** | OQ-MAP-012 |

---

## RISK-MAP-005 — Misleading Price Display

| Field | Value |
|-------|-------|
| **Description** | Platform displays incorrect or implied-certain prices for variable services. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | discovery module, service catalogue |
| **Prevention direction** | Price display rules; no invention FR-MAP-019 |
| **Detection direction** | Customer complaints; QA on price labels |
| **Owner** | Product |
| **Status** | `RISK` |
| **Related requirements** | FR-MAP-019 |
| **Related scenarios** | SCN-MAP-013 |
| **Related open decisions** | OQ-MAP-011 |

---

## RISK-MAP-006 — Duplicate Provider or Professional Results

| Field | Value |
|-------|-------|
| **Description** | Same branch or professional appears multiple times in results confusing comparison. |
| **Severity** | medium |
| **Likelihood** | medium |
| **Affected systems** | discovery module |
| **Prevention direction** | Dedup by branch ID; professional search rules |
| **Detection direction** | Result set validation tests |
| **Owner** | Backend lead |
| **Status** | `RISK` |
| **Related requirements** | FR-MAP-010, FR-MAP-011 |
| **Related scenarios** | SCN-MAP-018 |
| **Related open decisions** | — |

---

## RISK-MAP-007 — Ranking Bias Toward Established Providers

| Field | Value |
|-------|-------|
| **Description** | Review volume and completeness signals suppress new quality providers. |
| **Severity** | medium |
| **Likelihood** | medium |
| **Affected systems** | discovery module |
| **Prevention direction** | Neutral prior for low review count; weight tuning OQ-MAP-006/007 |
| **Detection direction** | New provider booking share metrics |
| **Owner** | Product |
| **Status** | `RISK` |
| **Related requirements** | FR-MAP-022 |
| **Related scenarios** | SCN-MAP-029 |
| **Related open decisions** | OQ-MAP-006, OQ-MAP-007 |

---

## RISK-MAP-008 — Gaming Reviews or Profile Completeness

| Field | Value |
|-------|-------|
| **Description** | Providers manipulate reviews or profile fields to rank higher. |
| **Severity** | medium |
| **Likelihood** | medium |
| **Affected systems** | discovery module, reviews module, operations |
| **Prevention direction** | Moderation; anti-gaming caps; audit |
| **Detection direction** | Anomaly detection on rating spikes |
| **Owner** | Operations |
| **Status** | `RISK` |
| **Related requirements** | FR-MAP-022 |
| **Related scenarios** | SCN-MAP-029 |
| **Related open decisions** | OQ-MAP-007 |

---

## RISK-MAP-009 — Search Misunderstanding Persian Terms

| Field | Value |
|-------|-------|
| **Description** | Intent parser or FTS fails on colloquial Persian reducing search quality. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | discovery module |
| **Prevention direction** | Synonym governance OQ-MAP-009; normalisation OQ-MAP-010 |
| **Detection direction** | Zero-result query log; SCN-MAP-010 |
| **Owner** | Product / Backend lead |
| **Status** | `RISK` |
| **Related requirements** | FR-MAP-016 |
| **Related scenarios** | SCN-MAP-009, SCN-MAP-010 |
| **Related open decisions** | OQ-MAP-009, OQ-MAP-010 |
| **Foundation risk** | RISK-TECH-010 |

---

## RISK-MAP-010 — Filter Overload Reducing Conversion

| Field | Value |
|-------|-------|
| **Description** | Too many or confusing filters cause customers to over-narrow and abandon. |
| **Severity** | medium |
| **Likelihood** | medium |
| **Affected systems** | Customer App |
| **Prevention direction** | V1 limited filter set; clear reset; EMPTY-002 recovery |
| **Detection direction** | Filter usage funnel analytics |
| **Owner** | Product |
| **Status** | `RISK` |
| **Related requirements** | FR-MAP-017 |
| **Related scenarios** | SCN-MAP-024 |
| **Related open decisions** | OQ-MAP-013 |

---

## RISK-MAP-011 — Paid Placement Damaging Trust

| Field | Value |
|-------|-------|
| **Description** | Future sponsored results without transparency erode marketplace trust. |
| **Severity** | high |
| **Likelihood** | low (V1 out of scope) |
| **Affected systems** | discovery module |
| **Prevention direction** | No paid ranking V1; policy OQ-MAP-019 before launch |
| **Detection direction** | Product review gate |
| **Owner** | Product / Legal |
| **Status** | `RISK` |
| **Related requirements** | FR-MAP-022 |
| **Related scenarios** | — |
| **Related open decisions** | OQ-MAP-019 |

---

## RISK-MAP-012 — Map Provider Outage or Poor Coverage

| Field | Value |
|-------|-------|
| **Description** | Map tile SDK unavailable or poor Iran coverage blocks map tab. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | Customer App, map adapter |
| **Prevention direction** | Adapter boundary; list fallback; provider evaluation OQ-MAP-001 |
| **Detection direction** | Map error rate monitoring |
| **Owner** | iOS lead / Infrastructure |
| **Status** | `RISK` |
| **Related requirements** | FR-MAP-001 |
| **Related scenarios** | SCN-MAP-026 |
| **Related open decisions** | OQ-MAP-001 |
| **Foundation risk** | RISK-TECH-007 |

---

## RISK-MAP-013 — Performance Problems While Panning Map

| Field | Value |
|-------|-------|
| **Description** | Auto-refresh on pan causes API overload and janky UX. |
| **Severity** | medium |
| **Likelihood** | high if misimplemented |
| **Affected systems** | Customer App, discovery API |
| **Prevention direction** | Search this area pattern FR-MAP-020 |
| **Detection direction** | API rate per session; pan event metrics |
| **Owner** | Backend lead |
| **Status** | `RISK` |
| **Related requirements** | FR-MAP-020 |
| **Related scenarios** | SCN-MAP-015 |
| **Related open decisions** | — |

---

## RISK-MAP-014 — Stale Map and List Synchronisation

| Field | Value |
|-------|-------|
| **Description** | Bottom sheet list and map pins show different result sets. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | Customer App, discovery module |
| **Prevention direction** | Single discovery context FR-MAP-029 |
| **Detection direction** | Integration tests SCN-MAP-016 |
| **Owner** | iOS lead / Backend lead |
| **Status** | `RISK` |
| **Related requirements** | FR-MAP-029 |
| **Related scenarios** | SCN-MAP-016 |
| **Related open decisions** | — |

---

## RISK-MAP-015 — Exposing Private Professional Relationships

| Field | Value |
|-------|-------|
| **Description** | Search exposes professional's private org relationships or employment history. |
| **Severity** | high |
| **Likelihood** | low |
| **Affected systems** | discovery module, professionals module |
| **Prevention direction** | Only active public assignments in index |
| **Detection direction** | Privacy review |
| **Owner** | Backend lead |
| **Status** | `RISK` |
| **Related requirements** | FR-MAP-011 |
| **Related scenarios** | SCN-MAP-007 |
| **Related open decisions** | OQ-IDORG-014 (domain 07) |

---

## RISK-MAP-016 — False Claim That Provider Is Available

| Field | Value |
|-------|-------|
| **Description** | UI labels provider available when filters or slots do not support claim. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | discovery module, Customer App |
| **Prevention direction** | Honest empty states; availability filter rules |
| **Detection direction** | QA on SCN-MAP-005, SCN-MAP-025 |
| **Owner** | Product |
| **Status** | `RISK` |
| **Related requirements** | FR-MAP-018 |
| **Related scenarios** | SCN-MAP-025 |
| **Related open decisions** | OQ-MAP-012 |

---

## RISK-MAP-017 — Weak No-Result Recovery

| Field | Value |
|-------|-------|
| **Description** | Empty states dead-end without expand/filter suggestions. |
| **Severity** | medium |
| **Likelihood** | medium |
| **Affected systems** | Customer App |
| **Prevention direction** | Recovery matrix; FR-MAP-023 |
| **Detection direction** | Bounce rate after empty state |
| **Owner** | Product |
| **Status** | `RISK` |
| **Related requirements** | FR-MAP-023 |
| **Related scenarios** | SCN-MAP-023, SCN-MAP-024 |
| **Related open decisions** | — |

---

## RISK-MAP-018 — Over-Collection of Location Data

| Field | Value |
|-------|-------|
| **Description** | Platform stores or shares precise location beyond discovery need. |
| **Severity** | high |
| **Likelihood** | low |
| **Affected systems** | Customer App, analytics |
| **Prevention direction** | Minimisation; aggregated analytics OQ-MAP-017 |
| **Detection direction** | Privacy audit |
| **Owner** | Security / Legal |
| **Status** | `RISK` |
| **Related requirements** | FR-MAP-028 |
| **Related scenarios** | SCN-MAP-001 |
| **Related open decisions** | OQ-MAP-017 |

---

## RISK-MAP-019 — Low-Quality Provider Profile Data

| Field | Value |
|-------|-------|
| **Description** | Incomplete profiles degrade discovery trust and ranking signals. |
| **Severity** | medium |
| **Likelihood** | high (early supply) |
| **Affected systems** | discovery module, organisations module |
| **Prevention direction** | Publication readiness checklist domain 07; completeness signal modest weight |
| **Detection direction** | Profile completeness metrics |
| **Owner** | Operations / Product |
| **Status** | `RISK` |
| **Related requirements** | FR-MAP-006 |
| **Related scenarios** | SCN-MAP-004 |
| **Related open decisions** | — |

---

## RISK-MAP-020 — Inconsistent Discovery Between Map and Search

| Field | Value |
|-------|-------|
| **Description** | Text search entry path uses different rules than map viewport path. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | discovery module |
| **Prevention direction** | Unified discovery service FR-MAP-029 |
| **Detection direction** | Cross-path integration tests |
| **Owner** | Backend lead |
| **Status** | `RISK` |
| **Related requirements** | FR-MAP-029, FR-MAP-016 |
| **Related scenarios** | SCN-MAP-008, SCN-MAP-015 |
| **Related open decisions** | — |

---

## Summary

| Severity | Count |
|----------|-------|
| critical | 1 |
| high | 10 |
| medium | 9 |
| **Total** | **20** |
