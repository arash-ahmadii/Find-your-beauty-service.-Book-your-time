# Information Architecture Risk Register

**Status:** `RISK` (register)  
**ID Prefix:** `RISK-IAUX-`  
**Domain:** `17-product-information-architecture-ux-flows-and-cross-app-design-foundation`

---

## RISK-IAUX-001 — من becomes generic profile page

**Description:** من implemented as profile/settings mirror instead of action-first hub.  
**Severity:** high  
**Likelihood:** medium  
**Affected systems:** Customer App  
**Prevention direction:** Enforce content priority in acceptance tests  
**Detection direction:** من audit against action-priority matrix  
**Owner:** Product  
**Status:** `RISK`  
**Related requirements:** FR-IAUX-002  
**Related scenarios:** SCN-IAUX-010  
**Related open decisions:** OQ-IAUX-011

---

## RISK-IAUX-002 — من duplicates Account or history

**Description:** Appointment history or settings dominate من.  
**Severity:** high  
**Likelihood:** medium  
**Affected systems:** Customer App  
**Prevention direction:** Separate ownership table in reviews  
**Detection direction:** Tab responsibility review  
**Owner:** Product  
**Status:** `RISK`  
**Related requirements:** FR-IAUX-002; FR-IAUX-006  
**Related scenarios:** SCN-IAUX-010  
**Related open decisions:** OQ-IAUX-004

---

## RISK-IAUX-003 — خدمات loses map-first discovery

**Description:** Discovery becomes list-only catalogue.  
**Severity:** high  
**Likelihood:** medium  
**Affected systems:** Customer App  
**Prevention direction:** Map canvas required in SCN-IAUX-001  
**Detection direction:** Discovery funnel metrics  
**Owner:** Product  
**Status:** `RISK`  
**Related requirements:** FR-IAUX-003  
**Related scenarios:** SCN-IAUX-001  
**Related open decisions:** OQ-IAUX-009

---

## RISK-IAUX-004 — Map too hidden inside Services

**Description:** Users fail to find map canvas.  
**Severity:** medium  
**Likelihood:** medium  
**Affected systems:** Customer App  
**Prevention direction:** Default خدمات shows map  
**Detection direction:** Session replay  
**Owner:** Product  
**Status:** `RISK`  
**Related requirements:** FR-IAUX-003; FR-IAUX-004  
**Related scenarios:** SCN-IAUX-001  
**Related open decisions:** None

---

## RISK-IAUX-005 — Search and map inconsistent results

**Description:** Sheet and pins diverge.  
**Severity:** high  
**Likelihood:** medium  
**Affected systems:** Customer App  
**Prevention direction:** Single discovery query source  
**Detection direction:** QA cross-check  
**Owner:** Engineering  
**Status:** `RISK`  
**Related requirements:** FR-IAUX-003; FR-IAUX-037  
**Related scenarios:** SCN-IAUX-003  
**Related open decisions:** OQ-IAUX-006

---

## RISK-IAUX-006 — Customer loses booking context

**Description:** Provider/Branch/Service changes silently in flow.  
**Severity:** critical  
**Likelihood:** medium  
**Affected systems:** Customer App  
**Prevention direction:** Context persistence FR  
**Detection direction:** Booking funnel drop analysis  
**Owner:** Product  
**Status:** `RISK`  
**Related requirements:** FR-IAUX-008  
**Related scenarios:** SCN-IAUX-005; SCN-IAUX-035  
**Related open decisions:** None

---

## RISK-IAUX-007 — Stale price or availability shown as final

**Description:** Customer confirms outdated terms.  
**Severity:** critical  
**Likelihood:** medium  
**Affected systems:** Customer App  
**Prevention direction:** Revalidation before confirm  
**Detection direction:** Price mismatch reports  
**Owner:** Engineering  
**Status:** `RISK`  
**Related requirements:** FR-IAUX-014; FR-IAUX-032  
**Related scenarios:** SCN-IAUX-035  
**Related open decisions:** None

---

## RISK-IAUX-008 — Consultation and Instant Booking confused

**Description:** Unstructured chat replaces consultation.  
**Severity:** high  
**Likelihood:** low  
**Affected systems:** Customer App  
**Prevention direction:** Separate flows in atlas  
**Detection direction:** Support ticket taxonomy  
**Owner:** Product  
**Status:** `RISK`  
**Related requirements:** FR-IAUX-012; FR-IAUX-013  
**Related scenarios:** SCN-IAUX-008  
**Related open decisions:** None

---

## RISK-IAUX-009 — Account hides active booking or support actions

**Description:** Urgent items only in settings.  
**Severity:** high  
**Likelihood:** medium  
**Affected systems:** Customer App  
**Prevention direction:** Active actions in من  
**Detection direction:** Support SLA breaches  
**Owner:** Product  
**Status:** `RISK`  
**Related requirements:** FR-IAUX-016; FR-IAUX-007  
**Related scenarios:** SCN-IAUX-019  
**Related open decisions:** OQ-IAUX-004

---

## RISK-IAUX-010 — Provider navigation grants hidden authority

**Description:** UI visibility implies permission.  
**Severity:** critical  
**Likelihood:** low  
**Affected systems:** Provider App  
**Prevention direction:** Role-scope matrix  
**Detection direction:** Permission penetration tests  
**Owner:** Engineering  
**Status:** `RISK`  
**Related requirements:** FR-IAUX-017; FR-IAUX-021  
**Related scenarios:** SCN-IAUX-025  
**Related open decisions:** OQ-IAUX-016

---

## RISK-IAUX-011 — Reception Business or finance access leakage

**Description:** Reception edits pricing or finance.  
**Severity:** critical  
**Likelihood:** low  
**Affected systems:** Provider App  
**Prevention direction:** Default deny Business high-risk  
**Detection direction:** Role audit logs  
**Owner:** Engineering  
**Status:** `RISK`  
**Related requirements:** FR-IAUX-021  
**Related scenarios:** SCN-IAUX-025  
**Related open decisions:** None

---

## RISK-IAUX-012 — Professional sees unrelated calendars

**Description:** Privacy breach across team.  
**Severity:** high  
**Likelihood:** low  
**Affected systems:** Provider App  
**Prevention direction:** Calendar scope FR  
**Detection direction:** Access reviews  
**Owner:** Engineering  
**Status:** `RISK`  
**Related requirements:** FR-IAUX-019  
**Related scenarios:** SCN-IAUX-024  
**Related open decisions:** OQ-IAUX-015

---

## RISK-IAUX-013 — Setup Mode looks like failed empty dashboard

**Description:** Draft Providers abandon onboarding.  
**Severity:** high  
**Likelihood:** medium  
**Affected systems:** Provider App  
**Prevention direction:** Setup Mode priority FR  
**Detection direction:** Onboarding completion rate  
**Owner:** Product  
**Status:** `RISK`  
**Related requirements:** FR-IAUX-020  
**Related scenarios:** SCN-IAUX-020  
**Related open decisions:** OQ-IAUX-017

---

## RISK-IAUX-014 — Operations Module becomes standalone dashboard

**Description:** Scope creep to new product.  
**Severity:** high  
**Likelihood:** low  
**Affected systems:** Host Application  
**Prevention direction:** Bounded module rule  
**Detection direction:** Architecture review  
**Owner:** Platform  
**Status:** `RISK`  
**Related requirements:** FR-IAUX-025; FR-IAUX-026  
**Related scenarios:** SCN-IAUX-030  
**Related open decisions:** OQ-IAUX-018

---

## RISK-IAUX-015 — Host unrelated functionality disrupted

**Description:** Regression on live website.  
**Severity:** critical  
**Likelihood:** low  
**Affected systems:** Host Application  
**Prevention direction:** Preservation FR  
**Detection direction:** Regression suite  
**Owner:** Platform  
**Status:** `RISK`  
**Related requirements:** FR-IAUX-025  
**Related scenarios:** SCN-IAUX-029  
**Related open decisions:** OQ-IAUX-019

---

## RISK-IAUX-016 — Generic Host user sees internal Marketplace option

**Description:** Security and confusion risk.  
**Severity:** critical  
**Likelihood:** low  
**Affected systems:** Host Application  
**Prevention direction:** Entitlement gate  
**Detection direction:** Access audit  
**Owner:** Security  
**Status:** `RISK`  
**Related requirements:** FR-IAUX-026  
**Related scenarios:** SCN-IAUX-029  
**Related open decisions:** OQ-IAUX-020

---

## RISK-IAUX-017 — Duplicate action across apps

**Description:** Customer Provider Ops all suspend or refund.  
**Severity:** high  
**Likelihood:** low  
**Affected systems:** Cross-app  
**Prevention direction:** Ownership matrix  
**Detection direction:** Incident review  
**Owner:** Product  
**Status:** `RISK`  
**Related requirements:** FR-IAUX-023; FR-IAUX-024  
**Related scenarios:** SCN-IAUX-034  
**Related open decisions:** None

---

## RISK-IAUX-018 — Notification deep link invalid context

**Description:** Broken action from push.  
**Severity:** high  
**Likelihood:** medium  
**Affected systems:** Customer App  
**Prevention direction:** Deep link validation  
**Detection direction:** Notification click-through errors  
**Owner:** Engineering  
**Status:** `RISK`  
**Related requirements:** FR-IAUX-015  
**Related scenarios:** SCN-IAUX-033  
**Related open decisions:** OQ-IAUX-002

---

## RISK-IAUX-019 — State errors imply booking confirmation

**Description:** False success on failure.  
**Severity:** critical  
**Likelihood:** medium  
**Affected systems:** Customer App  
**Prevention direction:** Degraded mode FR  
**Detection direction:** Booking integrity audits  
**Owner:** Engineering  
**Status:** `RISK`  
**Related requirements:** FR-IAUX-034; FR-IAUX-028  
**Related scenarios:** SCN-IAUX-036  
**Related open decisions:** OQ-IAUX-024

---

## RISK-IAUX-020 — No-result dead end

**Description:** Customer abandons discovery.  
**Severity:** medium  
**Likelihood:** medium  
**Affected systems:** Customer App  
**Prevention direction:** Recovery options FR  
**Detection direction:** Zero-result sessions  
**Owner:** Product  
**Status:** `RISK`  
**Related requirements:** FR-IAUX-029  
**Related scenarios:** SCN-IAUX-001; SCN-IAUX-002  
**Related open decisions:** None

---

## RISK-IAUX-021 — Unavailable Provider exposes internal reasons

**Description:** Trust/safety leak in copy.  
**Severity:** high  
**Likelihood:** low  
**Affected systems:** Customer App  
**Prevention direction:** Customer-safe messaging  
**Detection direction:** Copy review  
**Owner:** Content  
**Status:** `RISK`  
**Related requirements:** FR-IAUX-031  
**Related scenarios:** SCN-IAUX-007  
**Related open decisions:** OQ-IAUX-023

---

## RISK-IAUX-022 — Stale role permission access leak

**Description:** Cached role grants unauthorised view.  
**Severity:** critical  
**Likelihood:** low  
**Affected systems:** Provider App; Operations  
**Prevention direction:** Permission refresh  
**Detection direction:** Security testing  
**Owner:** Engineering  
**Status:** `RISK`  
**Related requirements:** FR-IAUX-033  
**Related scenarios:** SCN-IAUX-024; SCN-IAUX-031  
**Related open decisions:** OQ-IAUX-020

---

## RISK-IAUX-023 — Offline duplicate action or false success

**Description:** Double booking or completion.  
**Severity:** critical  
**Likelihood:** medium  
**Affected systems:** All apps  
**Prevention direction:** Idempotency and pending states  
**Detection direction:** Ops reconciliation  
**Owner:** Engineering  
**Status:** `RISK`  
**Related requirements:** FR-IAUX-034  
**Related scenarios:** SCN-IAUX-036; SCN-IAUX-037  
**Related open decisions:** OQ-IAUX-024

---

## RISK-IAUX-024 — Unclear ownership inconsistent cross-app behaviour

**Description:** Teams implement conflicting flows.  
**Severity:** high  
**Likelihood:** medium  
**Affected systems:** Cross-app  
**Prevention direction:** This domain atlas  
**Detection direction:** Cross-team reviews  
**Owner:** Product  
**Status:** `RISK`  
**Related requirements:** FR-IAUX-023  
**Related scenarios:** SCN-IAUX-034  
**Related open decisions:** None

---

## RISK-IAUX-025 — Persian date and terminology inconsistencies

**Description:** Usability damage in Persian-first app.  
**Severity:** medium  
**Likelihood:** medium  
**Affected systems:** Customer App  
**Prevention direction:** Jalali FR and glossary OQ  
**Detection direction:** Linguistic QA  
**Owner:** Content  
**Status:** `RISK`  
**Related requirements:** FR-IAUX-039  
**Related scenarios:** SCN-IAUX-010  
**Related open decisions:** OQ-IAUX-026

---

## RISK-IAUX-026 — Favourites tab creep

**Description:** Extra primary tab added for favourites.  
**Severity:** medium  
**Likelihood:** low  
**Affected systems:** Customer App  
**Prevention direction:** Three-tab FR  
**Detection direction:** Nav audits  
**Owner:** Product  
**Status:** `RISK`  
**Related requirements:** FR-IAUX-010  
**Related scenarios:** SCN-IAUX-015  
**Related open decisions:** OQ-IAUX-011

---

