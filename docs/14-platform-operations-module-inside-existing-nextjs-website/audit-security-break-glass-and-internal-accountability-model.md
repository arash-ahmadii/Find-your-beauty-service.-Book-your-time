# Audit, Security, Break-glass and Internal Accountability Model

**Status:** `DECIDED`  
**Related:** [Domain 03 — Security](../03-data-security-and-privacy/)

## Audit Purpose

High-risk internal actions require audit records created through **Core Backend API** — `DECIDED`.

## Required Audit Attributes

| Attribute | Required when |
|-----------|---------------|
| Actor | Always |
| Role and scope context | Always |
| Action | Always |
| Target entity | Always |
| Reason | High-risk actions |
| Timestamp | Always |
| Before and after context | State changes |
| Related case or workflow | Case-driven actions |

## Break-glass Access Rules

Break-glass allowed **only for Super Admin** — `DECIDED`.

| Requirement | Rule |
|-------------|------|
| Time-limited | Yes — OQ-OPS-029 |
| Reason-required | Yes |
| Fully audited | Yes |
| Security review visible | Yes |
| Emergency use only | Yes — OQ-OPS-028 |
| Ordinary browsing | Prohibited — SCN-OPS-031 |

## Break-glass Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Requested
    Requested --> Active: approved or self-activate per policy
    Active --> Expired: time limit
    Active --> Revoked: manual revoke
    Expired --> PostReview: mandatory review
    Revoked --> PostReview
    PostReview --> Closed
    Closed --> [*]
```

## High-Risk Action Table

| Action | Audit | Break-glass eligible |
|--------|-------|----------------------|
| Provider suspension | Yes | No — normal workflow |
| Identity merge | Yes | No |
| Finance adjustment | Yes | No |
| Emergency data access | Yes | Yes — documented |
| Policy version publish | Yes | No |

## Emergency Access Decision Flow

1. Super Admin documents emergency reason
2. Break-glass session activated with time limit
3. All actions fully audited
4. Session expires automatically
5. Post-access review mandatory — SCN-OPS-030

## Prohibited Break-glass Behaviours

1. Routine browsing under break-glass — SCN-OPS-031
2. Break-glass without reason
3. Non-Super Admin break-glass
4. Break-glass session without post-review

## Related Requirements

- [FR-OPS-041](functional-requirements-catalog.md#fr-ops-041--audit-event-creation) through [FR-OPS-043](functional-requirements-catalog.md#fr-ops-043--post-break-glass-review)
