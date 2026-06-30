# Engineering Blueprint Open Decisions

**Status:** `OPEN_DECISION` (register)  
**ID Prefix:** `OQ-ENG-`  
**Domain:** `18-engineering-implementation-blueprint`

---

## OQ-ENG-001 — Exact authentication mechanism

**Why it matters:** Blocks secure API design.  
**Affected modules:** MOD-ENG-001  
**Implementation blocking level:** BLOCKER  
**Decision owner:** Security  
**Information required:** Identity architecture review  
**Status:** `OPEN_DECISION`  
**Related requirements:** FR-ENG-010  
**Related scenarios:** SCN-ENG-004  
**Related risks:** RISK-ENG-025

---

## OQ-ENG-002 — Exact access-token and session model

**Why it matters:** Client and Host integration.  
**Affected modules:** MOD-ENG-001  
**Implementation blocking level:** BLOCKER  
**Decision owner:** Security  
**Information required:** Token lifetime policy  
**Status:** `OPEN_DECISION`  
**Related requirements:** FR-ENG-010  
**Related scenarios:** SCN-ENG-001  
**Related risks:** RISK-ENG-025

---

## OQ-ENG-003 — Exact existing Next.js Host Application session bridge

**Why it matters:** Ops module integration.  
**Affected modules:** MOD-ENG-001; MOD-ENG-014  
**Implementation blocking level:** BLOCKER  
**Decision owner:** Platform Engineering  
**Information required:** Host auth audit  
**Status:** `OPEN_DECISION`  
**Related requirements:** FR-ENG-031  
**Related scenarios:** SCN-ENG-003  
**Related risks:** RISK-ENG-025

---

## OQ-ENG-004 — Exact API error-code catalogue

**Why it matters:** Client recovery consistency.  
**Affected modules:** All API  
**Implementation blocking level:** non-blocking  
**Decision owner:** Backend Lead  
**Information required:** Error taxonomy workshop  
**Status:** `OPEN_DECISION`  
**Related requirements:** FR-ENG-009  
**Related scenarios:** SCN-ENG-025  
**Related risks:** RISK-ENG-016

---

## OQ-ENG-005 — Exact idempotency-key format and retention duration

**Why it matters:** Duplicate command prevention.  
**Affected modules:** MOD-ENG-016  
**Implementation blocking level:** BLOCKER  
**Decision owner:** Backend Lead  
**Information required:** Client retry patterns  
**Status:** `OPEN_DECISION`  
**Related requirements:** FR-ENG-013  
**Related scenarios:** SCN-ENG-005  
**Related risks:** RISK-ENG-008

---

## OQ-ENG-006 — Exact API deprecation policy

**Why it matters:** Release coordination.  
**Affected modules:** All API  
**Implementation blocking level:** non-blocking  
**Decision owner:** Product  
**Information required:** Mobile release cadence  
**Status:** `OPEN_DECISION`  
**Related requirements:** FR-ENG-030  
**Related scenarios:** SCN-ENG-026  
**Related risks:** RISK-ENG-029

---

## OQ-ENG-007 — Exact Booking transaction isolation and conflict-constraint strategy

**Why it matters:** Double-booking prevention.  
**Affected modules:** MOD-ENG-008  
**Implementation blocking level:** BLOCKER  
**Decision owner:** Backend Lead  
**Information required:** Schedule logical model  
**Status:** `OPEN_DECISION`  
**Related requirements:** FR-ENG-016  
**Related scenarios:** SCN-ENG-007  
**Related risks:** RISK-ENG-006

---

## OQ-ENG-008 — Exact database row-lock and retry strategy

**Why it matters:** Concurrency tuning.  
**Affected modules:** MOD-ENG-008  
**Implementation blocking level:** BLOCKER  
**Decision owner:** Backend Lead  
**Information required:** Load testing plan  
**Status:** `OPEN_DECISION`  
**Related requirements:** FR-ENG-016  
**Related scenarios:** SCN-ENG-007  
**Related risks:** RISK-ENG-006

---

## OQ-ENG-009 — Exact retry and dead-letter policy

**Why it matters:** Worker reliability.  
**Affected modules:** MOD-ENG-016  
**Implementation blocking level:** non-blocking  
**Decision owner:** Backend Lead  
**Information required:** SLO targets  
**Status:** `OPEN_DECISION`  
**Related requirements:** FR-ENG-020  
**Related scenarios:** SCN-ENG-011  
**Related risks:** RISK-ENG-010

---

## OQ-ENG-010 — Exact Outbox polling or delivery mechanism

**Why it matters:** Async pipeline.  
**Affected modules:** MOD-ENG-016  
**Implementation blocking level:** non-blocking  
**Decision owner:** Backend Lead  
**Information required:** Infra preferences  
**Status:** `OPEN_DECISION`  
**Related requirements:** FR-ENG-019  
**Related scenarios:** SCN-ENG-035  
**Related risks:** RISK-ENG-009

---

## OQ-ENG-011 — Exact Worker queue names and concurrency settings

**Why it matters:** Operations tuning.  
**Affected modules:** MOD-ENG-016  
**Implementation blocking level:** non-blocking  
**Decision owner:** DevOps  
**Information required:** Capacity plan  
**Status:** `OPEN_DECISION`  
**Related requirements:** FR-ENG-020  
**Related scenarios:** SCN-ENG-011  
**Related risks:** 

---

## OQ-ENG-012 — Exact public API pagination standard

**Why it matters:** Large list APIs.  
**Affected modules:** All query APIs  
**Implementation blocking level:** non-blocking  
**Decision owner:** Backend Lead  
**Information required:** Client UX needs  
**Status:** `OPEN_DECISION`  
**Related requirements:** FR-ENG-007  
**Related scenarios:** SCN-ENG-001  
**Related risks:** 

---

## OQ-ENG-013 — Exact private-download token lifetime

**Why it matters:** Media security.  
**Affected modules:** MOD-ENG-015  
**Implementation blocking level:** non-blocking  
**Decision owner:** Security  
**Information required:** Access pattern review  
**Status:** `OPEN_DECISION`  
**Related requirements:** FR-ENG-024  
**Related scenarios:** SCN-ENG-014  
**Related risks:** RISK-ENG-012

---

## OQ-ENG-014 — Exact media malware-scanning solution

**Why it matters:** Activation gate for untrusted upload.  
**Affected modules:** MOD-ENG-015  
**Implementation blocking level:** BLOCKER  
**Decision owner:** Security  
**Information required:** Vendor shortlist  
**Status:** `OPEN_DECISION`  
**Related requirements:** FR-ENG-023  
**Related scenarios:** SCN-ENG-013  
**Related risks:** RISK-ENG-030

---

## OQ-ENG-015 — Exact media transformation pipeline

**Why it matters:** Portfolio processing.  
**Affected modules:** MOD-ENG-015  
**Implementation blocking level:** non-blocking  
**Decision owner:** Engineering  
**Information required:** Media requirements  
**Status:** `OPEN_DECISION`  
**Related requirements:** FR-ENG-022  
**Related scenarios:** SCN-ENG-015  
**Related risks:** 

---

## OQ-ENG-016 — Exact canonical Iran money storage and display unit

**Why it matters:** Financial consistency.  
**Affected modules:** MOD-ENG-010  
**Implementation blocking level:** BLOCKER  
**Decision owner:** Product; Finance  
**Information required:** Domain 11 alignment  
**Status:** `OPEN_DECISION`  
**Related requirements:** FR-ENG-027  
**Related scenarios:** SCN-ENG-021  
**Related risks:** RISK-ENG-019

---

## OQ-ENG-017 — Exact currency conversion and rounding policy

**Why it matters:** Pricing display.  
**Affected modules:** MOD-ENG-010  
**Implementation blocking level:** non-blocking  
**Decision owner:** Product  
**Information required:** Finance rules  
**Status:** `OPEN_DECISION`  
**Related requirements:** FR-ENG-027  
**Related scenarios:** SCN-ENG-022  
**Related risks:** 

---

## OQ-ENG-018 — Exact migration framework

**Why it matters:** Schema evolution.  
**Affected modules:** All persistence  
**Implementation blocking level:** BLOCKER  
**Decision owner:** Backend Lead  
**Information required:** NestJS/TypeORM choice  
**Status:** `OPEN_DECISION`  
**Related requirements:** FR-ENG-028  
**Related scenarios:** SCN-ENG-027  
**Related risks:** RISK-ENG-021

---

## OQ-ENG-019 — Exact seed-execution mechanism

**Why it matters:** Reference data deploy.  
**Affected modules:** MOD-ENG-018  
**Implementation blocking level:** non-blocking  
**Decision owner:** Backend Lead  
**Information required:** CI/CD design  
**Status:** `OPEN_DECISION`  
**Related requirements:** FR-ENG-029  
**Related scenarios:** SCN-ENG-027  
**Related risks:** RISK-ENG-022

---

## OQ-ENG-020 — Exact migration rollback and recovery policy

**Why it matters:** Destructive changes.  
**Affected modules:** All persistence  
**Implementation blocking level:** non-blocking  
**Decision owner:** DevOps  
**Information required:** DR plan  
**Status:** `OPEN_DECISION`  
**Related requirements:** FR-ENG-028  
**Related scenarios:** SCN-ENG-028  
**Related risks:** 

---

## OQ-ENG-021 — Exact OpenAPI validation and compatibility gate

**Why it matters:** Contract safety.  
**Affected modules:** All API  
**Implementation blocking level:** non-blocking  
**Decision owner:** Backend Lead  
**Information required:** CI pipeline  
**Status:** `OPEN_DECISION`  
**Related requirements:** FR-ENG-008  
**Related scenarios:** SCN-ENG-026  
**Related risks:** RISK-ENG-029

---

## OQ-ENG-022 — Exact external provider selection

**Why it matters:** Adapter implementation.  
**Affected modules:** MOD-ENG-017  
**Implementation blocking level:** BLOCKER  
**Decision owner:** Product; Engineering  
**Information required:** Vendor evaluation  
**Status:** `OPEN_DECISION`  
**Related requirements:** FR-ENG-025  
**Related scenarios:** SCN-ENG-029  
**Related risks:** RISK-ENG-023

---

## OQ-ENG-023 — Exact operational monitoring and tracing implementation

**Why it matters:** Incident response.  
**Affected modules:** All runtime  
**Implementation blocking level:** non-blocking  
**Decision owner:** DevOps  
**Information required:** Observability stack  
**Status:** `OPEN_DECISION`  
**Related requirements:** FR-ENG-002  
**Related scenarios:** SCN-ENG-032  
**Related risks:** 

---

## OQ-ENG-024 — Exact identifier format (UUID vs ULID etc.)

**Why it matters:** Cross-system references.  
**Affected modules:** All modules  
**Implementation blocking level:** non-blocking  
**Decision owner:** Backend Lead  
**Information required:** Interoperability needs  
**Status:** `OPEN_DECISION`  
**Related requirements:** FR-ENG-010  
**Related scenarios:**   
**Related risks:** 

---

## OQ-ENG-025 — Exact data retention schedule requiring legal review

**Why it matters:** Deletion and archive.  
**Affected modules:** MOD-ENG-016; trust modules  
**Implementation blocking level:** BLOCKER  
**Decision owner:** Legal; Product  
**Information required:** Legal review  
**Status:** `OPEN_DECISION`  
**Related requirements:** FR-ENG-028  
**Related scenarios:** SCN-ENG-031  
**Related risks:** RISK-ENG-026

---

