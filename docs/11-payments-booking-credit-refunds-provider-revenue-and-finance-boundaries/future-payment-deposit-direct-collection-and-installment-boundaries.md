# Future Payment, Deposit, Direct Collection and Installment Boundaries

**Status:** `DECIDED` (boundaries); capabilities `FUTURE_PHASE` unless noted

This document defines future paths without selecting providers or claiming legal compliance.

## Capability Register

### CAP-PAY-001 — Booking Credit Activation

| Field | Value |
|-------|-------|
| **Problem solved** | Prepaid platform-limited booking payment |
| **Dependency** | Payment provider, legal review, ledger |
| **Activation trigger** | Activation gate satisfied — [booking-credit-ledger-and-activation-gate-model.md](booking-credit-ledger-and-activation-gate-model.md) |
| **Legal/operational blocker** | OQ-PAY-001, OQ-PAY-003 |
| **Technical boundary now** | Immutable ledger, derived balance, no wallet |
| **Not in active V1** | Disabled by default |
| **Risk** | RISK-PAY-001 |
| **Status** | `FUTURE_PHASE` |

### CAP-PAY-002 — Deposit

| Field | Value |
|-------|-------|
| **Problem solved** | Partial upfront commitment for high-value services |
| **Dependency** | Payment gateway, refund policy, booking holds — Domain 10 |
| **Activation trigger** | Product + legal approval — OQ-PAY-021 |
| **Legal/operational blocker** | OQ-PAY-003, OQ-PAY-022 |
| **Technical boundary now** | Separate from reservation; ledger/hold release rules |
| **Not in active V1** | `OUT_OF_SCOPE` V1 |
| **Risk** | RISK-PAY-011 |
| **Status** | `FUTURE_PHASE` |

### CAP-PAY-003 — Direct Online Payment

| Field | Value |
|-------|-------|
| **Problem solved** | Customer pays online at booking |
| **Dependency** | Payment gateway adapter — BOUNDARY policy Domain 05 |
| **Activation trigger** | OQ-PAY-001, OQ-PAY-023 |
| **Legal/operational blocker** | OQ-PAY-003 |
| **Technical boundary now** | Slot hold + verified callback; no native in-app V1 |
| **Not in active V1** | `OUT_OF_SCOPE` V1 native; web future |
| **Risk** | RISK-PAY-013, RISK-PAY-019 |
| **Status** | `FUTURE_PHASE` |

### CAP-PAY-004 — Full Platform-Collected Payment

| Field | Value |
|-------|-------|
| **Problem solved** | Platform collects full service value |
| **Dependency** | CAP-PAY-003 + settlement |
| **Activation trigger** | Commercial agreement — OQ-PAY-013 |
| **Legal/operational blocker** | Tax, settlement — OQ-PAY-022, OQ-PAY-023 |
| **Technical boundary now** | Fee + settlement separation |
| **Not in active V1** | `FUTURE_PHASE` |
| **Risk** | RISK-PAY-008 |
| **Status** | `FUTURE_PHASE` |

### CAP-PAY-005 — Provider Settlement Automation

| Field | Value |
|-------|-------|
| **Problem solved** | Pay providers for platform-collected funds |
| **Dependency** | Payout provider — OQ-PAY-017 |
| **Activation trigger** | Settlement policy approved |
| **Legal/operational blocker** | OQ-PAY-016, OQ-PAY-018 |
| **Technical boundary now** | No auto settlement for Pay at Venue |
| **Not in active V1** | `FUTURE_PHASE` |
| **Risk** | RISK-PAY-008, RISK-PAY-024 |
| **Status** | `FUTURE_PHASE` |

### CAP-PAY-006 — Refund Automation

| Field | Value |
|-------|-------|
| **Problem solved** | Automated refund to source |
| **Dependency** | Gateway refund API, policy engine |
| **Activation trigger** | Refund policy — OQ-PAY-019, OQ-PAY-020 |
| **Technical boundary now** | Ledger events; no manual overwrite |
| **Not in active V1** | Manual/review path first — ASSUMPTION |
| **Risk** | RISK-PAY-009 |
| **Status** | `FUTURE_PHASE` |

### CAP-PAY-007 — Payment Gateway Adapter

| Field | Value |
|-------|-------|
| **Problem solved** | External payment collection |
| **Dependency** | Provider selection — OQ-PAY-001 |
| **Activation trigger** | Integration phase |
| **Technical boundary now** | Domain 05 adapter policy |
| **Not in active V1** | No provider selected |
| **Risk** | RISK-PAY-019 |
| **Status** | `FUTURE_PHASE` |

### CAP-PAY-008 — Installment Provider Adapter

| Field | Value |
|-------|-------|
| **Problem solved** | Customer pays in installments for eligible bookings |
| **Dependency** | External financial provider — OQ-PAY-026 |
| **Activation trigger** | Legal + provider contract |
| **Legal/operational blocker** | Platform must not become lender |
| **Technical boundary now** | Adapter receives approved result only |
| **Not in active V1** | `OUT_OF_SCOPE` V1 internal debt |
| **Risk** | RISK-PAY-018 |
| **Status** | `FUTURE_PHASE` |

### CAP-PAY-009 — Tax and Invoice Integration

| Field | Value |
|-------|-------|
| **Problem solved** | Official tax documents |
| **Dependency** | Legal review — OQ-PAY-023 |
| **Activation trigger** | Regulatory approval |
| **Not in active V1** | No regulatory claims in docs |
| **Risk** | RISK-PAY-017 |
| **Status** | `FUTURE_PHASE` |

### CAP-PAY-010 — Provider Commercial Plan Linkage

| Field | Value |
|-------|-------|
| **Problem solved** | Fee rules per plan |
| **Dependency** | OQ-PAY-013, OQ-PAY-014 |
| **Technical boundary now** | Versioned fee rule snapshot |
| **Status** | `FUTURE_PHASE` |

## Installment External Provider Rule

| Rule | Status |
|------|--------|
| Installments via external financial provider only | `DECIDED` |
| Platform must not become lender | `DECIDED` |
| Platform must not run credit scoring or collection | `DECIDED` |
| Platform may receive approved payment/settlement result | `DECIDED` |

## No Future Mode May Bypass

- Immutable ledger for credit
- Audit trail for financial changes
- Cancellation ≠ refund separation
- Provider-collected vs platform-collected separation

## Related Requirements

- [FR-PAY-027](functional-requirements-catalog.md#fr-pay-027--future-external-installment-adapter)
- [FR-PAY-010](functional-requirements-catalog.md#fr-pay-010--booking-credit-activation-gate)
