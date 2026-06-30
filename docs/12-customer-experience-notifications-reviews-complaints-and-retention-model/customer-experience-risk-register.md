# Customer Experience Risk Register

**Status:** `RISK` (living register)  
**Domain:** `12-customer-experience-notifications-reviews-complaints-and-retention-model`  
**ID Prefix:** `RISK-CX-NNN`  
**Related:** [Technical Risk Register](../06-technical-risks-and-readiness/technical-risk-register.md)

---

## RISK-CX-001 — My Beauty Becomes a Confusing History Dump

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-CX-001 |
| **Title** | My Beauty becomes a confusing history dump |
| **Description** | Cancelled, expired, resolved and historical items are surfaced in Next Appointment or Active Requests alongside future obligations, causing customers to miss real actions or treat obsolete items as current bookings. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | Customer App My Beauty section, active-action aggregation, booking summary module (Domain 10) |
| **Prevention direction** | Enforce future versus historical separation — FR-CX-001, FR-CX-002, FR-CX-006; information hierarchy — OQ-CX-002 |
| **Detection direction** | UX audit for cancelled items in Next Appointment; SCN-CX-001 negative checks; active-item age monitoring |
| **Owner** | Product Owner + Customer App lead |
| **Status** | `RISK` |
| **Related requirements** | FR-CX-001, FR-CX-002, FR-CX-006 |
| **Related scenarios** | SCN-CX-001, SCN-CX-002, SCN-CX-007 |
| **Related open decisions** | OQ-CX-001, OQ-CX-002 |

---

## RISK-CX-002 — Rebook Uses Stale Price or Invalid Professional Context

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-CX-002 |
| **Title** | Rebook uses stale price or invalid Professional context |
| **Description** | Rebook flow confirms or displays a booking using historical price, retired service configuration or a Professional no longer capable of the service without full revalidation against current catalogue and availability. |
| **Severity** | critical |
| **Likelihood** | medium |
| **Affected systems** | Rebook flow, service catalogue validation (Domain 09), availability module (Domain 10), Customer App |
| **Prevention direction** | Revalidate all context on Rebook — FR-CX-007, FR-CX-008; current price only — FR-CX-009; fresh availability from Domain 10 |
| **Detection direction** | Reconciliation between confirmed booking snapshot and Rebook source history; SCN-CX-010 price-display checks |
| **Owner** | Backend lead + Product Owner |
| **Status** | `RISK` |
| **Related requirements** | FR-CX-007, FR-CX-008, FR-CX-009 |
| **Related scenarios** | SCN-CX-008, SCN-CX-009, SCN-CX-010 |
| **Related open decisions** | OQ-CX-003 |

---

## RISK-CX-003 — Silent Substitution Damages Customer Trust

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-CX-003 |
| **Title** | Silent substitution damages customer trust |
| **Description** | Rebook or recovery flow assigns a different Professional, Branch or Service Offering without explicit customer selection or consent, violating the no-silent-substitution rule. |
| **Severity** | critical |
| **Likelihood** | medium |
| **Affected systems** | Rebook flow, booking composition module (Domain 10), Customer App |
| **Prevention direction** | No silent substitution — FR-CX-008; explicit alternative offer — FR-CX-009; recommendation logic — OQ-CX-003 |
| **Detection direction** | Audit of confirmed bookings where assigned Professional differs from Rebook pre-selection without consent event; SCN-CX-009 negative checks |
| **Owner** | Product Owner |
| **Status** | `RISK` |
| **Related requirements** | FR-CX-008, FR-CX-009 |
| **Related scenarios** | SCN-CX-009 |
| **Related open decisions** | OQ-CX-003 |

---

## RISK-CX-004 — Routine Reminders Become Spam

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-CX-004 |
| **Title** | Routine reminders become spam |
| **Description** | Beauty routine reminders are sent too frequently, without customer enablement, after pause or delete, or duplicated across push, SMS and inbox channels, causing notification fatigue and opt-out of all messages. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | routines module, notification module, Customer App preference settings |
| **Prevention direction** | Customer-controlled enable, pause, delete — FR-CX-014 through FR-CX-017; retention category classification — FR-CX-018; deduplication rules |
| **Detection direction** | Reminder frequency monitoring per customer; sends after Deleted or Paused state; SCN-CX-015, SCN-CX-016 negative checks |
| **Owner** | Product Owner + Backend lead |
| **Status** | `RISK` |
| **Related requirements** | FR-CX-014, FR-CX-015, FR-CX-016, FR-CX-017, FR-CX-018 |
| **Related scenarios** | SCN-CX-014, SCN-CX-015, SCN-CX-016 |
| **Related open decisions** | OQ-CX-005, OQ-CX-006, OQ-CX-007 |

---

## RISK-CX-005 — Routine Reminders Imply Medical or Mandatory Advice

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-CX-005 |
| **Title** | Routine reminders imply medical or mandatory advice |
| **Description** | Routine reminder copy states or implies medical necessity, professional diagnosis, guaranteed treatment outcome or mandatory booking obligation, misrepresenting optional beauty maintenance as healthcare. |
| **Severity** | critical |
| **Likelihood** | low |
| **Affected systems** | routines module, notification content templates, Customer App |
| **Prevention direction** | Prohibited language list in beauty-routines model; no mandatory booking — FR-CX-017; content review before template publication |
| **Detection direction** | Automated content scan for medical or mandatory keywords; manual copy audit; customer complaint category spikes |
| **Owner** | Product Owner + Legal counsel |
| **Status** | `RISK` |
| **Related requirements** | FR-CX-014, FR-CX-017 |
| **Related scenarios** | SCN-CX-014, SCN-CX-016 |
| **Related open decisions** | OQ-CX-005 |

---

## RISK-CX-006 — Provider Sends Unsolicited Promotional Reminders

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-CX-006 |
| **Title** | Provider sends unsolicited promotional reminders |
| **Description** | A Provider Organisation triggers recurring marketing or routine-style reminders to customers without recorded consent, bypassing customer-controlled routine and retention notification rules. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | Provider App marketing boundary, routines module, notification module |
| **Prevention direction** | Provider marketing restriction — FR-CX-016; consent audit for provider-suggested intervals — OQ-CX-006; retention category preference required |
| **Detection direction** | Notification source audit for provider-initiated retention sends without consent record; SCN-CX-017 negative checks |
| **Owner** | Product Owner + Operations lead |
| **Status** | `RISK` |
| **Related requirements** | FR-CX-016, FR-CX-017, FR-CX-018 |
| **Related scenarios** | SCN-CX-017 |
| **Related open decisions** | OQ-CX-006 |

---

## RISK-CX-007 — Transactional Notification Mixed with Promotion

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-CX-007 |
| **Title** | Transactional notification mixed with promotion |
| **Description** | Booking confirmation, payment-status, consultation or support transactional notifications include marketing copy, upsell offers, coupon prompts or retention content in the same message body or push payload. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | notification module, notification template engine, Customer App inbox display |
| **Prevention direction** | No marketing bundling rule — FR-CX-020; category separation — FR-CX-019; prohibited behaviours in notification-classification model |
| **Detection direction** | Template audit for promotional tokens in transactional templates; SCN-CX-018, SCN-CX-020 negative checks |
| **Owner** | Product Owner |
| **Status** | `RISK` |
| **Related requirements** | FR-CX-019, FR-CX-020 |
| **Related scenarios** | SCN-CX-018, SCN-CX-020 |
| **Related open decisions** | OQ-CX-007, OQ-CX-028 |

---

## RISK-CX-008 — Notification Delivery Failure Hides Critical Event

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-CX-008 |
| **Title** | Notification delivery failure hides critical event |
| **Description** | Push, SMS or email delivery fails and the customer has no durable inbox record or visible Active Request for a high-value transactional or operational event such as waitlist offer, booking change or payment dispute update. |
| **Severity** | critical |
| **Likelihood** | medium |
| **Affected systems** | notification delivery workers, in-app inbox module, Active Requests aggregation |
| **Prevention direction** | Delivery failure must not erase source event — FR-CX-020; inbox required for high-value events; retry policy — OQ-CX-009 |
| **Detection direction** | Delivery-failed without inbox row monitor; SCN-CX-021 outcome validation; gap between source event and customer-visible record |
| **Owner** | Backend lead + Product Owner |
| **Status** | `RISK` |
| **Related requirements** | FR-CX-019, FR-CX-020, FR-CX-021, FR-CX-023 |
| **Related scenarios** | SCN-CX-021 |
| **Related open decisions** | OQ-CX-008, OQ-CX-009 |

---

## RISK-CX-009 — Inbox Exposes Internal Notes

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-CX-009 |
| **Title** | Inbox exposes internal notes |
| **Description** | Operations, provider or system internal notes, staff identifiers, investigation commentary or moderation rationale appear in customer-visible inbox item body or linked case summary. |
| **Severity** | critical |
| **Likelihood** | low |
| **Affected systems** | in-app inbox module, notification content assembly, complaint and moderation modules |
| **Prevention direction** | No-internal-note rule in inbox model — FR-CX-021; customer-facing copy layer separate from operations record |
| **Detection direction** | Content audit for internal field leakage into inbox payloads; SCN-CX-022 negative checks |
| **Owner** | Backend lead + Operations lead |
| **Status** | `RISK` |
| **Related requirements** | FR-CX-021, FR-CX-022 |
| **Related scenarios** | SCN-CX-021, SCN-CX-022 |
| **Related open decisions** | OQ-CX-010, OQ-CX-024 |

---

## RISK-CX-010 — Review Submitted Without Completed Service

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-CX-010 |
| **Title** | Review submitted without completed service |
| **Description** | A public Review is submitted or published for a booking that does not have Attendance Status `Completed`, including cancelled, no-show, pending or incomplete appointments. |
| **Severity** | critical |
| **Likelihood** | medium |
| **Affected systems** | review eligibility module, attendance module (Domain 10), moderation queue |
| **Prevention direction** | Attendance Completed gate — FR-CX-024; SM-CX-008 Not Eligible to Published block |
| **Detection direction** | Review submission audit against attendance state; SCN-CX-023, SCN-CX-024 negative checks |
| **Owner** | Backend lead + Operations lead |
| **Status** | `RISK` |
| **Related requirements** | FR-CX-024, FR-CX-025 |
| **Related scenarios** | SCN-CX-023, SCN-CX-024 |
| **Related open decisions** | OQ-CX-013, OQ-CX-019 |

---

## RISK-CX-011 — Duplicate Review Creation

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-CX-011 |
| **Title** | Duplicate review creation |
| **Description** | More than one Review is accepted or published for the same completed Booking, either from duplicate submissions or race conditions, inflating ratings and violating one-review-per-booking V1 rule. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | review module, Customer App review submission |
| **Prevention direction** | One review per booking V1 — FR-CX-025; idempotent submission keyed to booking identifier |
| **Detection direction** | Uniqueness constraint on booking-linked review; SCN-CX-026 negative checks |
| **Owner** | Backend lead |
| **Status** | `RISK` |
| **Related requirements** | FR-CX-025 |
| **Related scenarios** | SCN-CX-025, SCN-CX-026 |
| **Related open decisions** | OQ-CX-013 |

---

## RISK-CX-012 — Low-Volume Professional Rating Unfairness

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-CX-012 |
| **Title** | Low-volume professional rating unfairness |
| **Description** | A Professional-level public aggregate rating is displayed from too few reviews, causing volatile or misleading scores that unfairly harm or benefit individuals. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | review aggregation module, Professional public profile (Domain 08) |
| **Prevention direction** | Professional public rating optional V1 — FR-CX-026; threshold before display — OQ-CX-018 |
| **Detection direction** | Public profile audit for pro ratings below minimum review count; aggregation report for suppressed professionals |
| **Owner** | Product Owner + Operations lead |
| **Status** | `RISK` |
| **Related requirements** | FR-CX-026 |
| **Related scenarios** | SCN-CX-025, SCN-CX-027 |
| **Related open decisions** | OQ-CX-018 |

---

## RISK-CX-013 — Review Fraud or Coercion

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-CX-013 |
| **Title** | Review fraud or coercion |
| **Description** | Reviews are submitted through coercion, incentive abuse, fake accounts, provider staff participation or organised review rings, producing misleading public trust signals. |
| **Severity** | critical |
| **Likelihood** | medium |
| **Affected systems** | review module, fraud detection service, moderation queue, identity module (Domain 07) |
| **Prevention direction** | Fraud detection policy — OQ-CX-019; moderation policy — OQ-CX-016; verified completion gate — FR-CX-024 |
| **Detection direction** | Fraud signal monitoring on submission clusters; manual moderation queue for flagged reviews |
| **Owner** | Operations lead + Backend lead |
| **Status** | `RISK` |
| **Related requirements** | FR-CX-024, FR-CX-025, FR-CX-026 |
| **Related scenarios** | SCN-CX-025, SCN-CX-026 |
| **Related open decisions** | OQ-CX-016, OQ-CX-019 |

---

## RISK-CX-014 — Complaint Exposed Publicly

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-CX-014 |
| **Title** | Complaint exposed publicly |
| **Description** | Complaint content, case status, evidence or resolution outcome appears on public provider profiles, discovery surfaces or review areas, violating private resolution workflow. |
| **Severity** | critical |
| **Likelihood** | low |
| **Affected systems** | complaint module, public profile display (Domain 08), review module |
| **Prevention direction** | Complaint private by design — FR-CX-028; Submitted to Public block in SM-CX-009; review versus complaint separation — FR-CX-027 |
| **Detection direction** | Public API audit for complaint fields; SCN-CX-028 negative checks |
| **Owner** | Backend lead + Legal counsel |
| **Status** | `RISK` |
| **Related requirements** | FR-CX-027, FR-CX-028 |
| **Related scenarios** | SCN-CX-028, SCN-CX-029 |
| **Related open decisions** | OQ-CX-020 |

---

## RISK-CX-015 — Provider Sees Sensitive Complaint Evidence Unnecessarily

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-CX-015 |
| **Title** | Provider sees sensitive complaint evidence unnecessarily |
| **Description** | Provider-side complaint view includes customer evidence, images or allegations beyond what is necessary for good-faith response, exposing sensitive personal or unrelated dispute material. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | complaint module, Provider App case view, evidence access matrix |
| **Prevention direction** | Necessary-portions-only provider visibility — FR-CX-029; evidence limits — OQ-CX-020 |
| **Detection direction** | Access audit comparing provider-visible fields to necessity policy; support escalations for over-exposure |
| **Owner** | Product Owner + Operations lead |
| **Status** | `RISK` |
| **Related requirements** | FR-CX-029, FR-CX-030 |
| **Related scenarios** | SCN-CX-028, SCN-CX-030 |
| **Related open decisions** | OQ-CX-020 |

---

## RISK-CX-016 — Platform Internal Notes Leak to Provider

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-CX-016 |
| **Title** | Platform internal notes leak to provider |
| **Description** | Operations investigation notes, moderation commentary, fraud signals or internal case strategy visible to Provider users through complaint updates, notifications or shared case exports. |
| **Severity** | critical |
| **Likelihood** | low |
| **Affected systems** | complaint module, Operations Console, Provider App case notifications |
| **Prevention direction** | Internal notes Operations-only — FR-CX-030; visibility matrix from complaint model |
| **Detection direction** | Field-level access audit on provider complaint endpoints; SCN-CX-030 negative checks |
| **Owner** | Operations lead + Backend lead |
| **Status** | `RISK` |
| **Related requirements** | FR-CX-030, FR-CX-031 |
| **Related scenarios** | SCN-CX-028, SCN-CX-030 |
| **Related open decisions** | OQ-CX-024 |

---

## RISK-CX-017 — Complaint Used as Unrestricted Chat

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-CX-017 |
| **Title** | Complaint used as unrestricted chat |
| **Description** | Complaint workflow devolves into a free-form customer-provider messaging thread without case structure, moderation, retention limits or separation from Active Requests inbox behaviour. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | complaint module, Customer App case UI, Provider App response boundary |
| **Prevention direction** | Structured complaint not chat — FR-CX-028; prohibited behaviours in complaint model; no-chat Active Requests rule — FR-CX-002 |
| **Detection direction** | Message volume and unstructured thread pattern monitoring; case category misuse alerts |
| **Owner** | Product Owner + Operations lead |
| **Status** | `RISK` |
| **Related requirements** | FR-CX-002, FR-CX-028, FR-CX-031 |
| **Related scenarios** | SCN-CX-028, SCN-CX-031 |
| **Related open decisions** | OQ-CX-021, OQ-CX-022 |

---

## RISK-CX-018 — Complaint Automatically Causes Unfair Suspension

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-CX-018 |
| **Title** | Complaint automatically causes unfair suspension |
| **Description** | A single Complaint submission triggers automatic Provider Organisation suspension, branch delisting or professional removal without Operations review and escalation policy. |
| **Severity** | critical |
| **Likelihood** | low |
| **Affected systems** | complaint module, provider account status (Domain 07), discovery visibility (Domain 08) |
| **Prevention direction** | No auto suspension from one complaint — FR-CX-033; SM-CX-009 blocked transition |
| **Detection direction** | Audit of provider status changes linked to single complaint without escalation record; SCN-CX-032, SCN-CX-033 negative checks |
| **Owner** | Operations lead + Product Owner |
| **Status** | `RISK` |
| **Related requirements** | FR-CX-033 |
| **Related scenarios** | SCN-CX-032, SCN-CX-033 |
| **Related open decisions** | OQ-CX-022 |

---

## RISK-CX-019 — Customer Support Case Is Not Historically Traceable

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-CX-019 |
| **Title** | Customer support case is not historically traceable |
| **Description** | Complaint, support-case update or payment-dispute communication history is deleted, truncated or lacks auditable state transitions, preventing fair appeal, operations investigation or regulatory response. |
| **Severity** | high |
| **Likelihood** | low |
| **Affected systems** | complaint module, support-case update module, audit log, data lifecycle jobs |
| **Prevention direction** | Full case trail — FR-CX-031; retention policy — OQ-CX-024; SM-CX-009 and SM-CX-010 historical preservation |
| **Detection direction** | Case audit for missing transition events; retention compliance review |
| **Owner** | Operations lead + Backend lead |
| **Status** | `RISK` |
| **Related requirements** | FR-CX-028, FR-CX-031, FR-CX-032 |
| **Related scenarios** | SCN-CX-006, SCN-CX-028, SCN-CX-031 |
| **Related open decisions** | OQ-CX-024, OQ-CX-025 |

---

## RISK-CX-020 — Favourites Expose Private Provider Relationships

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-CX-020 |
| **Title** | Favourites expose private provider relationships |
| **Description** | Favourites reveal non-public Professional assignments, private branch locations, draft providers or customer-specific relationships to other customers, providers or public discovery surfaces. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | favourites module, discovery module (Domain 08), Provider and Professional visibility (Domain 07) |
| **Prevention direction** | Public entities only — FR-CX-010, FR-CX-011, FR-CX-012, FR-CX-013; favourite eligibility matrix |
| **Detection direction** | Favourite creation audit against entity publish state; SCN-CX-013 negative checks |
| **Owner** | Backend lead + Product Owner |
| **Status** | `RISK` |
| **Related requirements** | FR-CX-010, FR-CX-011, FR-CX-012, FR-CX-013 |
| **Related scenarios** | SCN-CX-011, SCN-CX-012, SCN-CX-013 |
| **Related open decisions** | OQ-CX-004 |

---

## RISK-CX-021 — Retention Logic Creates Dark Patterns

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-CX-021 |
| **Title** | Retention logic creates dark patterns |
| **Description** | My Beauty, Rebook, routines, favourites or retention notifications use false urgency, hidden cancel paths, countdown pressure without real expiry, mandatory enrollment or fake scarcity to pressure booking. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | Customer App My Beauty surfaces, routines module, notification module, Rebook flow |
| **Prevention direction** | No dark patterns rule in customer-trust boundaries; no automatic booking — FR-CX-017; prohibited manipulation patterns list |
| **Detection direction** | Copy and UX audit for prohibited patterns; customer complaint and opt-out rate monitoring |
| **Owner** | Product Owner + Legal counsel |
| **Status** | `RISK` |
| **Related requirements** | FR-CX-009, FR-CX-017, FR-CX-018, FR-CX-019 |
| **Related scenarios** | SCN-CX-010, SCN-CX-014, SCN-CX-020 |
| **Related open decisions** | OQ-CX-003, OQ-CX-007, OQ-CX-028 |

---

## RISK-CX-022 — Personalisation Becomes Undisclosed Paid Ranking

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-CX-022 |
| **Title** | Personalisation becomes undisclosed paid ranking |
| **Description** | Favourites, Rebook recommendations, routine suggestions or retention notifications reorder discovery or alternatives based on paid placement without clear disclosure, violating trust and discovery integrity. |
| **Severity** | critical |
| **Likelihood** | low |
| **Affected systems** | Rebook recommendation service, favourites module, discovery ranking (Domain 08), notification content |
| **Prevention direction** | V1 favourites not used for paid ranking — FR-CX-013; transparent use principle in trust boundaries; recommendation logic — OQ-CX-003 |
| **Detection direction** | Ranking audit for commercial boost flags in customer experience paths; disclosure copy review |
| **Owner** | Product Owner + Legal counsel |
| **Status** | `RISK` |
| **Related requirements** | FR-CX-003, FR-CX-013 |
| **Related scenarios** | SCN-CX-009, SCN-CX-011 |
| **Related open decisions** | OQ-CX-003, OQ-CX-027, OQ-CX-028 |

---
