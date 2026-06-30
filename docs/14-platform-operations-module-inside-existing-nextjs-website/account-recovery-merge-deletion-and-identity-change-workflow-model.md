# Account Recovery, Merge, Deletion and Identity Change Workflow Model

**Status:** `DECIDED`  
**Related:** [Domain 03 — Privacy](../03-data-security-and-privacy/) · [Domain 07 — Identity](../07-identity-organisation-and-provider-model/)

## High-Risk Identity Actions

Account recovery, merge, deletion request and linked-identity changes require **controlled workflows** — not unrestricted edit actions — `DECIDED`.

## Identity High-Risk Workflow Diagram

```mermaid
flowchart TD
    REQ[Request intake case] --> AUTH{Authorised role?}
    AUTH -->|No| DENY[Denied]
    AUTH -->|Yes| EVID[Evidence review]
    EVID --> RET[Retention and finance check]
    RET --> CONFLICT{Merge conflicts?}
    CONFLICT -->|Yes| ESC[Escalation — SCN-OPS-025]
    CONFLICT -->|No| DECIDE[Decision outcome]
    DECIDE --> APPLY[API-controlled apply]
    APPLY --> AUDIT[Audit record]
```

## Action Eligibility Matrix

| Action | Typical role | Case | Evidence |
|--------|--------------|------|----------|
| Account recovery | Operations Admin | Yes | OQ-OPS-023 |
| Account merge | Operations Admin | Yes | OQ-OPS-024 |
| Deletion request | Operations Admin | Yes | OQ-OPS-025 |
| Linked-identity change | Operations Admin | Yes | OQ-OPS-023 |

## Merge-Risk Matrix

| Risk | Mitigation |
|------|------------|
| Provider ownership collision | Escalation — SCN-OPS-025 |
| Finance history collision | Block silent merge |
| Audit trail fragmentation | API merge rules |
| Duplicate customer accounts | Identity verification |

Account merge must not silently merge unrelated customer, Provider, finance or audit history — `DECIDED`.

## Deletion Outcome Table

| Outcome category | Records |
|------------------|---------|
| Customer-facing deletion | Per privacy policy |
| Booking retention | Preserved where legally required |
| Finance retention | Preserved — `DECIDED` |
| Audit retention | Preserved — `DECIDED` |

Deletion must not destroy records requiring legal, financial, booking or audit retention — `DECIDED` — SCN-OPS-026.

## Prohibited Identity Operations

1. Simple edit-button merge without workflow
2. Untracked deletion
3. Support Agent performs merge
4. Host Application stores merged identity state without API

## Related Requirements

- [FR-OPS-037](functional-requirements-catalog.md#fr-ops-037--account-recovery-workflow) through [FR-OPS-039](functional-requirements-catalog.md#fr-ops-039--deletion-request-workflow)
