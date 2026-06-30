# Service Catalogue Risk Register

**Status:** `DECIDED` (register format)  
**Domain:** `09-service-catalogue-pricing-client-eligibility-and-consultation-model`

---

## RISK-SVC-001 — Uncontrolled Taxonomy Growth

| Field | Value |
|-------|-------|
| **Description** | Provider or operations pressure leads to ungoverned category proliferation, breaking search consistency |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | Search, Map, Reporting, Provider onboarding |
| **Prevention direction** | Platform-controlled taxonomy; block top-level provider categories — FR-SVC-001 |
| **Detection direction** | Taxonomy audit reports; anomaly detection on offering-template mapping |
| **Owner** | Platform Operations |
| **Status** | `RISK` |
| **Related requirements** | FR-SVC-001, FR-SVC-003 |
| **Related scenarios** | SCN-SVC-004 |
| **Related open decisions** | OQ-SVC-001, OQ-SVC-002 |

---

## RISK-SVC-002 — Duplicate or Misleading Service Names

| Field | Value |
|-------|-------|
| **Description** | Multiple offerings with similar display names confuse customers and search ranking |
| **Severity** | medium |
| **Likelihood** | high |
| **Affected systems** | Search, Provider pages |
| **Prevention direction** | Display-name policy and moderation — OQ-SVC-004, OQ-SVC-024 |
| **Detection direction** | Duplicate name reports; search quality review |
| **Owner** | Product Owner |
| **Status** | `RISK` |
| **Related requirements** | FR-SVC-003 |
| **Related scenarios** | SCN-SVC-003 |
| **Related open decisions** | OQ-SVC-004, OQ-SVC-024 |

---

## RISK-SVC-003 — Custom Service Bypassing Platform Rules

| Field | Value |
|-------|-------|
| **Description** | Provider custom offering circumvents consultation, eligibility or price rules via misconfiguration |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | Booking, Consultation, Compliance |
| **Prevention direction** | Mandatory template mapping; template-level rule enforcement — FR-SVC-003 |
| **Detection direction** | Configuration validation; audit of rule overrides |
| **Owner** | Product Owner |
| **Status** | `RISK` |
| **Related requirements** | FR-SVC-003 |
| **Related scenarios** | SCN-SVC-003, SCN-SVC-004 |
| **Related open decisions** | OQ-SVC-003, OQ-SVC-021 |

---

## RISK-SVC-004 — Incorrect Service-to-Professional Assignment

| Field | Value |
|-------|-------|
| **Description** | Customer books professional not capable of delivering selected service at branch |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | Booking, Customer trust |
| **Prevention direction** | Explicit Professional Capability — FR-SVC-005 |
| **Detection direction** | Pre-booking validity checks; post-booking complaint patterns |
| **Owner** | Product Owner |
| **Status** | `RISK` |
| **Related requirements** | FR-SVC-005, FR-SVC-014 |
| **Related scenarios** | SCN-SVC-006 |
| **Related open decisions** | — |

---

## RISK-SVC-005 — Price Ambiguity and Misleading Starting-From Price

| Field | Value |
|-------|-------|
| **Description** | Variable price displayed as fixed, or platform invents price, damaging trust |
| **Severity** | critical |
| **Likelihood** | medium |
| **Affected systems** | Discovery, Booking, Finance boundary |
| **Prevention direction** | Price model enforcement; no platform estimation — FR-SVC-009, FR-SVC-010, FR-SVC-030 |
| **Detection direction** | Price display audits; customer complaints |
| **Owner** | Product Owner |
| **Status** | `RISK` |
| **Related requirements** | FR-SVC-009, FR-SVC-010, FR-SVC-030 |
| **Related scenarios** | SCN-SVC-008, SCN-SVC-009 |
| **Related open decisions** | — |

---

## RISK-SVC-006 — Duration Mismatch Causing Booking Conflicts

| Field | Value |
|-------|-------|
| **Description** | Incorrect duration causes double-booking or insufficient slot allocation in availability engine |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | Availability (Domain 10), Booking |
| **Prevention direction** | Duration disclosure and add-on duration sum — FR-SVC-008, FR-SVC-022 |
| **Detection direction** | Overrun monitoring; calendar conflict reports |
| **Owner** | Product Owner |
| **Status** | `RISK` |
| **Related requirements** | FR-SVC-008, FR-SVC-006 |
| **Related scenarios** | SCN-SVC-007, SCN-SVC-013 |
| **Related open decisions** | OQ-SVC-008, OQ-SVC-009 |

---

## RISK-SVC-007 — Service Visible But Not Bookable Confusion

| Field | Value |
|-------|-------|
| **Description** | Customer perceives service as bookable when mode is Consultation Required or Temporarily Unavailable |
| **Severity** | high |
| **Likelihood** | high |
| **Affected systems** | Discovery, Provider pages, Booking entry |
| **Prevention direction** | Booking mode disclosure; separate CTAs — FR-SVC-013, FR-SVC-015, FR-SVC-016 |
| **Detection direction** | Abandoned booking funnel analysis; UX review |
| **Owner** | Product Owner |
| **Status** | `RISK` |
| **Related requirements** | FR-SVC-013, FR-SVC-015, FR-SVC-016 |
| **Related scenarios** | SCN-SVC-015, SCN-SVC-016 |
| **Related open decisions** | OQ-SVC-020 |

---

## RISK-SVC-008 — Misleading Instant Booking on Consultation Service

| Field | Value |
|-------|-------|
| **Description** | Consultation Required service presents instant book path |
| **Severity** | critical |
| **Likelihood** | low |
| **Affected systems** | Booking, Consultation |
| **Prevention direction** | Hard block on direct booking — FR-SVC-015 |
| **Detection direction** | Automated bookability tests |
| **Owner** | Engineering Lead — future |
| **Status** | `RISK` |
| **Related requirements** | FR-SVC-015 |
| **Related scenarios** | SCN-SVC-016 |
| **Related open decisions** | OQ-SVC-003 |

---

## RISK-SVC-009 — Consultation Used as Unmoderated Chat

| Field | Value |
|-------|-------|
| **Description** | Consultation devolves into unstructured messaging, escaping audit and safety controls |
| **Severity** | medium |
| **Likelihood** | medium |
| **Affected systems** | Consultation workflow |
| **Prevention direction** | Structured fields only; no free chat V1 — FR-SVC-017 |
| **Detection direction** | Feature scope review |
| **Owner** | Product Owner |
| **Status** | `RISK` |
| **Related requirements** | FR-SVC-017, FR-SVC-020 |
| **Related scenarios** | SCN-SVC-017 |
| **Related open decisions** | OQ-SVC-019 |

---

## RISK-SVC-010 — Private Consultation Images Exposed Publicly

| Field | Value |
|-------|-------|
| **Description** | Consultation customer images leak to public portfolio or discovery |
| **Severity** | critical |
| **Likelihood** | low |
| **Affected systems** | Media storage, Portfolio, Privacy |
| **Prevention direction** | Media class separation; access control — FR-SVC-019, FR-SVC-026 |
| **Detection direction** | Security audits; penetration testing |
| **Owner** | Security Lead |
| **Status** | `RISK` |
| **Related requirements** | FR-SVC-019, FR-SVC-026 |
| **Related scenarios** | SCN-SVC-018, SCN-SVC-023 |
| **Related open decisions** | OQ-SVC-017, OQ-SVC-018 |

---

## RISK-SVC-011 — Provider Consultation Response Delay

| Field | Value |
|-------|-------|
| **Description** | Slow provider response causes consultation abandonment and lost revenue |
| **Severity** | medium |
| **Likelihood** | high |
| **Affected systems** | Consultation, Notifications |
| **Prevention direction** | Response SLA and reminders — OQ-SVC-012 |
| **Detection direction** | SLA breach reports |
| **Owner** | Operations Lead |
| **Status** | `RISK` |
| **Related requirements** | FR-SVC-020 |
| **Related scenarios** | SCN-SVC-019 |
| **Related open decisions** | OQ-SVC-012 |

---

## RISK-SVC-012 — Unaccepted Consultation Proposal Converted Incorrectly

| Field | Value |
|-------|-------|
| **Description** | System creates booking from declined, expired or pending consultation |
| **Severity** | critical |
| **Likelihood** | low |
| **Affected systems** | Consultation, Booking |
| **Prevention direction** | Acceptance gate and expiration — FR-SVC-021 |
| **Detection direction** | Booking-consultation state reconciliation tests |
| **Owner** | Engineering Lead — future |
| **Status** | `RISK` |
| **Related requirements** | FR-SVC-021 |
| **Related scenarios** | SCN-SVC-021, SCN-SVC-022 |
| **Related open decisions** | OQ-SVC-013 |

---

## RISK-SVC-013 — Incompatible Add-ons Selected

| Field | Value |
|-------|-------|
| **Description** | Customer books add-on invalid for professional, branch or parent service |
| **Severity** | medium |
| **Likelihood** | medium |
| **Affected systems** | Booking, Service composition |
| **Prevention direction** | Add-on validation — FR-SVC-022, FR-SVC-023 |
| **Detection direction** | Pre-commit validation tests |
| **Owner** | Product Owner |
| **Status** | `RISK` |
| **Related requirements** | FR-SVC-022, FR-SVC-023 |
| **Related scenarios** | SCN-SVC-013, SCN-SVC-014 |
| **Related open decisions** | OQ-SVC-025 |

---

## RISK-SVC-014 — Package Duration or Price Inconsistency

| Field | Value |
|-------|-------|
| **Description** | Package price or duration does not match sum of components, misleading customers |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | Package configuration, Booking |
| **Prevention direction** | Package validation rules — FR-SVC-024 |
| **Detection direction** | Configuration validation on save |
| **Owner** | Product Owner |
| **Status** | `RISK` |
| **Related requirements** | FR-SVC-012, FR-SVC-024 |
| **Related scenarios** | SCN-SVC-011 |
| **Related open decisions** | OQ-SVC-011 |

---

## RISK-SVC-015 — Multi-Professional Booking Complexity Entering V1

| Field | Value |
|-------|-------|
| **Description** | Multi-professional or cross-branch packages slip into V1 scope |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | Booking, Scheduling |
| **Prevention direction** | Hard validation block — FR-SVC-025 |
| **Detection direction** | Package composition audits |
| **Owner** | Product Owner |
| **Status** | `RISK` |
| **Related requirements** | FR-SVC-025 |
| **Related scenarios** | SCN-SVC-012 |
| **Related open decisions** | — |

---

## RISK-SVC-016 — Client Eligibility Mismatch

| Field | Value |
|-------|-------|
| **Description** | Customer books service outside declared eligibility (gender, children) |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | Booking, Legal compliance |
| **Prevention direction** | Eligibility disclosure and enforcement — FR-SVC-007, FR-SVC-018 |
| **Detection direction** | Pre-booking eligibility checks |
| **Owner** | Product Owner + Legal |
| **Status** | `RISK` |
| **Related requirements** | FR-SVC-007, FR-SVC-018 |
| **Related scenarios** | SCN-SVC-026, SCN-SVC-027 |
| **Related open decisions** | OQ-SVC-005, OQ-SVC-006 |

---

## RISK-SVC-017 — Unnecessary Child Data Collection

| Field | Value |
|-------|-------|
| **Description** | Child booking flows collect excessive personal data beyond minimum |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | Identity, Privacy, Booking |
| **Prevention direction** | Minimum data principle — FR-SVC-018; Domain 07 |
| **Detection direction** | Privacy review of booking forms |
| **Owner** | Security Lead |
| **Status** | `RISK` |
| **Related requirements** | FR-SVC-018 |
| **Related scenarios** | SCN-SVC-026 |
| **Related open decisions** | OQ-SVC-005, OQ-SVC-007 |

---

## RISK-SVC-018 — Portfolio Falsely Implying Service Availability

| Field | Value |
|-------|-------|
| **Description** | Customer assumes service is bookable based on portfolio images alone |
| **Severity** | medium |
| **Likelihood** | high |
| **Affected systems** | Discovery, Provider pages |
| **Prevention direction** | Portfolio ≠ bookability rule; mode labels — FR-SVC-026 |
| **Detection direction** | UX review; customer feedback |
| **Owner** | Product Owner |
| **Status** | `RISK` |
| **Related requirements** | FR-SVC-026 |
| **Related scenarios** | SCN-SVC-030 |
| **Related open decisions** | OQ-SVC-022 |

---

## RISK-SVC-019 — Historical Price or Service Context Loss

| Field | Value |
|-------|-------|
| **Description** | Taxonomy or offering changes erase service/price context on past bookings |
| **Severity** | critical |
| **Likelihood** | low |
| **Affected systems** | Booking history, Reporting, Disputes |
| **Prevention direction** | Immutable booking snapshot — FR-SVC-027 |
| **Detection direction** | Migration tests; audit of historical records |
| **Owner** | Engineering Lead — future |
| **Status** | `RISK` |
| **Related requirements** | FR-SVC-002, FR-SVC-027 |
| **Related scenarios** | SCN-SVC-002, SCN-SVC-024, SCN-SVC-025 |
| **Related open decisions** | OQ-SVC-023 |

---

## RISK-SVC-020 — Service Changes Affecting Future Appointments Incorrectly

| Field | Value |
|-------|-------|
| **Description** | Catalogue price or configuration change alters terms of confirmed future bookings |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | Booking, Finance boundary |
| **Prevention direction** | Snapshot immunity — FR-SVC-029 |
| **Detection direction** | Regression tests on price change |
| **Owner** | Product Owner |
| **Status** | `RISK` |
| **Related requirements** | FR-SVC-029, FR-SVC-027 |
| **Related scenarios** | SCN-SVC-024 |
| **Related open decisions** | OQ-SVC-010 |

---

## RISK-SVC-021 — Finance and Booking Status Conflated

| Field | Value |
|-------|-------|
| **Description** | Catalogue price changes or consultation terms confused with payment/settlement state |
| **Severity** | medium |
| **Likelihood** | medium |
| **Affected systems** | Finance, Booking |
| **Prevention direction** | Clear domain boundaries in this documentation; separate finance domain |
| **Detection direction** | Architecture review |
| **Owner** | Product Owner |
| **Status** | `RISK` |
| **Related requirements** | FR-SVC-029 |
| **Related scenarios** | SCN-SVC-024 |
| **Related open decisions** | OQ-SVC-010 |
