# Platform Operations Readiness Report

**Status:** `DECIDED` (report)  
**Domain:** `14-platform-operations-module-inside-existing-nextjs-website`  
**Date:** 2026-06-29

## Summary Counts

| Artifact | Count |
|----------|-------|
| Documented concepts (traceability) | 14 |
| Functional requirements (`FR-OPS-`) | 47 |
| Scenarios (`SCN-OPS-`) | 35 |
| State machines (`SM-OPS-`) | 18 |
| Open decisions (`OQ-OPS-`) | 32 |
| Risks (`RISK-OPS-`) | 27 |
| Concept documents | 13 |
| Catalog and governance files | 8 |

## Confirmed Decisions Ready to Guide Implementation

- Existing Next.js website remains preserved Host Application — module is bounded addition only
- No separate Operations Console repository, Next.js project or internal dashboard app
- Core Backend API is sole Marketplace logic, permission and audit authority
- Platform Operations Module is authorised API client only — no direct database access
- Case-driven, queue-driven internal operations — not unrestricted admin panel
- Platform internal roles separate from Provider roles and generic Host users
- Verification approval does not equal publication
- Suspension does not silently cancel confirmed bookings — customer-protection cases required
- Support, Moderation, Finance and Analyst access remain distinct with data minimisation
- Break-glass limited to Super Admin with time limit, reason and post-review

## Boundaries Protecting Existing Next.js Host Application

1. Unrelated website features must not be removed, migrated, redesigned or constrained
2. Module must not assume Host is exclusively an admin tool or Marketplace-only site
3. Generic Host users must not see module without Marketplace internal entitlements
4. Route, navigation, layout and auth integration remain open — no assumed Host structure
5. Module must not take ownership of entire Host Application
6. No marketplace data canonical storage in unrelated Host storage

## Blockers Before Implementation

| Blocker | ID |
|---------|-----|
| Host Application capability inventory not completed | OQ-OPS-001 |
| Authentication bridge undefined | OQ-OPS-003 |
| Entitlement bridge undefined | OQ-OPS-004 |

## Non-blocking Decisions That May Wait

- OQ-OPS-002 navigation placement
- OQ-OPS-005 feature-flag method
- OQ-OPS-006 rollout strategy
- OQ-OPS-007 layout integration
- OQ-OPS-008 priority levels
- OQ-OPS-010 SLA policy
- OQ-OPS-026 analytics aggregation threshold
- OQ-OPS-029 break-glass duration

## High-risk Areas Requiring Product-owner Attention

1. Host Application preservation during integration — RISK-OPS-001, RISK-OPS-002, RISK-OPS-027
2. Auth and entitlement bridge — RISK-OPS-006, RISK-OPS-022, RISK-OPS-026
3. Direct DB access or duplicate logic — RISK-OPS-004, RISK-OPS-005
4. Suspension customer harm — RISK-OPS-009, RISK-OPS-021
5. Finance unaudited adjustments — RISK-OPS-008
6. Break-glass abuse — RISK-OPS-017

## Sufficiently Documented to Proceed

- Host Application versus module boundary model
- Core Backend integration and prohibited direct access
- Internal roles, queues, cases and workflow boundaries
- Verification, publication, suspension, support, moderation, finance, identity and audit models
- Full traceability across requirements, scenarios, state machines, risks and open decisions

## Must Not Be Implemented Yet

- Host integration routes or auth until OQ-OPS-001, OQ-OPS-003, OQ-OPS-004 resolved
- Finance adjustment queues until Domain 11 enables flows
- Dangerous feature-flag broad editing in V1
- Separate Operations Console or new Next.js project
- Direct Marketplace database connections from Host Application
- Unrestricted admin panel or internal chat patterns

## Recommended Next Product Documentation Domain

**15 — Trust, Safety, Privacy, Abuse Prevention and Platform Governance Model**

Domain 15 extends cross-cutting trust, safety and governance policies referenced by moderation, support, identity and break-glass workflows in this domain.

## Compliance Confirmation

| Check | Result |
|-------|--------|
| No source code created | Confirmed |
| No database schema created | Confirmed |
| No API endpoints created | Confirmed |
| No UI designs created | Confirmed |
| No infrastructure configured | Confirmed |
| No new Next.js project created | Confirmed |
| No separate Operations Console repository created | Confirmed |
| No existing Next.js website capability modified | Confirmed |
| No existing documentation outside Domain 14 folder modified | Confirmed |
| No legacy implementation treated as automatic future requirement | Confirmed |

