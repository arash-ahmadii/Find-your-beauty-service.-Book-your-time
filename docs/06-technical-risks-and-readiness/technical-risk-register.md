# Technical Risk Register

**Status:** `RISK` (living register)  
**Related:** [Decision Register](../00-governance/decision-register.md) | [Open Questions](../00-governance/open-questions.md) | [Documentation Protocol](../00-governance/documentation-protocol.md)

---

## RISK-TECH-001 — Building Too Much Before Validating Supply and Demand

| Field | Value |
|-------|-------|
| **Description** | Over-engineering infrastructure, modules, or features before confirming marketplace supply (providers) and demand (customers) creates waste and delays learning. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | All platform surfaces |
| **Prevention direction** | Modular monolith with strict V1 scope; defer FUTURE_PHASE capabilities; validate with constrained private beta |
| **Detection direction** | Feature usage metrics; provider onboarding funnel; booking conversion rates |
| **Owner** | Product / Leadership |
| **Status** | `RISK` |
| **Related ADRs** | ADR-019, ADR-005 |
| **Related open questions** | — |

---

## RISK-TECH-002 — Server Capacity Limits

| Field | Value |
|-------|-------|
| **Description** | Initial server (6 GB RAM, 6 CPU) cannot sustain public production load for API, Worker, PostgreSQL, and Redis combined. |
| **Severity** | high |
| **Likelihood** | high (if used for public production) |
| **Affected systems** | Core Backend API, Background Worker, PostgreSQL, Redis |
| **Prevention direction** | Use current server for dev/staging/private beta only; plan production topology before public launch |
| **Detection direction** | Memory and CPU monitoring; response time degradation; OOM kills |
| **Owner** | Infrastructure |
| **Status** | `RISK` |
| **Related ADRs** | ADR-010, ADR-021 |
| **Related open questions** | OQ-TECH-014 |

---

## RISK-TECH-003 — Booking Concurrency

| Field | Value |
|-------|-------|
| **Description** | Concurrent booking requests for the same slot may cause double-booking if transaction boundaries or locking are incorrect. |
| **Severity** | critical |
| **Likelihood** | medium |
| **Affected systems** | bookings module, availability module, PostgreSQL |
| **Prevention direction** | Atomic slot reservation in single transaction; booking hold expiry job; idempotency keys |
| **Detection direction** | Audit query for overlapping confirmed bookings; concurrency integration tests |
| **Owner** | Backend lead |
| **Status** | `RISK` |
| **Related ADRs** | ADR-006 |
| **Related open questions** | — |

---

## RISK-TECH-004 — Payment and Credit Legal Uncertainty

| Field | Value |
|-------|-------|
| **Description** | Booking credit classification, payment provider licensing, and Iranian financial regulations are unresolved. Implementation without legal review creates compliance exposure. |
| **Severity** | critical |
| **Likelihood** | high |
| **Affected systems** | payments module, finance module |
| **Prevention direction** | Do not launch booking credit until legal review complete; document terms of service |
| **Detection direction** | Legal review checkpoint before payment feature flag enabled |
| **Owner** | Legal / Finance / Product |
| **Status** | `BLOCKER` for booking credit launch |
| **Related ADRs** | ADR-016, ADR-017, ADR-023 |
| **Related open questions** | OQ-TECH-007, OQ-TECH-009, OQ-TECH-010, OQ-TECH-023, OQ-TECH-024 |

---

## RISK-TECH-005 — Sensitive Customer Images

| Field | Value |
|-------|-------|
| **Description** | Consultation images are sensitive private data. Mishandling exposes customer privacy and creates reputational and legal harm. |
| **Severity** | critical |
| **Likelihood** | medium |
| **Affected systems** | media module, bookings module, object storage |
| **Prevention direction** | Signed URL access only; role-based access; separate storage prefix; no public URLs; audit access |
| **Detection direction** | Access log review; penetration test; bucket policy audit |
| **Owner** | Backend lead / Security |
| **Status** | `RISK` |
| **Related ADRs** | ADR-008 |
| **Related open questions** | OQ-TECH-027, OQ-TECH-028 |

---

## RISK-TECH-006 — Provider Verification Fraud

| Field | Value |
|-------|-------|
| **Description** | Fraudulent providers may submit fake verification documents to gain public visibility and exploit customers. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | provider-verification module, operations module, discovery module |
| **Prevention direction** | Manual approval required; verification documents stored separately; staff review checklist |
| **Detection direction** | Post-approval audit sampling; customer complaint correlation |
| **Owner** | Operations / Product |
| **Status** | `RISK` |
| **Related ADRs** | ADR-015 |
| **Related open questions** | OQ-TECH-021, OQ-TECH-022 |

---

## RISK-TECH-007 — Map Provider Dependency

| Field | Value |
|-------|-------|
| **Description** | Map is a core product surface. Provider unavailability in Iran, licensing restrictions, or SDK limitations block Customer App map features. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | Customer iPhone App, map-and-location module |
| **Prevention direction** | Map provider adapter boundary; evaluate Iran availability before selection; backend pins remain provider-agnostic |
| **Detection direction** | SDK integration spike before commitment; fallback list evaluation |
| **Owner** | iOS lead / Product |
| **Status** | `RISK` |
| **Related ADRs** | ADR-012, ADR-003 |
| **Related open questions** | OQ-TECH-004 |

---

## RISK-TECH-008 — SMS Delivery Failures

| Field | Value |
|-------|-------|
| **Description** | OTP-first authentication depends on SMS delivery. Provider outages or Iran delivery issues block all login flows. |
| **Severity** | critical |
| **Likelihood** | medium |
| **Affected systems** | identity module, notifications module |
| **Prevention direction** | SMS adapter with retry; monitor delivery rates; evaluate secondary provider for FUTURE_PHASE |
| **Detection direction** | OTP delivery success rate metric; alert on threshold breach |
| **Owner** | Backend lead |
| **Status** | `BLOCKER` for authentication launch |
| **Related ADRs** | ADR-014 |
| **Related open questions** | OQ-TECH-005 |

---

## RISK-TECH-009 — Notification Delivery Failures

| Field | Value |
|-------|-------|
| **Description** | Failed push, SMS, or email notifications cause missed appointment reminders, verification follow-ups, and booking confirmations. |
| **Severity** | medium |
| **Likelihood** | medium |
| **Affected systems** | notifications module, Background Worker |
| **Prevention direction** | Retry jobs with backoff; dead-letter alerting; delivery status tracking |
| **Detection direction** | Notification failure rate metrics; queue dead-letter depth |
| **Owner** | Backend lead |
| **Status** | `RISK` |
| **Related ADRs** | ADR-007, ADR-011 |
| **Related open questions** | OQ-TECH-006 |

---

## RISK-TECH-010 — Poor Search Quality

| Field | Value |
|-------|-------|
| **Description** | PostgreSQL FTS and trigram search may produce irrelevant results for Persian text or fail at scale, degrading discovery experience. |
| **Severity** | medium |
| **Likelihood** | medium |
| **Affected systems** | discovery module |
| **Prevention direction** | Persian text search configuration; relevance testing with real data; structured filters as primary precision tool |
| **Detection direction** | Search click-through metrics; zero-result rate; user feedback |
| **Owner** | Backend lead / Product |
| **Status** | `RISK` |
| **Related ADRs** | ADR-020 |
| **Related open questions** | — |

---

## RISK-TECH-011 — Data Loss Without Restore Tests

| Field | Value |
|-------|-------|
| **Description** | Backups that are never restored may be corrupt or incomplete. A real disaster reveals unrecoverable data loss. |
| **Severity** | critical |
| **Likelihood** | low (if policy followed) |
| **Affected systems** | PostgreSQL, object storage |
| **Prevention direction** | Monthly restore tests; encrypted offsite backups; PITR planning |
| **Detection direction** | Restore test failure alert; backup job failure alert |
| **Owner** | Infrastructure |
| **Status** | `RISK` |
| **Related ADRs** | ADR-022 |
| **Related open questions** | — |

---

## RISK-TECH-012 — Staging and Production Contamination

| Field | Value |
|-------|-------|
| **Description** | Copying production data to staging without anonymisation exposes real customer PII to developers and testers. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | All environments |
| **Prevention direction** | Environment isolation; anonymisation procedure; separate credentials |
| **Detection direction** | Audit of staging data sources; environment configuration review |
| **Owner** | Infrastructure / Security |
| **Status** | `RISK` |
| **Related ADRs** | ADR-021 |
| **Related open questions** | — |

---

## RISK-TECH-013 — Overbuilding Microservices

| Field | Value |
|-------|-------|
| **Description** | Premature service extraction increases operational complexity, weakens transactions, and slows delivery before product validation. |
| **Severity** | medium |
| **Likelihood** | low (decision documented) |
| **Affected systems** | Core Backend API |
| **Prevention direction** | ADR-019 enforced; module boundaries instead of service boundaries |
| **Detection direction** | Architecture review checkpoint before any service extraction proposal |
| **Owner** | Backend lead |
| **Status** | `RISK` |
| **Related ADRs** | ADR-019, ADR-005 |
| **Related open questions** | — |

---

## RISK-TECH-014 — Weak Authorization Boundaries

| Field | Value |
|-------|-------|
| **Description** | Insufficient server-side authorization allows customers, providers, or staff to access data outside their permission scope. |
| **Severity** | critical |
| **Likelihood** | medium |
| **Affected systems** | All API modules, Operations Console |
| **Prevention direction** | Server-side enforcement only; roles-and-permissions module; authorization tests per endpoint |
| **Detection direction** | Authorization integration test suite; penetration test; audit log anomalies |
| **Owner** | Backend lead / Security |
| **Status** | `RISK` |
| **Related ADRs** | ADR-013, ADR-024 |
| **Related open questions** | OQ-TECH-026 |

---

## RISK-TECH-015 — App and Backend Contract Drift

| Field | Value |
|-------|-------|
| **Description** | Separate repositories for Customer App, Provider App, and backend allow API contract to diverge from client expectations, causing production crashes or silent data errors. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | Customer iPhone App, Provider iPhone App, Core Backend API, Operations Console |
| **Prevention direction** | OpenAPI contract discipline; breaking change version policy; contract tests |
| **Detection direction** | CI contract validation; client integration test against staging API |
| **Owner** | Backend lead / iOS lead |
| **Status** | `RISK` |
| **Related ADRs** | ADR-009, ADR-004 |
| **Related open questions** | — |

---

## RISK-TECH-016 — Future Android Compatibility

| Field | Value |
|-------|-------|
| **Description** | API or auth design choices that embed iOS-specific assumptions require backend changes when Android is added. |
| **Severity** | medium |
| **Likelihood** | low (if policy followed) |
| **Affected systems** | Core Backend API, identity module, notifications module |
| **Prevention direction** | Platform-neutral OpenAPI; push adapter accepts platform identifier; no Apple-only required headers |
| **Detection direction** | API design review against Android compatibility checklist |
| **Owner** | Backend lead |
| **Status** | `RISK` |
| **Related ADRs** | ADR-025 |
| **Related open questions** | — |

---

## RISK-TECH-017 — Accidental Public Media Access

| Field | Value |
|-------|-------|
| **Description** | Misconfigured object storage bucket policies or permanent public URLs expose verification documents or consultation images. |
| **Severity** | critical |
| **Likelihood** | low |
| **Affected systems** | media module, object storage |
| **Prevention direction** | Private buckets by default; signed URL only for sensitive media; separate prefixes per classification; bucket policy review in CI |
| **Detection direction** | Automated bucket policy scan; penetration test |
| **Owner** | Infrastructure / Backend lead |
| **Status** | `RISK` |
| **Related ADRs** | ADR-008 |
| **Related open questions** | OQ-TECH-013 |

---

## RISK-TECH-018 — Financial Ledger Inconsistency

| Field | Value |
|-------|-------|
| **Description** | Mutable balance fields without immutable ledger, or non-idempotent payment mutations, cause incorrect credit balances and settlement errors. |
| **Severity** | critical |
| **Likelihood** | medium |
| **Affected systems** | payments module, finance module |
| **Prevention direction** | Append-only ledger; idempotency keys on all credit mutations; reconciliation jobs |
| **Detection direction** | Ledger balance reconciliation check; audit integrity job |
| **Owner** | Backend lead / Finance |
| **Status** | `RISK` |
| **Related ADRs** | ADR-017, ADR-016 |
| **Related open questions** | OQ-TECH-009, OQ-TECH-011, OQ-TECH-012 |

---

## Summary

| Severity | Count |
|----------|-------|
| critical | 7 |
| high | 6 |
| medium | 5 |
| **Total risks** | **18** |

| Status | Count |
|--------|-------|
| `RISK` | 16 |
| `BLOCKER` (embedded in risk) | 2 (RISK-TECH-004, RISK-TECH-008) |
