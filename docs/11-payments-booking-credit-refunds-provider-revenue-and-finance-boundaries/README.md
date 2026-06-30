# Payments, Booking Credit, Refunds, Provider Revenue and Finance Boundaries

**Status:** `DECIDED` — product domain documentation  
**Domain ID:** `11-payments-booking-credit-refunds-provider-revenue-and-finance-boundaries`

## Purpose

This domain defines how **service value** differs from **payment obligation**, how **payment collection** differs from **platform fee** and **provider settlement**, how **Pay at Venue** works in V1, how **Booking Credit** may work without becoming a general-purpose wallet, and how **refunds** remain separate from **cancellation**.

It is the authoritative product reference for financial boundaries connecting bookings (Domain 10) to provider operations and internal finance controls.

**This is not legal, tax, banking, payment-provider or accounting advice. This is not a database schema, API contract, or payment-gateway implementation document.**

## Core Concept Relationships

```
Booking (Domain 10)
  └── Service Value (agreed commercial value)
        └── Customer Payment Obligation (what customer owes)
              └── Payment Collection (how money was collected)
                    ├── Platform Fee (platform entitlement — when applicable)
                    └── Provider Settlement (when platform collected funds)
```

| Concept | Role |
|---------|------|
| **Service Value** | Agreed value of services and add-ons for a booking |
| **Customer Payment Obligation** | Amount owed under payment method and policy |
| **Payment Collection** | Record of how money was actually collected |
| **Platform Fee** | Platform fee under versioned commercial rules |
| **Provider Settlement** | Payable to provider when platform collected funds |
| **Booking Credit** | Prepaid platform-limited credit via immutable ledger — not a wallet |

**Payment status** remains separate from Booking, Attendance, Consultation and Waitlist state (Domain 10).

## Connection to Other Domains

| Domain | Relationship |
|--------|--------------|
| [07 — Identity and Provider](../07-identity-organisation-and-provider-model/) | Provider roles, Finance Access, branch scope |
| [09 — Service Catalogue](../09-service-catalogue-pricing-client-eligibility-and-consultation-model/) | Price basis, service snapshots |
| [10 — Booking](../10-availability-booking-scheduling-cancellation-and-waitlist-model/) | Reservation, cancellation, slot holds, payment state separation |
| **12 — Customer Experience** (next) | Notifications, reviews, complaints |
| Growth / Retention (future) | Coupons, referrals — out of scope here |

## What This Domain Defines

| Topic | Document |
|-------|----------|
| Financial concept separation | [financial-concept-separation-model.md](financial-concept-separation-model.md) |
| Pay at Venue | [pay-at-venue-recording-confirmation-and-dispute-model.md](pay-at-venue-recording-confirmation-and-dispute-model.md) |
| Booking Credit ledger | [booking-credit-ledger-and-activation-gate-model.md](booking-credit-ledger-and-activation-gate-model.md) |
| Collection, fee, settlement | [payment-collection-platform-fee-provider-settlement-model.md](payment-collection-platform-fee-provider-settlement-model.md) |
| Refund and cancellation | [refund-credit-release-and-cancellation-boundary-model.md](refund-credit-release-and-cancellation-boundary-model.md) |
| Provider finance visibility | [provider-finance-visibility-and-role-scope-model.md](provider-finance-visibility-and-role-scope-model.md) |
| Operations finance controls | [operations-finance-controls-and-audit-boundary-model.md](operations-finance-controls-and-audit-boundary-model.md) |
| Future payment paths | [future-payment-deposit-direct-collection-and-installment-boundaries.md](future-payment-deposit-direct-collection-and-installment-boundaries.md) |
| State machines | [financial-state-atlas.md](financial-state-atlas.md) |
| Requirements | [functional-requirements-catalog.md](functional-requirements-catalog.md) |
| Scenarios | [scenario-and-acceptance-catalog.md](scenario-and-acceptance-catalog.md) |
| Open decisions | [payments-finance-open-decisions.md](payments-finance-open-decisions.md) |
| Risks | [payments-finance-risk-register.md](payments-finance-risk-register.md) |
| Traceability | [payments-finance-traceability-map.csv](payments-finance-traceability-map.csv) |
| Readiness | [payments-finance-readiness-report.md](payments-finance-readiness-report.md) |

## What This Domain Intentionally Does Not Define

| Excluded | Owner |
|----------|-------|
| Payment gateway selection or integration | `OPEN_DECISION` — implementation phase |
| Legal, tax, invoicing, regulatory compliance | Legal/finance review — `BLOCKER` where applicable |
| Database schema, API routes | Implementation phase |
| UI layouts | Design phase |
| Coupons, referrals, loyalty | Future Growth domain |
| General-purpose wallet, cash-out, P2P transfer | `OUT_OF_SCOPE` V1 |
| Native in-app payment V1 | `OUT_OF_SCOPE` V1 |
| Internal debt, lending, installment collection | `OUT_OF_SCOPE` V1 |
| Full accounting engine in Provider App | `OUT_OF_SCOPE` V1 |
| Automatic commission from Pay at Venue | `OUT_OF_SCOPE` V1 |

## How to Use This Folder

**Backend engineers** — Use FRs, ledger principles, and state separation to design payment and credit module boundaries.

**iOS engineers** — Use Pay at Venue flows, dispute boundaries, and finance visibility rules for Customer and Provider apps.

**Operations / finance stakeholders** — Use audit requirements, adjustment controls, and open decisions before enabling Booking Credit.

**QA** — SCN-PAY-001–030 are acceptance criteria.

## Decision Status Summary

| Area | Status |
|------|--------|
| Financial concept separation | `DECIDED` |
| Pay at Venue V1 active payment method | `DECIDED` |
| Booking Credit conditional; disabled until activation gate | `DECIDED` |
| Immutable credit ledger; derived balance | `DECIDED` |
| No automatic settlement for provider-collected funds | `DECIDED` |
| Cancellation ≠ Refund | `DECIDED` |
| Credit Release ≠ Credit Refund | `DECIDED` |
| Provider finance summary only in V1 | `DECIDED` |
| Installments via external provider only | `FUTURE_PHASE` |
| Payment provider selection | `OPEN_DECISION` |
| Legal/tax treatment | `OPEN_DECISION` / `BLOCKER` |

## Key Distinctions

| Must not conflate | With |
|-------------------|------|
| Service Value | Platform Revenue |
| Payment Collection | Provider Settlement (Pay at Venue) |
| Booking completion | Payment collected |
| Cancellation | Refund due |
| Credit Release | Credit Refund |
| Booking Credit | General wallet |
| Provider payment record | Irrefutable payment proof |
| Booking Value | Verified platform revenue |
