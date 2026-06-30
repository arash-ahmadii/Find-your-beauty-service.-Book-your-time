# Customer and Appointment Recipient Model

**Status:** `DECIDED`  
**Related:** [identity-and-account-model.md](identity-and-account-model.md) | [roles-permissions-and-scope-model.md](roles-permissions-and-scope-model.md)

## Core Concepts

| Concept | Definition |
|---------|------------|
| **Customer Account Holder** | Person with Account who uses customer context |
| **Booking Creator** | Account that initiated the booking transaction |
| **Appointment Recipient** | Person who receives the service at the appointment |
| **Paying Party** | Account or entity responsible for payment — future Payments domain |

These may be the same Person or different Persons.

## Booking Creator Versus Recipient

| Rule | Status |
|------|--------|
| Account holder may book for themselves | `DECIDED` |
| Account holder may book for a child recipient | `DECIDED` |
| Account holder booking for another adult | `OPEN_DECISION` — [OQ-IDORG-004](identity-organisation-open-decisions.md#oq-idorg-004--booking-for-another-adult) |
| Appointment Recipient is not automatically a Customer Account | `DECIDED` |
| Child does not receive independent Account in V1 | `DECIDED` |

## Appointment History Distinction

Every booking record must distinguish:

| Field | Purpose |
|-------|---------|
| Account holder | Customer account associated with booking |
| Booking creator | Who initiated the booking (usually account holder) |
| Appointment recipient | Who receives the service |
| Paying party | Who pays (future domain) |

## Child Appointment Recipient

| Rule | Detail |
|------|--------|
| Parent or legal guardian creates recipient record | `DECIDED` |
| Recipient record contains minimum necessary data | `DECIDED` |
| No Account for child in V1 | `DECIDED` |
| Guardian verification requirements | `OPEN_DECISION` — [OQ-IDORG-005](identity-organisation-open-decisions.md#oq-idorg-005--guardian-verification-requirements) |
| Child data retention rules | `OPEN_DECISION` — [OQ-IDORG-016](identity-organisation-open-decisions.md#oq-idorg-016--child-data-retention-rules) |
| Minimum age for account holders | `OPEN_DECISION` — [OQ-IDORG-017](identity-organisation-open-decisions.md#oq-idorg-017--minimum-age-for-account-holders) |

## Customer Profile Versus Appointment Recipient Profile

| Attribute | Customer Profile | Recipient Profile |
|-----------|-----------------|-------------------|
| Owned by | Account holder | Account holder (for dependents) |
| Persists across bookings | Yes | Yes, while active |
| Requires Account | Yes | No |
| Visible to provider | Booking-scoped customer data | Recipient name and service-relevant info only |
| Used for favourites/reviews | Customer only | Recipient does not have independent reviews |

## Visibility Boundaries for Providers

| Data | Professional | Reception | Manager |
|------|-------------|-----------|---------|
| Customer display name | Assigned bookings | Branch bookings | In scope |
| Customer mobile number | Assigned bookings — `ASSUMPTION` | Branch bookings | In scope |
| Child recipient name | Assigned bookings | Branch bookings | In scope |
| Child age or date of birth | If required for service — minimum only | Same | Same |
| Guardian relationship | Not required for service delivery | Not required | Not required |
| Full customer booking history across org | No (Professional) | Branch only | In scope |
| Consultation images | Assigned only | No — `ASSUMPTION` | Escalated cases |

Providers must not access unrelated customer data — [RISK-IDORG-003](identity-organisation-risk-register.md#risk-idorg-003--provider-access-to-unrelated-customer-data).

## Customer History and Rebooking Implications

| Scenario | Behaviour |
|----------|-----------|
| Customer rebooks for self | Prior history available to customer; provider sees scoped history |
| Customer rebooks for same child recipient | Recipient profile reused |
| Recipient record archived | Historical bookings retain recipient snapshot |

## Consent and Privacy Considerations

| Topic | Status |
|-------|--------|
| Sensitive health, body, face, or image data | Not collected unless specific product requirement and consent — `DECIDED` |
| Consultation images | Optional; separate consent — future Media domain |
| Child data minimisation | `DECIDED` |
| Provider retention of child data | Minimum necessary; retention `OPEN_DECISION` |

No medical records or health-data models in this domain.

## Age-Sensitive Service Eligibility

| Rule | Detail |
|------|--------|
| Some services may have minimum age requirements | `ASSUMPTION` — enforced at booking |
| Guardian must confirm eligibility for child bookings | `DECIDED` |
| Exact age rules per service category | Future Service Catalogue domain |

## Recipient Lifecycle

See [SM-IDORG-008](identity-and-organisation-state-atlas.md#sm-idorg-008--appointment-recipient-lifecycle).

| State | Meaning |
|-------|---------|
| Active | Available for new bookings |
| Archived | No longer used for new bookings; historical bookings preserved |

## Recipient Archival and Deletion

| Action | Effect |
|--------|--------|
| Archive recipient | Cannot select for new bookings; history preserved |
| Account deletion with active recipients | `OPEN_DECISION` — [OQ-IDORG-001](identity-organisation-open-decisions.md#oq-idorg-001--account-deletion-policy) |
| Recipient data in completed bookings | Preserved as booking snapshot |

## Conceptual Relationship Diagram

```mermaid
erDiagram
    ACCOUNT ||--|| PERSON : represents
    ACCOUNT ||--o{ APPOINTMENT_RECIPIENT : manages
    PERSON ||--o{ BOOKING_CREATOR : creates
    APPOINTMENT_RECIPIENT ||--o{ BOOKING : receives
    PERSON ||--o{ BOOKING : books_for_self
    BOOKING }o--|| PAYING_PARTY : paid_by

    ACCOUNT {
        string auth_identity
    }
    PERSON {
        string display_name
        string mobile
    }
    APPOINTMENT_RECIPIENT {
        string name
        string relationship_type
        date date_of_birth_optional
    }
    BOOKING {
        string snapshot_recipient
        string snapshot_creator
    }
```

## Customer and Recipient Responsibility Matrix

| Responsibility | Customer Account Holder | Child Recipient | Adult Recipient (if allowed) |
|----------------|------------------------|-----------------|------------------------------|
| Account/login | Yes | No | `OPEN_DECISION` |
| Booking creation | Yes | Via guardian | `OPEN_DECISION` |
| Payment authorisation | Yes | Via guardian | `OPEN_DECISION` |
| Reviews | Account holder | No independent reviews | `OPEN_DECISION` |
| Favourites | Account holder | N/A | N/A |
| Complaints | Account holder | Via guardian | `OPEN_DECISION` |
| Data deletion request | Account holder | Via guardian policy | `OPEN_DECISION` |

## Child Booking Acceptance Scenarios

| Scenario | Expected Outcome | Status |
|----------|------------------|--------|
| Guardian books haircut for child at salon | Booking created with recipient snapshot; provider sees child name | `DECIDED` |
| Guardian books without child date of birth when not required | Booking allowed | `DECIDED` |
| Service requires minimum age and child ineligible | Booking blocked with clear message | `ASSUMPTION` |
| Provider views child recipient on assigned booking | Name and service-relevant info only | `DECIDED` |
| Provider attempts to view child data on unrelated booking | Access denied | `DECIDED` |

## Privacy Risks

| Risk | ID |
|------|-----|
| Child PII overexposed to providers | [RISK-IDORG-011](identity-organisation-risk-register.md#risk-idorg-011--child-privacy-exposure) |
| Recipient data retained beyond necessity | [RISK-IDORG-011](identity-organisation-risk-register.md#risk-idorg-011--child-privacy-exposure) |
| Booking for another adult without consent | `OPEN_DECISION` — [OQ-IDORG-004](identity-organisation-open-decisions.md#oq-idorg-004--booking-for-another-adult) |

## Related Requirements and Scenarios

- [FR-IDORG-021](functional-requirements-catalog.md#fr-idorg-021--child-appointment-recipient)
- [FR-IDORG-022](functional-requirements-catalog.md#fr-idorg-022--booking-for-another-person-policy)
- [SCN-IDORG-019](scenario-and-acceptance-catalog.md#scn-idorg-019--parent-books-child-appointment)
- [SCN-IDORG-020](scenario-and-acceptance-catalog.md#scn-idorg-020--customer-attempts-booking-for-another-adult)
