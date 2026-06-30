# Booking Composition, Confirmation and Concurrency Model

**Status:** `DECIDED`  
**Related:** [Domain 09 — Composition](../09-service-catalogue-pricing-client-eligibility-and-consultation-model/add-ons-packages-and-service-composition-model.md)

## V1 Booking Composition

Every V1 Booking must have:

| Element | Cardinality |
|---------|-------------|
| Provider Organisation | Exactly one |
| Branch or Bookable Location | Exactly one |
| Assigned Professional | Exactly one (real, not placeholder) |
| Appointment Recipient | Exactly one |
| Continuous appointment time block | Exactly one |

May include: one primary service, additional compatible services, valid simple add-ons — all same org, branch, professional, one continuous block.

## Forbidden V1 Composition

| Forbidden | Status |
|-----------|--------|
| Multiple professionals | `OUT_OF_SCOPE` V1 |
| Multiple branches | `OUT_OF_SCOPE` V1 |
| Multiple independent recipients | `OUT_OF_SCOPE` V1 |
| Group booking | `OUT_OF_SCOPE` V1 |
| Multi-professional bridal coordination | `OUT_OF_SCOPE` V1 |
| Cross-branch composition | `OUT_OF_SCOPE` V1 |

## Booking Composition Table

| Component | Allowed V1 | Validation |
|-----------|------------|------------|
| Primary service | Yes | Capability, mode, price, duration |
| Additional compatible services | Yes | Same pro, branch, continuous block |
| Simple add-ons | Yes | Parent compatibility, duration sum |
| Package components | Yes | Domain 09 one-pro one-branch rule |
| Second professional | No | Blocked |
| Second branch | No | Blocked |

## Booking Confirmation Sequence

```mermaid
sequenceDiagram
    participant C as Customer
    participant S as System
    participant A as Availability Source of Truth

    C->>S: Request confirmation (Pay at Venue)
    S->>A: Atomic recheck slot + composition + pro
    alt Slot valid
        A-->>S: Valid
        S->>S: Create Confirmed reservation + snapshot
        S-->>C: Booking confirmed
    else Slot invalid
        A-->>S: Conflict
        S-->>C: Conflict outcome + alternatives
    end
```

Browsing and time selection do **not** create holds — `DECIDED`.

## Atomic Validation and Confirmation Principle

Pay at Venue: availability rechecked at final confirmation; booking creation atomic; concurrent attempts must not produce two confirmed bookings for same constrained capacity — `DECIDED`.

## Concurrency Conflict Decision Table

| Scenario | Outcome |
|----------|---------|
| Two customers confirm same slot simultaneously | One succeeds; one receives conflict outcome |
| Slot freed between browse and confirm | Confirmation fails; alternatives offered |
| Professional double-book attempt | Second confirmation blocked |
| Retry of same idempotent confirm | Same result, no duplicate booking |

## Idempotency and Retry Safety Rules

| Rule | Detail |
|------|--------|
| High-risk confirmation operations idempotent | `DECIDED` |
| Duplicate submit returns existing confirmed booking or clear status | `ASSUMPTION` |
| Client retry must not create second booking | `DECIDED` |

## Slot-Conflict Customer Outcome

When slot unavailable before confirmation: booking not created; clear conflict message; valid alternative slots where available — `DECIDED`.

## Booking Source Distinction

| Source | Indicator |
|--------|-----------|
| Customer self-booking | Default customer channel |
| Provider walk-in | Walk-in source flag |
| Consultation conversion | Linked consultation acceptance |
| Future internal operations | `FUTURE_PHASE` |

## Historical Snapshot Requirements

At confirmation, preserve: services, add-ons, price basis, duration basis, policy snapshot, org/branch/pro/recipient, consultation link if applicable — Domain 09 + this domain.

## Invalid Booking Composition Examples

1. Haircut + makeup requiring two professionals as one V1 booking
2. Services at Branch A and Branch B same booking
3. Booking without appointment recipient
4. Confirmed booking with placeholder professional ID
5. Discontinuous time blocks presented as one appointment

## Related Requirements

- [FR-BOOK-003](functional-requirements-catalog.md#fr-book-003--v1-booking-composition) through [FR-BOOK-011](functional-requirements-catalog.md#fr-book-011--idempotent-booking-confirmation)
- [SCN-BOOK-004](scenario-and-acceptance-catalog.md#scn-book-004--multiple-compatible-services) through [SCN-BOOK-011](scenario-and-acceptance-catalog.md#scn-book-011--pay-at-venue-without-broad-hold)
