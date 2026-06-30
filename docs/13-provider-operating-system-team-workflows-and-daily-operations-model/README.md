# Provider Operating System, Team Workflows and Daily Operations Model

**Status:** `DECIDED` — product domain documentation  
**Domain ID:** `13-provider-operating-system-team-workflows-and-daily-operations-model`

## Purpose

This domain defines how **Provider-side users** operate a beauty business daily through one **role-adaptive Provider App** — supporting independent professionals, salons, studios, and future multi-branch businesses across Owner, Manager, Reception, Professional and Finance Access roles.

**This is not a database schema, API contract, UI design, payroll system, accounting system, or HR platform.**

## One Provider App

| Principle | Rule |
|-----------|------|
| Single application | One Provider App for all provider roles — `DECIDED` |
| Role-adaptive | Screens, data and actions per active roles and scopes — `DECIDED` |
| No platform admin | Provider App never grants platform administration — `DECIDED` |
| Least privilege | Organisation, Branch, Professional scope boundaries — `DECIDED` |

## Operational Modes

| Mode | When |
|------|------|
| **Provider Setup Mode** | Draft, Pending Verification, Changes Requested |
| **Live Operations Mode** | Published Provider Organisation |

## Daily Operational Contexts

| Context | Primary roles |
|---------|---------------|
| Today Operations | Owner, Manager |
| Reception Desk | Reception, Manager, Owner |
| My Day | Professional |
| Finance Summary | Finance Access |

## Connection to Other Domains

| Domain | Relationship |
|--------|--------------|
| [07 — Identity and Provider](../07-identity-organisation-and-provider-model/) | Roles, membership, publication, verification |
| [09 — Service Catalogue](../09-service-catalogue-pricing-client-eligibility-and-consultation-model/) | Services, portfolio, consultation |
| [10 — Booking](../10-availability-booking-scheduling-cancellation-and-waitlist-model/) | Calendar, attendance, walk-in, conflicts |
| [11 — Payments](../11-payments-booking-credit-refunds-provider-revenue-and-finance-boundaries/) | Pay at Venue recording, finance summary |
| [12 — Customer Experience](../12-customer-experience-notifications-reviews-complaints-and-retention-model/) | Customer notifications, reviews, complaints |
| **14 — Platform Operations Console** (next) | Verification, moderation, internal admin |

## What This Domain Defines

| Topic | Document |
|-------|----------|
| Setup and live operations | [provider-setup-readiness-and-live-operations-model.md](provider-setup-readiness-and-live-operations-model.md) |
| Role-adaptive app and scope | [role-adaptive-provider-app-and-branch-scope-model.md](role-adaptive-provider-app-and-branch-scope-model.md) |
| Today Operations, Reception, My Day | [today-operations-reception-desk-and-my-day-model.md](today-operations-reception-desk-and-my-day-model.md) |
| Calendar and booking context | [provider-calendar-booking-context-and-operational-visibility-model.md](provider-calendar-booking-context-and-operational-visibility-model.md) |
| Attendance, walk-in | [attendance-service-delivery-no-show-and-walk-in-operations-model.md](attendance-service-delivery-no-show-and-walk-in-operations-model.md) |
| Booking change policy | [confirmed-booking-change-and-customer-commitment-policy.md](confirmed-booking-change-and-customer-commitment-policy.md) |
| Customer context and notes | [customer-context-operational-notes-and-data-minimisation-model.md](customer-context-operational-notes-and-data-minimisation-model.md) |
| Team invitation and offboarding | [team-invitation-role-delegation-and-offboarding-model.md](team-invitation-role-delegation-and-offboarding-model.md) |
| Schedule, leave, conflicts | [schedule-leave-availability-and-operational-conflict-model.md](schedule-leave-availability-and-operational-conflict-model.md) |
| Service, portfolio, profile | [provider-service-portfolio-and-public-profile-operations-model.md](provider-service-portfolio-and-public-profile-operations-model.md) |
| Finance summary boundary | [provider-finance-summary-and-role-scope-boundary.md](provider-finance-summary-and-role-scope-boundary.md) |
| State machines | [provider-operations-state-atlas.md](provider-operations-state-atlas.md) |
| Requirements | [functional-requirements-catalog.md](functional-requirements-catalog.md) |
| Scenarios | [scenario-and-acceptance-catalog.md](scenario-and-acceptance-catalog.md) |
| Open decisions | [provider-operations-open-decisions.md](provider-operations-open-decisions.md) |
| Risks | [provider-operations-risk-register.md](provider-operations-risk-register.md) |
| Traceability | [provider-operations-traceability-map.csv](provider-operations-traceability-map.csv) |
| Readiness | [provider-operations-readiness-report.md](provider-operations-readiness-report.md) |

## What This Domain Intentionally Does Not Define

| Excluded | Status |
|----------|--------|
| Separate Reception or Finance apps | `OUT_OF_SCOPE` |
| Unrestricted internal team chat V1 | `OUT_OF_SCOPE` |
| Payroll, commission engine, HR contracts | `OUT_OF_SCOPE` V1 |
| Full accounting in Provider App | `OUT_OF_SCOPE` |
| UI layouts and visual design | Design phase |
| Database schema, API routes | Implementation phase |
| Automated employee discipline | `OUT_OF_SCOPE` V1 |
| Future automated reassignment | `OUT_OF_SCOPE` V1 |

## How to Use This Folder

**Provider App engineers** — Role-adaptive contexts, authority matrices, scope rules.

**Backend engineers** — FRs, state machines, booking-change and conflict boundaries.

**Platform operations** — Setup readiness, escalation to Domain 14.

**QA** — SCN-PROVOPS-001–034 acceptance criteria.

## Decision Status Summary

| Area | Status |
|------|--------|
| One role-adaptive Provider App | `DECIDED` |
| Provider Setup Mode with checklist | `DECIDED` |
| Live Operations after Published | `DECIDED` |
| Today Operations / Reception Desk / My Day | `DECIDED` |
| Attendance authority matrix | `DECIDED` |
| No silent material booking changes | `DECIDED` |
| Purpose-limited operational notes only | `DECIDED` |
| Walk-in with capacity validation | `DECIDED` |
| Schedule conflict explicit resolution | `DECIDED` |
| Finance summary scoped — Domain 11 | `DECIDED` |
| Checklist completion thresholds | `OPEN_DECISION` |
| Material-change customer acceptance | `OPEN_DECISION` |

## Key Distinctions

| Must not conflate | With |
|-------------------|------|
| Provider-side roles | Platform internal roles |
| Reception Desk | Owner settings / finance |
| My Day | Organisation-wide calendar |
| Finance Access | Team or service management |
| Operational note | Complaint or CRM profile |
| Calendar display | Silent booking change |
| Walk-in | Capacity bypass |
