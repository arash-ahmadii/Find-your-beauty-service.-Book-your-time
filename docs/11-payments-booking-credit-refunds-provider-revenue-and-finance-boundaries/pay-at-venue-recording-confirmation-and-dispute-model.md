# Pay at Venue Recording, Confirmation and Dispute Model

**Status:** `DECIDED`  
**Related:** [Domain 10 — Pay at Venue](../10-availability-booking-scheduling-cancellation-and-waitlist-model/reservation-attendance-payment-and-consultation-state-separation.md) | [Domain 07 — Roles](../07-identity-organisation-and-provider-model/)

## Pay at Venue Purpose

**Pay at Venue** means the Provider collects money directly from the Customer at the service location. Platform records Customer Payment Obligation and collection status independently.

## Customer Payment Obligation

Recorded at booking confirmation from service snapshot. Remains distinct from collection confirmation — `DECIDED`.

## Provider-Side Payment Recording

Authorised provider roles may record that payment was received. Recording is an **operational declaration**, not proof beyond dispute — `DECIDED`.

## Payment Recording Authority Matrix

| Role | Record payment received | Default |
|------|-------------------------|---------|
| Owner | Yes | `DECIDED` |
| Manager | Yes | `DECIDED` |
| Reception | Yes | `DECIDED` |
| Professional | Configurable | Not assumed by default — `DECIDED` |
| Finance Access | View + per policy | `ASSUMPTION` |

Exact role permissions: `OPEN_DECISION` — [OQ-PAY-009](payments-finance-open-decisions.md#oq-pay-009--payment-correction-authority).

## Pay at Venue Lifecycle State Diagram

```mermaid
stateDiagram-v2
    [*] --> Due: booking confirmed
    Due --> RecordedByProvider: authorised role records
    RecordedByProvider --> CustomerNotified: notification sent
    CustomerNotified --> CustomerConfirmed: customer confirms optional
    CustomerNotified --> Disputed: customer disputes
    CustomerNotified --> RecordedFinal: no dispute within window
    Disputed --> UnderReview: operations/support
    UnderReview --> Resolved: resolution recorded
    RecordedFinal --> [*]
    Resolved --> [*]
```

Recording timing, confirmation window, dispute window: `OPEN_DECISION` — [OQ-PAY-010](payments-finance-open-decisions.md#oq-pay-010--pay-at-venue-recording-timing), [OQ-PAY-012](payments-finance-open-decisions.md#oq-pay-012--pay-at-venue-customer-confirmation-window), [OQ-PAY-025](payments-finance-open-decisions.md#oq-pay-025--pay-at-venue-customer-dispute-window).

## Customer Notification

Customer may receive payment-status notification when provider records payment — `DECIDED`.

## Optional Customer Confirmation

Customer confirmation is **not required** for provider record completion — `DECIDED`.

## Customer Dispute

| Rule | Detail |
|------|--------|
| Customer may dispute recorded payment | `DECIDED` |
| Dispute must not silently overwrite provider declaration | `DECIDED` |
| Dispute and resolution historically traceable | `DECIDED` |

## Customer Confirmation and Dispute Decision Table

| Customer action | Provider record | System behaviour |
|-----------------|-----------------|------------------|
| No action | Recorded | Record stands after window — OQ-PAY-012 |
| Confirms | Recorded | Affirmation logged |
| Disputes | Recorded | Dispute flag; record preserved |
| Disputes | Not recorded | N/A — dispute on due status |

## Valid and Invalid Pay at Venue State Combinations

| Reservation | Attendance | Payment | Valid |
|-------------|------------|---------|-------|
| Confirmed | Completed | Pay at Venue Due | Yes |
| Confirmed | Completed | Recorded by Provider | Yes |
| Confirmed | Completed | Disputed | Yes |
| Cancelled | — | Due | Yes if policy applies |

## No Automatic Settlement Rule

Pay at Venue must not automatically create Provider Settlement — `DECIDED`. Platform must not automatically claim commission collection from Pay at Venue — `DECIDED`.

## Booking and Attendance Relationship

Completed attendance does not imply payment collected — Domain 10 + this domain.

## Payment Record Correction Boundary

Corrections require authorised actor, reason, audit — not silent overwrite. Authority: OQ-PAY-009.

## Support and Operations Escalation

Dispute resolution process: `OPEN_DECISION` — [OQ-PAY-008](payments-finance-open-decisions.md#oq-pay-008--payment-dispute-resolution-process).

## Related Requirements

- [FR-PAY-004](functional-requirements-catalog.md#fr-pay-004--pay-at-venue-payment-recording) through [FR-PAY-009](functional-requirements-catalog.md#fr-pay-009--no-automatic-settlement-provider-collected)
- [SM-PAY-001](financial-state-atlas.md#sm-pay-001--pay-at-venue-payment-record-lifecycle)
