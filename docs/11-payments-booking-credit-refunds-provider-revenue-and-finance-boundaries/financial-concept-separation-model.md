# Financial Concept Separation Model

**Status:** `DECIDED`  
**Related:** [Domain 10 — Payment state separation](../10-availability-booking-scheduling-cancellation-and-waitlist-model/reservation-attendance-payment-and-consultation-state-separation.md)

## Purpose

The product must keep commercial and financial concepts distinct so reporting, settlement, refunds and customer trust remain correct across payment methods and future activation paths.

## Concept Definitions

### Service Value

| Attribute | Detail |
|-----------|--------|
| **Definition** | Agreed commercial value of selected services and valid add-ons for a Booking |
| **Why it exists** | Operational and commercial truth independent of collection timing |
| **Must not be confused with** | Platform Revenue, Payment Collection, Customer Payment Obligation when discounts apply — future |
| **Related states** | Booking snapshot — Domain 09/10 |
| **Customer visibility** | On booking confirmation and receipt context |
| **Provider visibility** | Booking value in finance summaries |
| **Operations visibility** | Reporting aggregates |
| **Audit** | Snapshot at booking confirmation |
| **Historical preservation** | Immutable on booking record |

### Customer Payment Obligation

| Attribute | Detail |
|-----------|--------|
| **Definition** | What the Customer owes for the Booking under applicable payment method and policy |
| **Why it exists** | Drives due/paid status separate from service delivery |
| **Must not be confused with** | Service Value when future promotions alter obligation |
| **Related states** | Pay at Venue Due, future credit debit target |
| **Customer visibility** | Amount due and method |
| **Provider visibility** | Due/recorded status |
| **Operations visibility** | Dispute and review context |
| **Audit** | Changes traceable |
| **Historical preservation** | Obligation at booking + amendments audited |

### Payment Collection

| Attribute | Detail |
|-----------|--------|
| **Definition** | Record of how money was actually collected |
| **Why it exists** | Separates intent from realised collection |
| **Must not be confused with** | Provider Settlement, Platform Fee accrual for Pay at Venue |
| **Related states** | Pay at Venue recorded, Paid, Payment Failed — boundary labels |
| **Customer visibility** | Status and dispute path |
| **Provider visibility** | Recording and confirmation |
| **Operations visibility** | Dispute review |
| **Audit** | All collection events |
| **Historical preservation** | Never deleted |

### Platform Fee

| Attribute | Detail |
|-----------|--------|
| **Definition** | Fee platform is entitled to under defined commercial rule |
| **Why it exists** | Commercial model separate from booking value |
| **Must not be confused with** | Booking Value, automatic Pay at Venue commission |
| **Related states** | Fee rule version snapshot |
| **Customer visibility** | If disclosed per policy — `OPEN_DECISION` |
| **Provider visibility** | Fee summary where valid |
| **Operations visibility** | Fee review |
| **Audit** | Rule version on booking |
| **Historical preservation** | Fee rule snapshot |

### Provider Settlement

| Attribute | Detail |
|-----------|--------|
| **Definition** | Payable amount to Provider when platform collected money or has defined payable obligation |
| **Why it exists** | Tracks platform-to-provider money movement |
| **Must not be confused with** | Pay at Venue provider-collected cash |
| **Related states** | Settlement eligibility, payout status — future |
| **Customer visibility** | None |
| **Provider visibility** | Payout status when applicable |
| **Operations visibility** | Settlement review |
| **Audit** | Full settlement lifecycle |
| **Historical preservation** | Settlement records retained |

### Booking Value

Operational aggregate of Service Value for a Booking. Used for reporting; **not** verified platform revenue for Pay at Venue — `DECIDED`.

### Provider Gross Value

Provider-facing gross booking commercial value before platform fee deductions where applicable.

### Platform Revenue

Revenue the platform recognises under finance policy when platform has collected funds or defined accrual rules. **Not** equal to Booking Value for Pay at Venue — `DECIDED`.

### Provider Payable Amount

Amount owed to provider from platform-collected flows after fee rules — future settlement context.

### Customer Credit Balance

Derived sum from immutable Booking Credit ledger events — not a mutable field — `DECIDED`.

### Refund

Money outcome returning value to customer per policy — separate from cancellation — `DECIDED`.

### Credit Release

Ledger event releasing reserved credit without refunding purchased credit — `DECIDED`.

### Financial Adjustment

Controlled audited Operations change to credit ledger — not casual balance edit — `DECIDED`.

## Conceptual Money-Flow Diagram

```mermaid
flowchart TB
    BV[Service Value / Booking Value]
    CPO[Customer Payment Obligation]
    PC[Payment Collection]
    PF[Platform Fee]
    PS[Provider Settlement]

    BV --> CPO
    CPO --> PC
    PC -->|platform collected| PF
    PC -->|platform collected| PS
    PC -->|Pay at Venue| PROV[Provider collects directly]
    PROV -.->|no auto settlement| X[No Provider Settlement]
```

## Concept Separation Matrix

| Concept A | Concept B | Relationship |
|-----------|-----------|--------------|
| Service Value | Platform Revenue | Not equivalent for Pay at Venue |
| Payment Collection | Provider Settlement | Settlement only when platform collected |
| Cancellation | Refund | Independent outcomes |
| Credit Release | Credit Refund | Distinct ledger events |
| Booking complete | Payment collected | Independent |
| Provider payment record | Payment proof | Operational declaration only |

## Valid Versus Invalid Interpretation Examples

| Valid | Invalid |
|-------|---------|
| Booking completed, Pay at Venue Due | Booking completed therefore Paid |
| Provider records payment received | Platform auto-settles commission from venue cash |
| Customer disputes provider record | Dispute silently deletes provider record |
| Cancellation with no platform-collected funds | Automatic platform refund for Pay at Venue |
| Derived credit balance from ledger | Mutable balance field edited by provider |

## Finance Terminology Glossary

| Term | Meaning in this product |
|------|-------------------------|
| Pay at Venue | Provider collects at location; platform records obligation |
| Booking Credit | Prepaid platform-limited credit; ledger-based |
| Ledger event | Immutable financial event record |
| Activation gate | Criteria before Booking Credit enabled |
| Finance Access | Scoped provider role for finance data — Domain 07 |

## Forbidden Concept Conflation Rules

1. Payment status must not be used as Booking status — Domain 10
2. Booking Value must not be treated as Platform Revenue for Pay at Venue
3. Cancellation must not imply Refund
4. Provider Settlement must not be created for provider-collected Pay at Venue funds
5. Booking Credit must not be presented as withdrawable wallet
6. Financial adjustments must not bypass audit

## Related Requirements

- [FR-PAY-001](functional-requirements-catalog.md#fr-pay-001--service-value-payment-obligation-separation) through [FR-PAY-003](functional-requirements-catalog.md#fr-pay-003--platform-fee-settlement-separation)
- [SM-PAY-002](financial-state-atlas.md#sm-pay-002--customer-payment-obligation-lifecycle)
