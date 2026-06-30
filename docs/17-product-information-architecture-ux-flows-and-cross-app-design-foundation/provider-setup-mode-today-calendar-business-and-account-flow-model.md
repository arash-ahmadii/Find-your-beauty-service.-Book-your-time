# Provider Setup Mode, Today, Calendar, Business and Account Flow Model

**Status:** `DECIDED`  
**Related:** [Domain 13](../13-provider-operating-system-team-workflows-and-daily-operations-model/)

## Setup Mode Versus Live Operations

```mermaid
stateDiagram-v2
    [*] --> SetupMode: Draft Pending Changes Requested
    SetupMode --> LiveOps: Published and role permits
    LiveOps --> SetupMode: Changes Requested regression
```

Provider Setup Mode must not present empty Live Operations dashboard as primary experience — `DECIDED`.

## Setup Mode Versus Live Operations Matrix

| State | Primary experience |
|-------|-------------------|
| Draft | Setup checklist, missing actions |
| Pending Verification | Verification status, next action |
| Changes Requested | Required corrections |
| Published + authorised | Live Operations |

## Today / Calendar / Business / Account Responsibility

| Surface | Responsibility |
|---------|----------------|
| Today Operations | Owner/Manager daily ops |
| Reception Desk | Check-in queue, arrivals |
| My Day | Professional own appointments |
| Calendar | Schedules, conflicts, blocked time |
| Business | Profile, team, services, availability, Portfolio |
| Account | Personal session, preferences |

## Role-Specific Operational Entry

| Action | Typical role |
|--------|--------------|
| Walk-in entry | Reception, Manager — authorised |
| Check-in | Reception |
| Service in progress / complete | Professional |
| Schedule conflict view | Manager, Owner |
| Finance summary | Finance Access, Owner |

## Invalid Provider Flow Examples

1. Reception modifying restricted service pricing
2. Professional completing another Professional's appointment without authority
3. Live dashboard shown during Draft with no checklist
4. Calendar exposing complaint evidence

## Related Requirements

- [FR-IAUX-020](functional-requirements-catalog.md#fr-iaux-020--provider-setup-mode-priority) through [FR-IAUX-022](functional-requirements-catalog.md#fr-iaux-022--provider-live-operations-entry)
