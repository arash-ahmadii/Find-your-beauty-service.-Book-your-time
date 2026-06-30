# Booking Lifecycle and State Atlas

**Status:** `DECIDED`  
**Related:** All concept documents in this domain

---

## SM-BOOK-001 — Availability Context Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Track validity of availability calculation context for a booking attempt |
| **States** | Stale, Fresh, Rechecking, Valid, Invalid |
| **Authorised actor** | System |
| **Audit requirement** | Recheck outcomes logged at confirmation |
| **Customer visibility** | Invalid → conflict message |
| **Provider visibility** | Operational dashboards — ASSUMPTION |
| **Downstream effects** | Valid enables confirmation attempt |
| **Historical preservation** | Recheck timestamp on booking audit |
| **Open decisions** | OQ-BOOK-022 |
| **Related requirements** | FR-BOOK-001, FR-BOOK-002 |
| **Related scenarios** | SCN-BOOK-009, SCN-BOOK-010 |

```mermaid
stateDiagram-v2
    [*] --> Fresh
    Fresh --> Stale: time elapsed
    Stale --> Rechecking: confirmation attempt
    Rechecking --> Valid: slot available
    Rechecking --> Invalid: conflict
    Valid --> [*]
    Invalid --> [*]
```

---

## SM-BOOK-002 — Slot Hold Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Govern payment-related temporary capacity holds |
| **States** | None, Active, Released, Expired, Consumed |
| **Authorised actor** | System; Customer starts payment flow — future |
| **Audit requirement** | Create, release, expire events |
| **Customer visibility** | Active hold countdown — OQ-BOOK-017 |
| **Provider visibility** | Optional blocked slot indicator |
| **Downstream effects** | Active reduces available capacity |
| **Historical preservation** | Hold events linked to booking attempt |
| **Open decisions** | OQ-BOOK-016, OQ-BOOK-017 |
| **Related requirements** | FR-BOOK-012, FR-BOOK-013 |
| **Related scenarios** | SCN-BOOK-012, SCN-BOOK-013, SCN-BOOK-014 |

| Blocked transition | Reason |
|--------------------|--------|
| None → Active on browse | Pay at Venue V1 rule |
| Expired → Active without new flow | Must recreate hold |

---

## SM-BOOK-003 — Reservation Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Govern booking reservation from confirmation through terminal states |
| **States** | Pending Confirmation, Confirmed, Cancelled, Expired |
| **Authorised actor** | Customer, Provider, System |
| **Audit requirement** | All terminal transitions |
| **Customer visibility** | Full reservation status |
| **Provider visibility** | Full + cancellation reason |
| **Downstream effects** | Confirmed consumes capacity; Cancelled releases |
| **Historical preservation** | Cancelled never deleted |
| **Open decisions** | OQ-BOOK-008, OQ-BOOK-009, OQ-BOOK-010 |
| **Related requirements** | FR-BOOK-009, FR-BOOK-014, FR-BOOK-019, FR-BOOK-021 |
| **Related scenarios** | SCN-BOOK-011, SCN-BOOK-015–020, SCN-BOOK-038 |

```mermaid
stateDiagram-v2
    [*] --> PendingConfirmation
    PendingConfirmation --> Confirmed: atomic success
    PendingConfirmation --> Expired: hold/timeout fail
    Confirmed --> Cancelled: cancel
    PendingConfirmation --> InvalidAttempt: conflict
```

---

## SM-BOOK-004 — Attendance Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Track service delivery from expected through completion or no-show |
| **States** | Expected, Checked In, In Service, Completed, Customer No-show, Provider No-show |
| **Authorised actor** | Authorised provider roles |
| **Audit requirement** | Each transition with actor and time |
| **Customer visibility** | Relevant status where product shows |
| **Provider visibility** | Full workflow |
| **Downstream effects** | Completed may trigger review eligibility — OQ-BOOK-025 |
| **Historical preservation** | Terminal states immutable |
| **Open decisions** | OQ-BOOK-013, OQ-BOOK-025 |
| **Related requirements** | FR-BOOK-015, FR-BOOK-023–025 |
| **Related scenarios** | SCN-BOOK-021–025 |

---

## SM-BOOK-005 — Payment Boundary Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Track payment state separately from reservation — product boundary only |
| **States** | Pay at Venue Due, Credit Reserved, Credit Debited, Paid, Payment Failed, Partially Refunded, Refunded |
| **Authorised actor** | Finance flows — Domain 11 |
| **Audit requirement** | Domain 11 |
| **Customer visibility** | Due/Paid per policy |
| **Provider visibility** | Per finance rules |
| **Downstream effects** | Must not change reservation status directly |
| **Historical preservation** | Payment event ledger |
| **Open decisions** | OQ-BOOK-012 |
| **Related requirements** | FR-BOOK-016 |
| **Related scenarios** | SCN-BOOK-014, SCN-BOOK-023 |

| Forbidden | Reason |
|-----------|--------|
| Paid → Confirmed reservation transition conflation | Separate models |

---

## SM-BOOK-006 — Cancellation Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Govern cancellation process and audit |
| **States** | Not Cancelled, Cancellation Requested, Cancelled |
| **Authorised actor** | Customer (before cutoff), Provider (with reason) |
| **Audit requirement** | Actor, reason, timestamp, policy snapshot ref |
| **Customer visibility** | Cancelled confirmation |
| **Provider visibility** | Full audit |
| **Downstream effects** | Capacity released; notification sent |
| **Historical preservation** | Booking record retained |
| **Open decisions** | OQ-BOOK-008, OQ-BOOK-010, OQ-BOOK-011 |
| **Related requirements** | FR-BOOK-019, FR-BOOK-021 |
| **Related scenarios** | SCN-BOOK-015, SCN-BOOK-016, SCN-BOOK-019 |

---

## SM-BOOK-007 — Rescheduling Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Govern customer self-reschedule limit and provider reschedule |
| **States** | Not Rescheduled, Reschedule In Progress, Rescheduled Once, Second Reschedule Blocked |
| **Authorised actor** | Customer (once), Provider |
| **Audit requirement** | Old and new slot in audit |
| **Customer visibility** | Updated appointment time |
| **Provider visibility** | Reschedule count |
| **Downstream effects** | Capacity moved |
| **Historical preservation** | Prior slot in audit trail |
| **Open decisions** | OQ-BOOK-009 |
| **Related requirements** | FR-BOOK-020 |
| **Related scenarios** | SCN-BOOK-017, SCN-BOOK-018 |

---

## SM-BOOK-008 — Schedule Conflict Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Track operational conflicts between schedule changes and confirmed bookings |
| **States** | None, Detected, Pending Resolution, Resolved, Rejected Change |
| **Authorised actor** | Owner, Manager |
| **Audit requirement** | Conflict creation and resolution |
| **Customer visibility** | On resolution affecting booking |
| **Provider visibility** | Conflict queue |
| **Downstream effects** | Blocks silent schedule apply |
| **Historical preservation** | Conflict record retained |
| **Open decisions** | OQ-BOOK-015 |
| **Related requirements** | FR-BOOK-027, FR-BOOK-028 |
| **Related scenarios** | SCN-BOOK-027, SCN-BOOK-028 |

---

## SM-BOOK-009 — Walk-in Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Govern provider-created walk-in appointments |
| **States** | Draft, Capacity Check, Confirmed, Cancelled |
| **Authorised actor** | Authorised provider roles |
| **Audit requirement** | Source=walk-in, actor, capacity check |
| **Customer visibility** | If linked to customer account — ASSUMPTION |
| **Provider visibility** | Full |
| **Downstream effects** | Consumes same capacity as self-booking |
| **Historical preservation** | Source indicator permanent |
| **Open decisions** | OQ-BOOK-014 |
| **Related requirements** | FR-BOOK-026 |
| **Related scenarios** | SCN-BOOK-026 |

---

## SM-BOOK-010 — Waitlist Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Govern waitlist entry through offer and acceptance |
| **States** | Active, Offer Sent, Accepted, Declined, Expired, Closed |
| **Authorised actor** | Customer, System |
| **Audit requirement** | Offer and acceptance events |
| **Customer visibility** | Own waitlist status |
| **Provider visibility** | Aggregate queue — ASSUMPTION |
| **Downstream effects** | No booking without acceptance |
| **Historical preservation** | Waitlist history retained |
| **Open decisions** | OQ-BOOK-019, OQ-BOOK-020, OQ-BOOK-021 |
| **Related requirements** | FR-BOOK-034–037 |
| **Related scenarios** | SCN-BOOK-033–036 |

| Blocked | Reason |
|---------|--------|
| Offer Sent → Confirmed booking without acceptance | No auto-booking |
| Active → Confirmed booking | No auto-booking |

---

## SM-BOOK-011 — Consultation-to-Booking Conversion Boundary

| Attribute | Value |
|-----------|-------|
| **Purpose** | Bridge Domain 09 consultation acceptance to reservation confirmation |
| **States** | Consultation Accepted, Booking Entry, Pending Confirmation, Confirmed, Conversion Failed |
| **Authorised actor** | Customer, System |
| **Audit requirement** | Consultation terms linked to booking |
| **Customer visibility** | Conversion progress |
| **Provider visibility** | Linked consultation ref |
| **Downstream effects** | Confirmed only after atomic booking success |
| **Historical preservation** | Consultation snapshot + booking snapshot |
| **Open decisions** | Domain 09 OQ-SVC-013 |
| **Related requirements** | FR-BOOK-017, FR-BOOK-002, FR-BOOK-009 |
| **Related scenarios** | SCN-BOOK-037 |

```mermaid
stateDiagram-v2
    [*] --> ConsultationAccepted
    ConsultationAccepted --> BookingEntry: customer enters flow
    BookingEntry --> PendingConfirmation: slot selected
    PendingConfirmation --> Confirmed: atomic success
    PendingConfirmation --> ConversionFailed: conflict
    ConversionFailed --> BookingEntry: retry
```
