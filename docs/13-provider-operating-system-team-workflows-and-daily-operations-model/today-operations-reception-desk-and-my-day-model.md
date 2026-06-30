# Today Operations, Reception Desk and My Day Model

**Status:** `DECIDED`  
**Related:** [Domain 12 — Customer notifications](../12-customer-experience-notifications-reviews-complaints-and-retention-model/notification-classification-delivery-and-preference-model.md)

## Daily Operational Hierarchy

```mermaid
flowchart TB
    subgraph owner_mgr [Owner / Manager]
        TO[Today Operations]
    end
    subgraph reception [Reception / Owner / Manager]
        RD[Reception Desk]
    end
    subgraph pro [Professional]
        MD[My Day]
    end
    subgraph fin [Finance Access]
        FS[Finance Summary]
    end
    TO --> RD
    RD --> MD
```

## Today Operations (Owner, Manager)

May include: booking count, upcoming, checked-in, in progress, completed, cancellations, no-shows, schedule/booking conflicts, service/pro issues, consultation work — `DECIDED`.

Must distinguish: **actionable issue**, **informational event**, **completed operational event** — `DECIDED`. Not a finance ledger, CRM or HR system — `DECIDED`.

## Reception Desk

| Supported | Restricted |
|-----------|------------|
| Next arrivals, check-in queue | Ownership settings |
| Walk-in creation | Role delegation |
| Pay at Venue recording — Domain 11 | Settlement details |
| Booking changes within policy | Full financial reporting |
| Customer contact context | Verification documents |
| Flag issues for Owner/Manager | Service policy changes |
| | Portfolio management |

Reception must not finalise Customer No-show by default — `DECIDED`. Late-arrival rules: OQ-PROVOPS-004.

## My Day (Professional)

| Default visible | Default hidden |
|-----------------|----------------|
| Own appointments | Unrelated staff calendars |
| Service details for delivery | Org-wide finance |
| Valid customer contact context | Unrelated customer history |
| Own schedule/availability | Internal platform notes |
| Own portfolio where authorised | Verification documents |

Additional access only from other scoped roles — `DECIDED`.

## Finance Summary (Finance Access)

Summary-oriented per Domain 11; no team management authority — `DECIDED`.

## Operational Alert Taxonomy

| Type | Example | Priority |
|------|---------|----------|
| Actionable | Schedule conflict unresolved | High |
| Actionable | Consultation response due | High |
| Informational | Booking cancelled | Medium |
| Completed | Check-in done | Low |

Alert priority rules: OQ-PROVOPS-003.

## Action Priority Table

| Priority | Event type | Typical actor | Response |
|----------|------------|---------------|----------|
| P1 — Immediate | Unresolved schedule-booking conflict | Owner, Manager | Resolve before customer impact |
| P1 — Immediate | Invalid or unassigned booking | Owner, Manager, Reception | Assign or escalate |
| P2 — Same day | Consultation response due | Owner, Manager, Professional | Respond per Domain 09 |
| P2 — Same day | Suspected Customer No-show | Reception flag; Manager review | Review queue |
| P3 — Informational | Booking cancelled | Reception, Manager | Update desk context |
| P3 — Informational | Completed service | Professional | History only |

## Role-Specific Daily Context Matrix

| Element | Today Ops | Reception Desk | My Day | Finance |
|---------|-----------|----------------|--------|---------|
| Branch selection | Yes | Yes | Implicit branch | Scoped |
| Check-in action | Yes | Yes | No default | No |
| Walk-in entry | Yes | Yes | No | No |
| Own appointments | All branch | All branch | Own only | No |
| Conflicts queue | Yes | Flag | Own | No |

## Invalid Daily Workspace Behaviours

1. Reception sees settlement ledger
2. Professional sees all-branch calendar by default
3. Finance Access invites team members
4. Today Operations without Branch context
5. Consultation inbox as unrestricted chat

## Related Requirements

- [FR-PROVOPS-011](functional-requirements-catalog.md#fr-provops-011--today-operations) through [FR-PROVOPS-014](functional-requirements-catalog.md#fr-provops-014--finance-summary-boundary)
