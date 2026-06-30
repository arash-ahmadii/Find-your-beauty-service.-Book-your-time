# Service Catalogue Readiness Report

**Status:** `DECIDED` — domain documentation complete  
**Domain:** `09-service-catalogue-pricing-client-eligibility-and-consultation-model`  
**Related:** [Domain 07 Readiness](../07-identity-organisation-and-provider-model/identity-organisation-readiness-report.md) | [Domain 08 Readiness](../08-map-search-and-discovery/map-search-readiness-report.md)

---

## Executive Summary

The **Service Catalogue, Pricing, Client Eligibility and Consultation Model** product domain is documented in technology-neutral, implementation-ready language. Platform-controlled taxonomy, service templates, provider offerings, professional capability, bookable service option validity, V1 price and booking modes, structured consultation, simple add-ons, limited packages, client eligibility separation, portfolio boundaries, and historical booking snapshots are defined. Exact initial taxonomy content, consultation SLA/expiration, age-band policy, and consultation media consent remain open.

---

## Documentation Totals

| Metric | Count |
|--------|-------|
| Concept documents | 10 |
| Supporting catalogs and policies | 6 |
| **Core concepts (traceability)** | **25** |
| Functional requirements (FR-SVC) | **30** |
| Business scenarios (SCN-SVC) | **30** |
| State machines (SM-SVC) | **11** |
| Open decisions (OQ-SVC) | **25** |
| Domain risks (RISK-SVC) | **21** |
| Traceability map rows | **25** |

---

## Confirmed Decisions Ready to Guide Implementation

| Area | Decision |
|------|----------|
| Platform-controlled canonical taxonomy | `DECIDED` |
| No provider top-level marketplace categories | `DECIDED` |
| Custom offerings only under approved template | `DECIDED` |
| Platform Taxonomy → Category → Template → Offering → Capability → Bookable Option | `DECIDED` |
| Client eligibility separate from Service Category | `DECIDED` |
| Eligibility values: women, men, children, mixed | `DECIDED` |
| V1 price models: Fixed, Starting From, Consultation Required, Package | `DECIDED` |
| No platform price estimation V1 | `DECIDED` |
| Duration disclosure before direct booking | `DECIDED` |
| V1 booking modes: Instant, Consultation Required, Temporarily Unavailable | `DECIDED` |
| No generic Request Only mode V1 | `OUT_OF_SCOPE` |
| Structured consultation (not free chat) | `DECIDED` |
| Consultation private media separation | `DECIDED` |
| Simple add-ons with parent compatibility | `DECIDED` |
| Packages: one professional, one branch V1 | `DECIDED` |
| No multi-professional or cross-branch packages V1 | `OUT_OF_SCOPE` |
| Portfolio does not imply bookability | `DECIDED` |
| Historical booking snapshot for service/price/duration | `DECIDED` |
| Taxonomy retirement without deleting history | `DECIDED` |
| Branch and professional configuration overrides | `DECIDED` |
| Future booking engine = slot validity source of truth | `DECIDED` |

---

## Blockers Before Implementation

| Blocker | Open Decision | Impact |
|---------|---------------|--------|
| Initial taxonomy content | OQ-SVC-001 | Cannot seed categories/templates for launch |
| Consultation image consent | OQ-SVC-018 | Cannot launch consultation image upload |
| Age-band policy for children | OQ-SVC-005 | Cannot finalise child-service eligibility |
| Consultation proposal expiration | OQ-SVC-013 | Cannot implement conversion timing rules |
| Consultation response SLA | OQ-SVC-012 | Cannot define provider obligations |

---

## Non-Blocking Decisions That May Wait

| Topic | Open Decision | Notes |
|-------|---------------|-------|
| Template governance workflow detail | OQ-SVC-002 | Architecture sufficient; ops playbook can follow |
| Display-name moderation rules | OQ-SVC-004, OQ-SVC-024 | Can ship with basic validation |
| Buffer/turnaround duration | OQ-SVC-008 | Owned by Domain 10 |
| Package discount limits | OQ-SVC-011 | Provider-defined within simple rules |
| Add-on count limits | OQ-SVC-025 | Can default conservatively |
| Pause reason policy | OQ-SVC-020 | Optional field acceptable in alpha |
| Portfolio moderation detail | OQ-SVC-022 | Future Trust domain |
| Category retirement migration | OQ-SVC-023 | Required before first retirement event |

---

## High-Risk Areas Requiring Product-Owner Attention

| Risk | ID | Action |
|------|-----|--------|
| Consultation images exposed publicly | RISK-SVC-010 | Resolve OQ-SVC-017, OQ-SVC-018; security review |
| Misleading price display | RISK-SVC-005 | Enforce FR-SVC-009/010/030 with Domain 08 |
| Consultation service appears instant bookable | RISK-SVC-008 | Enforce FR-SVC-015 in all surfaces |
| Unaccepted consultation converted to booking | RISK-SVC-012 | Acceptance gate tests |
| Historical context loss on taxonomy change | RISK-SVC-019 | Snapshot model in Domain 10 integration |
| Client eligibility mismatch | RISK-SVC-016 | Legal review + OQ-SVC-005/006 |
| Multi-professional package scope creep | RISK-SVC-015 | Hard validation FR-SVC-025 |

---

## Sufficiently Documented to Proceed

| Next Step | Readiness |
|-----------|-----------|
| Service catalogue module product spec | Ready |
| Provider service configuration product spec | Ready |
| Consultation workflow product spec (non-API) | Ready |
| Price transparency rules for Discovery integration | Ready |
| QA acceptance catalogue for service domain | Ready |
| Domain 10 Availability and Booking dependency mapping | Ready to start |

**Upstream dependencies satisfied:** Domain 07 (provider/branch/professional/recipient) and Domain 08 (discovery surfaces) provide integration boundaries referenced throughout this domain.

---

## What Must Not Be Implemented Yet

| Item | Reason |
|------|--------|
| Database schema for services | Documentation-only phase |
| API endpoints | Out of scope |
| Availability slot engine | Domain 10 |
| Payment/deposit/refund logic | Finance domain |
| Platform price estimation | `OUT_OF_SCOPE` V1 |
| Free chat consultation | `OUT_OF_SCOPE` V1 |
| Multi-professional packages | `OUT_OF_SCOPE` V1 |
| Cross-branch packages | `OUT_OF_SCOPE` V1 |
| Complex conditional add-on engine | `OUT_OF_SCOPE` V1 |
| Public consultation/before-after images | `OUT_OF_SCOPE` V1 |
| Exact taxonomy seed data | OQ-SVC-001 blocker |

---

## Recommended Next Product Documentation Domain

**`10 — Availability, Booking, Scheduling, Cancellation and Waitlist Model`**

Domain 10 must define slot validity (source of truth referenced throughout Domain 09), buffer/turnaround (OQ-SVC-008), consultation-to-booking handoff mechanics, hold/confirm/cancel flows, and price-change interaction with confirmed bookings (OQ-SVC-010).

---

## Quality Check Confirmation

| Check | Result |
|-------|--------|
| Taxonomy, Template, Offering, Capability, Bookable Option distinct | Pass |
| Client Eligibility separate from Category | Pass |
| No uncontrolled provider categories | Pass |
| Visible ≠ bookable | Pass |
| No invented price | Pass |
| Variable price not shown as fixed | Pass |
| Consultation Required blocks direct booking | Pass |
| No free chat consultation V1 | Pass |
| Consultation media not public | Pass |
| No multi-professional packages V1 | Pass |
| No cross-branch packages V1 | Pass |
| Add-ons respect validity | Pass |
| Portfolio ≠ bookability | Pass |
| Historical snapshots preserved | Pass |
| Requirements technology-neutral | Pass |
| Critical concepts traceable | Pass |
| Only requested files created | Pass |

---

## Compliance Confirmation

| Item | Status |
|------|--------|
| No source code created | Confirmed |
| No database schema created | Confirmed |
| No API endpoints created | Confirmed |
| No UI designs created | Confirmed |
| No infrastructure configured | Confirmed |
| No payment provider selected | Confirmed |
| No legal policy selected | Confirmed |
| No existing documentation outside `docs/09-service-catalogue-pricing-client-eligibility-and-consultation-model/` modified | Confirmed |
| No legacy implementation treated as automatic future requirement | Confirmed |
| NestJS not initialised | Confirmed |
| No iOS/SwiftUI projects created | Confirmed |
| No Docker files created | Confirmed |

---

## Document Index

| File | Purpose |
|------|---------|
| [README.md](README.md) | Domain overview |
| [platform-service-taxonomy-and-governance-model.md](platform-service-taxonomy-and-governance-model.md) | Taxonomy governance |
| [service-template-provider-offering-and-bookable-option-model.md](service-template-provider-offering-and-bookable-option-model.md) | Core service concepts |
| [provider-branch-professional-service-configuration-model.md](provider-branch-professional-service-configuration-model.md) | Configuration hierarchy |
| [client-eligibility-and-age-sensitive-service-policy.md](client-eligibility-and-age-sensitive-service-policy.md) | Eligibility policy |
| [pricing-duration-and-price-transparency-model.md](pricing-duration-and-price-transparency-model.md) | Price and duration |
| [booking-mode-and-service-availability-policy.md](booking-mode-and-service-availability-policy.md) | Booking modes |
| [structured-consultation-and-private-media-model.md](structured-consultation-and-private-media-model.md) | Consultation workflow |
| [add-ons-packages-and-service-composition-model.md](add-ons-packages-and-service-composition-model.md) | Composition rules |
| [service-portfolio-context-and-public-visibility-policy.md](service-portfolio-context-and-public-visibility-policy.md) | Portfolio boundaries |
| [service-lifecycle-and-state-atlas.md](service-lifecycle-and-state-atlas.md) | State machines |
| [functional-requirements-catalog.md](functional-requirements-catalog.md) | FR-SVC-001–030 |
| [scenario-and-acceptance-catalog.md](scenario-and-acceptance-catalog.md) | SCN-SVC-001–030 |
| [service-catalogue-open-decisions.md](service-catalogue-open-decisions.md) | OQ-SVC-001–025 |
| [service-catalogue-risk-register.md](service-catalogue-risk-register.md) | RISK-SVC-001–021 |
| [service-catalogue-traceability-map.csv](service-catalogue-traceability-map.csv) | Concept traceability |
| [service-catalogue-readiness-report.md](service-catalogue-readiness-report.md) | This report |
