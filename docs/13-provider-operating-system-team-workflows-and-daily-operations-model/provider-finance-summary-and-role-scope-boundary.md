# Provider Finance Summary and Role Scope Boundary

**Status:** `DECIDED`  
**Related:** [Domain 11 — Finance](../11-payments-booking-credit-refunds-provider-revenue-and-finance-boundaries/provider-revenue-settlement-and-payout-visibility-model.md)

## Provider App Finance Purpose

Summary-oriented finance visibility — not full accounting, payroll or settlement operations — `DECIDED`.

## Finance Visibility Matrix

| Data | Owner | Manager | Finance Access | Reception | Professional |
|------|-------|---------|----------------|-----------|--------------|
| Revenue summary | Yes | Restricted | Yes — scoped | No default | No |
| Payout status | Yes | Restricted | Yes — scoped | No | No |
| Booking Credit | Future | Future | Future | No | No |
| Settlement details | Domain 11 | Restricted | Scoped | No | No |
| Pay at Venue record | Yes | Yes | View | Yes — record | No |
| Team payroll | No | No | No | No | No |

Finance Access alone must not grant calendar, service, team or public-profile authority — `DECIDED`. Owner grants/revokes Finance Access — `DECIDED`.

## Summary vs Restricted Finance Data

| Permitted summary | Restricted |
|-------------------|------------|
| Period totals | Full ledger |
| Payout status indicator | Manual adjustments |
| Export request — OQ-PROVOPS-020 | Tax filing |

Exact finance-summary metrics: OQ-PROVOPS-019. Provider Web Dashboard: `FUTURE_PHASE` — OQ-PROVOPS-021.

## Invalid Finance Access Examples

1. Finance Access user invites Manager
2. Reception views settlement breakdown
3. Provider App becomes payroll engine
4. Finance summary shows unrelated Branch without scope

## Related Requirements

- [FR-PROVOPS-014](functional-requirements-catalog.md#fr-provops-014--finance-summary-boundary) · [FR-PROVOPS-043](functional-requirements-catalog.md#fr-provops-043--finance-scope-auditability)
