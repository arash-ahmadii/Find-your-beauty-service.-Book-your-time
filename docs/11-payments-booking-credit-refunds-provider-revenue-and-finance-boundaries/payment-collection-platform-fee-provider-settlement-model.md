# Payment Collection, Platform Fee and Provider Settlement Model

**Status:** `DECIDED`  
**Related:** [financial-concept-separation-model.md](financial-concept-separation-model.md)

## Provider-Collected Versus Platform-Collected Money

| Model | Who collects | Provider Settlement | Platform fee collection |
|-------|--------------|---------------------|-------------------------|
| Pay at Venue V1 | Provider at location | Not created automatically | Not assumed |
| Future Booking Credit | Platform | May become relevant | Per fee rules |
| Future deposit / direct payment | Platform | May become relevant | Per fee rules |

## Money-Flow Comparison Diagram

```mermaid
flowchart LR
    subgraph PAV [Pay at Venue V1]
        C1[Customer] -->|cash/card at venue| PR1[Provider]
        PR1 -.-> PL1[Platform records obligation only]
    end

    subgraph FUT [Future Platform-Collected]
        C2[Customer] -->|web/gateway| PL2[Platform]
        PL2 --> FEE[Platform Fee]
        PL2 --> SET[Provider Settlement]
        SET --> PR2[Provider payout]
    end
```

## Pay at Venue Flow

Provider collects directly. Platform records obligation and optional provider-recorded collection. No automatic settlement — `DECIDED`.

## Future Booking Credit Flow

Platform collects on purchase. On booking debit, fee and payable amounts may be calculated per versioned rules when settlement applies — `FUTURE_PHASE` detail.

## Platform Fee Boundary

| Rule | Detail |
|------|--------|
| Fee rules explicit and versioned | `DECIDED` |
| Fee snapshot on booking where applicable | `DECIDED` |
| Exact fee model | `OPEN_DECISION` — OQ-PAY-014, OQ-PAY-015 |
| No automatic Pay at Venue commission | `DECIDED` |

## Provider Settlement Applicability

| Condition | Settlement created? |
|-----------|---------------------|
| Pay at Venue booking exists | No — default |
| Pay at Venue booking completed | No — default |
| Platform collected funds | May become eligible — future |
| Booking exists only | No — `DECIDED` |

## Fee and Settlement Decision Table

| Event | Platform collected? | Fee calculated? | Settlement? |
|-------|---------------------|-----------------|-------------|
| Pay at Venue confirm | No | No auto | No |
| Pay at Venue complete | No | No auto | No |
| Credit purchase — future | Yes | Per policy | Per policy |
| Credit debit booking — future | Yes | Per policy | Per policy |

## Booking Completion Versus Financial Eligibility Matrix

| Booking state | Attendance | Pay at Venue | Settlement eligibility |
|---------------|------------|--------------|------------------------|
| Confirmed | Expected | Due | None |
| Confirmed | Completed | Due | None |
| Confirmed | Completed | Recorded | None |
| Confirmed | Completed | Paid via future credit | Per future rules |

## Provider Payable Amount and Gross Value

Provider gross booking value, payment collected, platform fee, provider payable and settlement remain conceptually separate — `DECIDED`.

## Settlement Lifecycle Boundary

Settlement frequency, payout method, eligibility: `OPEN_DECISION` — OQ-PAY-016, OQ-PAY-017, OQ-PAY-018. Documented as future boundary only.

## Commercial Agreement Dependency

Fee rules may differ by commercial plan — OQ-PAY-013. Multi-provider fee model: `FUTURE_PHASE`.

## Operations Review Boundary

Settlement and fee exceptions reviewed in Operations Console — [operations-finance-controls-and-audit-boundary-model.md](operations-finance-controls-and-audit-boundary-model.md).

## Prohibited Automatic Settlement Behaviours

1. Create settlement on Pay at Venue booking confirmation
2. Create settlement on attendance completion without platform collection
3. Treat Booking Value as platform revenue for Pay at Venue
4. Apply fee without versioned rule snapshot

## Related Requirements

- [FR-PAY-002](functional-requirements-catalog.md#fr-pay-002--payment-collection-platform-fee-separation)
- [FR-PAY-003](functional-requirements-catalog.md#fr-pay-003--platform-fee-settlement-separation)
- [FR-PAY-009](functional-requirements-catalog.md#fr-pay-009--no-automatic-settlement-provider-collected)
- [SM-PAY-009](financial-state-atlas.md#sm-pay-009--provider-settlement-eligibility-lifecycle)
