# State, Empty, Error, Permission and Recovery Flow Model

**Status:** `DECIDED`  
**Related:** [functional-requirements-catalog.md](functional-requirements-catalog.md) · [information-architecture-risk-register.md](information-architecture-risk-register.md)

## Recovery State Matrix (Summary)

| Category | State count | Primary document section |
|----------|------------:|--------------------------|
| Customer App | 19 | § Customer States |
| Provider App | 14 | § Provider States |
| Platform Operations Module | 12 | § Operations States |

---

## Customer States

### STATE-IAUX-CUST-001 — First Use

| Field | Value |
|-------|-------|
| **Trigger** | New Customer opens app first time |
| **Affected actor** | Customer |
| **Visible outcome** | Valid entry to discovery or guided first-use path |
| **Allowed recovery** | Continue to `خدمات`; optional onboarding per OQ-IAUX-007 |
| **Prohibited misleading outcome** | False logged-in state; false bookings |
| **Privacy boundary** | No internal data |
| **Related** | FR-IAUX-001, SCN-IAUX-001, RISK-IAUX-020 |

### STATE-IAUX-CUST-002 — No Location Permission

| Field | Value |
|-------|-------|
| **Trigger** | Location permission denied or unavailable |
| **Affected actor** | Customer |
| **Visible outcome** | City-based discovery with fallback per Domain 08 |
| **Allowed recovery** | Select city; enable permission via system settings |
| **Prohibited misleading outcome** | False current-location pin |
| **Related** | FR-IAUX-030, SCN-IAUX-001, STATE-IAUX-CUST-002 |

### STATE-IAUX-CUST-003 — No Results

| Field | Value |
|-------|-------|
| **Trigger** | Discovery query returns zero matches |
| **Visible outcome** | Empty results with adjustment guidance |
| **Allowed recovery** | Change filters, area, category |
| **Prohibited misleading outcome** | Dead end with no next action |
| **Related** | FR-IAUX-029, RISK-IAUX-020 |

### STATE-IAUX-CUST-004 — Low Supply

| Field | Value |
|-------|-------|
| **Trigger** | Few matches below useful comparison threshold |
| **Visible outcome** | Low-supply message with widen-area guidance |
| **Allowed recovery** | Expand map area or relax filters |
| **Related** | FR-IAUX-029, Domain 08 |

### STATE-IAUX-CUST-005 — No Available Slots

| Field | Value |
|-------|-------|
| **Trigger** | No bookable slots in horizon |
| **Visible outcome** | Clear unavailability for selected context |
| **Allowed recovery** | Other dates, Professionals, return to discovery |
| **Related** | SCN-IAUX-007, FR-IAUX-031 |

### STATE-IAUX-CUST-006 — Provider Unavailable

| Field | Value |
|-------|-------|
| **Trigger** | Provider paused, suspended or non-bookable |
| **Visible outcome** | Customer-appropriate unavailability |
| **Allowed recovery** | Alternatives in discovery; favourites update |
| **Prohibited misleading outcome** | Internal suspension or moderation reasons |
| **Related** | FR-IAUX-031, RISK-IAUX-021 |

### STATE-IAUX-CUST-007 — Stale Booking Context

| Field | Value |
|-------|-------|
| **Trigger** | Price, slot or eligibility changed during flow |
| **Visible outcome** | Revalidation required message |
| **Allowed recovery** | Re-select slot; refresh review |
| **Prohibited misleading outcome** | Confirm on stale data |
| **Related** | FR-IAUX-032, SCN-IAUX-035 |

### STATE-IAUX-CUST-008 — Booking Validation Failure

| Field | Value |
|-------|-------|
| **Trigger** | Server rejects confirmation |
| **Visible outcome** | Explicit failure with reason category safe for Customer |
| **Allowed recovery** | Adjust selection or retry |
| **Related** | FR-IAUX-014, SCN-IAUX-007 |

### STATE-IAUX-CUST-009 — Consultation Unavailable

| Field | Value |
|-------|-------|
| **Trigger** | Offering no longer accepts consultation |
| **Visible outcome** | Consultation entry blocked with explanation |
| **Allowed recovery** | Instant book if available; other Providers |
| **Related** | FR-IAUX-013 |

### STATE-IAUX-CUST-010 — Expired Consultation Proposal

| Field | Value |
|-------|-------|
| **Trigger** | Proposal past validity window |
| **Visible outcome** | Historical or closed state; not active action |
| **Allowed recovery** | New consultation or contact support |
| **Related** | FR-IAUX-007, Domain 10 |

### STATE-IAUX-CUST-011 — Expired Waitlist Offer

| Field | Value |
|-------|-------|
| **Trigger** | Waitlist Offer expired |
| **Visible outcome** | Removed from Active in `من` |
| **Allowed recovery** | Rejoin waitlist if permitted; new booking |
| **Related** | SCN-IAUX-012 |

### STATE-IAUX-CUST-012 — No Upcoming Appointment

| Field | Value |
|-------|-------|
| **Trigger** | No future confirmed appointment |
| **Visible outcome** | Empty Next Appointment with discovery path |
| **Allowed recovery** | Navigate to `خدمات` |
| **Related** | FR-IAUX-002 |

### STATE-IAUX-CUST-013 — No History

| Field | Value |
|-------|-------|
| **Trigger** | No past appointments |
| **Visible outcome** | Empty history section |
| **Allowed recovery** | Discovery encouragement |
| **Related** | FR-IAUX-036 |

### STATE-IAUX-CUST-014 — No Favourites

| Field | Value |
|-------|-------|
| **Trigger** | No saved favourites |
| **Visible outcome** | Empty favourites with discovery link |
| **Related** | FR-IAUX-010 |

### STATE-IAUX-CUST-015 — No Routines

| Field | Value |
|-------|-------|
| **Trigger** | No routines configured |
| **Visible outcome** | Optional routine setup prompt |
| **Related** | FR-IAUX-011 |

### STATE-IAUX-CUST-016 — Notification Context Unavailable

| Field | Value |
|-------|-------|
| **Trigger** | Deep-linked entity deleted or inaccessible |
| **Visible outcome** | Graceful unavailable with `من` fallback |
| **Prohibited misleading outcome** | Crash or unauthorised data |
| **Related** | FR-IAUX-015, RISK-IAUX-018 |

### STATE-IAUX-CUST-017 — Session Issue

| Field | Value |
|-------|-------|
| **Trigger** | Session expired or invalid |
| **Visible outcome** | Re-authentication prompt |
| **Allowed recovery** | Sign in again |
| **Related** | Domain 07 |

### STATE-IAUX-CUST-018 — Account Recovery Required

| Field | Value |
|-------|-------|
| **Trigger** | High-risk identity state detected |
| **Visible outcome** | Controlled recovery flow entry |
| **Audit requirement** | Per Domain 14/15 |
| **Related** | SCN-IAUX-018 |

### STATE-IAUX-CUST-019 — Connectivity Degraded

| Field | Value |
|-------|-------|
| **Trigger** | Network failure during action |
| **Visible outcome** | Pending or failure; no false success |
| **Allowed recovery** | Retry when connected |
| **Related** | FR-IAUX-034, SCN-IAUX-036 |

---

## Provider States

### STATE-IAUX-PROV-001 — Incomplete Provider Setup

| Field | Value |
|-------|-------|
| **Trigger** | Draft Organisation |
| **Visible outcome** | Setup Mode with checklist |
| **Related** | FR-IAUX-020, SCN-IAUX-020 |

### STATE-IAUX-PROV-002 — Pending Verification

| Field | Value |
|-------|-------|
| **Trigger** | Submitted for verification |
| **Visible outcome** | Verification status and wait guidance |
| **Related** | Domain 07 |

### STATE-IAUX-PROV-003 — Changes Requested

| Field | Value |
|-------|-------|
| **Trigger** | Operations returned changes |
| **Visible outcome** | Required corrections listed |
| **Allowed recovery** | Complete corrections in Business/Setup |
| **Related** | Domain 14 |

### STATE-IAUX-PROV-004 — No Branch Selected

| Field | Value |
|-------|-------|
| **Trigger** | Multi-Branch user without selection |
| **Visible outcome** | Branch selection required |
| **Related** | OQ-IAUX-014 |

### STATE-IAUX-PROV-005 — No Appointment Today

| Field | Value |
|-------|-------|
| **Trigger** | Empty Today queue |
| **Visible outcome** | Empty operational state with Calendar link |
| **Related** | Domain 13 |

### STATE-IAUX-PROV-006 — No Access to Branch

| Field | Value |
|-------|-------|
| **Trigger** | User lacks Branch scope |
| **Visible outcome** | Permission denied |
| **Related** | FR-IAUX-033 |

### STATE-IAUX-PROV-007 — No Schedule

| Field | Value |
|-------|-------|
| **Trigger** | Professional without configured schedule |
| **Visible outcome** | Setup guidance in Business |
| **Related** | Domain 13 |

### STATE-IAUX-PROV-008 — Schedule Conflict

| Field | Value |
|-------|-------|
| **Trigger** | Conflicting appointment or block |
| **Visible outcome** | Conflict indicator with resolution path |
| **Prohibited misleading outcome** | Silent overwrite of confirmed booking |
| **Related** | SCN-IAUX-026, Domain 10 |

### STATE-IAUX-PROV-009 — Walk-in Capacity Unavailable

| Field | Value |
|-------|-------|
| **Trigger** | No capacity for Walk-in |
| **Visible outcome** | Walk-in blocked with reason |
| **Related** | SCN-IAUX-027 |

### STATE-IAUX-PROV-010 — Unauthorised Action

| Field | Value |
|-------|-------|
| **Trigger** | Role insufficient for action |
| **Visible outcome** | Denied without data leak |
| **Related** | FR-IAUX-033, SCN-IAUX-024; SCN-IAUX-025 |

### STATE-IAUX-PROV-011 — Provider Paused or Suspended

| Field | Value |
|-------|-------|
| **Trigger** | Platform governance state |
| **Visible outcome** | Policy-appropriate Provider-facing message |
| **Related** | SCN-IAUX-034 |

### STATE-IAUX-PROV-012 — Service Invalid or Unpublished

| Field | Value |
|-------|-------|
| **Trigger** | Service removed or draft |
| **Visible outcome** | Cannot book; edit in Business if authorised |
| **Related** | Domain 09 |

### STATE-IAUX-PROV-013 — Finance Summary Unavailable

| Field | Value |
|-------|-------|
| **Trigger** | Data not ready or denied |
| **Visible outcome** | Unavailable state for Finance Access |
| **Related** | SCN-IAUX-028 |

### STATE-IAUX-PROV-014 — Connectivity Degraded

| Field | Value |
|-------|-------|
| **Trigger** | Network failure during operational action |
| **Visible outcome** | No false completion |
| **Related** | SCN-IAUX-037 |

---

## Platform Operations Module States

### STATE-IAUX-OPS-001 — Generic User Without Internal Permission

| Field | Value |
|-------|-------|
| **Trigger** | Unauthorised Host user |
| **Visible outcome** | Module hidden or access denied |
| **Related** | SCN-IAUX-029 |

### STATE-IAUX-OPS-002 — Expired Internal Entitlement

| Field | Value |
|-------|-------|
| **Trigger** | Session or role expired |
| **Visible outcome** | Re-authenticate or request access |
| **Related** | OQ-IAUX-020 |

### STATE-IAUX-OPS-003 — Core Backend Unavailable

| Field | Value |
|-------|-------|
| **Trigger** | API unreachable |
| **Visible outcome** | Degraded module; Host stable |
| **Related** | FR-IAUX-034 |

### STATE-IAUX-OPS-004 — Denied High-Risk Action

| Field | Value |
|-------|-------|
| **Trigger** | API policy denial |
| **Visible outcome** | Clear denial; no partial apply |
| **Related** | SCN-IAUX-032 |

### STATE-IAUX-OPS-005 — Missing Case Scope

| Field | Value |
|-------|-------|
| **Trigger** | User lacks case entitlement |
| **Visible outcome** | Access denied |
| **Related** | SCN-IAUX-031 |

### STATE-IAUX-OPS-006 — Stale Case State

| Field | Value |
|-------|-------|
| **Trigger** | Case updated elsewhere |
| **Visible outcome** | Refresh required message |
| **Related** | Domain 14 |

### STATE-IAUX-OPS-007 — Restricted Sensitive Evidence

| Field | Value |
|-------|-------|
| **Trigger** | Evidence beyond user clearance |
| **Visible outcome** | Redacted or denied view |
| **Related** | Domain 15 |

### STATE-IAUX-OPS-008 — Break-Glass Required but Unavailable

| Field | Value |
|-------|-------|
| **Trigger** | Emergency access not granted |
| **Visible outcome** | Action blocked |
| **Audit requirement** | Attempt logged |
| **Related** | Domain 15 |

### STATE-IAUX-OPS-009 — Audit Write Failure

| Field | Value |
|-------|-------|
| **Trigger** | Audit record cannot be created |
| **Visible outcome** | Sensitive action not completed |
| **Related** | SCN-IAUX-038 |

### STATE-IAUX-OPS-010 — Controlled-Action Validation Failure

| Field | Value |
|-------|-------|
| **Trigger** | Business rule rejection |
| **Visible outcome** | Validation message without internal leak |
| **Related** | Domain 14 |

### STATE-IAUX-OPS-011 — Module Access Denied

| Field | Value |
|-------|-------|
| **Trigger** | Direct navigation without entitlement |
| **Visible outcome** | Safe denial page inside Host |
| **Related** | FR-IAUX-026 |

### STATE-IAUX-OPS-012 — Connectivity Degraded

| Field | Value |
|-------|-------|
| **Trigger** | Intermittent API during case work |
| **Visible outcome** | Retry; no false case closure |
| **Related** | FR-IAUX-034 |

---

## Permission-Denied Handling Table

| Actor | Surface | Outcome |
|-------|---------|---------|
| Professional | Unrelated Calendar | Deny without schedule data |
| Reception | Business pricing | Deny or hide |
| Generic Host user | Operations Module | Hide or deny |
| Internal staff | Case beyond scope | Deny without evidence leak |
| Customer | Provider internal notes | Never visible |

## Stale-Context Handling Table

| Context | Detection | Recovery |
|---------|-----------|----------|
| Booking price | Pre-confirm revalidation | Refresh review |
| Booking slot | Pre-confirm revalidation | Re-select time |
| Rebook original | Rebook start | Alternatives labelled |
| Notification target | On open | Unavailable state |
| Operations Case | On action | Refresh case |

## Cross-App Degraded-Mode Table

| App | Critical actions | Rule |
|-----|------------------|------|
| Customer App | Booking confirm | No success without server ack |
| Provider App | Check-in, complete | Pending until ack |
| Operations Module | Suspension, moderation | No apply if audit fails |

## Prohibited Error-State Behaviours

1. Success UI on network failure
2. Internal moderation reason in Customer copy
3. Partial high-risk apply without audit
4. Permission error returning another user's data
5. Empty state implying system error when data is legitimately empty
