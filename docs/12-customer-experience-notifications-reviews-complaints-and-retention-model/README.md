# Customer Experience, Notifications, Reviews, Complaints and Retention Model

**Status:** `DECIDED` — product domain documentation  
**Domain ID:** `12-customer-experience-notifications-reviews-complaints-and-retention-model`

## Purpose

This domain defines the Customer-facing **My Beauty** product area, **active customer actions**, **service history and Rebook**, **favourites**, **beauty routines**, **notification classification**, **in-app notification inbox**, **verified reviews**, and **private complaints** — supporting customer trust and retention without spam, fake reviews, or uncontrolled provider communication.

**This is not a UI design, notification-provider selection, database schema, API contract, or customer-support staffing plan.**

## My Beauty Conceptual Sections

| Section | Role |
|---------|------|
| **Next Appointment** | Most relevant upcoming confirmed appointment |
| **Active Requests and Actions** | Items requiring customer attention |
| **Service History and Rebook** | Historical context and validated rebooking |
| **Favourites** | Saved public providers, branches, professionals |
| **Beauty Routines and Reminders** | Optional customer-controlled reminders |

## Connection to Other Domains

| Domain | Relationship |
|--------|--------------|
| [08 — Map, Search and Discovery](../08-map-search-and-discovery/) | Favourites link to public discovery entities |
| [09 — Service Catalogue](../09-service-catalogue-pricing-client-eligibility-and-consultation-model/) | Consultation actions; service context for history |
| [10 — Booking](../10-availability-booking-scheduling-cancellation-and-waitlist-model/) | Appointment state, cancellation, waitlist offers |
| [11 — Payments](../11-payments-booking-credit-refunds-provider-revenue-and-finance-boundaries/) | Payment-status summaries; dispute visibility |
| **13 — Provider Operating System** (next) | Provider-side operations counterpart |
| Growth / Retention (future) | Loyalty, referrals, promotions — out of scope |

## What This Domain Defines

| Topic | Document |
|-------|----------|
| My Beauty, Next Appointment, Active Actions | [my-beauty-next-appointment-and-active-actions-model.md](my-beauty-next-appointment-and-active-actions-model.md) |
| History, Rebook, Favourites | [service-history-rebook-and-favourites-model.md](service-history-rebook-and-favourites-model.md) |
| Routines and reminders | [beauty-routines-and-customer-controlled-reminders-model.md](beauty-routines-and-customer-controlled-reminders-model.md) |
| Notification classification | [notification-classification-delivery-and-preference-model.md](notification-classification-delivery-and-preference-model.md) |
| In-app inbox | [in-app-notification-inbox-model.md](in-app-notification-inbox-model.md) |
| Verified reviews | [verified-review-eligibility-submission-and-public-display-model.md](verified-review-eligibility-submission-and-public-display-model.md) |
| Complaints | [complaint-support-case-and-private-resolution-model.md](complaint-support-case-and-private-resolution-model.md) |
| Trust boundaries | [customer-trust-retention-and-communication-boundaries.md](customer-trust-retention-and-communication-boundaries.md) |
| State machines | [customer-experience-state-atlas.md](customer-experience-state-atlas.md) |
| Requirements | [functional-requirements-catalog.md](functional-requirements-catalog.md) |
| Scenarios | [scenario-and-acceptance-catalog.md](scenario-and-acceptance-catalog.md) |
| Open decisions | [customer-experience-open-decisions.md](customer-experience-open-decisions.md) |
| Risks | [customer-experience-risk-register.md](customer-experience-risk-register.md) |
| Traceability | [customer-experience-traceability-map.csv](customer-experience-traceability-map.csv) |
| Readiness | [customer-experience-readiness-report.md](customer-experience-readiness-report.md) |

## What This Domain Intentionally Does Not Define

| Excluded | Owner |
|----------|-------|
| Navigation layout, screens | Design phase |
| Notification/SMS/email provider selection | `OPEN_DECISION` — integration phase |
| Public social feed | `OUT_OF_SCOPE` V1 |
| Customer-provider unrestricted chat | `OUT_OF_SCOPE` V1 |
| Provider public review reply V1 | `OUT_OF_SCOPE` V1 |
| Database schema, API routes | Implementation phase |
| Moderation provider selection | Future Trust domain |
| Loyalty, referral, coupon engine | Future Growth domain |

## How to Use This Folder

**Customer App engineers** — My Beauty sections, inbox linking, review and complaint flows.

**Backend engineers** — FRs, state machines, notification classification boundaries.

**Operations** — Complaint review, moderation policy references.

**QA** — SCN-CX-001–034 acceptance criteria.

## Decision Status Summary

| Area | Status |
|------|--------|
| My Beauty product area with five sections | `DECIDED` |
| Active Requests separate from history | `DECIDED` |
| Rebook with full revalidation | `DECIDED` |
| Favourites for public entities only | `DECIDED` |
| Optional customer-controlled routines | `DECIDED` |
| Transactional / operational / retention notification separation | `DECIDED` |
| In-app Notification Inbox V1 | `DECIDED` |
| Verified review after Completed only | `DECIDED` |
| One review per completed booking V1 | `DECIDED` |
| Review ≠ Complaint | `DECIDED` |
| Structured complaint, not chat | `DECIDED` |
| Notification channel selection | `OPEN_DECISION` |
| Review moderation detail | `OPEN_DECISION` |

## Key Distinctions

| Must not conflate | With |
|-------------------|------|
| Next Appointment | Service History |
| Active Request | Resolved history item |
| Rebook | Blind booking clone |
| Review | Complaint |
| Transactional notification | Marketing content |
| Notification delivery | Customer acknowledgement |
| Inbox | Chat channel |
| Routine reminder | Medical advice or mandatory booking |
