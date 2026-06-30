# Structured Consultation and Private Media Model

**Status:** `DECIDED`  
**Related:** [booking-mode-and-service-availability-policy.md](booking-mode-and-service-availability-policy.md) | [Domain 03 — Privacy](../03-data-security-and-privacy/security-and-privacy-baseline.md)

## Consultation Purpose

**Structured consultation** is a formal product workflow for services where price, duration, suitability, capacity, or expected result cannot be responsibly confirmed through direct booking alone.

Not unrestricted chat. Not a substitute for medical diagnosis.

## Consultation Eligibility

| Trigger | Customer may request consultation |
|---------|-----------------------------------|
| Service booking mode = Consultation Required | Yes |
| Service allows optional consultation | `FUTURE_PHASE` |
| Instant booking service | No consultation path required |

Typical consultation-required types (examples, not exhaustive list): complex colour, bleaching, restoration, extensions, bridal makeup/packages, correction work, specialised skin beauty services. Exact template requirements: platform policy — `OPEN_DECISION` OQ-SVC-003.

## Consultation Request Structure

| Field | Required |
|-------|----------|
| Selected service offering | Yes |
| Provider organisation / branch | Yes |
| Professional (if applicable) | Optional |
| Preferred date range | Yes |
| Short structured description | Yes |
| Private reference images | Optional |
| Current-state images | Optional |

## Consultation Lifecycle State Diagram

```mermaid
stateDiagram-v2
    [*] --> Draft: customer starts
    Draft --> Submitted: customer submits
    Submitted --> UnderReview: provider opens
    UnderReview --> ProposalSent: provider responds
    UnderReview --> Declined: provider declines
    ProposalSent --> Accepted: customer accepts
    ProposalSent --> DeclinedByCustomer: customer declines
    ProposalSent --> Expired: timeout
    Accepted --> BookingEntry: conversion
    BookingEntry --> [*]: booking created Domain 10
    Declined --> [*]
    DeclinedByCustomer --> [*]
    Expired --> [*]
```

## Customer Inputs

Structured fields only. No free-form chat thread as primary mechanism.

## Provider Response Structure

| Element | Included |
|---------|----------|
| Consultation decision | Approve / decline / request more info |
| Price or price range | When approving |
| Expected duration | When approving |
| Service conditions | When applicable |
| Proposed appointment options | When approving |
| Request for limited additional info | When permitted |

## Response Decision Types

| Decision | Customer effect |
|----------|-----------------|
| Approve with proposal | May accept or decline |
| Decline | Consultation ends |
| Request more info | Customer may supplement within limits — `ASSUMPTION` |

## Acceptance, Decline and Expiration

| Action | Result |
|--------|--------|
| Customer accepts | Enters booking journey with locked terms |
| Customer declines | Consultation closed |
| Expiration | Proposal invalid; no auto-booking |

Expiration policy: `OPEN_DECISION` — [OQ-SVC-013](service-catalogue-open-decisions.md#oq-svc-013--consultation-expiration-policy).

## Conversion Boundary from Consultation to Booking

| Rule | Detail |
|------|--------|
| Acceptance required | `DECIDED` |
| Unaccepted proposal must not create booking | `DECIDED` — RISK-SVC-012 |
| Terms auditable | `DECIDED` |
| Booking engine validates slot separately | Domain 10 |

## Consultation-to-Booking Conversion Decision Flow

```mermaid
flowchart TD
    A[Proposal Sent] --> B{Customer accepts?}
    B -->|No| C[Decline or Expire]
    B -->|Yes| D{Proposal expired?}
    D -->|Yes| E[Block conversion]
    D -->|No| F{All booking preconditions valid?}
    F -->|No| G[Block with reason]
    F -->|Yes| H[Enter booking flow Domain 10]
```

## Private Consultation Image Policy

| Rule | Detail |
|------|--------|
| Consultation media is sensitive private data | `DECIDED` |
| Not public portfolio | `DECIDED` |
| Authorised provider roles only | `DECIDED` |
| No public before/after V1 | `OUT_OF_SCOPE` |
| Consent for upload | Required — OQ-SVC-018 |

## Authorisation and Visibility Boundaries

| Actor | Access consultation media |
|-------|---------------------------|
| Customer who uploaded | Yes |
| Assigned provider staff (authorised) | Yes |
| Other customers | No |
| Public discovery | No |
| Platform support | Escalation only — `ASSUMPTION` |

## Signed-Access Principle

Media access via authorised, time-limited access mechanism at product level — implementation in Domain 03/05. Not direct public URLs.

## Data Minimisation

Collect only images necessary for consultation. Optional images remain optional.

## Public Portfolio Prohibition

Provider must not publish consultation images as portfolio without separate explicit consent — [SCN-SVC-023](scenario-and-acceptance-catalog.md#scn-svc-023--consultation-media-not-portfolio).

## Retention and Deletion

`OPEN_DECISION` — [OQ-SVC-017](service-catalogue-open-decisions.md#oq-svc-017--consultation-media-retention).

## Audit Trail

Consultation state, proposals, acceptance history, media access events auditable.

## Support and Dispute Boundary

Dispute process: `OPEN_DECISION` — [OQ-SVC-016](service-catalogue-open-decisions.md#oq-svc-016--consultation-dispute-process). Response time: [OQ-SVC-012](service-catalogue-open-decisions.md#oq-svc-012--consultation-response-time).

## No-Free-Chat Policy

`OUT_OF_SCOPE` V1 — unstructured messaging as consultation mechanism. RISK-SVC-009.

## Consultation Request and Response Table

| Stage | Customer | Provider |
|-------|----------|----------|
| Submit | Service, branch, dates, description, optional images | — |
| Review | — | View request and media |
| Respond | — | Decision, price, duration, options |
| Accept/decline | Accept or decline proposal | — |
| Convert | Enter booking | — |

## Media Access Matrix

| Media type | Customer | Provider staff | Public | Portfolio |
|------------|----------|----------------|--------|-----------|
| Consultation reference | Own | Authorised | No | No without consent |
| Current-state consultation | Own | Authorised | No | No |
| Public portfolio | N/A | Owner | Yes if approved | Yes |

## Privacy-Risk Matrix

| Risk | Severity | Control |
|------|----------|---------|
| Public exposure of consultation images | Critical | Access control — RISK-SVC-010 |
| Over-collection of images | Medium | Optional fields |
| Provider delay | Medium | SLA OQ-SVC-012 |
| Wrong conversion to booking | High | Acceptance gate — RISK-SVC-012 |

## Related Requirements

- [FR-SVC-017](functional-requirements-catalog.md#fr-svc-017--consultation-request) through [FR-SVC-021](functional-requirements-catalog.md#fr-svc-021--consultation-booking-conversion)
- [SM-SVC-008](service-lifecycle-and-state-atlas.md#sm-svc-008--consultation-lifecycle)
