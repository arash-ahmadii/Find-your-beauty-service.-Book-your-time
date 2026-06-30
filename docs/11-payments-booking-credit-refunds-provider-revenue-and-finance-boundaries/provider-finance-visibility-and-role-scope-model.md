# Provider Finance Visibility and Role Scope Model

**Status:** `DECIDED`  
**Related:** [Domain 07 — Roles and Finance Access](../07-identity-organisation-and-provider-model/)

## Provider App Finance Purpose

Operational and summary-oriented finance visibility — not a full accounting system — `DECIDED`.

## V1 Permitted Summary Metrics

| Metric | Visible when |
|--------|--------------|
| Sales today | Finance Access / Owner |
| Upcoming booking value | Per role scope |
| Completed booking value | Per role scope |
| Pay at Venue due or recorded | Owner, Manager, Reception — operational |
| Booking Credit-funded status | Future activation |
| Platform fee summary | Where valid per commercial rules |
| Payout status | Future settlement |
| Basic export request | Finance Access — `ASSUMPTION` |

## Restricted in Provider App V1

| Capability | Status |
|------------|--------|
| Full accounting ledger | `OUT_OF_SCOPE` |
| Tax-reporting engine | `OUT_OF_SCOPE` |
| Complex invoicing | `OUT_OF_SCOPE` |
| Manual bank reconciliation | `OUT_OF_SCOPE` |
| Uncontrolled accounting adjustments | `OUT_OF_SCOPE` |
| Month close | `OUT_OF_SCOPE` |
| Advanced P&L | `OUT_OF_SCOPE` |
| Multi-level commission engine | `OUT_OF_SCOPE` |

Complex finance belongs to Operations Console or future Provider Web Dashboard — `DECIDED`.

## Finance Visibility Matrix

| Data | Owner | Manager | Reception | Professional | Finance Access |
|------|-------|---------|-----------|--------------|----------------|
| Sales today summary | Yes | Delegated — ASSUMPTION | No | No | Yes |
| Upcoming booking value | Yes | Yes | Limited — ASSUMPTION | Own only — ASSUMPTION | Yes |
| Pay at Venue record payment | Yes | Yes | Yes | Configurable | View |
| Settlement detail | Yes | Restricted | No | No | Yes |
| Payout status — future | Yes | Restricted | No | No | Yes |
| Export request | Yes | Delegated | No | No | Yes |

## Provider Role Finance Scope Table

| Role | Organisation scope | Branch scope |
|------|-------------------|--------------|
| Owner | Full org | All branches |
| Finance Access | Per assignment | Per assignment |
| Manager | Delegated | Assigned branches |
| Reception | Operational payment only | Assigned branch |
| Professional | No finance default | No |

Finance Access is separate from general Manager or Reception access — `DECIDED`.

## Permitted Summary Versus Restricted Detail

| Permitted V1 | Restricted |
|--------------|------------|
| Aggregate booking values | Full settlement ledger |
| Due/recorded payment status | Other providers' data |
| Own branch summaries | Cross-org data |
| Export request initiation | Raw customer payment instruments |

## Finance Action Audit Matrix

| Action | Audit required |
|--------|------------------|
| View finance summary | Sensitive access — ASSUMPTION |
| Record Pay at Venue payment | Yes |
| Export request | Yes |
| Access settlement data | Yes |

## Customer Privacy Implications

Finance views must not expose unnecessary customer PII beyond operational need — Domain 03.

## Future Provider Web Dashboard Boundary

Advanced reporting, deeper settlement views — `FUTURE_PHASE`.

## Related Requirements

- [FR-PAY-022](functional-requirements-catalog.md#fr-pay-022--provider-finance-summary-visibility)
- [FR-PAY-023](functional-requirements-catalog.md#fr-pay-023--reception-finance-restriction)
- [FR-PAY-024](functional-requirements-catalog.md#fr-pay-024--finance-access-scoped-visibility)
- [FR-PAY-026](functional-requirements-catalog.md#fr-pay-026--no-full-accounting-provider-app)
