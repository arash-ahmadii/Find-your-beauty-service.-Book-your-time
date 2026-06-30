# Identity, Organisation, Roles and Provider Model

**Status:** `DECIDED` — product domain documentation  
**Domain ID:** `07-identity-organisation-and-provider-model`

## Purpose

This documentation domain defines, in technology-neutral but implementation-ready product language, **who exists on the platform**, **how they relate to one another**, and **how access, visibility, and lifecycle states govern their behaviour**.

It is the authoritative product reference for identity, organisational structure, role scoping, provider onboarding, and customer/appointment-recipient relationships.

**This is not a database schema, API specification, or UI design document.** No tables, endpoints, components, or code appear here.

## What This Domain Defines

| Area | Document |
|------|----------|
| Account and Person model | [identity-and-account-model.md](identity-and-account-model.md) |
| Provider Organisation and Branch model | [provider-organisation-and-branch-model.md](provider-organisation-and-branch-model.md) |
| Professional membership and assignment | [professional-membership-and-assignment-model.md](professional-membership-and-assignment-model.md) |
| Provider-side roles and permissions | [roles-permissions-and-scope-model.md](roles-permissions-and-scope-model.md) |
| Platform team internal access | [platform-team-and-internal-access-model.md](platform-team-and-internal-access-model.md) |
| Customer and appointment recipient | [customer-and-appointment-recipient-model.md](customer-and-appointment-recipient-model.md) |
| Onboarding, verification, publication | [provider-onboarding-verification-and-publication-model.md](provider-onboarding-verification-and-publication-model.md) |
| State machines | [identity-and-organisation-state-atlas.md](identity-and-organisation-state-atlas.md) |
| Access matrices | [access-responsibility-matrix.md](access-responsibility-matrix.md) |
| Functional requirements | [functional-requirements-catalog.md](functional-requirements-catalog.md) |
| Business scenarios | [scenario-and-acceptance-catalog.md](scenario-and-acceptance-catalog.md) |
| Open decisions | [identity-organisation-open-decisions.md](identity-organisation-open-decisions.md) |
| Domain risks | [identity-organisation-risk-register.md](identity-organisation-risk-register.md) |
| Traceability | [identity-organisation-traceability-map.csv](identity-organisation-traceability-map.csv) |
| Readiness assessment | [identity-organisation-readiness-report.md](identity-organisation-readiness-report.md) |

## What This Domain Intentionally Does Not Define

| Excluded | Future Domain |
|----------|---------------|
| Map pin rendering, search ranking, discovery algorithms | `08 — Map, Search and Discovery` |
| Service catalogue structure, pricing rules, duration | Service Catalogue domain |
| Booking hold, confirmation, cancellation mechanics | Booking domain |
| Payment methods, booking credit ledger | Payments domain |
| Notification templates and delivery channels | Notifications domain |
| Operations Console screen layouts | Operations UX domain |
| Database schema, API routes, token formats | Implementation phase |
| Exact verification document types | `OPEN_DECISION` — legal/operations review |

## Relationship to Technical Foundation

This domain extends and productises decisions from:

- [ADR-013](../00-governance/decision-register.md#adr-013--public-browse-before-login) — public browse before login
- [ADR-014](../00-governance/decision-register.md#adr-014--otp-first-authentication-with-optional-linked-identities) — OTP-first identity
- [ADR-015](../00-governance/decision-register.md#adr-015--provider-manual-approval-before-public-visibility) — provider manual approval
- [ADR-018](../00-governance/decision-register.md#adr-018--no-home-service-in-v1) — no home service V1
- Backend modules: identity, customers, organisations, branches, professionals, roles-and-permissions, provider-verification, operations, audit

Foundation open questions that this domain references but does not resolve:

- [OQ-TECH-020](../00-governance/open-questions.md#oq-tech-020--account-deletion-scope-and-timeline) — account deletion
- [OQ-TECH-021](../00-governance/open-questions.md#oq-tech-021--provider-verification-document-requirements) — verification documents
- [OQ-TECH-025](../00-governance/open-questions.md#oq-tech-025--session-and-token-format) — session design (technical)
- [OQ-TECH-026](../00-governance/open-questions.md#oq-tech-026--operations-console-authentication-model) — staff auth (technical)

## Decision Status Summary

| Category | Status |
|----------|--------|
| Account/Person separation | `DECIDED` |
| One account, multiple contexts | `DECIDED` |
| Provider Organisation as business container | `DECIDED` |
| Independent Professional as Organisation type | `DECIDED` |
| Profession ≠ Role | `DECIDED` |
| Scoped permissions | `DECIDED` |
| Platform roles ≠ Provider roles | `DECIDED` |
| Provider lifecycle states | `DECIDED` |
| Approved ≠ Published | `DECIDED` |
| Child appointment recipient (no child account V1) | `DECIDED` |
| Booking for another adult | `OPEN_DECISION` |
| Exact verification documents | `OPEN_DECISION` |
| Home service | `OUT_OF_SCOPE` V1 |
| Ownership transfer, franchise | `OUT_OF_SCOPE` V1 |

## How to Use This Folder

**Product designers** — Use scenarios and functional requirements to validate flows before UI design. Respect state machines and access matrices.

**Backend engineers** — Use concepts, state machines, and FRs to design modules (identity, organisations, roles-and-permissions) without inferring schema from this doc.

**iOS engineers** — Use role scope and context-switching rules to design Provider App navigation; Customer App uses customer context only unless person is also a provider (separate app).

**QA** — Scenarios define acceptance criteria; FRs define testable rules.

**Operations** — Platform role matrix and verification workflow define staff responsibilities.

## Key Concept Distinctions

| Concept | Is | Is Not |
|---------|-----|--------|
| Account | Authentication identity | A separate person per role |
| Person | Real human | A login credential |
| Customer | Product context of a Person | A separate Person record |
| Provider Organisation | Business container | A map pin |
| Branch | Bookable location | A professional |
| Professional | Person performing services | A role (though may hold roles) |
| Profession | Service specialty label | A permission role |
| Role | Permission assignment | A profession |
| Map Pin | Public bookable location | An individual professional |

## Related Foundation Risks

- [RISK-TECH-006](../06-technical-risks-and-readiness/technical-risk-register.md#risk-tech-006--provider-verification-fraud)
- [RISK-TECH-014](../06-technical-risks-and-readiness/technical-risk-register.md#risk-tech-014--weak-authorization-boundaries)
- Domain-specific risks in [identity-organisation-risk-register.md](identity-organisation-risk-register.md)
