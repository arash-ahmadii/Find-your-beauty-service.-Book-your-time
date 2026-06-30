# Work Queues, Case Management and Assignment Model

**Status:** `DECIDED`  
**Related:** [Domain 12 — Complaints](../12-customer-experience-notifications-reviews-complaints-and-retention-model/complaint-support-case-and-private-resolution-model.md)

## Queue-driven Operations Purpose

Platform Operations Module is **case-driven and queue-driven** — not an unrestricted view-and-edit-everything admin panel — `DECIDED`.

## Initial Queue Categories

| Queue | V1 active |
|-------|-----------|
| Provider Verification | Yes |
| Provider Publication Readiness | Yes |
| Provider Suspension, Reinstatement and Archival | Yes |
| Branch and Public Location Governance | Yes |
| Complaint and Support | Yes |
| Review and Public Content Moderation | Yes |
| Booking Incident and Operational Conflict | Yes |
| Payment Dispute | Future — Domain 11 |
| Booking Credit Adjustment | Future |
| Refund Review | Future |
| Account Recovery, Merge and Deletion | Yes |
| Security and Audit Escalation | Yes |

Future payment queues remain disabled until approved — `DECIDED`.

## Case Definition

Each **Case** includes: case type, related Marketplace entities, priority, status, assigned owner, assignment history, due/escalation context where applicable, audit timeline, resolution outcome — `DECIDED`.

Cases must not become unrestricted internal chat threads — `DECIDED`.

## Case Lifecycle

```mermaid
stateDiagram-v2
    [*] --> New
    New --> Triaged: queue intake
    Triaged --> Assigned: owner set
    Assigned --> InProgress: work started
    InProgress --> PendingExternal: waiting customer or Provider
    InProgress --> Escalated: higher tier
    Escalated --> InProgress: de-escalated
    InProgress --> Resolved: outcome recorded
    Resolved --> Closed: confirmed
    Closed --> [*]
```

## Queue-to-Role Matrix

| Queue | Primary roles | May assign |
|-------|---------------|------------|
| Provider Verification | Verif. Reviewer | Ops Admin |
| Publication Readiness | Ops Admin | Ops Admin |
| Complaint and Support | Support Agent | Support lead / Ops Admin |
| Moderation | Moderator | Ops Admin |
| Finance — future | Finance Operations | Finance lead |
| Security Escalation | Super Admin, Ops Admin | Super Admin |

## Case Priority Matrix

| Priority | Examples | Escalation |
|----------|----------|------------|
| Critical | Active safety, mass booking harm | Immediate — OQ-OPS-009 |
| High | Suspension with confirmed bookings | Same day |
| Medium | Standard verification | SLA — OQ-OPS-010 |
| Low | Analyst queue volume review | Scheduled |

Exact priority levels — OQ-OPS-008.

## Structured Note Eligibility Rules

| Valid note | Invalid note |
|------------|--------------|
| Case-specific factual update | Unrestricted chat |
| Purpose-limited investigation finding | Unverified allegations as fact |
| Escalation reason with context | Customer profiling beyond case |

Structured notes: attributable, auditable, purpose-limited — `DECIDED`.

## Invalid Case Handling Examples

1. Case closed without resolution outcome
2. Support Agent reassigns to self without audit
3. Queue membership grants suspension authority automatically
4. Case updates used as live chat substitute

## Related Requirements

- [FR-OPS-010](functional-requirements-catalog.md#fr-ops-010--queue-assignment) through [FR-OPS-013](functional-requirements-catalog.md#fr-ops-013--case-resolution-outcome)
