# Incident Severity, Triage, Escalation and Case Routing Model

**Status:** `DECIDED`

## Severity Levels

| Level | Examples — `DECIDED` |
|-------|----------------------|
| **Low** | Minor content concern; isolated minor conduct |
| **Medium** | Repeated cancellations; misleading profile; review manipulation concern |
| **High** | Credible private-media misuse; impersonation; serious harassment; threat; fraudulent location |
| **Critical** | Credible immediate threat; serious child-safety concern; major account compromise; serious sensitive-data exposure |

Severity influences: queue priority, access scope, response urgency, protective-action eligibility, escalation route, audit expectations — `DECIDED`. Response deadlines — OQ-TRUST-004, OQ-TRUST-005.

## Severity-Triage Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Received
    Received --> Triaged
    Triaged --> SeverityAssigned
    SeverityAssigned --> Routed
    Routed --> InReview
    InReview --> SeverityReassessed: new evidence
    SeverityReassessed --> InReview
    InReview --> Closed
```

## Case-Routing Table

| Severity | Primary route | Escalation |
|----------|---------------|------------|
| Low | Moderation or Support | Ops if repeated |
| Medium | Safety Case — Ops assignment | OQ-TRUST-001 |
| High | Safety Case — priority queue | Sensitive evidence scope |
| Critical | Urgent Safety Case | OQ-TRUST-005; child protocol OQ-TRUST-012 |

Support may receive and escalate but not auto-grant full evidence access — `DECIDED` Domain 14.

## Prohibited Triage Behaviours

1. Critical child case as ordinary support ticket — RISK-TRUST-001
2. Severity assigned without reassessment path
3. Volume of reports alone increases severity
4. Emergency law-enforcement claims in product workflow — `OUT_OF_SCOPE`

## Related Requirements

- [FR-TRUST-007](functional-requirements-catalog.md#fr-trust-007--incident-severity-assignment) through [FR-TRUST-009](functional-requirements-catalog.md#fr-trust-009--case-routing)
