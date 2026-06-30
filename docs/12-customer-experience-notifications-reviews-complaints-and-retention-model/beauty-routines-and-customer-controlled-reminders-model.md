# Beauty Routines and Customer-Controlled Reminders Model

**Status:** `DECIDED`  
**Related:** [Domain 09 — Service templates](../09-service-catalogue-pricing-client-eligibility-and-consultation-model/)

## Routine Purpose

Optional, customer-controlled reminders informed by service history and preferences — not mandatory treatment schedules — `DECIDED`.

## Customer-Controlled Rule

Customer must enable, pause, edit, delete routines and control notification preference — `DECIDED`. Provider must not activate periodic or promotional reminders without customer consent — `DECIDED`.

## Routine Sources and Priority

| Source | Priority |
|--------|----------|
| Customer-selected preference | Highest — `DECIDED` |
| Completed service history | Informative |
| Platform service-template guidance | Suggest only — OQ-CX-005 |
| Provider-suggested interval | Subordinate to customer — OQ-CX-006 |

## Routine Lifecycle State Diagram

```mermaid
stateDiagram-v2
    [*] --> Disabled
    Disabled --> Enabled: customer enables
    Enabled --> Paused: customer pauses
    Paused --> Enabled: customer resumes
    Enabled --> Edited: customer edits timing
    Edited --> Enabled
    Enabled --> Deleted: customer deletes
    Paused --> Deleted
    Deleted --> [*]
```

## Reminder Decision Flow

```mermaid
flowchart TD
    A[Routine due] --> B{Customer enabled?}
    B -->|No| C[No reminder]
    B -->|Yes| D{Retention notifications allowed?}
    D -->|No| C
    D -->|Yes| E[Send optional retention reminder]
    E --> F[Link to booking discovery - not auto book]
```

## Allowed Versus Prohibited Reminder Language

| Allowed | Prohibited |
|---------|------------|
| "Time to consider your next haircut" | "You must book now" |
| "Based on your last visit" | Medical diagnosis or treatment requirement |
| "Review booking options" | Guaranteed beauty outcome |
| Customer-controlled timing | Provider unsolicited promotion |

## No Automatic Booking

Routines must not create automatic bookings — `DECIDED`.

## Provider Marketing Restriction

Provider-created recurring marketing without consent: `OUT_OF_SCOPE` V1 — [SCN-CX-017](scenario-and-acceptance-catalog.md#scn-cx-017--provider-marketing-without-consent).

## Future Personalisation Boundary

Personalised routine recommendations: `FUTURE_PHASE` only.

## Future Routine Innovation Backlog

| Feature | Status |
|---------|--------|
| AI-suggested intervals | FUTURE_PHASE |
| Cross-service routine bundles | FUTURE_PHASE |
| Provider co-branded reminders with consent | FUTURE_PHASE |

## Related Requirements

- [FR-CX-014](functional-requirements-catalog.md#fr-cx-014--routine-enable) through [FR-CX-017](functional-requirements-catalog.md#fr-cx-017--routine-deletion)
- [SM-CX-005](customer-experience-state-atlas.md#sm-cx-005--routine-lifecycle)
