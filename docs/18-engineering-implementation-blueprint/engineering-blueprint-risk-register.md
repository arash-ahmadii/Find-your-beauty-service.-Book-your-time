# Engineering Blueprint Risk Register

**Status:** `RISK` (register)  
**ID Prefix:** `RISK-ENG-`  
**Domain:** `18-engineering-implementation-blueprint`

---

## RISK-ENG-001 — Modular Monolith becomes unbounded

**Description:** Unclear module ownership leads to spaghetti.  
**Severity:** high  
**Likelihood:** medium  
**Affected modules:** All modules  
**Prevention direction:** Module map enforcement  
**Detection direction:** Architecture reviews  
**Owner:** Backend Lead  
**Status:** `RISK`  
**Related requirements:** FR-ENG-001  
**Related scenarios:** SCN-ENG-001  
**Related open decisions:** OQ-ENG-007

---

## RISK-ENG-002 — Client duplicates Core Backend logic

**Description:** iOS implements booking rules locally.  
**Severity:** critical  
**Likelihood:** medium  
**Affected modules:** Clients  
**Prevention direction:** API-only rule; code review  
**Detection direction:** Integration tests  
**Owner:** Mobile Lead  
**Status:** `RISK`  
**Related requirements:** FR-ENG-005  
**Related scenarios:** SCN-ENG-008  
**Related open decisions:** None

---

## RISK-ENG-003 — Host duplicates marketplace behaviour

**Description:** Next.js implements verification logic.  
**Severity:** critical  
**Likelihood:** low  
**Affected modules:** Host  
**Prevention direction:** FR-ENG-006  
**Detection direction:** Host PR review  
**Owner:** Platform Lead  
**Status:** `RISK`  
**Related requirements:** FR-ENG-006  
**Related scenarios:** SCN-ENG-003  
**Related open decisions:** OQ-ENG-003

---

## RISK-ENG-004 — Direct database access introduced

**Description:** Client or Host gets DB credentials.  
**Severity:** critical  
**Likelihood:** low  
**Affected modules:** All  
**Prevention direction:** Network isolation  
**Detection direction:** Credential audit  
**Owner:** Security  
**Status:** `RISK`  
**Related requirements:** FR-ENG-005  
**Related scenarios:** SCN-ENG-001  
**Related open decisions:** None

---

## RISK-ENG-005 — Redis accidental source of truth

**Description:** Booking confirmed only in cache.  
**Severity:** critical  
**Likelihood:** low  
**Affected modules:** MOD-ENG-008  
**Prevention direction:** FR-ENG-004  
**Detection direction:** Redis loss test  
**Owner:** Backend Lead  
**Status:** `RISK`  
**Related requirements:** FR-ENG-004  
**Related scenarios:** SCN-ENG-034  
**Related open decisions:** None

---

## RISK-ENG-006 — Booking double-booking race

**Description:** Concurrent confirms overlap.  
**Severity:** critical  
**Likelihood:** medium  
**Affected modules:** MOD-ENG-008  
**Prevention direction:** Transaction + constraints  
**Detection direction:** Concurrency tests  
**Owner:** Backend Lead  
**Status:** `RISK`  
**Related requirements:** FR-ENG-016  
**Related scenarios:** SCN-ENG-007  
**Related open decisions:** OQ-ENG-007

---

## RISK-ENG-007 — Stale availability as confirmed

**Description:** Slot taken after UI display.  
**Severity:** critical  
**Likelihood:** medium  
**Affected modules:** MOD-ENG-008  
**Prevention direction:** FR-ENG-015  
**Detection direction:** SCN-ENG-008  
**Owner:** Backend Lead  
**Status:** `RISK`  
**Related requirements:** FR-ENG-015  
**Related scenarios:** SCN-ENG-008  
**Related open decisions:** None

---

## RISK-ENG-008 — Idempotency failure duplicate action

**Description:** Retry creates second booking.  
**Severity:** critical  
**Likelihood:** medium  
**Affected modules:** MOD-ENG-016  
**Prevention direction:** FR-ENG-013  
**Detection direction:** Idempotency tests  
**Owner:** Backend Lead  
**Status:** `RISK`  
**Related requirements:** FR-ENG-013  
**Related scenarios:** SCN-ENG-006  
**Related open decisions:** OQ-ENG-005

---

## RISK-ENG-009 — Outbox lost after commit

**Description:** Async never runs.  
**Severity:** critical  
**Likelihood:** low  
**Affected modules:** MOD-ENG-016  
**Prevention direction:** Same-transaction outbox  
**Detection direction:** Outbox reconciliation  
**Owner:** Backend Lead  
**Status:** `RISK`  
**Related requirements:** FR-ENG-019  
**Related scenarios:** SCN-ENG-035  
**Related open decisions:** OQ-ENG-010

---

## RISK-ENG-010 — Worker duplicate side effect

**Description:** Double notification or charge attempt.  
**Severity:** high  
**Likelihood:** medium  
**Affected modules:** Worker  
**Prevention direction:** FR-ENG-020  
**Detection direction:** Worker idempotency tests  
**Owner:** Backend Lead  
**Status:** `RISK`  
**Related requirements:** FR-ENG-020  
**Related scenarios:** SCN-ENG-011  
**Related open decisions:** OQ-ENG-009

---

## RISK-ENG-011 — Audit missing for sensitive action

**Description:** Compliance gap.  
**Severity:** critical  
**Likelihood:** low  
**Affected modules:** MOD-ENG-016  
**Prevention direction:** FR-ENG-018  
**Detection direction:** Audit completeness checks  
**Owner:** Security  
**Status:** `RISK`  
**Related requirements:** FR-ENG-018  
**Related scenarios:** SCN-ENG-020  
**Related open decisions:** None

---

## RISK-ENG-012 — Private media public URL

**Description:** Consultation image exposed.  
**Severity:** critical  
**Likelihood:** low  
**Affected modules:** MOD-ENG-015  
**Prevention direction:** FR-ENG-022  
**Detection direction:** Access penetration tests  
**Owner:** Security  
**Status:** `RISK`  
**Related requirements:** FR-ENG-022  
**Related scenarios:** SCN-ENG-033  
**Related open decisions:** OQ-ENG-013

---

## RISK-ENG-013 — Consultation media in Portfolio

**Description:** Wrong class attachment.  
**Severity:** critical  
**Likelihood:** low  
**Affected modules:** MOD-ENG-015  
**Prevention direction:** Class validation  
**Detection direction:** Media QA  
**Owner:** Backend Lead  
**Status:** `RISK`  
**Related requirements:** FR-ENG-022  
**Related scenarios:** SCN-ENG-033  
**Related open decisions:** None

---

## RISK-ENG-014 — Evidence access ignores Case scope

**Description:** Overbroad internal access.  
**Severity:** critical  
**Likelihood:** low  
**Affected modules:** MOD-ENG-013  
**Prevention direction:** FR-ENG-012  
**Detection direction:** Case scope tests  
**Owner:** Security  
**Status:** `RISK`  
**Related requirements:** FR-ENG-012  
**Related scenarios:** SCN-ENG-016  
**Related open decisions:** None

---

## RISK-ENG-015 — Public API exposes internal model

**Description:** DB columns in JSON.  
**Severity:** high  
**Likelihood:** medium  
**Affected modules:** All API  
**Prevention direction:** DTO layer  
**Detection direction:** Contract review  
**Owner:** Backend Lead  
**Status:** `RISK`  
**Related requirements:** FR-ENG-008  
**Related scenarios:** SCN-ENG-025  
**Related open decisions:** None

---

## RISK-ENG-016 — Error responses leak sensitive info

**Description:** Stack traces to client.  
**Severity:** high  
**Likelihood:** low  
**Affected modules:** All API  
**Prevention direction:** FR-ENG-009  
**Detection direction:** Error response audit  
**Owner:** Security  
**Status:** `RISK`  
**Related requirements:** FR-ENG-009  
**Related scenarios:** SCN-ENG-025  
**Related open decisions:** OQ-ENG-004

---

## RISK-ENG-017 — Stale permission allows action

**Description:** Revoked role still works.  
**Severity:** critical  
**Likelihood:** low  
**Affected modules:** MOD-ENG-004  
**Prevention direction:** Permission refresh  
**Detection direction:** AuthZ tests  
**Owner:** Security  
**Status:** `RISK`  
**Related requirements:** FR-ENG-011  
**Related scenarios:** SCN-ENG-018  
**Related open decisions:** OQ-ENG-002

---

## RISK-ENG-018 — Provider scope leaks across Branches

**Description:** Reception sees all Branches.  
**Severity:** high  
**Likelihood:** low  
**Affected modules:** MOD-ENG-004  
**Prevention direction:** Scope enforcement  
**Detection direction:** Branch isolation tests  
**Owner:** Backend Lead  
**Status:** `RISK`  
**Related requirements:** FR-ENG-011  
**Related scenarios:** SCN-ENG-002  
**Related open decisions:** None

---

## RISK-ENG-019 — Floating-point money ambiguity

**Description:** Rounding errors.  
**Severity:** critical  
**Likelihood:** low  
**Affected modules:** MOD-ENG-010  
**Prevention direction:** FR-ENG-027  
**Detection direction:** Schema review  
**Owner:** Backend Lead  
**Status:** `RISK`  
**Related requirements:** FR-ENG-027  
**Related scenarios:** SCN-ENG-021  
**Related open decisions:** OQ-ENG-016

---

## RISK-ENG-020 — Timezone damages scheduling

**Description:** DST edge cases.  
**Severity:** high  
**Likelihood:** medium  
**Affected modules:** MOD-ENG-006  
**Prevention direction:** UTC+IANA contract  
**Detection direction:** Timezone test suite  
**Owner:** Backend Lead  
**Status:** `RISK`  
**Related requirements:** FR-ENG-026  
**Related scenarios:** SCN-ENG-021  
**Related open decisions:** None

---

## RISK-ENG-021 — Migration breaks mobile client

**Description:** Breaking API deploy.  
**Severity:** high  
**Likelihood:** medium  
**Affected modules:** API  
**Prevention direction:** FR-ENG-030  
**Detection direction:** Compatibility CI  
**Owner:** Mobile Lead  
**Status:** `RISK`  
**Related requirements:** FR-ENG-030  
**Related scenarios:** SCN-ENG-026  
**Related open decisions:** OQ-ENG-006

---

## RISK-ENG-022 — Seed bypasses governance

**Description:** Ad-hoc prod taxonomy.  
**Severity:** high  
**Likelihood:** low  
**Affected modules:** MOD-ENG-018  
**Prevention direction:** FR-ENG-029  
**Detection direction:** Deploy review  
**Owner:** Product  
**Status:** `RISK`  
**Related requirements:** FR-ENG-029  
**Related scenarios:** SCN-ENG-027  
**Related open decisions:** OQ-ENG-019

---

## RISK-ENG-023 — Provider SDK in core domain

**Description:** Vendor lock-in.  
**Severity:** high  
**Likelihood:** low  
**Affected modules:** MOD-ENG-017  
**Prevention direction:** Adapter boundary  
**Detection direction:** Code review  
**Owner:** Backend Lead  
**Status:** `RISK`  
**Related requirements:** FR-ENG-025  
**Related scenarios:** SCN-ENG-029  
**Related open decisions:** OQ-ENG-022

---

## RISK-ENG-024 — Payment failure inconsistent state

**Description:** Partial payment record.  
**Severity:** critical  
**Likelihood:** medium  
**Affected modules:** MOD-ENG-010  
**Prevention direction:** Transaction boundaries  
**Detection direction:** Payment tests  
**Owner:** Backend Lead  
**Status:** `RISK`  
**Related requirements:** FR-ENG-025  
**Related scenarios:** SCN-ENG-029  
**Related open decisions:** OQ-ENG-022

---

## RISK-ENG-025 — Host entitlement bridge excessive access

**Description:** Generic user sees ops APIs.  
**Severity:** critical  
**Likelihood:** low  
**Affected modules:** Host  
**Prevention direction:** FR-ENG-031  
**Detection direction:** Entitlement audit  
**Owner:** Security  
**Status:** `RISK`  
**Related requirements:** FR-ENG-031  
**Related scenarios:** SCN-ENG-004  
**Related open decisions:** OQ-ENG-003

---

## RISK-ENG-026 — Destructive archive removes required records

**Description:** Legal retention breach.  
**Severity:** critical  
**Likelihood:** low  
**Affected modules:** MOD-ENG-016  
**Prevention direction:** Retention policy  
**Detection direction:** Deletion audits  
**Owner:** Legal  
**Status:** `RISK`  
**Related requirements:** FR-ENG-028  
**Related scenarios:** SCN-ENG-031  
**Related open decisions:** OQ-ENG-025

---

## RISK-ENG-027 — Missing event correlation

**Description:** Incident investigation blocked.  
**Severity:** medium  
**Likelihood:** medium  
**Affected modules:** MOD-ENG-016  
**Prevention direction:** Correlation IDs  
**Detection direction:** Trace search  
**Owner:** DevOps  
**Status:** `RISK`  
**Related requirements:** FR-ENG-009  
**Related scenarios:** SCN-ENG-010  
**Related open decisions:** OQ-ENG-023

---

## RISK-ENG-028 — Job before valid transaction

**Description:** False notification.  
**Severity:** critical  
**Likelihood:** low  
**Affected modules:** Worker  
**Prevention direction:** Outbox after commit  
**Detection direction:** Ordering tests  
**Owner:** Backend Lead  
**Status:** `RISK`  
**Related requirements:** FR-ENG-019  
**Related scenarios:** SCN-ENG-010  
**Related open decisions:** None

---

## RISK-ENG-029 — API change without compatibility

**Description:** Client break.  
**Severity:** high  
**Likelihood:** medium  
**Affected modules:** API  
**Prevention direction:** FR-ENG-030  
**Detection direction:** OpenAPI gate  
**Owner:** Backend Lead  
**Status:** `RISK`  
**Related requirements:** FR-ENG-008  
**Related scenarios:** SCN-ENG-026  
**Related open decisions:** OQ-ENG-021

---

## RISK-ENG-030 — Upload bypasses purpose validation

**Description:** Arbitrary file upload.  
**Severity:** critical  
**Likelihood:** low  
**Affected modules:** MOD-ENG-015  
**Prevention direction:** FR-ENG-023  
**Detection direction:** Upload security tests  
**Owner:** Security  
**Status:** `RISK`  
**Related requirements:** FR-ENG-023  
**Related scenarios:** SCN-ENG-013  
**Related open decisions:** OQ-ENG-014

---

## RISK-ENG-031 — Booking before foundations

**Description:** Rework and bugs.  
**Severity:** high  
**Likelihood:** high  
**Affected modules:** Delivery  
**Prevention direction:** PH-ENG sequence  
**Detection direction:** Phase gate review  
**Owner:** Engineering Lead  
**Status:** `RISK`  
**Related requirements:** FR-ENG-032  
**Related scenarios:** SCN-ENG-007  
**Related open decisions:** None

---

