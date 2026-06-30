# Find your beauty service. Book your time.

**Persian tagline:** خدمت زیبایی‌ات را پیدا کن. زمانت را رزرو کن.

[![Documentation only](https://img.shields.io/badge/status-documentation--only-blue)]()
[![Market: Iran](https://img.shields.io/badge/market-Iran-green)]()
[![Language: Persian-first](https://img.shields.io/badge/product-Persian--first-orange)]()

---

## What this repository is

This is a **complete technical and product documentation blueprint** for a **location-first beauty-services marketplace** built for **Iran** (Persian-first, Jalali dates, branch-based providers).

It describes a full platform that was **designed in depth but not implemented**:

- No production backend code  
- No database schema or migrations  
- No API implementation or OpenAPI files  
- No iOS or Next.js application code  

What you get instead is a **heavy, structured specification** — architecture decisions, domain models, functional requirements, acceptance scenarios, risks, open questions, traceability maps, and implementation blueprints — so another team can build the product without reinventing core marketplace rules.

**Suggested GitHub repository name:** `find-your-beauty-service-book-your-time`  
**Technical codename (legacy in some docs):** `beauty-marketplace-platform`

---

## The product (in one paragraph)

Customers discover salons and beauty professionals on a **map-first** experience, book instantly or via **consultation**, and manage life through a Persian **action-first hub** (`من`). Providers run daily operations in one **role-adaptive app** (Today, Calendar, Business, Account). Internal staff use a **bounded operations module** inside an existing **Next.js host website** — not a separate admin product. All business logic is owned by a **Core Backend modular monolith** (API + Worker, PostgreSQL, Redis, outbox pattern).

---

## System surfaces (planned, not built)

| Surface | Role | Status in this repo |
|---------|------|---------------------|
| **Customer iPhone App** | Discovery, booking, `من` hub, account | Documented only |
| **Provider iPhone App** | Operations, setup, team, calendar | Documented only |
| **Core Backend API** | Source of truth for all rules | Blueprint only |
| **Background Worker** | Outbox, reminders, expiry, notifications | Blueprint only |
| **Existing Next.js Host + Ops Module** | Internal governance, cases, verification | Documented only |

---

## What is inside (scale)

| Metric | Approximate count |
|--------|------------------:|
| Documentation domains | 17 (00–15, 17–18; domain 16 deferred) |
| Markdown files | 200+ |
| Traceability CSV files | 11 |
| Functional requirements (`FR-*`) | 395+ |
| Acceptance scenarios (`SCN-*`) | 360+ |
| Architecture decision records | 20+ |
| Documented product surfaces (Domain 17) | 50 |
| Logical backend modules (Domain 18) | 18 |
| Logical entities (Domain 18) | 55 |

---

## Documentation map

Start here:

| Document | Purpose |
|----------|---------|
| [**docs/README.md**](docs/README.md) | Full domain index and reading order |
| [**WHAT-WAS-BUILT.md**](WHAT-WAS-BUILT.md) | Inventory of everything documented so far |
| [**HOW-TO-CONTINUE.md**](HOW-TO-CONTINUE.md) | How to pick up implementation or extend docs |
| [**ABOUT-fa.md**](ABOUT-fa.md) | Persian overview for readers |
| [Documentation Protocol](docs/00-governance/documentation-protocol.md) | Status labels, IDs, change rules |
| [Decision Register](docs/00-governance/decision-register.md) | Platform ADRs |
| [Open Questions](docs/00-governance/open-questions.md) | Unresolved technical decisions |

### Domain folders (product → engineering)

| # | Folder | Topic |
|---|--------|--------|
| 00 | `docs/00-governance/` | Protocol, decisions, open questions |
| 01 | `docs/01-technical-foundation/` | Stack, system context, API/data baselines |
| 02–06 | `docs/02-*` … `06-*` | ADRs, security, infra, integration, risks |
| 07 | `docs/07-identity-organisation-and-provider-model/` | Accounts, roles, Provider org |
| 08 | `docs/08-map-search-and-discovery/` | Map, search, filters |
| 09 | `docs/09-service-catalogue-*` | Services, pricing, consultation |
| 10 | `docs/10-availability-booking-*` | Booking, waitlist, scheduling |
| 11 | `docs/11-payments-*` | Payments, booking credit, refunds |
| 12 | `docs/12-customer-experience-*` | Notifications, reviews, retention |
| 13 | `docs/13-provider-operating-system-*` | Provider daily ops |
| 14 | `docs/14-platform-operations-module-*` | Next.js internal ops module |
| 15 | `docs/15-trust-safety-*` | Trust, safety, privacy, governance |
| — | *(16 analytics — intentionally not created)* | `FUTURE_PHASE` |
| 17 | `docs/17-product-information-architecture-*` | IA, UX flows, cross-app design |
| 18 | `docs/18-engineering-implementation-blueprint/` | Data model, API contracts, events, permissions |

Each product domain (07–18) typically includes: concept docs, `functional-requirements-catalog.md`, `scenario-and-acceptance-catalog.md`, open decisions, risk register, traceability CSV, and readiness report.

---

## Key product decisions (already documented)

- Customer app: **exactly three tabs** — `من`, `خدمات`, `حساب کاربری` (map inside `خدمات`, not a separate tab)
- Provider app: **one shared app**, role-adaptive (Today / Calendar / Business / Account)
- **Setup Mode** vs **Live Operations** for provider onboarding
- **Atomic booking confirmation** with availability revalidation and price/duration snapshots
- **Trust/safety** separated from ordinary support (complaints vs safety reports)
- **Public vs private media** from day one (consultation images ≠ portfolio)
- **Modular monolith** backend — not microservices by default

---

## Who might use this

- Teams building a **beauty / wellness marketplace** in Iran or similar markets  
- Architects studying **marketplace booking + trust + ops** documentation patterns  
- Product managers needing a **reference IA** for map-first discovery and action hubs  
- Engineers evaluating **modular monolith + outbox + idempotent booking** before coding  

---

## How to use this repo

1. Read [HOW-TO-CONTINUE.md](HOW-TO-CONTINUE.md)  
2. Browse [docs/README.md](docs/README.md) for your role (product / iOS / backend / ops)  
3. Check **readiness reports** at the end of domains 17 and 18 for blockers  
4. Do **not** treat undocumented areas as decided — follow `OPEN_DECISION` and `BLOCKER` labels  

---

## License

Documentation is released under [MIT License](LICENSE) unless you replace it with another license before publishing.

---

## Author note

This project was prepared as a **documentation-only artifact**: the infrastructure, standards, and domain rules are specified; implementation was intentionally left for a future phase or another team.
