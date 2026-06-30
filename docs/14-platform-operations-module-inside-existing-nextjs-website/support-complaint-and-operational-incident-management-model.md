# Support, Complaint and Operational Incident Management Model

**Status:** `DECIDED`  
**Related:** [Domain 12 — Complaints](../12-customer-experience-notifications-reviews-complaints-and-retention-model/complaint-support-case-and-private-resolution-model.md) · [Domain 13 — Conflicts](../13-provider-operating-system-team-workflows-and-daily-operations-model/schedule-leave-availability-and-operational-conflict-model.md)

## Support Agent Boundaries

Support Agent access is **case-limited and purpose-limited** — `DECIDED`.

| Permitted | Default denied |
|-----------|----------------|
| Assigned case booking/account context | Unrelated customer history |
| Relevant Provider context for case | Unrelated Provider data |
| Structured case updates | Verification documents |
| Escalation within workflow | Settlement data |
| Resolution where permitted | Booking Credit adjustment |
| | Broad role-management |
| | Suspension controls |

## Support and Incident Lifecycle

```mermaid
flowchart LR
    INTAKE[Case intake] --> ASSIGN[Assigned to Support]
    ASSIGN --> WORK[Investigation]
    WORK --> ESC[Escalate to Finance or Ops]
    WORK --> RES[Resolution]
    ESC --> RES
    RES --> CLOSE[Closed with outcome]
```

## Case-Context Access Matrix

| Context type | Support visibility | Escalation target |
|--------------|-------------------|-------------------|
| Booking incident | Case-scoped booking | Operations Admin |
| Provider cancellation incident | Case-scoped | Operations Admin |
| Operational conflict | Case-scoped summary | Operations Admin |
| Payment dispute | Summary only | Finance Operations |
| Complaint | Domain 12 boundaries | Moderation referral separate |

## Internal Versus External Communication Table

| Channel | Customer-visible | Provider-visible | Internal only |
|---------|------------------|----------------|---------------|
| Structured case update | When policy sends | When policy sends | Investigation notes |
| Internal note | No | No | Yes — scoped |
| Live chat | OUT_OF_SCOPE V1 | OUT_OF_SCOPE V1 | — |

Support communication must not become unrestricted live chat — `DECIDED`.

## Escalation Matrix

| From | To | Trigger |
|------|-----|---------|
| Support Agent | Finance Operations | Payment dispute — SCN-OPS-016 |
| Support Agent | Operations Admin | Suspension need, conflict |
| Support Agent | Moderator | Public content referral — not full complaint evidence |

## Prohibited Support Actions

1. Access unrelated customer private history — SCN-OPS-015
2. Suspend Provider without authority
3. Edit Booking Credit balance
4. Use case thread as unrestricted chat

## Related Requirements

- [FR-OPS-025](functional-requirements-catalog.md#fr-ops-025--support-case-access-limitation) through [FR-OPS-027](functional-requirements-catalog.md#fr-ops-027--internal-note-privacy)
