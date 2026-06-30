# Provider Setup Readiness and Live Operations Model

**Status:** `DECIDED`  
**Related:** [Domain 07 — Onboarding](../07-identity-organisation-and-provider-model/provider-onboarding-verification-and-publication-model.md)

## Provider Setup Mode Purpose

Organisations in **Draft**, **Pending Verification**, or **Changes Requested** use Provider Setup Mode — not an empty operational dashboard — `DECIDED`.

## Setup-to-Live Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> PendingVerification: submit
    PendingVerification --> ChangesRequested: reviewer requests changes
    ChangesRequested --> PendingVerification: resubmit
    PendingVerification --> Approved: verification pass
    Approved --> Published: owner publishes + readiness met
    Published --> LiveOperations: operational entry
    Draft --> LiveOperations: blocked
```

Public discovery requires approval and publication — Domain 07. Operational incompleteness may persist after creation — `DECIDED`.

## Readiness Checklist Matrix

| Item | Owner | Manager | Other roles |
|------|-------|---------|-------------|
| Organisation profile | Configure | View delegated | Hidden detail |
| Public business details | Configure | Delegated | Limited |
| Branch / bookable location | Configure | Delegated | — |
| Team members | Invite | Delegated | — |
| Professional assignment | Configure | Delegated | — |
| Services | Configure | Delegated | — |
| Service availability | Configure | Delegated | — |
| Schedules | Configure | Delegated | Own schedule — Pro |
| Booking policies | Configure | Delegated | — |
| Verification documents | Submit | Restricted | No private docs |
| Publication readiness | Owner action | — | — |

Completion thresholds: `OPEN_DECISION` — [OQ-PROVOPS-001](provider-operations-open-decisions.md#oq-provops-001--exact-provider-setup-checklist-completion-thresholds), [OQ-PROVOPS-002](provider-operations-open-decisions.md#oq-provops-002--exact-draft-to-published-operational-readiness-rule).

## Role Responsibility Table

| Responsibility | Owner | Manager | Reception | Professional | Finance Access |
|----------------|-------|---------|-----------|--------------|----------------|
| Complete setup checklist | Yes | Delegated | No | Own items only | No |
| Submit verification documents | Yes | Restricted | No | No | No |
| Publish organisation | Yes | No default | No | No | No |
| View setup blockers | Yes | Delegated | No | No | No |
| Enter Live Operations | Yes | Delegated | Per role | Per role | Per role |
| See private verification detail | Yes | Restricted | No | No | No |

## Live Operations Entry Conditions

| Condition | Required |
|-----------|----------|
| Provider Organisation Published | Yes |
| At least one operational Branch — ASSUMPTION | Yes for multi-service |
| Minimum setup per OQ-PROVOPS-002 | Policy |

## Setup Progress Privacy

Private verification data not exposed to unauthorised provider users — `DECIDED`.

## Blocker and Recovery Table

| Blocker | Recovery |
|---------|----------|
| Missing Branch | Add branch in setup |
| No services | Configure catalogue |
| Verification rejected | Changes Requested workflow |
| Not Published | Complete verification + publish |

## Invalid Readiness States

1. Public discovery while Draft
2. Live Operations dashboard without Published state
3. Verification documents visible to Reception
4. Empty setup with no checklist guidance

## Related Requirements

- [FR-PROVOPS-001](functional-requirements-catalog.md#fr-provops-001--provider-setup-mode) through [FR-PROVOPS-003](functional-requirements-catalog.md#fr-provops-003--live-operations-eligibility)
- [SM-PROVOPS-001](provider-operations-state-atlas.md#sm-provops-001--provider-setup-readiness-lifecycle)
