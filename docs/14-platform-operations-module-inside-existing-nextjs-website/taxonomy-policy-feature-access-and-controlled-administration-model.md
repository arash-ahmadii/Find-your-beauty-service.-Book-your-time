# Taxonomy, Policy, Feature Access and Controlled Administration Model

**Status:** `DECIDED`  
**Related:** [Domain 09 — Service Taxonomy](../09-service-catalogue-pricing-client-eligibility-and-consultation-model/)

## Controlled Platform Administration Purpose

Operations Admin manages authorised platform configuration through **explicit workflows** — not untracked free-form edits — `DECIDED`.

## Controlled Configuration Scope

| Configuration | Authority | V1 restriction |
|---------------|-----------|----------------|
| Service Taxonomy governance | Operations Admin | Versioned workflow |
| Service Template lifecycle | Operations Admin | Controlled actions |
| Public discovery rules | Operations Admin | Audited |
| Provider publication actions | Operations Admin | Case-driven |
| Operational policy versions | Operations Admin | Versioned |
| Moderation-policy versions | Operations Admin | Versioned |
| Feature access flags | Operations Admin | Dangerous flags restricted V1 — `DECIDED` |
| Financial configuration | Restricted | Not broadly editable V1 — `DECIDED` |

## Controlled-Administration Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> PendingApproval: submit
    PendingApproval --> Active: approve
    PendingApproval --> Rejected: reject
    Active --> Superseded: new version
    Active --> RolledBack: safe rollback
    Superseded --> [*]
```

## Configuration Risk Matrix

| Setting | Risk level | Workflow required |
|---------|------------|-------------------|
| Service Taxonomy rename | High | Version + audit |
| Moderation policy version | High | Approval — OQ-OPS-022 |
| Dangerous feature flag | Critical | Blocked V1 broad edit |
| Financial fee configuration | Critical | OUT_OF_SCOPE V1 broad edit |

## Versioning and Rollback Table

| Requirement | Rule |
|-------------|------|
| Versioned | High-risk changes — `DECIDED` |
| Attributable | Actor on every publish |
| Auditable | Immutable history |
| Reversible | Where safely possible — `DECIDED` |

## Prohibited Configuration Actions

1. Free-form edit of financial configuration in V1
2. Dangerous feature-flag change without workflow — SCN-OPS-023
3. Untracked taxonomy change
4. Module stores canonical policy in Host-only storage bypassing API

## Related Requirements

- [FR-OPS-034](functional-requirements-catalog.md#fr-ops-034--taxonomy-lifecycle-action) through [FR-OPS-036](functional-requirements-catalog.md#fr-ops-036--controlled-feature-access)
