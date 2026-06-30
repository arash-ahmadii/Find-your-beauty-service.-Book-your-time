# Booking Horizon, Lead Time, Time Zone and Jalali Calendar Model

**Status:** `DECIDED`  
**Related:** [ADR timezone assumptions](../01-technical-foundation/) | Domain 07 Branch model

## Booking Horizon

| Rule | Detail |
|------|--------|
| Provider may configure how far ahead customers book | `DECIDED` |
| Platform defines maximum horizon cap | `DECIDED` |
| Provider config within platform limits | `DECIDED` |

Exact values: `OPEN_DECISION` — [OQ-BOOK-005](booking-open-decisions.md#oq-book-005--exact-booking-horizon-maximum), [OQ-BOOK-006](booking-open-decisions.md#oq-book-006--exact-allowed-provider-horizon-options).

## Minimum Lead Time

| Rule | Detail |
|------|--------|
| Platform defines minimum lead time before appointment start | `DECIDED` |
| Immediate "book this minute" not V1 | `OUT_OF_SCOPE` V1 |
| Slots inside lead-time window excluded | `DECIDED` |

Exact lead time: `OPEN_DECISION` — [OQ-BOOK-007](booking-open-decisions.md#oq-book-007--exact-minimum-lead-time).

## Time Handling Model Diagram

```mermaid
flowchart LR
    UTC[Canonical UTC Storage]
    TZ[Branch IANA Timezone]
    DISP[Persian Locale + Jalali Display]
    
    UTC --> TZ
    TZ --> DISP
    DISP -.->|display only| Customer
    UTC -->|authority| PolicyCutoffs
    TZ -->|authority| PolicyCutoffs
```

## UTC Canonical Timestamp Principle

Backend stores canonical time in UTC — `DECIDED`. Each Branch has operational IANA timezone — `DECIDED`. Iran launch: **Asia/Tehran** — `DECIDED`.

## Jalali Display Integrity Rules

| Rule | Detail |
|------|--------|
| Customer and Provider experiences support Persian locale | `DECIDED` |
| Jalali calendar presentation supported | `DECIDED` |
| Jalali display must not change canonical time | `DECIDED` |
| No ambiguous booking timestamps from display conversion | `DECIDED` |

Date-picker UI: outside this domain.

## Horizon and Lead-Time Decision Table

| Constraint | Enforced at | Failure |
|------------|-------------|---------|
| Max horizon | Slot generation | Slot hidden |
| Min lead time | Slot generation | Slot hidden |
| Branch timezone | All local calculations | — |
| UTC storage | Persistence | — |

## UTC Versus Branch Display Table

| Context | Storage | Display |
|---------|---------|---------|
| Booking start instant | UTC | Jalali + local Tehran |
| Cancellation cutoff | Branch local rules → UTC instant | Local + Jalali |
| Reminder scheduling | Branch context | Persian — notifications future |
| Historical booking | Immutable UTC | Jalali at view time |

## Edge-Case Table for Date/Time Conversions

| Edge case | Handling |
|-----------|----------|
| DST / future Iran rule change | Historical UTC preserved; display rules versioned — `ASSUMPTION` |
| Booking near midnight local | Single unambiguous UTC instant |
| Policy cutoff "24h before" | Calculated in branch timezone |
| Jalali month boundary display | Display layer only |

Timezone expansion policy: `OPEN_DECISION` — [OQ-BOOK-026](booking-open-decisions.md#oq-book-026--exact-time-zone-support-expansion-policy).

## Related Requirements

- [FR-BOOK-030](functional-requirements-catalog.md#fr-book-030--booking-horizon-configuration)
- [FR-BOOK-031](functional-requirements-catalog.md#fr-book-031--minimum-lead-time-rule)
- [FR-BOOK-032](functional-requirements-catalog.md#fr-book-032--utc-canonical-timestamp)
- [FR-BOOK-033](functional-requirements-catalog.md#fr-book-033--jalali-display-support)
