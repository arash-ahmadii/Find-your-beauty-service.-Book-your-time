# Operations Finance Controls and Audit Boundary Model

**Status:** `DECIDED`  
**Related:** [Domain 07 — Platform roles](../07-identity-organisation-and-provider-model/)

## Internal Operations Finance Purpose

Controlled finance operations for disputes, adjustments, refunds, settlements and exceptions — without uncontrolled balance editing — `DECIDED`.

## Support Versus Finance Operations Separation

Finance-sensitive actions separated from ordinary Support where sensitive data not required — `DECIDED`. Exact permissions: OQ-PAY-024.

## Operations Console Capabilities (Future-Ready)

| Capability | V1 boundary |
|------------|-------------|
| Payment dispute review | Documented; Pay at Venue disputes |
| Booking Credit adjustment review | When credit activated |
| Refund review | Per policy |
| Provider settlement review | Future |
| Platform fee review | Future |
| Financial exception handling | Audited |
| Finance audit review | Required |

## High-Risk Finance Action Matrix

| Action | Authorised role | Reason | Audit | Before/after |
|--------|-----------------|--------|-------|--------------|
| Credit Adjustment | Operations Finance | Required | Yes | Yes |
| Refund approval | Operations Finance | Required | Yes | Yes |
| Dispute resolution | Operations Finance / Support | Per case | Yes | Yes |
| Settlement override | Operations Finance | Required | Yes | Yes |
| Manual balance edit | — | **Forbidden** | — | — |

## Internal Role Access Matrix

| Role | Disputes | Credit adjust | Refund approve | Settlement | Raw payment data |
|------|----------|---------------|----------------|------------|------------------|
| Support | Limited | No | No | No | Minimal |
| Finance Operations | Yes | Yes | Yes | Yes | Per need |
| Platform Admin | Escalation | Escalation | Escalation | Yes | Audited |

## Finance Exception Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Reported
    Reported --> UnderReview
    UnderReview --> Approved
    UnderReview --> Rejected
    Approved --> Executed
    Executed --> Audited
    Rejected --> [*]
    Audited --> [*]
```

## Audit Event Requirements

Every high-risk action records: actor, timestamp, reason, before state, after state, linked booking/credit case.

## Dual-Control Future Boundary

High-value adjustments may require dual approval — `OPEN_DECISION` — [OQ-PAY-028](payments-finance-open-decisions.md#oq-pay-028--dual-approval-requirements-for-high-value-adjustments).

## Prohibited Operations Actions

1. Uncontrolled balance editing without ledger event
2. Silent overwrite of provider payment record on dispute
3. Refund without eligibility evaluation
4. Settlement creation without platform collection evidence
5. Copying production financial data to staging without controls — RISK-PAY-022

## Financial Incident Escalation

Policy: `OPEN_DECISION` — [OQ-PAY-027](payments-finance-open-decisions.md#oq-pay-027--financial-incident-escalation-policy).

## Related Requirements

- [FR-PAY-015](functional-requirements-catalog.md#fr-pay-015--controlled-operations-credit-adjustment)
- [FR-PAY-025](functional-requirements-catalog.md#fr-pay-025--operations-finance-review-controls)
- [SM-PAY-011](financial-state-atlas.md#sm-pay-011--financial-adjustment-lifecycle)
