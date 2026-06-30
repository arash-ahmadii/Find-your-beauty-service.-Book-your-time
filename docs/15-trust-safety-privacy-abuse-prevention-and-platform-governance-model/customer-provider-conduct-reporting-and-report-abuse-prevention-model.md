# Customer and Provider Conduct Reporting and Report Abuse Prevention Model

**Status:** `DECIDED`

## Customer Versus Provider Report Matrix

| Reporter | May report | Must not cause |
|----------|------------|----------------|
| Customer | Provider, Professional misconduct | Automatic public Provider penalty — `DECIDED` |
| Provider | Customer harassment, unsafe behaviour | Platform-wide Customer block — `DECIDED` |

Both may submit **structured Safety Reports** with limited explanation and evidence where policy permits — `DECIDED`.

## Conduct-Report Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Submitted
    Submitted --> Classified
    Classified --> SafetyCase
    SafetyCase --> Reviewed
    Reviewed --> OutcomeRecorded
    OutcomeRecorded --> Closed
```

## Report-Abuse Prevention Controls

| Control | Rule |
|---------|------|
| Rate limiting | Context-aware — OQ-TRUST-020 |
| Volume ≠ credibility | Repeated reports not auto-credible — `DECIDED` |
| Reporter punishment | Separate review; not automatic — `DECIDED` |
| Legitimate reporting | Must not be suppressed — `DECIDED` |
| Pattern detection | Internal review only — OQ-TRUST-021 |

## Credibility and Escalation Boundary

Suspicious reporting patterns reviewed internally. False-report action separate from automatic punishment — `DECIDED`. Retaliatory reporting — RISK-TRUST-008, RISK-TRUST-009.

## Prohibited Report Handling

1. Auto-suspend from report count
2. Block legitimate vulnerable-user reporting via over-aggressive limits — RISK-TRUST-024
3. Safety Report as free-form chat

## Related Requirements

- [FR-TRUST-002](functional-requirements-catalog.md#fr-trust-002--customer-safety-report-submission) through [FR-TRUST-004](functional-requirements-catalog.md#fr-trust-004--provider-safety-report-submission) · [FR-TRUST-020](functional-requirements-catalog.md#fr-trust-020--report-rate-limiting) · [FR-TRUST-021](functional-requirements-catalog.md#fr-trust-021--report-abuse-review)
