# Financial State Atlas

**Status:** `DECIDED`  
**Related:** All concept documents in this domain

---

## SM-PAY-001 — Pay at Venue Payment Record Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Track provider-recorded collection and customer dispute for Pay at Venue |
| **States** | Not Recorded, Recorded by Provider, Customer Confirmed, Disputed, Resolved |
| **Authorised actor** | Owner, Manager, Reception; Customer dispute/confirm |
| **Customer visibility** | Due, recorded, disputed, resolved |
| **Provider visibility** | Full record and audit |
| **Operations visibility** | Dispute cases |
| **Audit requirements** | All transitions; dispute never silent overwrite |
| **Historical preservation** | Permanent |
| **Open decisions** | OQ-PAY-009, OQ-PAY-010, OQ-PAY-012, OQ-PAY-025, OQ-PAY-008 |
| **Related requirements** | FR-PAY-004, FR-PAY-006, FR-PAY-007, FR-PAY-008 |
| **Related scenarios** | SCN-PAY-002, SCN-PAY-003, SCN-PAY-006, SCN-PAY-007, SCN-PAY-008 |

```mermaid
stateDiagram-v2
    [*] --> NotRecorded
    NotRecorded --> RecordedByProvider: authorised role records
    RecordedByProvider --> CustomerConfirmed: customer confirms optional
    RecordedByProvider --> Disputed: customer disputes
    Disputed --> Resolved: operations resolution
    CustomerConfirmed --> [*]
    Resolved --> [*]
```

| Blocked | Reason |
|---------|--------|
| Disputed → Not Recorded | Preserve provider declaration |

---

## SM-PAY-002 — Customer Payment Obligation Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Track amount owed independent of collection |
| **States** | Established, Amended — audited, Satisfied, Waived — future policy |
| **Authorised actor** | System at booking; Operations exception |
| **Customer visibility** | Amount due |
| **Provider visibility** | Obligation vs collected |
| **Operations visibility** | Exceptions |
| **Audit requirements** | Amendments audited |
| **Historical preservation** | Snapshot at booking |
| **Open decisions** | OQ-PAY-009 |
| **Related requirements** | FR-PAY-001 |
| **Related scenarios** | SCN-PAY-001, SCN-PAY-009 |

---

## SM-PAY-003 — Booking Credit Ledger Event Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Immutable ledger events — no mutable balance |
| **States** | N/A — events append-only; types: Purchase, Reservation, Debit, Release, Refund, Adjustment, Expiry |
| **Authorised actor** | System; Operations for Adjustment only |
| **Customer visibility** | Derived balance and history |
| **Provider visibility** | None for customer credit |
| **Operations visibility** | Full ledger |
| **Audit requirements** | Every event immutable |
| **Historical preservation** | Never delete events |
| **Open decisions** | OQ-PAY-005, OQ-PAY-007, OQ-PAY-023 |
| **Related requirements** | FR-PAY-011, FR-PAY-012 |
| **Related scenarios** | SCN-PAY-014, SCN-PAY-020 |

| Blocked | Reason |
|---------|--------|
| Event delete | Immutability |
| Provider-created event | Forbidden |

---

## SM-PAY-004 — Booking Credit Availability Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Product-level credit feature availability |
| **States** | Disabled, Active |
| **Authorised actor** | Platform after activation gate |
| **Customer visibility** | Purchase UI only when Active |
| **Provider visibility** | Funded booking labels when active |
| **Operations visibility** | Gate status |
| **Audit requirements** | Activation/deactivation |
| **Historical preservation** | Activation audit |
| **Open decisions** | OQ-PAY-001, OQ-PAY-003 |
| **Related requirements** | FR-PAY-010 |
| **Related scenarios** | SCN-PAY-012 |

---

## SM-PAY-005 — Credit Reservation Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Hold credit during payment-pending booking |
| **States** | None, Active, Consumed, Released, Expired |
| **Authorised actor** | System |
| **Customer visibility** | Reserved amount in flow |
| **Provider visibility** | None |
| **Operations visibility** | Exception monitoring |
| **Audit requirements** | Reserve/release pairs |
| **Historical preservation** | Event chain |
| **Open decisions** | OQ-PAY-002 |
| **Related requirements** | FR-PAY-016, FR-PAY-018 |
| **Related scenarios** | SCN-PAY-016, SCN-PAY-017 |

```mermaid
stateDiagram-v2
    [*] --> None
    None --> Active: reservation created
    Active --> Consumed: debit on confirm
    Active --> Released: booking failed
    Active --> Expired: timeout
```

---

## SM-PAY-006 — Credit Release Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Release reserved credit without refunding purchase |
| **States** | N/A — ledger event outcome |
| **Related requirements** | FR-PAY-018 |
| **Related scenarios** | SCN-PAY-017, SCN-PAY-022 |
| **Open decisions** | OQ-PAY-006 |

Distinct from Credit Refund — SM-PAY-007.

---

## SM-PAY-007 — Credit Refund Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Return purchased credit per refund policy |
| **States** | Not Requested, Under Review, Approved, Rejected, Executed |
| **Authorised actor** | Customer request; Operations approve |
| **Customer visibility** | Refund status |
| **Provider visibility** | Notification if booking-related |
| **Operations visibility** | Full review |
| **Audit requirements** | Approval chain |
| **Historical preservation** | Ledger Refund event |
| **Open decisions** | OQ-PAY-006, OQ-PAY-019, OQ-PAY-020 |
| **Related requirements** | FR-PAY-019, FR-PAY-021 |
| **Related scenarios** | SCN-PAY-021, SCN-PAY-022, SCN-PAY-024 |

---

## SM-PAY-008 — Refund Request Review Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | General refund eligibility review beyond credit |
| **States** | Submitted, Under Review, Approved, Rejected, Executed |
| **Authorised actor** | Customer; Operations Finance |
| **Customer visibility** | Case status |
| **Provider visibility** | Per policy |
| **Operations visibility** | Full |
| **Audit requirements** | Reason and outcome |
| **Historical preservation** | Case record |
| **Open decisions** | OQ-PAY-019, OQ-PAY-020 |
| **Related requirements** | FR-PAY-021 |
| **Related scenarios** | SCN-PAY-023, SCN-PAY-024 |

---

## SM-PAY-009 — Provider Settlement Eligibility Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Track when settlement may be considered |
| **States** | Not Applicable, Eligible — future, In Settlement, Settled, Disputed |
| **Authorised actor** | System; Operations |
| **Customer visibility** | None |
| **Provider visibility** | Payout status when active |
| **Operations visibility** | Full |
| **Audit requirements** | Eligibility transitions |
| **Historical preservation** | Yes |
| **Open decisions** | OQ-PAY-016, OQ-PAY-017, OQ-PAY-018 |
| **Related requirements** | FR-PAY-003, FR-PAY-009 |
| **Related scenarios** | SCN-PAY-010, SCN-PAY-027 |

| Blocked | Reason |
|---------|--------|
| Pay at Venue → Eligible | No auto settlement |

---

## SM-PAY-010 — Provider Settlement Lifecycle Boundary

| Attribute | Value |
|-----------|-------|
| **Purpose** | Future payout batch lifecycle — boundary only |
| **States** | Draft, Pending Payout, Paid, Failed, Reversed — future |
| **Status** | `FUTURE_PHASE` |
| **Related requirements** | FR-PAY-003 |
| **Related scenarios** | SCN-PAY-027 |
| **Open decisions** | OQ-PAY-016, OQ-PAY-017 |

No detailed gateway states documented — per user instruction.

---

## SM-PAY-011 — Financial Adjustment Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Controlled Operations credit corrections |
| **States** | Requested, Approved, Rejected, Executed |
| **Authorised actor** | Operations Finance |
| **Customer visibility** | Notification — ASSUMPTION |
| **Provider visibility** | None |
| **Operations visibility** | Full |
| **Audit requirements** | Reason, before/after, actor |
| **Historical preservation** | Adjustment ledger event |
| **Open decisions** | OQ-PAY-008, OQ-PAY-028 |
| **Related requirements** | FR-PAY-015 |
| **Related scenarios** | SCN-PAY-020 |

---

## SM-PAY-012 — Payment Dispute Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Customer dispute of provider payment record |
| **States** | Open, Under Review, Resolved — Customer Favoured, Resolved — Provider Record Stands, Escalated |
| **Authorised actor** | Customer; Operations/Support |
| **Customer visibility** | Dispute status |
| **Provider visibility** | Dispute flag on record |
| **Operations visibility** | Full evidence |
| **Audit requirements** | No silent overwrite |
| **Historical preservation** | All dispute events |
| **Open decisions** | OQ-PAY-008 |
| **Related requirements** | FR-PAY-007, FR-PAY-008 |
| **Related scenarios** | SCN-PAY-007, SCN-PAY-008 |

```mermaid
stateDiagram-v2
    [*] --> Open
    Open --> UnderReview: operations picks up
    UnderReview --> ResolvedCustomer: policy outcome
    UnderReview --> ResolvedProvider: record stands
    UnderReview --> Escalated: complex case
    ResolvedCustomer --> [*]
    ResolvedProvider --> [*]
```
