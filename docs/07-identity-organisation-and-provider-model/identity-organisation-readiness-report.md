# Identity and Organisation Readiness Report

**Status:** `DECIDED` — domain documentation complete  
**Domain:** `07-identity-organisation-and-provider-model`  
**Related:** [Technical Foundation Readiness Report](../06-technical-risks-and-readiness/technical-foundation-readiness-report.md)

---

## Executive Summary

The **Identity, Organisation, Roles and Provider Model** product domain is documented in technology-neutral, implementation-ready language. Core concepts, state machines, access matrices, functional requirements, and acceptance scenarios are defined. Several areas remain `OPEN_DECISION` and must not be implemented until resolved.

---

## Documentation Totals

| Metric | Count |
|--------|-------|
| Concept documents | 8 |
| Supporting catalogs and matrices | 7 |
| **Core concepts documented** | **28** (CONCEPT-001 through CONCEPT-028 in traceability map) |
| Functional requirements (FR-IDORG) | **30** |
| Business scenarios (SCN-IDORG) | **24** |
| State machines (SM-IDORG) | **8** |
| Provider-side roles | **5** (Owner, Manager, Reception, Professional, Finance Access) |
| Platform-side roles | **7** (Super Admin, Operations Admin, Verification Reviewer, Support Agent, Finance Operations, Moderator, Analyst) |
| Domain open decisions (OQ-IDORG) | **19** |
| Domain risks (RISK-IDORG) | **17** |
| Traceability map rows | **28** |

---

## Confirmed Decisions Ready to Guide Implementation

| Area | Decision | Status |
|------|----------|--------|
| Account/Person separation | One Account per Person; contexts not separate records | `DECIDED` |
| Multi-context single account | Customer + Provider Owner + Professional on same Account | `DECIDED` |
| Provider Organisation model | All providers including independent professionals | `DECIDED` |
| Profession ≠ Role | Separate labels and permission assignments | `DECIDED` |
| Scoped permissions | SELF, ASSIGNED_PROFESSIONAL, BRANCH, ORGANISATION, PLATFORM, NONE | `DECIDED` |
| Platform ≠ Provider roles | Independent permission evaluation | `DECIDED` |
| Provider lifecycle states | Draft through Archived (9 states) | `DECIDED` |
| Approved ≠ Published | Separate gates | `DECIDED` |
| Map pin = branch/location | Not professional | `DECIDED` |
| Child recipient without Account | Guardian-managed recipient record | `DECIDED` |
| Finance Access delegation | Owner-only grant/revoke with audit | `DECIDED` |
| Reception finance denial | Default NO_ACCESS | `DECIDED` |
| Professional booking scope | ASSIGNED_PROFESSIONAL only | `DECIDED` |
| Historical preservation | On departure, pause, suspension, archival | `DECIDED` |
| Support case scoping | Platform agent limited to case | `DECIDED` |
| Verification reviewer scoping | Queue-based document access | `DECIDED` |
| Audit for high-risk access changes | Required | `DECIDED` |

---

## Blockers Before Implementation

| Blocker | Open Decision | Impact |
|---------|---------------|--------|
| Verification document types | OQ-IDORG-006 / OQ-TECH-021 | Cannot complete verification workflow |
| Adult third-party booking | OQ-IDORG-004 | FR-IDORG-022 blocked |
| Account deletion scope | OQ-IDORG-001 / OQ-TECH-020 | Cannot implement deletion flow |

---

## Non-Blocking Decisions That May Wait

| Topic | Open Decision | Notes |
|-------|---------------|-------|
| Team invitation expiry | OQ-IDORG-012 | Default timeout can be ASSUMPTION at implementation |
| Configurable manager permissions | OQ-IDORG-011 | V1 may use fixed defaults |
| Employment history visibility | OQ-IDORG-014 | Discovery UX detail |
| Multi-owner model | OQ-IDORG-019 | `OUT_OF_SCOPE` V1 |
| Ownership transfer | OQ-IDORG-008 | `OUT_OF_SCOPE` V1 |
| Portfolio portability | OQ-IDORG-015 | Required before professional departure media handling |

---

## High-Risk Areas Requiring Product-Owner Attention

| Risk | ID | Priority |
|------|-----|----------|
| Role escalation | RISK-IDORG-002 | Address in authorization design |
| Provider unrelated customer data access | RISK-IDORG-003 | Scope enforcement critical path |
| Platform support overreach | RISK-IDORG-005 | Case-scoped access mandatory |
| Private location on map | RISK-IDORG-007 | Pre-publication review |
| Suspension with future bookings | RISK-IDORG-008 | Operations playbook needed |
| Account deletion vs finance retention | RISK-IDORG-017 | Legal input required |
| Verification fraud | RISK-IDORG-006 | Document checklist from legal |

---

## Sufficiently Documented to Proceed

| Next Step | Readiness |
|-----------|-----------|
| Identity module domain design | Ready — pending OQ-TECH-025 (technical session) |
| Organisations module domain design | Ready |
| Branches module domain design | Ready |
| Professionals module domain design | Ready |
| Roles-and-permissions module design | Ready |
| Provider-verification workflow design | Partial — blocked on OQ-IDORG-006 |
| Operations Console staff workflows | Ready at product level |
| API contract design for identity/org endpoints | Ready for domain modelling phase (not endpoint definition here) |

---

## What Must Not Be Implemented Yet

| Item | Reason |
|------|--------|
| Database schema for identity/org | Awaits domain review and open decision resolution |
| API endpoints | Explicitly excluded from this domain |
| Verification document upload UI | Document types undecided |
| Adult third-party booking flow | OQ-IDORG-004 open |
| Account deletion flow | OQ-IDORG-001 open |
| Ownership transfer | `OUT_OF_SCOPE` V1 |
| Multi-owner support | `OUT_OF_SCOPE` V1 |
| Home service locations | `OUT_OF_SCOPE` V1 |

---

## Recommended Next Product Documentation Domain

**`08 — Map, Search and Discovery`**

That domain should document:

- Map pin data contract (branch-level, from this domain)
- Discovery query behaviour for Published providers only
- Persian text search requirements
- Proximity and map-bound filter behaviour
- Professional-within-branch discovery (not pin-level)
- Public vs authenticated discovery differences
- Integration with provider lifecycle states from this domain

---

## Foundation Phase Confirmations

| Confirmation | Status |
|--------------|--------|
| No source code was created | Confirmed |
| No database schema was created | Confirmed |
| No API endpoints were created | Confirmed |
| No UI designs were created | Confirmed |
| No infrastructure was configured | Confirmed |
| No existing documentation outside `docs/07-identity-organisation-and-provider-model/` was modified | Confirmed |
| No legacy implementation treated as automatic requirement | Confirmed |
| No third-party providers selected | Confirmed |
| No brand name invented | Confirmed |

---

## Document Index

| File | Purpose |
|------|---------|
| [README.md](README.md) | Domain overview |
| [identity-and-account-model.md](identity-and-account-model.md) | Account and Person |
| [provider-organisation-and-branch-model.md](provider-organisation-and-branch-model.md) | Organisation and Branch |
| [professional-membership-and-assignment-model.md](professional-membership-and-assignment-model.md) | Professional assignments |
| [roles-permissions-and-scope-model.md](roles-permissions-and-scope-model.md) | Provider roles |
| [platform-team-and-internal-access-model.md](platform-team-and-internal-access-model.md) | Platform roles |
| [customer-and-appointment-recipient-model.md](customer-and-appointment-recipient-model.md) | Customer and recipient |
| [provider-onboarding-verification-and-publication-model.md](provider-onboarding-verification-and-publication-model.md) | Onboarding lifecycle |
| [identity-and-organisation-state-atlas.md](identity-and-organisation-state-atlas.md) | State machines |
| [access-responsibility-matrix.md](access-responsibility-matrix.md) | Permission matrices |
| [functional-requirements-catalog.md](functional-requirements-catalog.md) | FR-IDORG-001–030 |
| [scenario-and-acceptance-catalog.md](scenario-and-acceptance-catalog.md) | SCN-IDORG-001–024 |
| [identity-organisation-open-decisions.md](identity-organisation-open-decisions.md) | OQ-IDORG-001–019 |
| [identity-organisation-risk-register.md](identity-organisation-risk-register.md) | RISK-IDORG-001–017 |
| [identity-organisation-traceability-map.csv](identity-organisation-traceability-map.csv) | Traceability |
| [identity-organisation-readiness-report.md](identity-organisation-readiness-report.md) | This report |

---

## Conclusion

Domain **07 — Identity, Organisation, Roles and Provider Model** documentation is **complete**. Implementation of verification workflows, account deletion, and adult third-party booking must wait for open decision resolution. The domain is ready to inform the next documentation phase: **08 — Map, Search and Discovery**.
