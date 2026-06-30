# Privacy Governance, Data Rights and Retention Boundary

**Status:** `DECIDED`  
**Related:** [Domain 03](../03-data-security-and-privacy/) · [Domain 14 — Deletion](../14-platform-operations-module-inside-existing-nextjs-website/account-recovery-merge-deletion-and-identity-change-workflow-model.md)

## Privacy Decision Matrix

| Request type | Safety Case relationship | Retention conflict |
|--------------|-------------------------|-------------------|
| Access request | Case-scoped review | OQ-TRUST-027 |
| Correction | Identity workflow Domain 14 | Audit preservation |
| Deletion request | Privacy + finance + audit review — SCN-TRUST-028 | Booking/finance retained where required — `DECIDED` |
| Evidence deletion | OQ-TRUST-016 | Safety Case history may require retention |

No unsupported privacy-compliance claims in this documentation — `DECIDED`. Legal review gap — OQ-TRUST-028.

## Data-Request and Retention Relationship

Deletion must not destroy records requiring legal, financial, booking or audit retention — `DECIDED`. Consent records boundary aligned with Portfolio domain.

## Retention Conflict Examples

| Situation | Outcome |
|-----------|---------|
| Customer deletion with open Safety Case | Case retention review |
| Deletion vs finance record | Finance retained per Domain 11 |
| Child-data deletion | OQ-TRUST-012 |

## Related Requirements

- [FR-TRUST-027](functional-requirements-catalog.md#fr-trust-027--privacy-retention-conflict-handling)
