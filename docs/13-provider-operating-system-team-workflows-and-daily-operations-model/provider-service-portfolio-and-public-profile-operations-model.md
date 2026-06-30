# Provider Service, Portfolio and Public Profile Operations Model

**Status:** `DECIDED`  
**Related:** [Domain 09 — Catalogue](../09-service-catalogue-pricing-client-eligibility-and-consultation-model/service-catalogue-and-pricing-model.md)

## Service and Profile Authority Matrix

| Capability | Owner | Manager | Reception | Professional |
|------------|-------|---------|-----------|--------------|
| Service prices | Yes | Delegated | No default | No |
| Duration | Yes | Delegated | No default | No |
| Booking mode | Yes | Delegated | No default | No |
| Client eligibility | Yes | Delegated | No default | No |
| Public Provider profile | Yes | Delegated | No | No |
| Branch public info | Yes | Delegated | No | No |
| Organisation Portfolio | Yes | Delegated | No | No |
| Own Portfolio | — | — | No | Yes — moderated |
| Own eligible services | — | — | No | Yes — authorised |

## Public Impact Change Table

| Change | Verification | Audit |
|--------|--------------|-------|
| Price increase | Domain 09 rules | High-impact |
| New public service | Publication rules | Yes |
| Portfolio media | Moderation | Yes |
| Branch address | Publication | Yes |

Public-profile changes must not bypass verification, publication or moderation — `DECIDED`. Approval workflow: OQ-PROVOPS-017. Professional service delegation: OQ-PROVOPS-018.

## Prohibited Provider-Side Content Changes

1. Reception changes client eligibility
2. Professional changes organisation-wide pricing
3. Portfolio publish bypassing moderation
4. Unverified profile goes public

## Related Requirements

- [FR-PROVOPS-040](functional-requirements-catalog.md#fr-provops-040--service-setting-authority) through [FR-PROVOPS-042](functional-requirements-catalog.md#fr-provops-042--reception-restriction-for-prices-and-policies)
