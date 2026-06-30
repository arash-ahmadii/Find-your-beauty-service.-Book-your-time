# Service Catalogue, Pricing, Client Eligibility and Consultation Model

**Status:** `DECIDED` — product domain documentation  
**Domain ID:** `09-service-catalogue-pricing-client-eligibility-and-consultation-model`

## Purpose

This domain defines how beauty services are **classified**, **governed**, **configured**, **priced**, **made bookable**, and how **structured consultation** works when direct booking is not appropriate.

It is the authoritative product reference for the service catalogue layer that connects provider operations to customer discovery and future booking.

**This is not a database schema, API contract, UI design, booking-engine specification, or payment implementation document.**

## Core Concept Relationships

```
Platform Service Taxonomy (platform-controlled)
  └── Service Category (broad grouping)
        └── Service Template (standard concept + rules)
              └── Provider Service Offering (provider/branch configured)
                    └── Professional Capability (who can deliver where)
                          └── Bookable Service Option (customer-facing when all conditions valid)
```

| Concept | Role |
|---------|------|
| **Platform Service Taxonomy** | Platform-controlled hierarchy for discovery, search, reporting, governance |
| **Service Category** | Broad grouping (hair, nails, makeup, etc.) |
| **Service Template** | Platform-defined standard service with rules |
| **Provider Service Offering** | Service actually offered by organisation/branch |
| **Professional Capability** | Which professional delivers which offering in which branch |
| **Bookable Service Option** | Customer-facing option bookable only when all validity conditions met |

**Client eligibility** is separate from Service Category — it is policy context on offerings, not a taxonomy substitute.

## Connection to Other Domains

| Domain | Relationship |
|--------|--------------|
| [07 — Identity, Organisation and Provider](../07-identity-organisation-and-provider-model/) | Branch/professional scope; child appointment recipient; provider Published state |
| [08 — Map, Search and Discovery](../08-map-search-and-discovery/) | Searchable taxonomy, price display, eligibility filters, consultation-required labels |
| **10 — Availability, Booking** (next) | Slot validity source of truth; duration input; consultation-to-booking conversion |
| **Payments / Finance** (future) | Deposits, refunds, settlement — out of scope here |
| Technical foundation | [ADR-020](../00-governance/decision-register.md#adr-020--postgresql-search-stack-for-v1-no-external-search-engine) — searchable catalogue indexing |

## What This Domain Defines

| Topic | Document |
|-------|----------|
| Platform taxonomy and governance | [platform-service-taxonomy-and-governance-model.md](platform-service-taxonomy-and-governance-model.md) |
| Templates, offerings, bookable options | [service-template-provider-offering-and-bookable-option-model.md](service-template-provider-offering-and-bookable-option-model.md) |
| Provider/branch/professional configuration | [provider-branch-professional-service-configuration-model.md](provider-branch-professional-service-configuration-model.md) |
| Client eligibility | [client-eligibility-and-age-sensitive-service-policy.md](client-eligibility-and-age-sensitive-service-policy.md) |
| Pricing and duration | [pricing-duration-and-price-transparency-model.md](pricing-duration-and-price-transparency-model.md) |
| Booking modes | [booking-mode-and-service-availability-policy.md](booking-mode-and-service-availability-policy.md) |
| Structured consultation | [structured-consultation-and-private-media-model.md](structured-consultation-and-private-media-model.md) |
| Add-ons and packages | [add-ons-packages-and-service-composition-model.md](add-ons-packages-and-service-composition-model.md) |
| Portfolio context | [service-portfolio-context-and-public-visibility-policy.md](service-portfolio-context-and-public-visibility-policy.md) |
| State machines | [service-lifecycle-and-state-atlas.md](service-lifecycle-and-state-atlas.md) |
| Requirements | [functional-requirements-catalog.md](functional-requirements-catalog.md) |
| Scenarios | [scenario-and-acceptance-catalog.md](scenario-and-acceptance-catalog.md) |
| Open decisions | [service-catalogue-open-decisions.md](service-catalogue-open-decisions.md) |
| Risks | [service-catalogue-risk-register.md](service-catalogue-risk-register.md) |
| Traceability | [service-catalogue-traceability-map.csv](service-catalogue-traceability-map.csv) |
| Readiness | [service-catalogue-readiness-report.md](service-catalogue-readiness-report.md) |

## What This Domain Intentionally Does Not Define

| Excluded | Owner |
|----------|-------|
| Availability slot calculation, buffers, turnaround | Domain 10 |
| Booking hold, confirmation, cancellation mechanics | Domain 10 |
| Payment, deposit, refund, credit, settlement | Payments domain |
| Database schema, API routes | Implementation phase |
| UI layouts and screens | Design phase |
| Exact initial category list (names) | `OPEN_DECISION` |
| Medical diagnosis or treatment suitability guarantees | `OUT_OF_SCOPE` |
| Platform price estimation | `OUT_OF_SCOPE` V1 |
| Free chat consultation | `OUT_OF_SCOPE` V1 |
| Multi-professional / cross-branch packages | `OUT_OF_SCOPE` V1 |

## How to Use This Folder

**Product designers** — Use booking modes, price transparency rules, and consultation workflow before UX design.

**Backend engineers** — Use FRs and state machines to design service-catalogue module boundaries without inferring schema from prose.

**iOS engineers** — Use customer-facing disclosure checklist and eligibility rules for Customer/Provider app flows.

**Operations** — Use taxonomy governance and consultation audit requirements for console workflows.

**QA** — SCN-SVC-001–030 are acceptance criteria.

## Decision Status Summary

| Area | Status |
|------|--------|
| Platform-controlled taxonomy | `DECIDED` |
| No provider top-level categories | `DECIDED` |
| Custom offerings under approved template | `DECIDED` |
| Client eligibility ≠ category | `DECIDED` |
| V1 price models (4 types) | `DECIDED` |
| V1 booking modes (3 types) | `DECIDED` |
| Structured consultation (not chat) | `DECIDED` |
| Simple add-ons; limited packages | `DECIDED` |
| Historical snapshot on booking | `DECIDED` |
| Exact initial taxonomy list | `OPEN_DECISION` |
| Consultation expiration/SLA | `OPEN_DECISION` |
| Age-band policy | `OPEN_DECISION` |

## Key Distinctions

| Must not conflate | With |
|-------------------|------|
| Service Category | Client eligibility |
| Service Category | Provider type |
| Provider Service Offering | Bookable Service Option |
| Visible service | Bookable service |
| Portfolio image | Proof of current bookability |
| Consultation Required price model | Instant bookable price |
| Consultation media | Public portfolio |
