# Review, Content, Portfolio and Public Profile Moderation Model

**Status:** `DECIDED`  
**Related:** [Domain 12 — Reviews](../12-customer-experience-notifications-reviews-complaints-and-retention-model/verified-review-eligibility-submission-and-public-display-model.md) · [Domain 09 — Portfolio](../09-service-catalogue-pricing-client-eligibility-and-consultation-model/)

## Moderation Purpose

Content and Review Moderator handles **public Marketplace content only** within authorised scope — `DECIDED`.

## Moderation Scope Matrix

| Content type | In scope | Default denied |
|--------------|----------|----------------|
| Public Provider profile | Yes | Private consultation media |
| Public Branch content | Yes | Private complaint evidence |
| Public Portfolio | Yes | Payment dispute details |
| Public Service display integrity | Yes | Settlement data |
| Verified public Reviews | Yes | Booking Credit ledger |
| | | Unrelated customer private data |

## Moderation Lifecycle

```mermaid
stateDiagram-v2
    [*] --> PendingReview
    PendingReview --> UnderReview: moderator assigned
    UnderReview --> Approved: publish or keep
    UnderReview --> ActionTaken: hide remove or flag
    UnderReview --> Referred: complaint referral
    ActionTaken --> Appealed: appeal — OQ-OPS-016
    Approved --> [*]
    ActionTaken --> [*]
```

## Moderation Action Table

| Action | Original content | Audit |
|--------|------------------|-------|
| Approve | Preserved | Actor, timestamp |
| Hide | Preserved per policy | Reason required |
| Remove | Preserved in history | Reason required |
| Edit public display | Policy-defined only | Must not silently alter Reviews — `DECIDED` |

## Complaint Referral Boundary

A Complaint may create a **moderation referral** without granting Moderator access to all complaint evidence — SCN-OPS-019 — `DECIDED`. Complaint handling and Moderation remain distinct workflows.

## Prohibited Moderation Actions

1. Access private consultation media by default
2. Silently alter public Reviews without auditable reason
3. Access finance data for content case
4. View unrestricted complaint evidence without case scope

Exact moderation standards — OQ-OPS-015, OQ-OPS-016, OQ-OPS-017.

## Related Requirements

- [FR-OPS-028](functional-requirements-catalog.md#fr-ops-028--public-content-moderation) through [FR-OPS-030](functional-requirements-catalog.md#fr-ops-030--portfolio-moderation)
