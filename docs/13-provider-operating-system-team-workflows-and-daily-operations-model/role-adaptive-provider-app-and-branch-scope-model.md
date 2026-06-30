# Role-adaptive Provider App and Branch Scope Model

**Status:** `DECIDED`  
**Related:** [Domain 07 — Roles](../07-identity-organisation-and-provider-model/provider-role-and-permission-model.md)

## One Provider App Principle

One application; role-adaptive experience; no separate Owner/Manager/Reception/Professional/Finance apps — `DECIDED`.

## Role-and-Scope Hierarchy

```mermaid
flowchart TB
    ORG[Provider Organisation]
    ORG --> BR1[Branch A]
    ORG --> BR2[Branch B]
    BR1 --> PRO1[Professional scope]
    BR1 --> REC[Reception scope]
    ORG --> FIN[Finance Access scope]
    USER[User] --> ROLES[Active Roles]
    ROLES --> ORG
    ROLES --> BR1
```

## Provider-Side Roles

| Role | Default scope |
|------|---------------|
| Owner | Organisation + all Branches |
| Manager | Delegated Branches |
| Reception | Assigned Branch operations |
| Professional | Own appointments + delegated |
| Finance Access | Finance summary per assignment |

Provider roles distinct from Platform internal roles — `DECIDED`.

## Capability Visibility Matrix (Summary)

| Capability | Owner | Manager | Reception | Professional | Finance |
|------------|-------|---------|-----------|--------------|---------|
| Today Operations | Yes | Yes | Via desk | No | No |
| Reception Desk | Yes | Yes | Yes | No | No |
| My Day | If also Pro | If also Pro | No | Yes | No |
| Team invite | Yes | Delegated | No | No | No |
| Finance summary | Yes | Restricted | No | No | Yes |
| Service price edit | Yes | Delegated | No | No | No |
| Platform admin | No | No | No | No | No |

## Branch Switching Rules

| Rule | Detail |
|------|--------|
| User selects authorised Branch context | `DECIDED` |
| Data filtered to selected Branch | `DECIDED` |
| Cross-branch view Owner only where authorised | `DECIDED` |
| Multi-branch future-compatible | `DECIDED` |

## Multi-Role Resolution Matrix

| User roles | Effective capabilities |
|------------|------------------------|
| Professional only | My Day, own calendar, own availability |
| Reception only | Reception Desk, Branch calendar where authorised |
| Professional + Owner | Union of Professional and Owner scopes per Branch |
| Finance Access only | Finance summary; no calendar or team admin |
| Manager + Reception | Reception Desk + delegated Manager capabilities |
| Owner + Finance Access | Full Owner ops plus finance summary |

Additional access must come only from the additional scoped role — `DECIDED`.

## Forbidden Scope Escalations

1. Reception → Finance Access without Owner grant
2. Professional → unrelated staff calendar
3. Provider user → Platform Operations Console
4. Branch A user → Branch B data without scope
5. Finance Access → team management by default

## Access-Denied Behaviour

Clear denial without exposing existence of restricted data where policy requires — `ASSUMPTION` aligned Domain 03.

## Related Requirements

- [FR-PROVOPS-004](functional-requirements-catalog.md#fr-provops-004--one-role-adaptive-provider-app) through [FR-PROVOPS-010](functional-requirements-catalog.md#fr-provops-010--selected-branch-scope)
