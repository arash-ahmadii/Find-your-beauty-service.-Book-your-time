# Documentation Index

**Project:** Find your beauty service. Book your time.  
**Parent README:** [../README.md](../README.md)

All technical documentation lives under `docs/`. Domains are numbered; **domain 16 is intentionally skipped** (analytics deferred).

---

## Start here

| Order | Document | Audience |
|------:|----------|----------|
| 1 | [00-governance/documentation-protocol.md](00-governance/documentation-protocol.md) | Everyone |
| 2 | [00-governance/decision-register.md](00-governance/decision-register.md) | Architects, leads |
| 3 | [01-technical-foundation/system-context.md](01-technical-foundation/system-context.md) | Engineers |
| 4 | Domain relevant to your role (see below) | Specialists |
| 5 | Domain **17** then **18** before implementation | Product + engineering |

---

## Foundation (00–06)

| Folder | Focus | Key files |
|--------|-------|-----------|
| [00-governance/](00-governance/) | Protocol, ADRs, open questions | `documentation-protocol.md`, `decision-register.md` |
| [01-technical-foundation/](01-technical-foundation/) | Stack, context, API/data baselines | `system-context.md`, `technology-baseline.md` |
| [02-architecture-decisions/](02-architecture-decisions/) | Future compatibility | `future-compatibility-boundaries.md` |
| [03-data-security-and-privacy/](03-data-security-and-privacy/) | Security baseline | `security-and-privacy-baseline.md` |
| [04-infrastructure-and-operations/](04-infrastructure-and-operations/) | Deploy, backup | `environment-and-deployment-baseline.md` |
| [05-integration-boundaries/](05-integration-boundaries/) | External adapters | `external-provider-adapter-policy.md` |
| [06-technical-risks-and-readiness/](06-technical-risks-and-readiness/) | Technical risks | `technical-risk-register.md`, readiness report |

---

## Product domains (07–15)

| # | Folder | Topic |
|---|--------|--------|
| 07 | [07-identity-organisation-and-provider-model/](07-identity-organisation-and-provider-model/) | Accounts, Provider org, roles |
| 08 | [08-map-search-and-discovery/](08-map-search-and-discovery/) | Map-first discovery, search |
| 09 | [09-service-catalogue-pricing-client-eligibility-and-consultation-model/](09-service-catalogue-pricing-client-eligibility-and-consultation-model/) | Services, pricing, consultation |
| 10 | [10-availability-booking-scheduling-cancellation-and-waitlist-model/](10-availability-booking-scheduling-cancellation-and-waitlist-model/) | Booking, waitlist, scheduling |
| 11 | [11-payments-booking-credit-refunds-provider-revenue-and-finance-boundaries/](11-payments-booking-credit-refunds-provider-revenue-and-finance-boundaries/) | Payments, booking credit |
| 12 | [12-customer-experience-notifications-reviews-complaints-and-retention-model/](12-customer-experience-notifications-reviews-complaints-and-retention-model/) | CX, notifications, reviews |
| 13 | [13-provider-operating-system-team-workflows-and-daily-operations-model/](13-provider-operating-system-team-workflows-and-daily-operations-model/) | Provider daily ops |
| 14 | [14-platform-operations-module-inside-existing-nextjs-website/](14-platform-operations-module-inside-existing-nextjs-website/) | Internal Next.js ops module |
| 15 | [15-trust-safety-privacy-abuse-prevention-and-platform-governance-model/](15-trust-safety-privacy-abuse-prevention-and-platform-governance-model/) | Trust, safety, governance |

Each domain folder typically contains:

- `README.md` (where present)  
- Concept / model markdown files  
- `functional-requirements-catalog.md`  
- `scenario-and-acceptance-catalog.md`  
- `*-open-decisions.md`  
- `*-risk-register.md`  
- `*-traceability-map.csv`  
- `*-readiness-report.md`  

---

## Product IA and engineering (17–18)

| # | Folder | Topic |
|---|--------|--------|
| 17 | [17-product-information-architecture-ux-flows-and-cross-app-design-foundation/](17-product-information-architecture-ux-flows-and-cross-app-design-foundation/) | Tabs, screens, journeys, states — **not visual design** |
| 18 | [18-engineering-implementation-blueprint/](18-engineering-implementation-blueprint/) | Modules, entities, API ops, events — **not code or SQL** |

**Readiness entry points:**

- [17-.../information-architecture-readiness-report.md](17-product-information-architecture-ux-flows-and-cross-app-design-foundation/information-architecture-readiness-report.md)  
- [18-.../engineering-blueprint-readiness-report.md](18-engineering-implementation-blueprint/engineering-blueprint-readiness-report.md)  

---

## Reading paths by role

### Product / UX

1. Domain 17 (full folder)  
2. Domains 08, 10, 12 (discovery, booking, CX)  
3. Domain 17 open decisions before visual design  

### iOS (Customer + Provider)

1. Domain 17 screen atlas and client boundaries  
2. Domain 18 cross-client integration and API operation groups  
3. Domains 10, 12 for booking and notification behaviour  

### Backend

1. Domains 01, 05, 06  
2. Domain 18 (full folder)  
3. Product domains 07–11 for business rules  

### Internal ops / Next.js

1. Domain 14  
2. Domain 15  
3. Domain 17 Host module UX boundary  

---

## ID conventions (cross-domain)

| Prefix | Meaning |
|--------|---------|
| `ADR-*` | Architecture decision |
| `FR-*` | Functional requirement (per-domain prefix, e.g. `FR-ENG-`, `FR-IAUX-`) |
| `SCN-*` | Acceptance scenario |
| `OQ-*` | Open decision |
| `RISK-*` | Risk |
| `MOD-ENG-*` | Logical backend module (Domain 18) |
| `ENT-ENG-*` | Logical entity (Domain 18) |
| `SURF-*` | Product surface (Domain 17) |

---

## Not in this repository

| Item | Status |
|------|--------|
| Domain 16 (Analytics) | `FUTURE_PHASE` — folder not created |
| Domain 19 (QA / release / monitoring) | Recommended next — not created |
| Source code, SQL, OpenAPI files | Out of scope |

---

## Reference

- [../reference/legacy-product-memory/](../reference/legacy-product-memory/) — legacy context only  
- [../WHAT-WAS-BUILT.md](../WHAT-WAS-BUILT.md) — full inventory  
- [../HOW-TO-CONTINUE.md](../HOW-TO-CONTINUE.md) — continuation guide  
