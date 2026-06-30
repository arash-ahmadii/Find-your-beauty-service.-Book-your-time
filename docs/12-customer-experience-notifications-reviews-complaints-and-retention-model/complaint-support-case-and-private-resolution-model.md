# Complaint, Support Case and Private Resolution Model

**Status:** `DECIDED`  
**Related:** [verified-review-eligibility-submission-and-public-display-model.md](verified-review-eligibility-submission-and-public-display-model.md) | [Domain 11 — Disputes](../11-payments-booking-credit-refunds-provider-revenue-and-finance-boundaries/)

## Complaint Purpose

Structured **private** case for support and resolution — not public review, not unrestricted chat — `DECIDED`.

## Complaint Versus Review

| Aspect | Review | Complaint |
|--------|--------|-----------|
| Visibility | Public when published | Private |
| Trigger | Completed service | Issue context |
| Provider suspension | No automatic | No automatic from one case |
| Rating impact | Public score | No silent rating change |

## Complaint Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Submitted: customer submits
    Submitted --> UnderReview: platform/provider per category
    UnderReview --> AwaitingCustomer: more info needed
    UnderReview --> AwaitingProvider: provider response
    AwaitingProvider --> UnderReview
    UnderReview --> Resolved
    Resolved --> Closed
    AwaitingCustomer --> Submitted
    Closed --> [*]
```

## V1 Complaint Categories

Booking issue; Provider cancellation; payment issue; service quality; Professional conduct; location/hygiene; private media concern; account/technical — `DECIDED`.

## Valid Complaint Contexts

Booking; payment record; Provider Organisation; Branch; Professional; Consultation; review moderation issue; account/technical — `DECIDED`.

## Evidence Handling Table

| Evidence type | Customer upload | Provider sees | Operations sees |
|---------------|-----------------|---------------|-----------------|
| Structured text | Yes | Necessary portions | Full |
| Limited images | Per policy — OQ-CX-020 | Necessary only | Full |
| Private consultation media | Referenced | No direct access | Escalation only |
| Platform internal notes | No | No | Yes |

## Visibility and Data-Access Matrix

| Data | Customer | Provider | Operations |
|------|----------|----------|------------|
| Customer statement | Own | Relevant | Full |
| Provider response | Yes | Own | Full |
| Internal platform notes | No | No | Yes |
| Payment dispute detail | Own | Limited | Full |

## Resolution Outcome Boundary

Complaint resolution must not silently change public review content without moderation process — `DECIDED`. No automatic provider suspension from one complaint — `DECIDED`.

## Prohibited Complaint Behaviours

1. Unrestricted chat thread as primary mechanism
2. Public exposure of complaint
3. Provider access to internal investigation notes
4. Automatic suspension on submit
5. Complaint auto-creates public negative review

## Open Decisions

Response deadline OQ-CX-021; escalation OQ-CX-022; appeal OQ-CX-023; evidence limits OQ-CX-020.

## Related Requirements

- [FR-CX-027](functional-requirements-catalog.md#fr-cx-027--review-complaint-separation) through [FR-CX-033](functional-requirements-catalog.md#fr-cx-033--no-auto-suspension-from-complaint)
- [SM-CX-009](customer-experience-state-atlas.md#sm-cx-009--complaint-lifecycle)
