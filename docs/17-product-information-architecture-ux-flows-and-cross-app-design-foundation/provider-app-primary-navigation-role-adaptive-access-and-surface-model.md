# Provider App Primary Navigation, Role-Adaptive Access and Surface Model

**Status:** `DECIDED`  
**Related:** [Domain 07](../07-identity-organisation-and-provider-model/) · [Domain 13](../13-provider-operating-system-team-workflows-and-daily-operations-model/)

## Primary Conceptual Areas

| Area | Purpose |
|------|---------|
| **Today** | Operational entry — role-adaptive |
| **Calendar** | Appointment and schedule context |
| **Business** | Organisation configuration within role scope |
| **Account** | Personal identity and session |

No separate applications for Owner, Manager, Reception, Professional or Finance Access — `DECIDED`. Shared navigation must not grant shared authority — `DECIDED`.

## Provider App Information Architecture

```mermaid
flowchart TB
    NAV[Shared Primary Navigation]
    NAV --> TODAY[Today]
    NAV --> CAL[Calendar]
    NAV --> BIZ[Business]
    NAV --> ACC[Account]
    TODAY --> TO[Today Operations - Owner Manager]
    TODAY --> RD[Reception Desk]
    TODAY --> MD[My Day - Professional]
    TODAY --> FIN[Finance summary - Finance Access]
```

## Role-to-Surface Matrix

| Role | Today | Calendar | Business | Account |
|------|-------|----------|----------|---------|
| Owner | Full ops | Authorised scope | Full authorised | Personal |
| Manager | Full ops | Authorised scope | Authorised subset | Personal |
| Reception | Reception Desk | Branch ops only | Restricted | Personal |
| Professional | My Day | Own schedule | Own authorised | Personal |
| Finance Access | Finance summary | — | No broad mgmt | Personal |

## Multi-Role Resolution

When user holds multiple roles, effective permissions are union of role scopes with least-privilege for conflicting actions — per Domain 07/13.

## Prohibited Provider Navigation Behaviours

1. Separate app per role
2. Navigation visibility implying hidden Business authority for Reception
3. Professional viewing unrelated calendars by default
4. Finance Access gaining team management through finance summary visibility

## Related Requirements

- [FR-IAUX-017](functional-requirements-catalog.md#fr-iaux-017--provider-app-shared-navigation) through [FR-IAUX-022](functional-requirements-catalog.md#fr-iaux-022--provider-live-operations-entry)
