# Internal Trust, Safety Access, Audit and Accountability Model

**Status:** `DECIDED`  
**Related:** [Domain 14 — Audit and Break-glass](../14-platform-operations-module-inside-existing-nextjs-website/audit-security-break-glass-and-internal-accountability-model.md)

## Internal Access and Responsibility Matrix

| Role | Safety intake | Full sensitive evidence | Protective Action |
|------|---------------|-------------------------|-------------------|
| Support Agent | Receive, classify, escalate — `DECIDED` | No default | No |
| Operations Admin | Handle until dedicated role — OQ-TRUST-001 | Case-scoped | Authorised scope |
| Super Admin | Escalation | Break-glass emergency only | Domain 14 |
| Moderator | Public content referral | No private Complaint/Consultation default | Content protective only |
| Finance | Payment fraud path | Payment case minimum | No |

Dedicated Trust and Safety role — `OPEN_DECISION` OQ-TRUST-001.

## Sensitive-Action Audit Matrix

Required attributes — `DECIDED`: actor, role, scope, case, reason, timestamp, before/after context, review outcome.

## Safety Case Assignment Flow

```mermaid
flowchart LR
    INTAKE[Report intake] --> TRIAGE[Triage + severity]
    TRIAGE --> ASSIGN[Case owner assigned]
    ASSIGN --> WORK[Investigation]
    WORK --> ACTION[Protective or enforcement]
    ACTION --> AUDIT[Audit + post-review]
```

Break-glass excluded from ordinary Safety workflow — Domain 14 — `DECIDED`. Internal notes not gossip — `DECIDED`.

## Prohibited Internal Access

1. Support full sensitive evidence without case — SCN-TRUST-016
2. Break-glass for routine case browsing — SCN-TRUST-029
3. Share private evidence outside case — SCN-TRUST-034

## Related Requirements

- [FR-TRUST-028](functional-requirements-catalog.md#fr-trust-028--audit-record-for-sensitive-action) · [FR-TRUST-029](functional-requirements-catalog.md#fr-trust-029--internal-role-and-case-scope-validation)
