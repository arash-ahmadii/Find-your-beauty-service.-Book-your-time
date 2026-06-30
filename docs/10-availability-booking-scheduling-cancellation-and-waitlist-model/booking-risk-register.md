# Booking Risk Register

**Status:** `RISK` (living register)  
**Domain:** `10-availability-booking-scheduling-cancellation-and-waitlist-model`  
**ID Prefix:** `RISK-BOOK-NNN`  
**Related:** [Technical Risk Register](../06-technical-risks-and-readiness/technical-risk-register.md)

---

## RISK-BOOK-001 — Double Booking from Concurrent Confirmation

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-BOOK-001 |
| **Title** | Double booking from concurrent confirmation |
| **Description** | Two customers confirm the same constrained professional-time capacity simultaneously and both receive Confirmed reservation status. |
| **Severity** | critical |
| **Likelihood** | medium |
| **Affected systems** | booking module, availability module, Customer App |
| **Prevention direction** | Atomic availability recheck and single-winner confirmation — FR-BOOK-009, FR-BOOK-010, FR-BOOK-011 |
| **Detection direction** | Overlap detection job on confirmed bookings; conflict rate monitoring on SCN-BOOK-009 |
| **Owner** | Backend lead |
| **Status** | `RISK` |
| **Related requirements** | FR-BOOK-009, FR-BOOK-010, FR-BOOK-011 |
| **Related scenarios** | SCN-BOOK-009 |
| **Related open decisions** | OQ-BOOK-001, OQ-BOOK-003 |

---

## RISK-BOOK-002 — Stale Availability in Search or Map

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-BOOK-002 |
| **Title** | Stale availability shown in Search or Map |
| **Description** | Discovery surfaces display indicative slots or availability signals that no longer exist when the customer enters booking confirmation. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | discovery module (Domain 08), availability module, Customer App |
| **Prevention direction** | Mandatory final recheck at confirmation — FR-BOOK-002; freshness threshold — OQ-BOOK-022 |
| **Detection direction** | Booking failure rate after discovery click-through; SCN-BOOK-010 conflict outcomes |
| **Owner** | Backend lead + Product Owner |
| **Status** | `RISK` |
| **Related requirements** | FR-BOOK-001, FR-BOOK-002 |
| **Related scenarios** | SCN-BOOK-009, SCN-BOOK-010 |
| **Related open decisions** | OQ-BOOK-022 |

---

## RISK-BOOK-003 — Booking Without Real Professional Assignment

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-BOOK-003 |
| **Title** | Booking without real Professional assignment |
| **Description** | A confirmed booking is created with an unassigned, placeholder, or ineligible Professional identifier. |
| **Severity** | critical |
| **Likelihood** | low |
| **Affected systems** | booking module, professionals module, Provider App |
| **Prevention direction** | Mandatory real assignment before confirmation — FR-BOOK-007, FR-BOOK-008; audit on system assignment |
| **Detection direction** | Pre-release validation on confirmed bookings; SCN-BOOK-003 negative checks |
| **Owner** | Backend lead |
| **Status** | `RISK` |
| **Related requirements** | FR-BOOK-006, FR-BOOK-007, FR-BOOK-008 |
| **Related scenarios** | SCN-BOOK-002, SCN-BOOK-003 |
| **Related open decisions** | OQ-BOOK-018 |

---

## RISK-BOOK-004 — Service or Add-On Duration Mismatch

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-BOOK-004 |
| **Title** | Service or Add-on duration mismatch |
| **Description** | Total appointment duration used for slot allocation does not match selected services and add-ons, causing overlap with the next booking or false slot availability. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | availability module, booking module, Domain 09 catalogue |
| **Prevention direction** | Sum durations at composition and confirmation — FR-BOOK-004, FR-BOOK-005; Domain 09 FR-SVC-008 |
| **Detection direction** | Appointment overrun reports; calendar overlap alerts |
| **Owner** | Product Owner |
| **Status** | `RISK` |
| **Related requirements** | FR-BOOK-004, FR-BOOK-005 |
| **Related scenarios** | SCN-BOOK-004, SCN-BOOK-005, SCN-BOOK-006 |
| **Related open decisions** | OQ-BOOK-001, OQ-BOOK-002 |

---

## RISK-BOOK-005 — Hold Not Releasing After Expiry

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-BOOK-005 |
| **Title** | Hold not releasing after expiry |
| **Description** | A payment-related slot hold reaches its expiration time but capacity remains blocked because release worker or release logic fails. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | slot-hold module, background worker, availability module |
| **Prevention direction** | Explicit expiry release rules — FR-BOOK-013; idempotent release worker |
| **Detection direction** | Orphan hold monitor; hold age alerts past OQ-BOOK-016 duration |
| **Owner** | Backend lead |
| **Status** | `RISK` |
| **Related requirements** | FR-BOOK-012, FR-BOOK-013 |
| **Related scenarios** | SCN-BOOK-013 |
| **Related open decisions** | OQ-BOOK-016 |

---

## RISK-BOOK-006 — Expired Hold Still Blocking Inventory

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-BOOK-006 |
| **Title** | Expired hold still blocking inventory |
| **Description** | Availability calculation continues to treat an expired or failed-payment hold as active capacity consumption. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | availability module, slot-hold module |
| **Prevention direction** | Hold state excluded from availability when not Active — FR-BOOK-001, FR-BOOK-013 |
| **Detection direction** | Reconciliation between hold store and availability inputs; SCN-BOOK-013 slot visibility checks |
| **Owner** | Backend lead |
| **Status** | `RISK` |
| **Related requirements** | FR-BOOK-001, FR-BOOK-013 |
| **Related scenarios** | SCN-BOOK-013 |
| **Related open decisions** | OQ-BOOK-016, OQ-BOOK-017 |

---

## RISK-BOOK-007 — Payment State Mixed with Reservation Status

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-BOOK-007 |
| **Title** | Payment state mixed with reservation status |
| **Description** | Payment outcomes such as Payment Failed or Paid are stored or displayed as Reservation Status values, causing incorrect cancellation and attendance workflows. |
| **Severity** | critical |
| **Likelihood** | medium |
| **Affected systems** | booking module, Domain 11 payments boundary, Customer App |
| **Prevention direction** | Separate state models — FR-BOOK-014, FR-BOOK-016; SM-BOOK-003 and SM-BOOK-005 boundary |
| **Detection direction** | State model conformance tests; audit of terminal reservation records |
| **Owner** | Backend lead + Product Owner |
| **Status** | `RISK` |
| **Related requirements** | FR-BOOK-014, FR-BOOK-016 |
| **Related scenarios** | SCN-BOOK-011, SCN-BOOK-014, SCN-BOOK-023 |
| **Related open decisions** | OQ-BOOK-012 |

---

## RISK-BOOK-008 — Attendance State Mixed with Payment State

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-BOOK-008 |
| **Title** | Attendance state mixed with payment state |
| **Description** | Service delivery states such as Completed or Customer No-show are used to infer payment settlement, or payment states block attendance transitions incorrectly. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | attendance module, Domain 11 payments boundary, Provider App |
| **Prevention direction** | Independent attendance and payment lifecycles — FR-BOOK-015, FR-BOOK-016; Pay at Venue Due after Completed permitted |
| **Detection direction** | State combination matrix tests; support cases where completion blocked by payment |
| **Owner** | Product Owner |
| **Status** | `RISK` |
| **Related requirements** | FR-BOOK-015, FR-BOOK-016, FR-BOOK-025 |
| **Related scenarios** | SCN-BOOK-023, SCN-BOOK-024 |
| **Related open decisions** | OQ-BOOK-012 |

---

## RISK-BOOK-009 — Provider Cancellation Without Customer Recovery

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-BOOK-009 |
| **Title** | Provider cancellation without customer recovery |
| **Description** | A provider-initiated cancellation completes without customer notification or a defined recovery route, leaving the customer without rebooking options. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | booking module, notifications boundary, Customer App |
| **Prevention direction** | Mandatory notification and recovery policy — FR-BOOK-021, FR-BOOK-029; OQ-BOOK-011 |
| **Detection direction** | Audit of provider cancellations missing recovery events; SCN-BOOK-019 checks |
| **Owner** | Product Owner + Operations lead |
| **Status** | `RISK` |
| **Related requirements** | FR-BOOK-021, FR-BOOK-029 |
| **Related scenarios** | SCN-BOOK-019 |
| **Related open decisions** | OQ-BOOK-010, OQ-BOOK-011 |

---

## RISK-BOOK-010 — Schedule Change Silently Invalidating Bookings

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-BOOK-010 |
| **Title** | Schedule change silently invalidating bookings |
| **Description** | A leave period, blocked time, or schedule edit removes or overlaps a confirmed booking without creating an operational conflict or customer notification. |
| **Severity** | critical |
| **Likelihood** | low |
| **Affected systems** | schedule module, booking module, Provider App |
| **Prevention direction** | Conflict detection and explicit resolution — FR-BOOK-027, FR-BOOK-028; no silent cancellation rule |
| **Detection direction** | Confirmed booking overlap monitor after schedule publishes; SCN-BOOK-027, SCN-BOOK-028 |
| **Owner** | Backend lead + Operations lead |
| **Status** | `RISK` |
| **Related requirements** | FR-BOOK-027, FR-BOOK-028, FR-BOOK-029 |
| **Related scenarios** | SCN-BOOK-027, SCN-BOOK-028, SCN-BOOK-029 |
| **Related open decisions** | OQ-BOOK-015, OQ-BOOK-024 |

---

## RISK-BOOK-011 — Excessive Rescheduling Abuse

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-BOOK-011 |
| **Title** | Excessive rescheduling abuse |
| **Description** | Customers or provider staff circumvent the one self-reschedule rule or repeatedly move appointments, destabilising capacity and fairness. |
| **Severity** | medium |
| **Likelihood** | medium |
| **Affected systems** | booking module, policy enforcement, Provider App |
| **Prevention direction** | One self-reschedule limit — FR-BOOK-020; second attempt blocked per SM-BOOK-007 |
| **Detection direction** | Reschedule count audit per booking; SCN-BOOK-018 negative checks |
| **Owner** | Product Owner |
| **Status** | `RISK` |
| **Related requirements** | FR-BOOK-020, FR-BOOK-022 |
| **Related scenarios** | SCN-BOOK-017, SCN-BOOK-018 |
| **Related open decisions** | OQ-BOOK-009 |

---

## RISK-BOOK-012 — No-Show Misuse or False Reporting

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-BOOK-012 |
| **Title** | No-show misuse or false reporting |
| **Description** | Customer No-show or Provider No-show is recorded without adequate evidence, dispute path, or authorisation, harming the wrong party. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | attendance module, Provider App, support operations |
| **Prevention direction** | Authorised roles only — FR-BOOK-023; dispute process — OQ-BOOK-013 |
| **Detection direction** | No-show rate anomalies per branch; dispute ticket correlation |
| **Owner** | Operations lead |
| **Status** | `RISK` |
| **Related requirements** | FR-BOOK-023, FR-BOOK-024, FR-BOOK-025 |
| **Related scenarios** | SCN-BOOK-024, SCN-BOOK-025 |
| **Related open decisions** | OQ-BOOK-013 |

---

## RISK-BOOK-013 — Walk-In Bypassing Capacity

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-BOOK-013 |
| **Title** | Walk-in bypassing capacity |
| **Description** | A Walk-in Appointment is created without real-time capacity validation, causing double booking against online customers or other walk-ins. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | Provider App walk-in flow, availability module, booking module |
| **Prevention direction** | Same availability rules as self-booking — FR-BOOK-026; capacity check in SM-BOOK-009 |
| **Detection direction** | Overlap detection including walk-in source; SCN-BOOK-026 negative checks |
| **Owner** | Backend lead |
| **Status** | `RISK` |
| **Related requirements** | FR-BOOK-026 |
| **Related scenarios** | SCN-BOOK-026 |
| **Related open decisions** | OQ-BOOK-014 |

---

## RISK-BOOK-014 — Waitlist Auto-Booking Without Consent

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-BOOK-014 |
| **Title** | Waitlist auto-booking without consent |
| **Description** | A Waitlist Offer converts to a Confirmed booking without explicit customer acceptance or final availability recheck. |
| **Severity** | critical |
| **Likelihood** | low |
| **Affected systems** | waitlist module, booking module |
| **Prevention direction** | No auto-booking rule — FR-BOOK-037; acceptance with recheck — FR-BOOK-036 |
| **Detection direction** | Audit of bookings with waitlist source missing acceptance event; SCN-BOOK-036 |
| **Owner** | Backend lead |
| **Status** | `RISK` |
| **Related requirements** | FR-BOOK-034, FR-BOOK-036, FR-BOOK-037 |
| **Related scenarios** | SCN-BOOK-035, SCN-BOOK-036 |
| **Related open decisions** | OQ-BOOK-019, OQ-BOOK-020 |

---

## RISK-BOOK-015 — Waitlist Offer Sent to Wrong Customer

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-BOOK-015 |
| **Title** | Waitlist offer sent to wrong customer |
| **Description** | A slot opening triggers a Waitlist Offer to a customer who does not match service, branch, professional, eligibility, or priority rules. |
| **Severity** | high |
| **Likelihood** | low |
| **Affected systems** | waitlist module, notifications boundary |
| **Prevention direction** | Matching prerequisites and priority — FR-BOOK-034, FR-BOOK-035; OQ-BOOK-019 |
| **Detection direction** | Offer eligibility audit log; mismatch reports on acceptance failure |
| **Owner** | Backend lead |
| **Status** | `RISK` |
| **Related requirements** | FR-BOOK-034, FR-BOOK-035 |
| **Related scenarios** | SCN-BOOK-034, SCN-BOOK-035 |
| **Related open decisions** | OQ-BOOK-019, OQ-BOOK-021 |

---

## RISK-BOOK-016 — Time-Zone Calculation Error

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-BOOK-016 |
| **Title** | Time-zone calculation error |
| **Description** | Appointment start, cutoff, or horizon boundaries are computed in the wrong zone, shifting bookings relative to branch operational hours. |
| **Severity** | critical |
| **Likelihood** | low |
| **Affected systems** | booking module, availability module, branches module |
| **Prevention direction** | UTC canonical storage with Branch IANA context — FR-BOOK-032; Asia/Tehran launch default |
| **Detection direction** | Cutoff boundary test suite; SCN-BOOK-030, SCN-BOOK-031, SCN-BOOK-032 |
| **Owner** | Backend lead |
| **Status** | `RISK` |
| **Related requirements** | FR-BOOK-030, FR-BOOK-031, FR-BOOK-032 |
| **Related scenarios** | SCN-BOOK-030, SCN-BOOK-031, SCN-BOOK-032 |
| **Related open decisions** | OQ-BOOK-026 |

---

## RISK-BOOK-017 — Jalali Conversion Confusion

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-BOOK-017 |
| **Title** | Jalali conversion confusion |
| **Description** | Customer or provider sees a Jalali calendar date or time that does not match the underlying UTC appointment, causing missed or wrong-day attendance. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | Customer App, Provider App, booking display layer |
| **Prevention direction** | Jalali display only; UTC canonical — FR-BOOK-033; single conversion path per branch zone |
| **Detection direction** | Locale display regression tests; SCN-BOOK-030 cross-check |
| **Owner** | iOS lead + Backend lead |
| **Status** | `RISK` |
| **Related requirements** | FR-BOOK-032, FR-BOOK-033 |
| **Related scenarios** | SCN-BOOK-030 |
| **Related open decisions** | — |

---

## RISK-BOOK-018 — Cancellation Policy Changed After Booking

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-BOOK-018 |
| **Title** | Cancellation policy changed after booking |
| **Description** | A provider or platform policy update retroactively alters cutoff or reschedule rules on an existing confirmed booking instead of using the confirmation-time snapshot. |
| **Severity** | high |
| **Likelihood** | low |
| **Affected systems** | booking module, policy snapshot store, Provider policy configuration |
| **Prevention direction** | Policy snapshot preservation — FR-BOOK-022; snapshot immutable on confirmed booking |
| **Detection direction** | Compare live policy to snapshot on cancel attempt; SCN-BOOK-015, SCN-BOOK-038 |
| **Owner** | Product Owner |
| **Status** | `RISK` |
| **Related requirements** | FR-BOOK-019, FR-BOOK-020, FR-BOOK-022 |
| **Related scenarios** | SCN-BOOK-015, SCN-BOOK-038 |
| **Related open decisions** | OQ-BOOK-008, OQ-BOOK-009 |

---

## RISK-BOOK-019 — Lost Historical Booking Snapshot

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-BOOK-019 |
| **Title** | Lost historical booking snapshot |
| **Description** | Services, add-ons, price basis, duration basis, policy snapshot, or org/branch/professional context is missing or overwritten after cancellation, completion, or provider change. |
| **Severity** | critical |
| **Likelihood** | low |
| **Affected systems** | booking module, audit store, reporting |
| **Prevention direction** | Snapshot at confirmation — FR-BOOK-009, FR-BOOK-022; no hard delete on cancel — FR-BOOK-038 boundary |
| **Detection direction** | Snapshot completeness checks on terminal states; SCN-BOOK-038 |
| **Owner** | Backend lead |
| **Status** | `RISK` |
| **Related requirements** | FR-BOOK-009, FR-BOOK-022 |
| **Related scenarios** | SCN-BOOK-038 |
| **Related open decisions** | — |

---

## RISK-BOOK-020 — Incomplete Audit Trail

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-BOOK-020 |
| **Title** | Incomplete audit trail |
| **Description** | Booking, cancellation, reschedule, assignment, hold, attendance, or conflict-resolution events lack actor, timestamp, or reason required for operations and dispute investigation. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | booking module, attendance module, audit log |
| **Prevention direction** | Audit on all state transitions per SM-BOOK atlas; assignment audit — FR-BOOK-008 |
| **Detection direction** | Audit completeness sampling; support investigation gaps |
| **Owner** | Backend lead + Operations lead |
| **Status** | `RISK` |
| **Related requirements** | FR-BOOK-008, FR-BOOK-021, FR-BOOK-027, FR-BOOK-028 |
| **Related scenarios** | SCN-BOOK-019, SCN-BOOK-020, SCN-BOOK-027 |
| **Related open decisions** | OQ-BOOK-010 |

---

## RISK-BOOK-021 — Customer Notification Delay

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-BOOK-021 |
| **Title** | Customer notification delay |
| **Description** | Booking-affecting events (provider cancellation, reschedule from conflict resolution, waitlist offer) reach the customer too late for action. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | notifications boundary, booking module, waitlist module |
| **Prevention direction** | Notification on booking-affecting changes — FR-BOOK-029; waitlist channel policy — OQ-BOOK-021 |
| **Detection direction** | Notification delivery SLA monitoring; time-to-open metrics on offers |
| **Owner** | Product Owner |
| **Status** | `RISK` |
| **Related requirements** | FR-BOOK-029, FR-BOOK-035 |
| **Related scenarios** | SCN-BOOK-019, SCN-BOOK-027, SCN-BOOK-034 |
| **Related open decisions** | OQ-BOOK-011, OQ-BOOK-021 |

---

## RISK-BOOK-022 — Booking Horizon Misconfiguration

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-BOOK-022 |
| **Title** | Booking horizon misconfiguration |
| **Description** | A provider configures or the platform enforces a horizon beyond limits or inconsistent with availability generation, exposing slots that cannot be honoured. |
| **Severity** | medium |
| **Likelihood** | medium |
| **Affected systems** | Provider policy configuration, availability module |
| **Prevention direction** | Platform maximum cap — FR-BOOK-030; provider options within limits — OQ-BOOK-005, OQ-BOOK-006 |
| **Detection direction** | Configuration validation on save; SCN-BOOK-031 blocked attempts |
| **Owner** | Product Owner |
| **Status** | `RISK` |
| **Related requirements** | FR-BOOK-030 |
| **Related scenarios** | SCN-BOOK-031 |
| **Related open decisions** | OQ-BOOK-005, OQ-BOOK-006 |

---

## RISK-BOOK-023 — Lead-Time Misconfiguration

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-BOOK-023 |
| **Title** | Lead-time misconfiguration |
| **Description** | Minimum lead time is set or applied incorrectly, allowing bookings inside prohibited windows or blocking valid near-future slots. |
| **Severity** | medium |
| **Likelihood** | medium |
| **Affected systems** | availability module, booking confirmation |
| **Prevention direction** | Minimum lead-time rule — FR-BOOK-031; OQ-BOOK-007 |
| **Detection direction** | Lead-time boundary tests; SCN-BOOK-032 |
| **Owner** | Product Owner |
| **Status** | `RISK` |
| **Related requirements** | FR-BOOK-031 |
| **Related scenarios** | SCN-BOOK-032 |
| **Related open decisions** | OQ-BOOK-007 |

---

## RISK-BOOK-024 — Future Payment Flow Blocking Slots Indefinitely

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-BOOK-024 |
| **Title** | Future payment flow blocking slots indefinitely |
| **Description** | A future web checkout, credit, deposit, or online payment flow creates holds that do not expire or release on failure, permanently reducing bookable capacity. |
| **Severity** | critical |
| **Likelihood** | medium (when payment flows enabled) |
| **Affected systems** | slot-hold module, background worker, Domain 11 payments boundary |
| **Prevention direction** | Hold expiry and release — FR-BOOK-013; duration cap — OQ-BOOK-016 |
| **Detection direction** | RISK-BOOK-005 and RISK-BOOK-006 monitors; payment failure release tests — SCN-BOOK-013, SCN-BOOK-014 |
| **Owner** | Backend lead |
| **Status** | `RISK` |
| **Related requirements** | FR-BOOK-012, FR-BOOK-013 |
| **Related scenarios** | SCN-BOOK-012, SCN-BOOK-013, SCN-BOOK-014 |
| **Related open decisions** | OQ-BOOK-016, OQ-BOOK-017 |

---

## RISK-BOOK-025 — Multi-Professional Scope Entering V1

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-BOOK-025 |
| **Title** | Multi-professional scope accidentally entering V1 |
| **Description** | Implementation accepts bookings with multiple professionals, multiple branches, group recipients, or cross-branch composition despite V1 `OUT_OF_SCOPE` rules. |
| **Severity** | critical |
| **Likelihood** | low |
| **Affected systems** | booking module, booking composition validation, Customer App |
| **Prevention direction** | V1 composition enforcement — FR-BOOK-003; explicit rejection of forbidden composition |
| **Detection direction** | Composition validation test suite; SCN-BOOK-004 negative paths |
| **Owner** | Product Owner + Backend lead |
| **Status** | `RISK` |
| **Related requirements** | FR-BOOK-003 |
| **Related scenarios** | SCN-BOOK-004, SCN-BOOK-007 |
| **Related open decisions** | OQ-BOOK-003, OQ-BOOK-004 |
