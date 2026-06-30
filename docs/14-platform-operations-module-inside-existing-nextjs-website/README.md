# Platform Operations Module Inside the Existing Next.js Website

**Status:** `DECIDED` — product domain documentation  
**Domain ID:** `14-platform-operations-module-inside-existing-nextjs-website`

## Purpose

This domain defines how **authorised internal platform staff** use a **bounded Platform Operations Module** inside the **existing Next.js Host Application** to perform controlled Marketplace operations — verification, moderation, support, finance review, governance and audit — without replacing the Host Application or creating a standalone Operations Console.

**This is not a new standalone dashboard, database schema, API specification, or UI design document.**

## Host Application vs Platform Operations Module

```text
Existing Next.js Website = Host Application (preserved, extended only)
Platform Operations Module = New bounded internal capability inside Host Application
Core Backend API = Source of truth for Marketplace logic, permissions, state and audit
```

| Component | Role |
|-----------|------|
| **Host Application** | Existing Next.js website with many current capabilities; unrelated features remain intact — `DECIDED` |
| **Platform Operations Module** | Optional internal section for Marketplace operations staff — `DECIDED` |
| **Core Backend API** | Validates actions, owns state transitions, creates audit events — `DECIDED` |

## Relationship to Other Surfaces

| Surface | Relationship |
|---------|--------------|
| [Customer App](../12-customer-experience-notifications-reviews-complaints-and-retention-model/) | Customer-facing; module handles escalated cases only |
| [Provider App](../13-provider-operating-system-team-workflows-and-daily-operations-model/) | Provider-facing; module governs verification, suspension, moderation |
| Public website (Host Application) | May include public pages; module is internal-only |
| [Core Backend API](../05-integration-boundaries/) | Sole Marketplace logic and data authority for module |

## What This Domain Defines

| Topic | Document |
|-------|----------|
| Host Application boundary | [host-application-and-platform-operations-module-boundary.md](host-application-and-platform-operations-module-boundary.md) |
| Core Backend integration | [core-backend-api-and-host-application-integration-boundary.md](core-backend-api-and-host-application-integration-boundary.md) |
| Internal roles and case access | [internal-roles-scope-and-case-driven-access-model.md](internal-roles-scope-and-case-driven-access-model.md) |
| Queues and cases | [work-queues-case-management-and-assignment-model.md](work-queues-case-management-and-assignment-model.md) |
| Verification and publication | [provider-verification-publication-and-location-governance-model.md](provider-verification-publication-and-location-governance-model.md) |
| Pause, suspension, archival | [provider-pause-suspension-reinstatement-and-archival-model.md](provider-pause-suspension-reinstatement-and-archival-model.md) |
| Support and incidents | [support-complaint-and-operational-incident-management-model.md](support-complaint-and-operational-incident-management-model.md) |
| Content moderation | [review-content-portfolio-and-public-profile-moderation-model.md](review-content-portfolio-and-public-profile-moderation-model.md) |
| Finance operations boundary | [finance-operations-credit-adjustment-refund-and-dispute-boundary.md](finance-operations-credit-adjustment-refund-and-dispute-boundary.md) |
| Taxonomy and controlled admin | [taxonomy-policy-feature-access-and-controlled-administration-model.md](taxonomy-policy-feature-access-and-controlled-administration-model.md) |
| Identity workflows | [account-recovery-merge-deletion-and-identity-change-workflow-model.md](account-recovery-merge-deletion-and-identity-change-workflow-model.md) |
| Analytics | [read-only-analytics-reporting-and-data-minimisation-model.md](read-only-analytics-reporting-and-data-minimisation-model.md) |
| Audit and break-glass | [audit-security-break-glass-and-internal-accountability-model.md](audit-security-break-glass-and-internal-accountability-model.md) |
| State machines | [platform-operations-state-atlas.md](platform-operations-state-atlas.md) |
| Requirements | [functional-requirements-catalog.md](functional-requirements-catalog.md) |
| Scenarios | [scenario-and-acceptance-catalog.md](scenario-and-acceptance-catalog.md) |
| Open decisions | [platform-operations-open-decisions.md](platform-operations-open-decisions.md) |
| Risks | [platform-operations-risk-register.md](platform-operations-risk-register.md) |
| Traceability | [platform-operations-traceability-map.csv](platform-operations-traceability-map.csv) |
| Readiness | [platform-operations-readiness-report.md](platform-operations-readiness-report.md) |

## What This Domain Intentionally Does Not Define

| Excluded | Status |
|----------|--------|
| Separate Operations Console repository | `OUT_OF_SCOPE` — `DECIDED` |
| Separate Next.js project or internal dashboard app | `OUT_OF_SCOPE` — `DECIDED` |
| Redesign of unrelated Host Application features | `OUT_OF_SCOPE` — `DECIDED` |
| Direct Marketplace database access from module | `OUT_OF_SCOPE` — `DECIDED` |
| Duplicate Marketplace business logic in Next.js | `OUT_OF_SCOPE` — `DECIDED` |
| Unrestricted edit-everything admin panel | `OUT_OF_SCOPE` — `DECIDED` |
| API endpoint paths | Implementation phase |
| Route names, folder structure, layout | `OPEN_DECISION` |
| UI mockups | Design phase |

## Existing Website Preservation

The existing Next.js website capabilities remain **intact and out of scope for redesign** — `DECIDED`. The Platform Operations Module is a **bounded optional internal capability** that must not force unrelated Host Application users into Marketplace workflows.

## How to Use This Folder

**Next.js engineers** — Host Application boundary, integration open decisions, no direct DB access.

**Backend engineers** — Core Backend as source of truth; action validation and audit propagation.

**Operations staff** — Queues, cases, role matrices, workflow boundaries.

**QA** — SCN-OPS-001–035 acceptance criteria.

**Security reviewers** — Break-glass, role separation, data-minimisation matrices.

## Decision Status Summary

| Area | Status |
|------|--------|
| Host Application preserved; module bounded inside it | `DECIDED` |
| No separate repo or Next.js project | `DECIDED` |
| Core Backend API source of truth | `DECIDED` |
| Case-driven, queue-driven operations | `DECIDED` |
| Platform roles separate from Provider roles | `DECIDED` |
| Verification ≠ publication | `DECIDED` |
| Suspension does not silently cancel bookings | `DECIDED` |
| Host Application route/auth integration | `OPEN_DECISION` |
| Publication readiness thresholds | `OPEN_DECISION` |
| Break-glass duration and criteria | `OPEN_DECISION` |

## Key Distinctions

| Must not conflate | With |
|-------------------|------|
| Host Application | Dedicated Marketplace admin dashboard |
| Platform Operations Module | Entire Next.js website |
| Verification approval | Public publication |
| Support Agent | Finance Operations |
| Moderator | Complaint investigator with full evidence |
| Break-glass | Routine browsing access |
| Module UI | Marketplace business logic owner |
