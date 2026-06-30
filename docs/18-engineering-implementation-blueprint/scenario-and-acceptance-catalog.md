# Scenario and Acceptance Catalog — Engineering Implementation Blueprint

**Status:** `DECIDED` (catalog format)  
**ID Prefix:** `SCN-ENG-`  
**Domain:** `18-engineering-implementation-blueprint`

---

## SCN-ENG-001 — Customer Discovery Via Versioned API

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** Client integration  
**Primary Actor:** Customer App  
**Supporting Actors:** Core Backend  
**Related Requirements:** FR-ENG-005; FR-ENG-007

### Goal
Fetch public discovery without database access.

### Preconditions
Customer authenticated; API available.

### Trigger
Customer opens خدمات.

### Steps
1. App calls /v1/ discovery endpoints.
2. Backend returns eligible public records only.
3. No direct PG connection from app.

### Expected Outcome
Discovery data rendered from API.

### Required Side Effects
As documented.

### Negative Checks
Direct PostgreSQL from mobile.

### Open Decisions
None

### Source References
Domain 08; Domain 17

---

## SCN-ENG-002 — Provider Scoped Branch Calendar

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** Authorisation  
**Primary Actor:** Provider App  
**Supporting Actors:** Core Backend  
**Related Requirements:** FR-ENG-010; FR-ENG-011

### Goal
Receive only authorised Branch calendar data.

### Preconditions
Reception role; Branch scope.

### Trigger
Calendar API query.

### Steps
1. Provider App sends request with auth context.
2. Backend validates role and Branch scope.
3. Returns Branch appointments only.

### Expected Outcome
Scoped calendar payload.

### Required Side Effects
As documented.

### Negative Checks
Unrelated Branch appointments exposed.

### Open Decisions
None

### Source References
Domain 13

---

## SCN-ENG-003 — Ops Module Case Via API

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** Host integration  
**Primary Actor:** Internal staff  
**Supporting Actors:** Core Backend  
**Related Requirements:** FR-ENG-005; FR-ENG-031

### Goal
Open Case through Host module API client.

### Preconditions
Internal entitlement.

### Trigger
Staff opens Case.

### Steps
1. Host module calls /v1/ internal Case API.
2. Backend validates internal actor and Case scope.
3. Returns authorised Case context.

### Expected Outcome
Case detail without direct DB.

### Required Side Effects
As documented.

### Negative Checks
Host SQL query to marketplace DB.

### Open Decisions
OQ-ENG-003

### Source References
Domain 14

---

## SCN-ENG-004 — Generic Host User Denied Internal API

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** Authorisation  
**Primary Actor:** Generic Host user  
**Supporting Actors:** Core Backend  
**Related Requirements:** FR-ENG-011; FR-ENG-031

### Goal
Block internal marketplace API without entitlement.

### Preconditions
User on Host without internal role.

### Trigger
Attempt internal API call.

### Steps
1. Request reaches API.
2. Authorisation fails.
3. Safe 403 returned.

### Expected Outcome
No internal data leak.

### Required Side Effects
As documented.

### Negative Checks
Marketplace ops data returned.

### Open Decisions
None

### Source References
Domain 14

---

## SCN-ENG-005 — Booking With Idempotency Key

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** Idempotency  
**Primary Actor:** Customer  
**Supporting Actors:** Core Backend  
**Related Requirements:** FR-ENG-013

### Goal
Submit booking confirm with idempotency key.

### Preconditions
Valid booking draft context.

### Trigger
Customer confirms.

### Steps
1. Client sends confirm with Idempotency-Key.
2. Backend processes command.
3. Stores idempotency outcome.

### Expected Outcome
Booking confirmed once.

### Required Side Effects
As documented.

### Negative Checks
Duplicate without key handling.

### Open Decisions
OQ-ENG-005

### Source References
Domain 10

---

## SCN-ENG-006 — Booking Retry No Duplicate

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** Idempotency  
**Primary Actor:** Customer  
**Supporting Actors:** Core Backend  
**Related Requirements:** FR-ENG-013

### Goal
Retry after network loss creates no duplicate booking.

### Preconditions
First confirm succeeded server-side; client unaware.

### Trigger
Client retries same key.

### Steps
1. Duplicate request arrives.
2. Backend finds idempotency record.
3. Returns original success response.

### Expected Outcome
Single booking exists.

### Required Side Effects
As documented.

### Negative Checks
Second booking row created.

### Open Decisions
None

### Source References
Domain 10

---

## SCN-ENG-007 — Concurrent Booking Capacity

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** Concurrency  
**Primary Actor:** Customer  
**Supporting Actors:** Core Backend  
**Related Requirements:** FR-ENG-014; FR-ENG-016

### Goal
Only valid capacity confirmed under overlap.

### Preconditions
One slot; two customers.

### Trigger
Simultaneous confirm.

### Steps
1. Two confirm transactions start.
2. DB conflict protection applied.
3. One commits; one gets conflict error.

### Expected Outcome
Single reservation.

### Required Side Effects
As documented.

### Negative Checks
Double booking.

### Open Decisions
OQ-ENG-007

### Source References
Domain 10

---

## SCN-ENG-008 — Stale Slot On Confirm

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** Booking  
**Primary Actor:** Customer  
**Supporting Actors:** Core Backend  
**Related Requirements:** FR-ENG-015

### Goal
Reject confirm when slot taken during flow.

### Preconditions
Slot shown earlier.

### Trigger
Confirm after slot taken.

### Steps
1. Confirm transaction revalidates.
2. Slot unavailable detected.
3. Transaction rolls back.

### Expected Outcome
409 stale/conflict; no booking.

### Required Side Effects
As documented.

### Negative Checks
False confirmed booking.

### Open Decisions
None

### Source References
Domain 10; Domain 17

---

## SCN-ENG-009 — Walk-in Versus Online Capacity

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** Concurrency  
**Primary Actor:** Reception  
**Supporting Actors:** Customer  
**Related Requirements:** FR-ENG-035; FR-ENG-016

### Goal
Walk-in respects same capacity as online.

### Preconditions
Near-full capacity.

### Trigger
Walk-in and online confirm compete.

### Steps
1. Both enter MOD-ENG-008 transaction.
2. Capacity enforced in PG.
3. One succeeds; other conflict.

### Expected Outcome
Capacity never exceeded.

### Required Side Effects
As documented.

### Negative Checks
Walk-in bypasses online rules.

### Open Decisions
None

### Source References
Domain 13

---

## SCN-ENG-010 — Confirm Writes State Audit Outbox

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** Transaction  
**Primary Actor:** System  
**Supporting Actors:** Customer  
**Related Requirements:** FR-ENG-014; FR-ENG-018; FR-ENG-019

### Goal
Single transaction writes booking, audit, outbox.

### Preconditions
Valid confirm.

### Trigger
Commit path.

### Steps
1. BEGIN.
2. Insert booking + snapshots.
3. Insert audit + outbox.
4. COMMIT.

### Expected Outcome
All records committed together.

### Required Side Effects
As documented.

### Negative Checks
Outbox without booking; booking without audit.

### Open Decisions
None

### Source References
Domain 18

---

## SCN-ENG-011 — Worker Duplicate Outbox No Duplicate Notification

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** Worker  
**Primary Actor:** System  
**Supporting Actors:** Worker  
**Related Requirements:** FR-ENG-020

### Goal
Idempotent worker on duplicate outbox delivery.

### Preconditions
Outbox row processed once.

### Trigger
Worker redelivers same event.

### Steps
1. Worker claims event.
2. Deduplication detects prior success.
3. Skips duplicate notification side effect.

### Expected Outcome
One customer notification effect.

### Required Side Effects
As documented.

### Negative Checks
Duplicate push sent.

### Open Decisions
None

### Source References
Domain 18

---

## SCN-ENG-012 — Notification Failure Booking Stays Confirmed

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** Adapter failure  
**Primary Actor:** System  
**Supporting Actors:** Customer  
**Related Requirements:** FR-ENG-021; FR-ENG-025

### Goal
Push failure does not undo booking.

### Preconditions
Booking confirmed.

### Trigger
Push adapter fails.

### Steps
1. Outbox triggers notification job.
2. Adapter returns failure.
3. Job retries; booking unchanged.

### Expected Outcome
Booking confirmed in app; delivery retried.

### Required Side Effects
As documented.

### Negative Checks
Booking rolled back on push fail.

### Open Decisions
None

### Source References
Domain 12

---

## SCN-ENG-013 — Consultation Private Image Upload

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** Media  
**Primary Actor:** Customer  
**Supporting Actors:** Core Backend  
**Related Requirements:** FR-ENG-022; FR-ENG-023

### Goal
Upload private consultation image via temp auth.

### Preconditions
Consultation flow active.

### Trigger
Customer attaches image.

### Steps
1. Request upload grant for consultation class.
2. Upload to private storage.
3. Register metadata and attachment.

### Expected Outcome
Private media linked to consultation.

### Required Side Effects
As documented.

### Negative Checks
Public URL issued.

### Open Decisions
None

### Source References
Domain 09; Domain 15

---

## SCN-ENG-014 — Unauthorised Private Media Access Denied

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** Media  
**Primary Actor:** Unauthorised user  
**Supporting Actors:** Core Backend  
**Related Requirements:** FR-ENG-024

### Goal
Deny private consultation media access.

### Preconditions
Private asset exists.

### Trigger
Unauthorised download request.

### Steps
1. Access API validates actor and grant.
2. Deny without asset metadata leak.

### Expected Outcome
403 safe denial.

### Required Side Effects
As documented.

### Negative Checks
Direct public URL works.

### Open Decisions
None

### Source References
Domain 15

---

## SCN-ENG-015 — Portfolio Upload Moderation Eligibility

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** Media  
**Primary Actor:** Provider  
**Supporting Actors:** Core Backend  
**Related Requirements:** FR-ENG-022

### Goal
Portfolio media subject to publication rules.

### Preconditions
Provider authorised.

### Trigger
Portfolio upload complete.

### Steps
1. Media registered as public class.
2. Moderation state set per policy.
3. Discovery excludes until eligible.

### Expected Outcome
Publication gated.

### Required Side Effects
As documented.

### Negative Checks
Immediate public discovery without check.

### Open Decisions
None

### Source References
Domain 09

---

## SCN-ENG-016 — Complaint Evidence Case Scoped

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** Trust  
**Primary Actor:** Internal staff  
**Supporting Actors:** Core Backend  
**Related Requirements:** FR-ENG-012; FR-ENG-024

### Goal
Evidence only for authorised Case handlers.

### Preconditions
Complaint with evidence.

### Trigger
Staff requests evidence.

### Steps
1. Validate Case assignment.
2. Issue short-lived access grant.
3. Deny others.

### Expected Outcome
Scoped evidence access.

### Required Side Effects
As documented.

### Negative Checks
Any support user sees all evidence.

### Open Decisions
None

### Source References
Domain 15

---

## SCN-ENG-017 — Verification Document Isolation

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** Trust  
**Primary Actor:** Internal staff  
**Supporting Actors:** Core Backend  
**Related Requirements:** FR-ENG-024

### Goal
Verification docs not visible to unrelated agents.

### Preconditions
Verification doc uploaded.

### Trigger
Unrelated agent access attempt.

### Steps
1. Access check for verification role.
2. Deny unrelated agent.

### Expected Outcome
Isolation maintained.

### Required Side Effects
As documented.

### Negative Checks
Support agent sees verification doc.

### Open Decisions
None

### Source References
Domain 14

---

## SCN-ENG-018 — Reception Finance Action Denied

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** Authorisation  
**Primary Actor:** Reception  
**Supporting Actors:** Core Backend  
**Related Requirements:** FR-ENG-011

### Goal
Backend denies manipulated finance request.

### Preconditions
Reception session.

### Trigger
Crafted finance API request.

### Steps
1. API receives request.
2. Role scope check fails.
3. 403 returned.

### Expected Outcome
No finance mutation.

### Required Side Effects
As documented.

### Negative Checks
Client-side hide sufficient.

### Open Decisions
None

### Source References
Domain 13

---

## SCN-ENG-019 — Suspension With Case And Audit

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** Operations  
**Primary Actor:** Internal Admin  
**Supporting Actors:** Core Backend  
**Related Requirements:** FR-ENG-012; FR-ENG-018

### Goal
Apply suspension with valid Case and audit.

### Preconditions
Case open; admin entitled.

### Trigger
Suspension command.

### Steps
1. Validate Case and reason.
2. Transaction: protective action + audit + outbox.
3. Commit.

### Expected Outcome
Provider suspended with audit trail.

### Required Side Effects
As documented.

### Negative Checks
Suspension without audit.

### Open Decisions
None

### Source References
Domain 14; Domain 15

---

## SCN-ENG-020 — Audit Failure Blocks Sensitive Action

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** Audit  
**Primary Actor:** Internal Admin  
**Supporting Actors:** Core Backend  
**Related Requirements:** FR-ENG-018

### Goal
No commit if audit write fails.

### Preconditions
Sensitive action requested.

### Trigger
Audit insert fails.

### Steps
1. BEGIN transaction.
2. Business change attempted.
3. Audit fails; ROLLBACK entire transaction.

### Expected Outcome
No unsafe state change.

### Required Side Effects
As documented.

### Negative Checks
Action succeeds without audit.

### Open Decisions
None

### Source References
Domain 15

---

## SCN-ENG-021 — Rebook Creates Current Snapshots

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** Booking  
**Primary Actor:** Customer  
**Supporting Actors:** Core Backend  
**Related Requirements:** FR-ENG-017

### Goal
Rebook confirm uses current price and duration snapshots.

### Preconditions
Historical booking exists.

### Trigger
Rebook confirm.

### Steps
1. Revalidate offering.
2. Create new booking with fresh snapshots.
3. Not copy old snapshot values blindly.

### Expected Outcome
New booking reflects current terms.

### Required Side Effects
As documented.

### Negative Checks
Stale historical price applied.

### Open Decisions
None

### Source References
Domain 10; Domain 17

---

## SCN-ENG-022 — Historical Booking Price Immutable

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** Snapshots  
**Primary Actor:** System  
**Supporting Actors:** Customer  
**Related Requirements:** FR-ENG-017; FR-ENG-027

### Goal
Past booking shows snapshot after offering price change.

### Preconditions
Completed booking with snapshot.

### Trigger
Provider changes current price.

### Steps
1. Offering price updated.
2. Historical booking read uses snapshot.
3. Current offering shows new price.

### Expected Outcome
Historical financial consistency.

### Required Side Effects
As documented.

### Negative Checks
Past booking price changes in place.

### Open Decisions
None

### Source References
Domain 11

---

## SCN-ENG-023 — Consultation Accept Revalidates Availability

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** Consultation  
**Primary Actor:** Customer  
**Supporting Actors:** Core Backend  
**Related Requirements:** FR-ENG-033; FR-ENG-015

### Goal
Proposal acceptance runs availability revalidation before booking.

### Preconditions
Active proposal.

### Trigger
Customer accepts.

### Steps
1. Accept command idempotent.
2. Revalidate slot in transaction.
3. Create booking or conflict error.

### Expected Outcome
Booking only if slot valid.

### Required Side Effects
As documented.

### Negative Checks
Bypass availability on accept.

### Open Decisions
None

### Source References
Domain 09

---

## SCN-ENG-024 — Waitlist Offer Expiry Worker

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** Worker  
**Primary Actor:** System  
**Supporting Actors:** Worker  
**Related Requirements:** FR-ENG-020; FR-ENG-021

### Goal
Expire Waitlist Offer without affecting unrelated bookings.

### Preconditions
Offer past expiry.

### Trigger
Expiry job runs.

### Steps
1. Worker claims expiry job.
2. Updates offer state only.
3. Idempotent on replay.

### Expected Outcome
Expired offer; bookings untouched.

### Required Side Effects
As documented.

### Negative Checks
Cancel confirmed booking.

### Open Decisions
None

### Source References
Domain 10

---

## SCN-ENG-025 — Stable Error Categories

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** API  
**Primary Actor:** System  
**Supporting Actors:** All clients  
**Related Requirements:** FR-ENG-009

### Goal
Return validation, conflict, forbidden, retryable categories.

### Preconditions
API error conditions.

### Trigger
Various failures.

### Steps
1. Map domain failure to error contract.
2. Include correlation_id.
3. Set retryable/conflict flags.

### Expected Outcome
Clients recover consistently.

### Required Side Effects
As documented.

### Negative Checks
Raw stack traces to client.

### Open Decisions
OQ-ENG-004

### Source References
api-contract-conventions doc

---

## SCN-ENG-026 — Older Client API Compatibility

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** Compatibility  
**Primary Actor:** Customer App  
**Supporting Actors:** Core Backend  
**Related Requirements:** FR-ENG-030

### Goal
Older client continues critical flows on compatible API.

### Preconditions
Client on prior minor version.

### Trigger
API call after additive backend deploy.

### Steps
1. Backend deploys additive change.
2. Older client calls existing fields.
3. Receives valid response.

### Expected Outcome
No break on additive change.

### Required Side Effects
As documented.

### Negative Checks
Required new field breaks old client.

### Open Decisions
OQ-ENG-006

### Source References
migration-compatibility doc

---

## SCN-ENG-027 — Taxonomy Seed Version Governance

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** Reference data  
**Primary Actor:** Engineering  
**Supporting Actors:** Product  
**Related Requirements:** FR-ENG-029

### Goal
Deploy new taxonomy version with governance.

### Preconditions
Approved taxonomy update.

### Trigger
Controlled seed deploy.

### Steps
1. Version increment recorded.
2. Apply forward migration/seed.
3. Audit reference change.

### Expected Outcome
Traceable taxonomy version.

### Required Side Effects
As documented.

### Negative Checks
Ad-hoc production SQL seed.

### Open Decisions
OQ-ENG-019

### Source References
Domain 09

---

## SCN-ENG-028 — Destructive Change Rejected Without Plan

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** Migration  
**Primary Actor:** Engineering  
**Supporting Actors:** Product  
**Related Requirements:** FR-ENG-028

### Goal
Block destructive migration without recovery plan.

### Preconditions
Destructive change proposed.

### Trigger
Migration review.

### Steps
1. Review identifies destructive op.
2. Require documented recovery plan.
3. Reject if missing.

### Expected Outcome
No unplanned destructive deploy.

### Required Side Effects
As documented.

### Negative Checks
Drop column without plan.

### Open Decisions
None

### Source References
migration-compatibility doc

---

## SCN-ENG-029 — Payment Adapter Failure Controlled Outcome

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** Adapter  
**Primary Actor:** System  
**Supporting Actors:** Customer  
**Related Requirements:** FR-ENG-025

### Goal
Map payment failure to domain outcome not provider payload.

### Preconditions
Payment record attempted.

### Trigger
Adapter error.

### Steps
1. Adapter throws provider error.
2. Map to domain payment-failed state.
3. Return safe API error to client.

### Expected Outcome
Consistent client error; no SDK leak.

### Required Side Effects
As documented.

### Negative Checks
Stripe error JSON to mobile.

### Open Decisions
OQ-ENG-022

### Source References
Domain 11

---

## SCN-ENG-030 — Break-Glass Audited Internal Context

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** Trust  
**Primary Actor:** Internal staff  
**Supporting Actors:** Core Backend  
**Related Requirements:** FR-ENG-012; FR-ENG-018

### Goal
Break-glass represented in actor context and audit.

### Preconditions
Break-glass granted.

### Trigger
Sensitive read or action.

### Steps
1. Actor context includes break-glass reason.
2. Action executed with enhanced audit.
3. Audit immutable.

### Expected Outcome
Traceable emergency access.

### Required Side Effects
As documented.

### Negative Checks
Silent elevated access.

### Open Decisions
None

### Source References
Domain 15

---

## SCN-ENG-031 — Account Deletion Retention Boundary

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** Retention  
**Primary Actor:** Customer  
**Supporting Actors:** Internal  
**Related Requirements:** FR-ENG-028

### Goal
Deletion request preserves required booking finance audit records.

### Preconditions
Deletion requested.

### Trigger
Deletion workflow.

### Steps
1. Mark account deletion state.
2. Retain bookings, payments, audit per policy.
3. Redact where allowed only.

### Expected Outcome
Compliance retention preserved.

### Required Side Effects
As documented.

### Negative Checks
Hard-delete all bookings.

### Open Decisions
OQ-ENG-025

### Source References
Domain 15

---

## SCN-ENG-032 — Backend Outage No False Success

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** Degraded mode  
**Primary Actor:** Customer  
**Supporting Actors:** Core Backend  
**Related Requirements:** FR-ENG-009

### Goal
High-risk confirm not shown success when API unavailable.

### Preconditions
Customer at confirm.

### Trigger
API timeout.

### Steps
1. Request fails.
2. Client shows failure/ambiguous state.
3. No local confirmed flag without ack.

### Expected Outcome
User knows booking uncertain.

### Required Side Effects
As documented.

### Negative Checks
Success UI without server ack.

### Open Decisions
None

### Source References
Domain 17

---

## SCN-ENG-033 — Media Class Separation

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** Media  
**Primary Actor:** System  
**Supporting Actors:** Engineering  
**Related Requirements:** FR-ENG-022

### Goal
Portfolio and consultation media in separate access classes.

### Preconditions
Both media types exist.

### Trigger
Access checks.

### Steps
1. Class stored on media asset.
2. Access policy enforces separation.
3. Cross-class URL blocked.

### Expected Outcome
No cross-class leakage.

### Required Side Effects
As documented.

### Negative Checks
Consultation in portfolio CDN.

### Open Decisions
None

### Source References
Domain 15

---

## SCN-ENG-034 — Redis Outage Booking Truth From PostgreSQL

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** Resilience  
**Primary Actor:** System  
**Supporting Actors:** Customer  
**Related Requirements:** FR-ENG-004

### Goal
Confirmed booking readable after Redis loss.

### Preconditions
Booking confirmed in PG; Redis down.

### Trigger
Customer loads من.

### Steps
1. API reads booking from PG.
2. Cache miss tolerated.
3. Correct state returned.

### Expected Outcome
Booking still confirmed.

### Required Side Effects
As documented.

### Negative Checks
Booking appears unconfirmed due to Redis.

### Open Decisions
None

### Source References
Domain 18

---

## SCN-ENG-035 — Outbox Recoverable After Worker Failure

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** Worker  
**Primary Actor:** System  
**Supporting Actors:** Worker  
**Related Requirements:** FR-ENG-019; FR-ENG-020

### Goal
Failed worker leaves outbox for retry.

### Preconditions
Outbox row committed.

### Trigger
Worker crash mid-process.

### Steps
1. Row remains unprocessed or retryable.
2. Next worker pass claims row.
3. Idempotent completion.

### Expected Outcome
Event eventually processed.

### Required Side Effects
As documented.

### Negative Checks
Lost outbox after commit.

### Open Decisions
OQ-ENG-010

### Source References
Domain 18

---

