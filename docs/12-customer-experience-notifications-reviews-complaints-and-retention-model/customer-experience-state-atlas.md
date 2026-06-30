# Customer Experience State Atlas

**Status:** `DECIDED`  
**Related:** All concept documents in this domain

---

## SM-CX-001 — My Beauty Upcoming Appointment Visibility Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Track which confirmed booking appears as Next Appointment |
| **States** | None, Active, Superseded, No Longer Upcoming |
| **Authorised actor** | System on booking state change |
| **Customer visibility** | Active shown in Next Appointment |
| **Provider visibility** | N/A |
| **Operations visibility** | N/A |
| **Audit requirements** | Booking state drives transition |
| **Historical preservation** | Past appointments in history |
| **Open decisions** | OQ-CX-002 |
| **Related requirements** | FR-CX-001 |
| **Related scenarios** | SCN-CX-001, SCN-CX-002 |

```mermaid
stateDiagram-v2
    [*] --> None
    None --> Active: confirmed future booking
    Active --> Superseded: newer sooner booking
    Active --> NoLongerUpcoming: cancelled or past
    NoLongerUpcoming --> [*]
```

| Blocked | Reason |
|---------|--------|
| Cancelled → Active | Cannot show cancelled as upcoming |

---

## SM-CX-002 — Active Customer Action Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Track customer items requiring attention in Active Requests |
| **States** | Active, Actioned, Expired, Resolved, Withdrawn |
| **Authorised actor** | Customer; System on expiry |
| **Customer visibility** | Active in Active Requests section |
| **Provider visibility** | Per underlying entity |
| **Operations visibility** | Support cases |
| **Audit requirements** | State transitions logged |
| **Historical preservation** | Resolved items traceable |
| **Open decisions** | OQ-CX-001 |
| **Related requirements** | FR-CX-002, FR-CX-003, FR-CX-004 |
| **Related scenarios** | SCN-CX-003, SCN-CX-004, SCN-CX-005, SCN-CX-006 |

| Blocked | Reason |
|---------|--------|
| Resolved → Active without new event | Prevents stale active items |

---

## SM-CX-003 — Rebook Request Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Track Rebook flow from history to new booking attempt |
| **States** | Initiated, Context Loaded, Validation Failed, Alternatives Offered, Ready to Book, Abandoned, Completed |
| **Authorised actor** | Customer; System validation |
| **Customer visibility** | Current step and validation messages |
| **Provider visibility** | N/A until new booking |
| **Operations visibility** | N/A |
| **Audit requirements** | Validation outcomes |
| **Historical preservation** | Source history preserved |
| **Open decisions** | OQ-CX-003 |
| **Related requirements** | FR-CX-007, FR-CX-008, FR-CX-009 |
| **Related scenarios** | SCN-CX-008, SCN-CX-009, SCN-CX-010 |

---

## SM-CX-004 — Favourite Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Track customer saved public entities |
| **States** | Active, Invalidated, Removed |
| **Authorised actor** | Customer add/remove; System on entity unpublish |
| **Customer visibility** | Active favourites list |
| **Provider visibility** | Aggregate favourited count — ASSUMPTION future |
| **Operations visibility** | N/A |
| **Audit requirements** | Add/remove events |
| **Historical preservation** | Removed trace optional — OQ-CX-004 |
| **Open decisions** | OQ-CX-004 |
| **Related requirements** | FR-CX-010, FR-CX-011, FR-CX-012, FR-CX-013 |
| **Related scenarios** | SCN-CX-011, SCN-CX-012, SCN-CX-013 |

---

## SM-CX-005 — Routine Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Customer-controlled beauty routine reminders |
| **States** | Disabled, Enabled, Paused, Deleted |
| **Authorised actor** | Customer only for enable/pause/edit/delete |
| **Customer visibility** | Full control |
| **Provider visibility** | No customer routine detail — ASSUMPTION |
| **Operations visibility** | N/A |
| **Audit requirements** | Preference changes |
| **Historical preservation** | Deleted routines per retention — ASSUMPTION |
| **Open decisions** | OQ-CX-005, OQ-CX-006 |
| **Related requirements** | FR-CX-014 through FR-CX-017 |
| **Related scenarios** | SCN-CX-014, SCN-CX-015, SCN-CX-016, SCN-CX-017 |

| Blocked | Reason |
|---------|--------|
| Provider → Enabled without consent | Marketing restriction |

---

## SM-CX-006 — Notification Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Track notification from source event through delivery |
| **States** | Created, Queued, Delivered, Failed, Superseded |
| **Authorised actor** | System |
| **Customer visibility** | Via inbox; push/SMS/email per channel |
| **Provider visibility** | Provider-targeted notifications — future |
| **Operations visibility** | Delivery logs — ASSUMPTION |
| **Audit requirements** | Source event retained regardless of delivery |
| **Historical preservation** | Inbox retention — OQ-CX-010 |
| **Open decisions** | OQ-CX-008, OQ-CX-009, OQ-CX-010 |
| **Related requirements** | FR-CX-019, FR-CX-020 |
| **Related scenarios** | SCN-CX-018, SCN-CX-019, SCN-CX-020, SCN-CX-021 |

---

## SM-CX-007 — In-app Inbox Item Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Durable customer notification record |
| **States** | Unread, Read, Actioned, Expired, Archived |
| **Authorised actor** | Customer; System on context expiry |
| **Customer visibility** | Full inbox |
| **Provider visibility** | None |
| **Operations visibility** | None |
| **Audit requirements** | Read state separate from delivery |
| **Historical preservation** | Per retention policy |
| **Open decisions** | OQ-CX-011, OQ-CX-012 |
| **Related requirements** | FR-CX-021, FR-CX-022, FR-CX-023 |
| **Related scenarios** | SCN-CX-021, SCN-CX-022 |

---

## SM-CX-008 — Review Eligibility and Review Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Verified public review from eligibility through publication |
| **States** | Not Eligible, Eligible, Draft, Submitted, Published, Rejected, Edit Closed |
| **Authorised actor** | Customer submit; Operations moderate |
| **Customer visibility** | Own review status |
| **Provider visibility** | Published reviews on profile |
| **Operations visibility** | Moderation queue |
| **Audit requirements** | Edits tracked after publication window |
| **Historical preservation** | Permanent review record |
| **Open decisions** | OQ-CX-013, OQ-CX-014, OQ-CX-015, OQ-CX-016, OQ-CX-017, OQ-CX-018, OQ-CX-019 |
| **Related requirements** | FR-CX-024, FR-CX-025, FR-CX-026 |
| **Related scenarios** | SCN-CX-023 through SCN-CX-027 |

```mermaid
stateDiagram-v2
    [*] --> NotEligible
    NotEligible --> Eligible: completed attendance
    Eligible --> Draft
    Draft --> Submitted
    Submitted --> Published
    Submitted --> Rejected
    Published --> EditClosed
```

| Blocked | Reason |
|---------|--------|
| Not Eligible → Published | No completed service |
| Second Submitted same booking | One review V1 |

---

## SM-CX-009 — Complaint Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Private structured support case |
| **States** | Draft, Submitted, Under Review, Awaiting Customer, Awaiting Provider, Resolved, Closed |
| **Authorised actor** | Customer; Provider limited; Operations |
| **Customer visibility** | Own case |
| **Provider visibility** | Necessary information only |
| **Operations visibility** | Full including internal notes |
| **Audit requirements** | Full case trail |
| **Historical preservation** | Per retention — OQ-CX-024 |
| **Open decisions** | OQ-CX-020, OQ-CX-021, OQ-CX-022, OQ-CX-023 |
| **Related requirements** | FR-CX-028 through FR-CX-033 |
| **Related scenarios** | SCN-CX-028 through SCN-CX-033 |

| Blocked | Reason |
|---------|--------|
| Submitted → Public | Complaints private |
| One complaint → Provider suspended | No auto suspension |

---

## SM-CX-010 — Support Case Update Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Customer-visible updates on complaints and payment disputes |
| **States** | None, Update Available, Acknowledged, Closed |
| **Authorised actor** | Operations; System |
| **Customer visibility** | Active Requests when update pending |
| **Provider visibility** | Per case type |
| **Operations visibility** | Full |
| **Audit requirements** | Update events |
| **Historical preservation** | Case history |
| **Open decisions** | OQ-CX-025 |
| **Related requirements** | FR-CX-002 |
| **Related scenarios** | SCN-CX-006 |
