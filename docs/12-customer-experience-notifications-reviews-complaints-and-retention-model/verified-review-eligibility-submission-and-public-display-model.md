# Verified Review Eligibility, Submission and Public Display Model

**Status:** `DECIDED`  
**Related:** [Domain 10 — Attendance Completed](../10-availability-booking-scheduling-cancellation-and-waitlist-model/no-show-check-in-completion-and-walk-in-model.md)

## Verified Review Purpose

Public customer opinion tied to verified completed service — trust signal with fraud controls — `DECIDED`.

## Eligibility Decision Flow

```mermaid
flowchart TD
    A[Booking ends] --> B{Attendance Completed?}
    B -->|No| C[Not eligible]
    B -->|Yes| D{Review already exists?}
    D -->|Yes| E[Block second review V1]
    D -->|No| F{Within submission window?}
    F -->|No| C
    F -->|Yes| G[Eligible to submit]
```

Submission window: `OPEN_DECISION` — OQ-CX-013.

## Review Lifecycle State Diagram

```mermaid
stateDiagram-v2
    [*] --> NotEligible
    NotEligible --> Eligible: attendance completed
    Eligible --> Draft: customer starts
    Draft --> Submitted: customer submits
    Submitted --> Published: moderation pass - OQ-CX-015
    Submitted --> Rejected: moderation fail
    Published --> EditWindowClosed: edit window ends
    Published --> EditedWithHistory: tracked edit - OQ-CX-014
```

## V1 Review Structure

| Element | Required |
|---------|----------|
| Overall rating 1–5 | Yes |
| Optional structured reason tags | Yes |
| Optional public written review | Yes |

V1 tags: professional behaviour, cleanliness, attention to detail, timekeeping, value for money — `DECIDED`.

## Review Context Matrix

| Association | Retained | Public V1 display focus |
|-------------|----------|-------------------------|
| Booking | Yes | — |
| Provider Organisation | Yes | Primary |
| Branch | Yes | Primary |
| Professional | Yes | Data retained; public pro rating optional V1 |
| Service context | Yes | Contextual |

Professional-level public rating display not required V1 — `DECIDED`. Activation criteria: `OPEN_DECISION` OQ-CX-018.

## Public Display Eligibility Table

| Review state | Public discovery | Provider page |
|--------------|------------------|---------------|
| Published | Per moderation policy | Yes |
| Submitted pending | No | No |
| Rejected | No | No |
| Eligible not submitted | No | No |

## Review Fraud-Risk Table

| Risk | Control |
|------|---------|
| Review without completed service | Attendance gate — RISK-CX-010 |
| Duplicate reviews | One per booking — RISK-CX-011 |
| Coerced reviews | Moderation — OQ-CX-019 |
| Low-volume pro unfairness | Threshold before public pro rating — RISK-CX-012 |

## Forbidden Review States

1. Public review for cancelled appointment
2. Public review for no-show without completion
3. Second review same booking V1
4. Provider public reply V1 — `OUT_OF_SCOPE`
5. Material edit without history after window

## Related Requirements

- [FR-CX-024](functional-requirements-catalog.md#fr-cx-024--verified-review-eligibility) through [FR-CX-026](functional-requirements-catalog.md#fr-cx-026--review-public-display-boundary)
- [SM-CX-008](customer-experience-state-atlas.md#sm-cx-008--review-eligibility-and-review-lifecycle)
