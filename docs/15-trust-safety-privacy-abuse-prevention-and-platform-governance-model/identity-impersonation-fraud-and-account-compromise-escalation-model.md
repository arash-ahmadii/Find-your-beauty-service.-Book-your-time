# Identity, Impersonation, Fraud and Account Compromise Escalation Model

**Status:** `DECIDED`  
**Related:** [Domain 14 — Identity](../14-platform-operations-module-inside-existing-nextjs-website/account-recovery-merge-deletion-and-identity-change-workflow-model.md)

## Incident-Type Matrix

| Concern | Route |
|---------|-------|
| Provider impersonation | Identity + publication review — SCN-TRUST-023 |
| False Professional identity | Verification / Safety Case |
| Deceptive public location | Protective discovery restriction — SCN-TRUST-024 |
| Suspected fraud attempt | Safety Case; finance path if payment |
| Suspicious account activity | Security signal — not guilt — `DECIDED` |
| Account compromise | Security escalation + recovery — SCN-TRUST-025 |
| Booking Credit misuse | Future Domain 11 — `FUTURE_PHASE` |

Suspicious activity signal is **not** final proof — `DECIDED`. Identity cases separate from ordinary support — `DECIDED`.

## Identity and Account-Security Escalation Flow

```mermaid
flowchart TD
    SIG[Signal or report] --> CLASS[Classify identity/security]
    CLASS --> CASE[Identity Security Case]
    CASE --> PA{Protective Action needed?}
    PA -->|Yes| PROTECT[Proportionate protective action]
    PA -->|No| INV[Investigation]
    PROTECT --> INV
    INV --> OUT[Outcome + audit]
    OUT --> REC[Recovery workflow Domain 14 if needed]
```

## Prohibited Fraud-Response Behaviours

1. Automated guilt from signal alone
2. Account compromise as ordinary support ticket — RISK-TRUST-016
3. Public impersonator remains discoverable — SCN-TRUST-023

Fraud signals and verification — OQ-TRUST-024, OQ-TRUST-025.

## Related Requirements

- [FR-TRUST-025](functional-requirements-catalog.md#fr-trust-025--impersonation-escalation) · [FR-TRUST-026](functional-requirements-catalog.md#fr-trust-026--account-compromise-escalation)
