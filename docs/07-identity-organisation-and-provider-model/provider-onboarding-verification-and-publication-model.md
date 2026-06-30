# Provider Onboarding, Verification and Publication Model

**Status:** `DECIDED`  
**Related ADRs:** [ADR-015](../00-governance/decision-register.md#adr-015--provider-manual-approval-before-public-visibility)  
**Related:** [provider-organisation-and-branch-model.md](provider-organisation-and-branch-model.md) | [identity-and-organisation-state-atlas.md](identity-and-organisation-state-atlas.md)

## Overview

Provider onboarding moves a Provider Organisation from self-registration through verification, approval, and optional publication to public marketplace discovery. **Approved** and **Published** are distinct states with different meanings and gates.

## Provider Self-Registration

| Rule | Detail |
|------|--------|
| Self-registration allowed | `DECIDED` |
| Creates Provider Organisation in Draft state | `DECIDED` |
| Does not create public visibility | `DECIDED` |
| Registrant receives Owner role assignment | `DECIDED` |
| Independent professional and salon follow same model | `DECIDED` |

## Draft Profile Creation

| Requirement | Status |
|-------------|--------|
| Organisation name | Required — `ASSUMPTION` |
| Organisation type selection | Required |
| Owner identity linked to Account | `DECIDED` |
| At least one branch or bookable location draft | Required for verification submission — `ASSUMPTION` |
| Service catalogue entries | Required before accepting bookings — future domain |
| Public location visibility authorisation for private studios | Required — `DECIDED` |

## Pending Verification

| Rule | Detail |
|------|--------|
| Entered when Owner submits for platform review | `DECIDED` |
| Public visibility remains off | `DECIDED` |
| Owner may not publish while Pending | `DECIDED` |
| Verification documents uploaded | Required — exact types `OPEN_DECISION` |

## Changes Requested

| Rule | Detail |
|------|--------|
| Platform reviewer requests corrections | `DECIDED` |
| Organisation returns to editable state with reviewer notes | `DECIDED` |
| Owner resubmits to return to Pending Verification | `DECIDED` |

## Manual Platform Review

| Rule | Detail |
|------|--------|
| Human reviewer required | `DECIDED` |
| Automated approval only | `OUT_OF_SCOPE` V1 |
| Reviewer role | Provider Verification Reviewer |
| Review queue assignment | Operations workflow — `ASSUMPTION` |
| SLA target | `OPEN_DECISION` — [OQ-TECH-022](../00-governance/open-questions.md#oq-tech-022--provider-verification-sla-and-escalation) |

## Approval

| Rule | Detail |
|------|--------|
| Approved means verification requirements satisfied | `DECIDED` |
| Approved does not mean publicly discoverable | `DECIDED` |
| Owner notified of approval | `DECIDED` |
| Branch readiness validated as part of approval | `ASSUMPTION` |

## Publication

| Rule | Detail |
|------|--------|
| Published means publicly discoverable via Map and Search | `DECIDED` |
| Requires Approved state | `DECIDED` |
| Initiated by Owner | `DECIDED` |
| Operational readiness required before accepting bookings | `DECIDED` — services and availability configured |
| Map pin appears for eligible branches | `DECIDED` |

## Owner Pause

| Rule | Detail |
|------|--------|
| Paused by Owner stops new public bookings | `DECIDED` |
| Historical records preserved | `DECIDED` |
| Map pin hidden | `DECIDED` |
| Existing future bookings | Preserved; modification policy — future Booking domain |
| Owner may resume to Published | `DECIDED` |

## Platform Suspension

| Rule | Detail |
|------|--------|
| Initiated by platform staff with authority | `DECIDED` |
| Provider restricted from public operations | `DECIDED` |
| Map pin hidden | `DECIDED` |
| Existing future bookings | Require escalation — [FR-IDORG-011](functional-requirements-catalog.md#fr-idorg-011--platform-suspension-with-future-bookings) |
| Appeal and reinstatement | `OPEN_DECISION` — [OQ-IDORG-007](identity-organisation-open-decisions.md#oq-idorg-007--appeal-and-reinstatement-process) |

## Rejection

| Rule | Detail |
|------|--------|
| Platform may reject verification submission | `DECIDED` |
| Provider not publicly visible | `DECIDED` |
| Reapplication allowed | `OPEN_DECISION` — [OQ-IDORG-007](identity-organisation-open-decisions.md#oq-idorg-007--appeal-and-reinstatement-process) |

## Archival

| Rule | Detail |
|------|--------|
| Organisation no longer operationally active | `DECIDED` |
| Historical booking, finance, and audit records preserved | `DECIDED` |
| No new bookings | `DECIDED` |
| Map pin removed | `DECIDED` |
| May be initiated by Owner or Platform | `ASSUMPTION` |

## Verification Document Boundary

| Rule | Detail |
|------|--------|
| Documents stored separately from public portfolio | `DECIDED` |
| Access limited to Owner (submit), Verification Reviewer, authorised platform staff | `DECIDED` |
| Exact document types | `OPEN_DECISION` — [OQ-IDORG-006](identity-organisation-open-decisions.md#oq-idorg-006--provider-verification-documents), [OQ-TECH-021](../00-governance/open-questions.md#oq-tech-021--provider-verification-document-requirements) |
| Business licence requirements | `OPEN_DECISION` — [OQ-IDORG-006](identity-organisation-open-decisions.md#oq-idorg-006--provider-verification-documents) |

## Business Profile Completion Requirements

| Item | Required Before Submission | Required Before Publication |
|------|---------------------------|----------------------------|
| Organisation name and type | Yes | Yes |
| Owner identity | Yes | Yes |
| Branch address (public locations) | Yes | Yes |
| Public location visibility consent | Yes (private studios) | Yes |
| Description and contact | `ASSUMPTION` | Yes |
| Logo/media | `ASSUMPTION` | Recommended |
| Services configured | No | Yes — future domain |
| Availability configured | No | Yes — future domain |

## Branch Readiness Requirements

| Requirement | Detail |
|-------------|--------|
| Valid address for public branch | `DECIDED` |
| Branch state Active | `DECIDED` |
| Not a private home address | `DECIDED` |
| Operating hours configured | `ASSUMPTION` — future Availability domain |

## Public Profile Publication Requirements

| Requirement | Status |
|-------------|--------|
| Organisation Approved | `DECIDED` |
| Owner initiates Published | `DECIDED` |
| At least one eligible branch | `DECIDED` |
| Services and availability ready | `DECIDED` |

## Public Map Visibility Requirements

| Requirement | Status |
|-------------|--------|
| Organisation Published | `DECIDED` |
| Branch Active and publicly eligible | `DECIDED` |
| Fixed bookable location | `DECIDED` |
| Not private residential address | `DECIDED` |

## Approved Versus Published

| Dimension | Approved | Published |
|-----------|----------|-----------|
| Verification satisfied | Yes | Yes (prerequisite) |
| Public map discovery | No | Yes |
| Public search discovery | No | Yes |
| Accepting new public bookings | No (until Published + operational ready) | Yes, when operationally ready |
| Owner action required to reach | Platform reviewer | Owner publishes |

## Provider and Branch Pause Behaviour

| Level | Effect on Bookings | Effect on Map |
|-------|-------------------|---------------|
| Branch Paused | No new bookings at branch | Branch pin hidden |
| Organisation Paused by Owner | No new org-wide public bookings | All pins hidden |
| Organisation Suspended | Escalation for future bookings | All pins hidden |

## Effects on Existing Bookings

| State Transition | Existing Future Bookings | Policy Owner |
|------------------|--------------------------|--------------|
| Owner Pause | Preserved | Product — future Booking domain |
| Platform Suspension | Requires review and customer communication | Operations |
| Archival | Completed or cancelled per policy | Product + Operations |
| Rejection (pre-publication) | None expected | N/A |

## Platform Action Audit Requirements

| Action | Audit Required |
|--------|----------------|
| Verification approval | Yes |
| Verification rejection | Yes |
| Changes requested | Yes |
| Platform suspension | Yes |
| Reinstatement | Yes — when policy defined |
| Archival by platform | Yes |

## Onboarding and Publication State Diagram

```mermaid
stateDiagram-v2
    [*] --> Draft: Self-registration
    Draft --> PendingVerification: Submit
    PendingVerification --> ChangesRequested: Request changes
    ChangesRequested --> PendingVerification: Resubmit
    PendingVerification --> Approved: Approve
    PendingVerification --> Rejected: Reject
    Approved --> Published: Owner publishes
    Published --> PausedByOwner: Owner pauses
    PausedByOwner --> Published: Resume
    Published --> SuspendedByPlatform: Platform suspends
    SuspendedByPlatform --> Published: Reinstate - OPEN_DECISION
    Published --> Archived: Archive
    PausedByOwner --> Archived: Archive
    SuspendedByPlatform --> Archived: Archive
    Rejected --> Draft: Reapply - OPEN_DECISION
```

## Provider Readiness Checklist

| # | Item | Gate |
|---|------|------|
| 1 | Account created with Owner role | Registration |
| 2 | Organisation profile complete | Verification submission |
| 3 | Branch with valid public address | Verification submission |
| 4 | Verification documents uploaded | Verification submission |
| 5 | Platform approval received | Approved |
| 6 | Services configured | Publication |
| 7 | Availability configured | Publication |
| 8 | Owner initiates publication | Published |
| 9 | Map pin active | Published + branch eligible |

Items 6–7 owned by future domains; gates documented here.

## Status Transition Table

| From | To | Actor | Conditions |
|------|-----|-------|------------|
| — | Draft | Account holder | Self-registration |
| Draft | Pending Verification | Owner | Profile and documents complete |
| Pending Verification | Changes Requested | Verification Reviewer | Issues found |
| Changes Requested | Pending Verification | Owner | Corrections made |
| Pending Verification | Approved | Verification Reviewer | Requirements met |
| Pending Verification | Rejected | Verification Reviewer | Requirements not met |
| Approved | Published | Owner | Operational readiness |
| Published | Paused by Owner | Owner | Temporary stop |
| Paused by Owner | Published | Owner | Resume |
| Published | Suspended by Platform | Platform staff | Policy violation |
| Suspended by Platform | Published | Platform staff | Reinstatement — `OPEN_DECISION` |
| * | Archived | Owner or Platform | No longer active |

## Public Visibility Policy Table

| Organisation State | Search Visible | Map Pin | New Public Bookings |
|-------------------|----------------|---------|---------------------|
| Draft | No | No | No |
| Pending Verification | No | No | No |
| Changes Requested | No | No | No |
| Approved | No | No | No |
| Published | Yes | Yes (eligible branches) | Yes (if operationally ready) |
| Paused by Owner | No | No | No |
| Suspended by Platform | No | No | No |
| Rejected | No | No | No |
| Archived | No | No | No |

## Open Questions Requiring Legal, Operations, or Product Decision

| ID | Topic |
|----|-------|
| [OQ-IDORG-006](identity-organisation-open-decisions.md#oq-idorg-006--provider-verification-documents) | Verification documents |
| [OQ-IDORG-007](identity-organisation-open-decisions.md#oq-idorg-007--appeal-and-reinstatement-process) | Appeal and reinstatement |
| [OQ-TECH-021](../00-governance/open-questions.md#oq-tech-021--provider-verification-document-requirements) | Verification requirements |
| [OQ-TECH-022](../00-governance/open-questions.md#oq-tech-022--provider-verification-sla-and-escalation) | Review SLA |

## Related Requirements and Scenarios

- [FR-IDORG-005](functional-requirements-catalog.md#fr-idorg-005--provider-self-registration) through [FR-IDORG-011](functional-requirements-catalog.md#fr-idorg-011--platform-suspension-with-future-bookings)
- [SCN-IDORG-006](scenario-and-acceptance-catalog.md#scn-idorg-006--organisation-remains-draft) through [SCN-IDORG-012](scenario-and-acceptance-catalog.md#scn-idorg-012--platform-suspends-provider-with-future-bookings)
