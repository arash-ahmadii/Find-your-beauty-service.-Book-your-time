# Service Lifecycle and State Atlas

**Status:** `DECIDED`  
**Related:** All concept documents in this domain

This atlas documents state machines governing service taxonomy, offerings, capabilities, bookability, booking modes, consultation, add-ons, packages, and price-change context.

---

## SM-SVC-001 — Service Taxonomy Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Govern platform-controlled taxonomy elements from introduction through retirement |
| **States** | Draft, Active, Paused, Merged, Retired |
| **Permitted actor** | Platform Operations |
| **Audit requirement** | All state changes logged with reason and effective date |
| **Customer visibility effect** | Active elements appear in filters/search; Retired/Merged redirect or hide from new configuration |
| **Booking effect** | Retired elements cannot attach to new offerings; existing bookings unaffected |
| **Historical preservation effect** | Retired/merged IDs preserved on historical records |
| **Related requirements** | FR-SVC-001, FR-SVC-002 |
| **Related scenarios** | SCN-SVC-001, SCN-SVC-002 |
| **Open decisions** | OQ-SVC-001, OQ-SVC-023 |
| **Risks** | RISK-SVC-001, RISK-SVC-019 |

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Active: publish taxonomy element
    Active --> Paused: temporary hold
    Paused --> Active: resume
    Active --> Merged: merge into successor
    Active --> Retired: retire without successor
    Paused --> Retired: retire
    Merged --> [*]
    Retired --> [*]
```

| From | To | Blocked if |
|------|-----|------------|
| Draft | Active | Missing governance approval — OQ-SVC-002 |
| Active | Merged | No successor mapping defined |
| Retired | Active | Terminal for new use; reactivation requires new element — `ASSUMPTION` |

---

## SM-SVC-002 — Service Template Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Govern platform-defined service templates and their rules |
| **States** | Draft, Active, Paused, Retired |
| **Permitted actor** | Platform Operations |
| **Audit requirement** | Template rule changes audited; offerings notified on material change — `ASSUMPTION` |
| **Customer visibility effect** | Active templates enable new offerings; Retired templates block new offerings |
| **Booking effect** | Paused template may block new instant bookings on governed offerings |
| **Historical preservation effect** | Template snapshot on bookings preserved |
| **Related requirements** | FR-SVC-001, FR-SVC-003 |
| **Related scenarios** | SCN-SVC-001, SCN-SVC-002 |
| **Open decisions** | OQ-SVC-002, OQ-SVC-003 |
| **Risks** | RISK-SVC-001, RISK-SVC-003 |

| Transition | Actor | Customer effect |
|------------|-------|-----------------|
| Draft → Active | Platform Ops | Templates available for provider offerings |
| Active → Retired | Platform Ops | No new offerings; historical preserved |

---

## SM-SVC-003 — Provider Service Offering Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Govern provider-configured service from creation through retirement |
| **States** | Draft, Active, Paused, Retired |
| **Permitted actor** | Provider Owner; Manager if delegated |
| **Audit requirement** | High-risk changes audited — FR-SVC-028 |
| **Customer visibility effect** | Active + published context = discoverable; Retired = hidden |
| **Booking effect** | Active accepts per booking mode; Paused/Retired block new bookings |
| **Historical preservation effect** | Retired offerings remain on past bookings |
| **Related requirements** | FR-SVC-003, FR-SVC-004, FR-SVC-028 |
| **Related scenarios** | SCN-SVC-003, SCN-SVC-028 |
| **Open decisions** | OQ-SVC-004, OQ-SVC-021 |
| **Risks** | RISK-SVC-003, RISK-SVC-020 |

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Active: activate offering
    Active --> Paused: pause or temp unavailable mode
    Paused --> Active: resume
    Active --> Retired: retire offering
    Paused --> Retired: retire
```

---

## SM-SVC-004 — Branch Service Activation Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Govern whether an offering is active at a specific branch |
| **States** | Inactive, Active, Paused |
| **Permitted actor** | Owner, Manager |
| **Audit requirement** | Activation/deactivation at branch level logged |
| **Customer visibility effect** | Active at public branch = discoverable at branch; Inactive = not shown at branch |
| **Booking effect** | Active required for branch bookability |
| **Historical preservation effect** | Branch activation state at booking time in snapshot |
| **Related requirements** | FR-SVC-004 |
| **Related scenarios** | SCN-SVC-005 |
| **Open decisions** | — |
| **Risks** | RISK-SVC-004 |

| From | To | Blocked |
|------|-----|---------|
| Inactive | Active | Offering not Active at org level |
| Active | Inactive | In-flight bookings policy — Domain 10 |

---

## SM-SVC-005 — Booking Mode Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Govern customer booking path for an offering context |
| **States** | Instant Booking, Consultation Required, Temporarily Unavailable |
| **Permitted actor** | Owner; Manager within policy |
| **Audit requirement** | All mode changes audited |
| **Customer visibility effect** | Mode label always disclosed |
| **Booking effect** | Determines instant vs consultation vs blocked path |
| **Historical preservation effect** | Mode at booking time in snapshot |
| **Related requirements** | FR-SVC-013, FR-SVC-014, FR-SVC-015, FR-SVC-016 |
| **Related scenarios** | SCN-SVC-015, SCN-SVC-016 |
| **Open decisions** | OQ-SVC-014, OQ-SVC-020 |
| **Risks** | RISK-SVC-008 |

See [booking-mode-and-service-availability-policy.md](booking-mode-and-service-availability-policy.md#booking-mode-state-diagram).

| Blocked transition | Reason |
|--------------------|--------|
| Consultation Required → Instant Booking | When template mandates consultation without override approval |
| Temporarily Unavailable → Instant Booking | When price/duration invalid |

---

## SM-SVC-006 — Bookable Service Option Validity Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Represent whether a customer-facing option satisfies all bookability preconditions |
| **States** | Not Evaluated, Invalid, Valid for Consultation, Valid for Instant Booking |
| **Permitted actor** | System evaluation; configuration changes by provider |
| **Audit requirement** | Invalid→Valid transitions on configuration change logged |
| **Customer visibility effect** | Invalid may still be visible with correct mode label |
| **Booking effect** | Only Valid for Instant Booking enters slot selection |
| **Historical preservation effect** | N/A — runtime evaluation state |
| **Related requirements** | FR-SVC-005, FR-SVC-014, FR-SVC-015 |
| **Related scenarios** | SCN-SVC-006, SCN-SVC-016, SCN-SVC-027 |
| **Open decisions** | — |
| **Risks** | RISK-SVC-008, RISK-SVC-016 |

```mermaid
stateDiagram-v2
    [*] --> NotEvaluated
    NotEvaluated --> Invalid: precondition fails
    NotEvaluated --> ValidForConsultation: consultation mode valid
    NotEvaluated --> ValidForInstantBooking: all instant preconditions met
    Invalid --> ValidForConsultation: config fixed + consultation mode
    Invalid --> ValidForInstantBooking: config fixed + instant mode
    ValidForInstantBooking --> Invalid: config or context change
    ValidForConsultation --> Invalid: config change
```

---

## SM-SVC-007 — Professional Capability Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Govern professional's ability to deliver offering at branch |
| **States** | Unassigned, Active, Paused, Removed |
| **Permitted actor** | Owner, Manager |
| **Audit requirement** | Assignment changes logged |
| **Customer visibility effect** | Active = professional appears bookable for service; Removed = not bookable |
| **Booking effect** | Active required for professional-specific booking |
| **Historical preservation effect** | Professional name and capability in booking snapshot even after Removed |
| **Related requirements** | FR-SVC-005, FR-SVC-006 |
| **Related scenarios** | SCN-SVC-006, SCN-SVC-007, SCN-SVC-025 |
| **Open decisions** | — |
| **Risks** | RISK-SVC-004 |

| Transition | Booking effect |
|------------|----------------|
| Active → Removed | No new bookings for that professional/service |
| Active → Paused | Professional not bookable; others may remain |

---

## SM-SVC-008 — Consultation Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Govern structured consultation from request through resolution |
| **States** | Draft, Submitted, Under Review, Proposal Sent, Accepted, Declined, Expired, Cancelled |
| **Permitted actor** | Customer (submit/accept/decline); Provider staff (review/respond) |
| **Audit requirement** | Full consultation audit trail |
| **Customer visibility effect** | Customer sees own consultation status |
| **Booking effect** | Accepted → booking entry; others no booking |
| **Historical preservation effect** | Consultation terms preserved with converted booking |
| **Related requirements** | FR-SVC-017 through FR-SVC-021 |
| **Related scenarios** | SCN-SVC-017 through SCN-SVC-022 |
| **Open decisions** | OQ-SVC-012, OQ-SVC-013, OQ-SVC-014, OQ-SVC-015, OQ-SVC-016 |
| **Risks** | RISK-SVC-009, RISK-SVC-010, RISK-SVC-011, RISK-SVC-012 |

See [structured-consultation-and-private-media-model.md](structured-consultation-and-private-media-model.md#consultation-lifecycle-state-diagram).

| Blocked transition | Reason |
|--------------------|--------|
| Proposal Sent → Accepted | Proposal expired |
| Submitted → Accepted | Provider must send proposal first |
| Any → Booking | Without Accepted state |

---

## SM-SVC-009 — Add-on Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Govern add-on availability for selection |
| **States** | Draft, Active, Paused, Retired |
| **Permitted actor** | Owner, Manager |
| **Audit requirement** | Price/duration changes on active add-ons logged |
| **Customer visibility effect** | Active add-ons shown when parent valid |
| **Booking effect** | Only Active add-ons selectable |
| **Historical preservation effect** | Selected add-ons in booking snapshot |
| **Related requirements** | FR-SVC-022, FR-SVC-023 |
| **Related scenarios** | SCN-SVC-013, SCN-SVC-014 |
| **Open decisions** | OQ-SVC-013 |
| **Risks** | RISK-SVC-013 |

---

## SM-SVC-010 — Package Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Govern package offering validity |
| **States** | Draft, Active, Paused, Retired |
| **Permitted actor** | Owner |
| **Audit requirement** | Component or price changes logged |
| **Customer visibility effect** | Active packages shown with components |
| **Booking effect** | Active required; composition rules enforced |
| **Historical preservation effect** | Package components and price in snapshot |
| **Related requirements** | FR-SVC-024, FR-SVC-025 |
| **Related scenarios** | SCN-SVC-011, SCN-SVC-012 |
| **Open decisions** | OQ-SVC-011 |
| **Risks** | RISK-SVC-014, RISK-SVC-015 |

| Blocked | Reason |
|---------|--------|
| Draft → Active | Multi-professional or cross-branch composition |
| Active | Component service retired without package update |

---

## SM-SVC-011 — Price Configuration Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Track price model and amount validity for an offering context |
| **States** | Undefined, Defined, Pending Consultation, Superseded |
| **Permitted actor** | Owner, Manager |
| **Audit requirement** | Price changes audited; future booking notification — OQ-SVC-010 |
| **Customer visibility effect** | Undefined = not instant bookable; Defined = per model rules |
| **Booking effect** | Instant booking requires Defined (except consultation path) |
| **Historical preservation effect** | Superseded prices remain on past bookings |
| **Related requirements** | FR-SVC-009 through FR-SVC-012, FR-SVC-027, FR-SVC-029 |
| **Related scenarios** | SCN-SVC-008 through SCN-SVC-011, SCN-SVC-024 |
| **Open decisions** | OQ-SVC-010 |
| **Risks** | RISK-SVC-005, RISK-SVC-006, RISK-SVC-019, RISK-SVC-020 |

```mermaid
stateDiagram-v2
    [*] --> Undefined
    Undefined --> Defined: provider sets price
    Undefined --> PendingConsultation: consultation model
    Defined --> Superseded: price change
    Superseded --> Defined: new price active
    PendingConsultation --> Defined: consultation accepted
```

| Transition | Future booking effect |
|------------|----------------------|
| Defined → Superseded | New bookings use new price; confirmed use snapshot — OQ-SVC-010 |
| Pending Consultation → Defined | On customer acceptance of proposal |
