# Product Information Architecture, UX Flows and Cross-App Design Foundation

**Status:** `DECIDED` — product domain documentation  
**Domain ID:** `17-product-information-architecture-ux-flows-and-cross-app-design-foundation`

## Purpose

This domain defines **product-level information architecture**, primary navigation responsibilities, screen responsibilities, critical user journeys, cross-app handoffs, role-based visibility, and state-aware navigation rules for the Customer App, Provider App, and Platform Operations Module inside the existing Next.js Host Application.

**This is not visual UI design, wireframing, frontend implementation, API specification, or database design.**

## Why This Domain Exists

Implementation of Customer App, Provider App and internal operations requires agreed answers to: which surface owns which capability, how users move between tabs and apps, what each screen may show and do, and how empty, error and permission states behave — before visual design or code.

## Product Surfaces

| Surface | Role |
|---------|------|
| **Customer App** | Discovery, booking, consultation, `من` hub, account — Persian-first |
| **Provider App** | Role-adaptive Today, Calendar, Business, Account |
| **Existing Next.js Host Application** | Preserved host; unrelated capabilities intact |
| **Platform Operations Module** | Bounded internal capability inside Host Application |
| **Core Backend API** | Source of truth for state, permissions and business logic |

## Connection to Prior Domains

| Domain | IA relationship |
|--------|-----------------|
| [08 — Map/Search](../08-map-search-and-discovery/) | `خدمات` map-first discovery, filters, fallback city |
| [09 — Services](../09-service-catalogue-pricing-client-eligibility-and-consultation-model/) | Booking and consultation entry |
| [10 — Booking](../10-availability-booking-scheduling-cancellation-and-waitlist-model/) | Instant Booking, availability, Jalali dates |
| [12 — Customer Experience](../12-customer-experience-notifications-reviews-complaints-and-retention-model/) | `من` content priority, notifications |
| [13 — Provider Operations](../13-provider-operating-system-team-workflows-and-daily-operations-model/) | Provider tabs, Setup Mode, role adaptation |
| [14 — Platform Operations Module](../14-platform-operations-module-inside-existing-nextjs-website/) | Host boundary, internal module |
| [15 — Trust and Safety](../15-trust-safety-privacy-abuse-prevention-and-platform-governance-model/) | Account high-risk actions, evidence boundaries |

## What This Domain Defines

| Topic | Document |
|-------|----------|
| Cross-product IA | [cross-product-information-architecture-and-responsibility-model.md](cross-product-information-architecture-and-responsibility-model.md) |
| Customer tabs | [customer-app-primary-navigation-and-tab-responsibility-model.md](customer-app-primary-navigation-and-tab-responsibility-model.md) |
| `من` hub | [customer-me-hub-active-actions-history-rebook-favourites-and-routines-model.md](customer-me-hub-active-actions-history-rebook-favourites-and-routines-model.md) |
| `خدمات` discovery | [customer-services-map-search-discovery-and-booking-entry-model.md](customer-services-map-search-discovery-and-booking-entry-model.md) |
| `حساب کاربری` | [customer-account-profile-settings-privacy-and-security-model.md](customer-account-profile-settings-privacy-and-security-model.md) |
| Booking flows | [customer-instant-booking-consultation-rebook-and-post-booking-flow-model.md](customer-instant-booking-consultation-rebook-and-post-booking-flow-model.md) |
| Provider navigation | [provider-app-primary-navigation-role-adaptive-access-and-surface-model.md](provider-app-primary-navigation-role-adaptive-access-and-surface-model.md) |
| Provider operational surfaces | [provider-setup-mode-today-calendar-business-and-account-flow-model.md](provider-setup-mode-today-calendar-business-and-account-flow-model.md) |
| Host Application boundary | [existing-nextjs-host-application-and-platform-operations-module-ux-boundary.md](existing-nextjs-host-application-and-platform-operations-module-ux-boundary.md) |
| Cross-app journeys | [cross-app-journeys-handoffs-and-responsibility-boundaries.md](cross-app-journeys-handoffs-and-responsibility-boundaries.md) |
| Screen atlas | [screen-responsibility-and-role-visibility-atlas.md](screen-responsibility-and-role-visibility-atlas.md) |
| States and recovery | [state-empty-error-permission-and-recovery-flow-model.md](state-empty-error-permission-and-recovery-flow-model.md) |
| Requirements | [functional-requirements-catalog.md](functional-requirements-catalog.md) |
| Scenarios | [scenario-and-acceptance-catalog.md](scenario-and-acceptance-catalog.md) |
| Open decisions | [information-architecture-open-decisions.md](information-architecture-open-decisions.md) |
| Risks | [information-architecture-risk-register.md](information-architecture-risk-register.md) |
| Traceability | [information-architecture-traceability-map.csv](information-architecture-traceability-map.csv) |
| Readiness | [information-architecture-readiness-report.md](information-architecture-readiness-report.md) |

## What This Domain Intentionally Does Not Define

| Excluded | Status |
|----------|--------|
| Visual styling, colours, typography, icons | `OUT_OF_SCOPE` |
| Wireframes, Figma, mockups | `OUT_OF_SCOPE` |
| iOS/SwiftUI navigation code | `OUT_OF_SCOPE` |
| Next.js route implementation | `OUT_OF_SCOPE` |
| API endpoints, database schema | `OUT_OF_SCOPE` |
| Design tokens | `OUT_OF_SCOPE` |
| Fourth Customer tab or standalone Map/Search tabs | `OUT_OF_SCOPE` — `DECIDED` |
| Separate Provider apps per role | `OUT_OF_SCOPE` — `DECIDED` |
| Separate Operations Console website | `OUT_OF_SCOPE` — `DECIDED` |

## Decision Status Summary

| Area | Status |
|------|--------|
| Customer three tabs: `من`, `خدمات`, `حساب کاربری` | `DECIDED` |
| Map-first inside `خدمات` | `DECIDED` |
| `من` action-first, not profile page | `DECIDED` |
| Provider shared navigation: Today, Calendar, Business, Account | `DECIDED` |
| Provider Setup Mode vs Live Operations | `DECIDED` |
| Host Application preserved; bounded Operations Module | `DECIDED` |
| Notification Inbox placement | `OPEN_DECISION` |
| Host module route/navigation integration | `OPEN_DECISION` |

## How to Use This Folder

**Product designers** — Surface responsibilities and journeys before visual design.

**Mobile engineers** — Tab ownership, flows, state rules without layout prescription.

**Backend engineers** — Cross-app boundaries and context persistence requirements.

**QA** — SCN-IAUX-001–038 acceptance criteria.
