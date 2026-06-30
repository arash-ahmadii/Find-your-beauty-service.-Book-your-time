# Payments and Finance Readiness Report

**Status:** `DECIDED` — domain documentation complete  
**Domain:** `11-payments-booking-credit-refunds-provider-revenue-and-finance-boundaries`  
**Related:** [Domain 10 Readiness](../10-availability-booking-scheduling-cancellation-and-waitlist-model/booking-readiness-report.md)

---

## Executive Summary

The **Payments, Booking Credit, Refunds, Provider Revenue and Finance Boundaries** product domain is documented in technology-neutral, implementation-ready language. Financial concept separation, Pay at Venue V1, Booking Credit ledger model with activation gate, refund/cancellation boundaries, provider finance visibility limits, and operations audit controls are defined. Payment provider selection, legal/tax treatment, and Booking Credit activation remain blockers for credit and online payment paths.

---

## Documentation Totals

| Metric | Count |
|--------|-------|
| Concept documents | 9 |
| Supporting catalogs and policies | 6 |
| **Core concepts (traceability)** | **27** |
| Functional requirements (FR-PAY) | **32** |
| Business scenarios (SCN-PAY) | **30** |
| State machines (SM-PAY) | **12** |
| Open decisions (OQ-PAY) | **28** |
| Domain risks (RISK-PAY) | **24** |
| Traceability map rows | **27** |

---

## Confirmed Decisions Ready to Guide Implementation

| Area | Decision |
|------|----------|
| Service Value, Payment Obligation, Collection, Fee, Settlement separate | `DECIDED` |
| Payment status separate from Booking/Attendance | `DECIDED` |
| Cancellation separate from Refund | `DECIDED` |
| Credit Release separate from Credit Refund | `DECIDED` |
| Pay at Venue V1 active payment method | `DECIDED` |
| Provider records payment; operational declaration | `DECIDED` |
| Customer confirmation not required for record completion | `DECIDED` |
| Dispute must not silently overwrite provider record | `DECIDED` |
| No automatic settlement for Pay at Venue | `DECIDED` |
| Booking Value ≠ Platform Revenue for provider-collected | `DECIDED` |
| Booking Credit not a wallet; immutable ledger | `DECIDED` |
| Derived balance; no provider credit edit | `DECIDED` |
| Booking Credit disabled until activation gate | `DECIDED` |
| Provider App finance summary only — no full accounting | `DECIDED` |
| Finance Access scoped; Reception restricted | `DECIDED` |
| Operations high-risk actions audited | `DECIDED` |
| Installments via external provider only | `FUTURE_PHASE` |
| No internal debt/lending V1 | `OUT_OF_SCOPE` V1 |
| Native in-app payment V1 | `OUT_OF_SCOPE` V1 |
| Historical financial records preserved | `DECIDED` |

---

## Blockers Before Implementation

| Blocker | Open Decision | Impact |
|---------|---------------|--------|
| Payment gateway selection | OQ-PAY-001 | Booking Credit and online payment blocked |
| Legal review of credit and payment flows | OQ-PAY-003 | `BLOCKER` for credit activation |
| Booking Credit customer terms | OQ-PAY-004 | Credit purchase blocked |
| Tax and invoice policy | OQ-PAY-022 | No official tax/invoice claims |
| Credit refund policy | OQ-PAY-006 | Refund rules incomplete |

---

## Non-Blocking Decisions That May Wait

| Topic | Open Decision | Notes |
|-------|---------------|-------|
| Pay at Venue timing and windows | OQ-PAY-010, OQ-PAY-012, OQ-PAY-025 | V1 can use conservative defaults — ASSUMPTION |
| Platform fee model | OQ-PAY-014, OQ-PAY-015 | Not needed for Pay at Venue V1 |
| Settlement frequency and payout | OQ-PAY-016–018 | Future platform-collected flows |
| Installment provider | OQ-PAY-026 | `FUTURE_PHASE` |
| Dual approval threshold | OQ-PAY-028 | Before high-value adjustments go live |
| Credit expiry | OQ-PAY-007 | Optional future policy |

---

## High-Risk Areas Requiring Product-Owner Attention

| Risk | ID | Action |
|------|-----|--------|
| Booking Credit treated as unregulated wallet | RISK-PAY-001 | Enforce ledger model; activation gate |
| Mutable balance without ledger | RISK-PAY-002 | Derived balance only |
| Platform revenue from provider cash | RISK-PAY-007 | Enforce FR-PAY-009, FR-PAY-029 |
| Refund on cancellation by default | RISK-PAY-009 | Separate evaluation FR-PAY-020 |
| Credit hold not released | RISK-PAY-011 | Release on booking failure |
| Payment callback fraud | RISK-PAY-013 | Verification before credit purchase |
| Installment becomes internal debt | RISK-PAY-018 | External adapter only |
| Finance access leak | RISK-PAY-014, RISK-PAY-015 | Role matrix enforcement |

---

## Sufficiently Documented to Proceed

| Next Step | Readiness |
|-----------|-----------|
| Pay at Venue product spec | Ready |
| Payment obligation and recording flows | Ready |
| Dispute and audit requirements | Ready (process detail open) |
| Booking Credit ledger design (conceptual) | Ready — activation blocked |
| Provider finance visibility rules | Ready |
| Operations finance controls framework | Ready |
| Domain 12 Notifications dependency mapping | Ready to start |

**Upstream dependencies satisfied:** Domains 07 (roles), 09 (price snapshots), 10 (booking, cancellation, payment state separation).

---

## What Must Not Be Implemented Yet

| Item | Reason |
|------|--------|
| Payment gateway integration | OQ-PAY-001; no provider selected |
| Booking Credit customer purchase | Activation gate not met |
| Database schema / APIs | Documentation-only phase |
| Automatic Pay at Venue settlement | `OUT_OF_SCOPE` |
| General wallet, cash-out, P2P transfer | `OUT_OF_SCOPE` |
| Internal installment/debt system | `OUT_OF_SCOPE` V1 |
| Full accounting in Provider App | `OUT_OF_SCOPE` V1 |
| Tax invoices or regulatory claims | OQ-PAY-022; legal review |
| Coupon/referral engine | Future Growth domain |

---

## Recommended Next Product Documentation Domain

**`12 — Customer Experience, Notifications, Reviews, Complaints and Retention Model`**

Domain 12 must define payment-status notifications, dispute communication, review eligibility after completion (OQ-PAY cross-ref), and complaint flows referenced throughout this domain.

---

## Quality Check Confirmation

| Check | Result |
|-------|--------|
| Financial concepts distinct | Pass |
| Booking Credit not wallet | Pass |
| No mutable balance outside audit | Pass |
| Provider record ≠ proof | Pass |
| Customer confirm not required | Pass |
| No auto settlement Pay at Venue | Pass |
| Booking Value ≠ Platform Revenue | Pass |
| Cancellation ≠ Refund | Pass |
| Credit Release ≠ Credit Refund | Pass |
| Provider finance scoped | Pass |
| No full accounting Provider App | Pass |
| No internal debt/installment V1 | Pass |
| No payment provider selected | Pass |
| No legal/tax claims | Pass |
| Historical records preserved | Pass |
| Only requested files created | Pass |

---

## Compliance Confirmation

| Item | Status |
|------|--------|
| No source code created | Confirmed |
| No database schema created | Confirmed |
| No API endpoints created | Confirmed |
| No UI designs created | Confirmed |
| No infrastructure configured | Confirmed |
| No payment provider selected | Confirmed |
| No legal, tax or regulatory conclusion claimed | Confirmed |
| No existing documentation outside `docs/11-payments-booking-credit-refunds-provider-revenue-and-finance-boundaries/` modified | Confirmed |
| No legacy implementation treated as automatic future requirement | Confirmed |
| NestJS not initialised | Confirmed |
| No iOS/SwiftUI projects created | Confirmed |
| No Docker files created | Confirmed |

---

## Document Index

| File | Purpose |
|------|---------|
| [README.md](README.md) | Domain overview |
| [financial-concept-separation-model.md](financial-concept-separation-model.md) | Core financial concepts |
| [pay-at-venue-recording-confirmation-and-dispute-model.md](pay-at-venue-recording-confirmation-and-dispute-model.md) | Pay at Venue V1 |
| [booking-credit-ledger-and-activation-gate-model.md](booking-credit-ledger-and-activation-gate-model.md) | Booking Credit |
| [payment-collection-platform-fee-provider-settlement-model.md](payment-collection-platform-fee-provider-settlement-model.md) | Collection and settlement |
| [refund-credit-release-and-cancellation-boundary-model.md](refund-credit-release-and-cancellation-boundary-model.md) | Refund boundaries |
| [provider-finance-visibility-and-role-scope-model.md](provider-finance-visibility-and-role-scope-model.md) | Provider App finance |
| [operations-finance-controls-and-audit-boundary-model.md](operations-finance-controls-and-audit-boundary-model.md) | Operations controls |
| [future-payment-deposit-direct-collection-and-installment-boundaries.md](future-payment-deposit-direct-collection-and-installment-boundaries.md) | Future capabilities |
| [financial-state-atlas.md](financial-state-atlas.md) | State machines |
| [functional-requirements-catalog.md](functional-requirements-catalog.md) | FR-PAY-001–032 |
| [scenario-and-acceptance-catalog.md](scenario-and-acceptance-catalog.md) | SCN-PAY-001–030 |
| [payments-finance-open-decisions.md](payments-finance-open-decisions.md) | OQ-PAY-001–028 |
| [payments-finance-risk-register.md](payments-finance-risk-register.md) | RISK-PAY-001–024 |
| [payments-finance-traceability-map.csv](payments-finance-traceability-map.csv) | Concept traceability |
| [payments-finance-readiness-report.md](payments-finance-readiness-report.md) | This report |
