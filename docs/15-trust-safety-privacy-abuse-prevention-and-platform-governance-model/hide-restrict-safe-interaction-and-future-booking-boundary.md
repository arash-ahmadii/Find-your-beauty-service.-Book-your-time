# Hide, Restrict, Safe Interaction and Future Booking Boundary

**Status:** `DECIDED`  
**Related:** [Domain 08 — Discovery](../08-map-search-and-discovery/)

## Customer Hide Versus Provider Restriction

| | Customer Hide | Provider future-booking restriction |
|---|---------------|-------------------------------------|
| Actor | Customer | Provider via controlled workflow |
| Scope | Personal discovery only — `DECIDED` | Policy-defined operational action — OQ-TRUST-022 |
| Public visibility | Unchanged for others — `DECIDED` | May affect booking eligibility |
| Allegation effect | None — `DECIDED` | None public by default |
| Platform block | No | No free platform-wide block — `DECIDED` |

## Customer Hide Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Active
    Active --> Hidden: customer hides entity
    Hidden --> Active: customer unhides
```

Eligible entities: Provider Organisation, public Branch, publicly discoverable Professional — `DECIDED`.

## Provider Restriction Decision Flow

```mermaid
flowchart TD
    REQ[Restriction request] --> DOC{Documented serious misconduct?}
    DOC -->|No| DENY[Denied — anti-retaliation]
    DOC -->|Yes| CASE[Safety or ops Case]
    CASE --> REVIEW[Controlled review]
    REVIEW --> APPLY[Policy-defined restriction]
```

Anti-discrimination and Complaint-avoidance — `DECIDED`. Mutual block — `FUTURE_PHASE`.

## Related Requirements

- [FR-TRUST-022](functional-requirements-catalog.md#fr-trust-022--customer-hide) through [FR-TRUST-024](functional-requirements-catalog.md#fr-trust-024--anti-retaliation-restriction)
