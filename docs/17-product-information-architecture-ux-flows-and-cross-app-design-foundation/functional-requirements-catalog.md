# Functional Requirements Catalog — Product Information Architecture, UX Flows and Cross-App Design Foundation

**Status:** `DECIDED` (catalog format)  
**ID Prefix:** `FR-IAUX-`  
**Domain:** `17-product-information-architecture-ux-flows-and-cross-app-design-foundation`

---

## FR-IAUX-001 — Customer App Three-Tab Primary Navigation

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Customer primary navigation  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Scope:** Customer App

### Requirement
The system must present exactly three Customer App primary tabs: من، خدمات، and حساب کاربری, and must not add a fourth primary tab for Map, Search, Booking History, Favourites, Notifications, Support or Payments.

### Business Purpose
Prevents navigation fragmentation and enforces confirmed IA.

### Preconditions
Customer App available.

### Trigger
Customer opens Customer App.

### Expected Outcome
Exactly three primary tabs visible with correct Persian labels.

### Rules and Constraints
No standalone Map or Search tab.

### Information Architecture, Flow, Privacy and Role Implications
Tab ownership drives all Customer navigation design.

### Related Scenarios
SCN-IAUX-001

### Source References
Domain 17 confirmed decisions

---

## FR-IAUX-002 — Me Hub Action-First Priority

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** من hub  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Scope:** Customer App من

### Requirement
The system must order من content action-first with Next Appointment and Active Requests above Service History, Favourites and Routines.

### Business Purpose
Ensures urgent actions are visible without hunting.

### Preconditions
Customer authenticated.

### Trigger
Customer opens من.

### Expected Outcome
Priority order matches confirmed model.

### Rules and Constraints
من must not be history-first or generic profile.

### Information Architecture, Flow, Privacy and Role Implications
Separates من from حساب کاربری.

### Related Scenarios
SCN-IAUX-010; SCN-IAUX-011

### Source References
Domain 12; Domain 17

---

## FR-IAUX-003 — Services Tab Map-First Discovery Ownership

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** خدمات discovery  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Scope:** Customer App خدمات

### Requirement
The system must place map-first discovery inside the خدمات tab including map canvas, search, filters and Results Bottom Sheet.

### Business Purpose
Preserves core discovery experience without extra tab.

### Preconditions
Customer on خدمات.

### Trigger
Customer initiates discovery.

### Expected Outcome
Map-first discovery available within خدمات.

### Rules and Constraints
Map is not a standalone primary tab.

### Information Architecture, Flow, Privacy and Role Implications
خدمات owns all discovery entry.

### Related Scenarios
SCN-IAUX-001; SCN-IAUX-002; SCN-IAUX-003

### Source References
Domain 08; Domain 17

---

## FR-IAUX-004 — No Standalone Map Tab

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Map tab prohibition  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Scope:** Customer App

### Requirement
The system must not expose Map as a standalone primary navigation tab.

### Business Purpose
DECIDED product architecture.

### Preconditions
Customer App loaded.

### Trigger
Any navigation state.

### Expected Outcome
Map accessible only within خدمات.

### Rules and Constraints
No fourth tab for Map.

### Information Architecture, Flow, Privacy and Role Implications
Prevents IA regression.

### Related Scenarios
SCN-IAUX-001

### Source References
Domain 17

---

## FR-IAUX-005 — No Standalone Search Tab

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Search tab prohibition  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Scope:** Customer App

### Requirement
The system must not expose Search as a standalone primary navigation tab.

### Business Purpose
Search belongs inside خدمات.

### Preconditions
Customer App loaded.

### Trigger
Customer searches.

### Expected Outcome
Search initiated from خدمات context.

### Rules and Constraints
No Search primary tab.

### Information Architecture, Flow, Privacy and Role Implications
Search integrated with map discovery.

### Related Scenarios
SCN-IAUX-002

### Source References
Domain 17

---

## FR-IAUX-006 — Account Tab Ownership Boundary

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** حساب کاربری  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Scope:** Customer App حساب کاربری

### Requirement
The system must limit حساب کاربری to account identity, settings, privacy, security and preferences and must not assign primary appointment history or active booking management to this tab.

### Business Purpose
Clear separation from من.

### Preconditions
Customer authenticated.

### Trigger
Customer opens حساب کاربری.

### Expected Outcome
Account capabilities only; no primary history list.

### Rules and Constraints
Active booking in من.

### Information Architecture, Flow, Privacy and Role Implications
Customer finds prefs in Account not mixed with next appointment.

### Related Scenarios
SCN-IAUX-017; SCN-IAUX-018

### Source References
Domain 17

---

## FR-IAUX-007 — Customer Active Action Visibility

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Active actions  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Scope:** Customer App من

### Requirement
The system must surface action-required items in من including booking changes, consultation proposals, valid Waitlist Offers and support updates requiring customer action.

### Business Purpose
Prevents missed deadlines.

### Preconditions
Active items exist.

### Trigger
Item requires customer action.

### Expected Outcome
Item visible in Active section of من.

### Rules and Constraints
Expired offers not in Active.

### Information Architecture, Flow, Privacy and Role Implications
Customer acts without deep Account search.

### Related Scenarios
SCN-IAUX-011; SCN-IAUX-012

### Source References
Domain 10; Domain 12

---

## FR-IAUX-008 — Customer Booking Context Persistence

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Booking context  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Scope:** Customer booking flow

### Requirement
The system must preserve visible selected Provider, Branch, Professional or Any Suitable context, Service, Add-ons, price, duration and date/time throughout Instant Booking and Consultation flows.

### Business Purpose
Prevents wrong-booking confusion.

### Preconditions
Booking flow started.

### Trigger
Customer progresses steps.

### Expected Outcome
Context visible and consistent until revalidation point.

### Rules and Constraints
No silent substitution.

### Information Architecture, Flow, Privacy and Role Implications
Customer confirms intended booking target.

### Related Scenarios
SCN-IAUX-005; SCN-IAUX-035

### Source References
Domain 09; Domain 10

---

## FR-IAUX-009 — Customer Rebook Entry and Revalidation

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Rebook  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Scope:** Customer App

### Requirement
The system must offer Rebook from من and contextual entry points and must revalidate Provider, Branch, Professional, service, Add-ons, eligibility, price, duration, booking mode and availability before confirmation.

### Business Purpose
Safe return booking.

### Preconditions
Prior completed service exists.

### Trigger
Customer selects Rebook.

### Expected Outcome
Revalidated context or clearly labelled alternatives.

### Rules and Constraints
No blind historical clone.

### Information Architecture, Flow, Privacy and Role Implications
Alternatives not presented as identical to original.

### Related Scenarios
SCN-IAUX-013; SCN-IAUX-014

### Source References
Domain 10; Domain 12

---

## FR-IAUX-010 — Customer Favourites Entry

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Favourites  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Scope:** Customer App

### Requirement
The system must expose Favourites within من and allow favourite actions from discovery surfaces without a standalone Favourites primary tab.

### Business Purpose
Confirmed IA placement.

### Preconditions
Customer has or has no favourites.

### Trigger
Customer views or adds favourite.

### Expected Outcome
Favourites accessible from من; optional discovery entry.

### Rules and Constraints
No Favourites tab.

### Information Architecture, Flow, Privacy and Role Implications
Favourite actions from Provider detail in خدمات.

### Related Scenarios
SCN-IAUX-015

### Source References
Domain 08

---

## FR-IAUX-011 — Customer Routines Entry

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Routines  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Scope:** Customer App

### Requirement
The system must expose Beauty Routines and Reminders within من with preference controls linked from حساب کاربری where appropriate.

### Business Purpose
Retention without extra tab.

### Preconditions
Customer account active.

### Trigger
Customer manages routine.

### Expected Outcome
Routine visible in من; prefs in Account.

### Rules and Constraints
Routine notifications configurable from Account.

### Information Architecture, Flow, Privacy and Role Implications
Links من routines to Account preferences.

### Related Scenarios
SCN-IAUX-016

### Source References
Domain 12

---

## FR-IAUX-012 — Instant Booking Flow

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Instant Booking  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Scope:** Customer App

### Requirement
The system must implement Instant Booking as select service, Professional or Any Suitable, date/time, Add-ons, review, confirm with final availability validation before appointment creation.

### Business Purpose
Core marketplace flow.

### Preconditions
Bookable offering selected.

### Trigger
Customer starts instant book.

### Expected Outcome
Confirmation or clear error.

### Rules and Constraints
No appointment before final validation.

### Information Architecture, Flow, Privacy and Role Implications
Distinct from Consultation flow.

### Related Scenarios
SCN-IAUX-005; SCN-IAUX-006; SCN-IAUX-007

### Source References
Domain 10

---

## FR-IAUX-013 — Consultation Flow

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Consultation  
**Primary Actor:** Customer  
**Supporting Actors:** Provider  
**Scope:** Customer App

### Requirement
The system must implement Consultation as structured request with optional private images, Provider proposal, customer accept/decline and booking confirmation with availability revalidation on acceptance.

### Business Purpose
Distinct from instant book and chat.

### Preconditions
Consultation-required offering.

### Trigger
Customer submits consultation.

### Expected Outcome
Proposal workflow completes or declines.

### Rules and Constraints
Not unrestricted chat; images private.

### Information Architecture, Flow, Privacy and Role Implications
Private images must not become Portfolio.

### Related Scenarios
SCN-IAUX-008; SCN-IAUX-009

### Source References
Domain 09; Domain 15

---

## FR-IAUX-014 — Booking Confirmation and Validation Outcome

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Booking confirmation  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Scope:** Customer App

### Requirement
The system must revalidate price and duration before confirmation and present clear confirmation or error outcome without implying success on validation failure.

### Business Purpose
Financial and schedule integrity.

### Preconditions
Customer at review step.

### Trigger
Customer confirms.

### Expected Outcome
Confirmed appointment or explicit failure.

### Rules and Constraints
Stale price not final.

### Information Architecture, Flow, Privacy and Role Implications
Return to من after success.

### Related Scenarios
SCN-IAUX-007; SCN-IAUX-035; SCN-IAUX-036

### Source References
Domain 10; Domain 11

---

## FR-IAUX-015 — Notification Deep-Link Responsibility

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Notifications  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Scope:** Customer App

### Requirement
The system must route notification items to valid product context for booking, consultation or من active actions and must not use a Notification primary tab.

### Business Purpose
Actionable notifications.

### Preconditions
Notification delivered.

### Trigger
Customer opens notification.

### Expected Outcome
Valid surface or graceful unavailable state.

### Rules and Constraints
No Notification tab.

### Information Architecture, Flow, Privacy and Role Implications
Inbox placement OQ-IAUX-003.

### Related Scenarios
SCN-IAUX-033

### Source References
Domain 12

---

## FR-IAUX-016 — Customer Support Entry Versus Active Case Context

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Support  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Scope:** Customer App

### Requirement
The system must allow Help entry from حساب کاربری while keeping action-required support updates visible in من.

### Business Purpose
Balances entry and urgency.

### Preconditions
Support case may exist.

### Trigger
Customer seeks help or has active case.

### Expected Outcome
Help reachable; active case in من.

### Rules and Constraints
Customer not forced to search Account for urgent issue.

### Information Architecture, Flow, Privacy and Role Implications
Support entry vs active visibility split.

### Related Scenarios
SCN-IAUX-019

### Source References
Domain 12

---

## FR-IAUX-017 — Provider App Shared Navigation

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Provider navigation  
**Primary Actor:** Provider-side user  
**Supporting Actors:** System  
**Scope:** Provider App

### Requirement
The system must use one Provider App with shared primary areas Today, Calendar, Business and Account for all eligible roles without separate role-specific applications.

### Business Purpose
Single app model.

### Preconditions
Provider user entitled.

### Trigger
Provider opens app.

### Expected Outcome
Shared nav with role-adaptive content.

### Rules and Constraints
No separate apps per role.

### Information Architecture, Flow, Privacy and Role Implications
Shared nav does not imply shared authority.

### Related Scenarios
SCN-IAUX-020

### Source References
Domain 13

---

## FR-IAUX-018 — Today Role Adaptation

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Today  
**Primary Actor:** Provider-side user  
**Supporting Actors:** System  
**Scope:** Provider App Today

### Requirement
The system must adapt Today surface by role: Today Operations, Reception Desk, My Day or limited finance summary.

### Business Purpose
Operational entry per role.

### Preconditions
Role assigned.

### Trigger
User opens Today.

### Expected Outcome
Role-appropriate Today content.

### Rules and Constraints
Reception not full Owner dashboard by default.

### Information Architecture, Flow, Privacy and Role Implications
Finance Access sees summary not full ops.

### Related Scenarios
SCN-IAUX-021; SCN-IAUX-022; SCN-IAUX-023

### Source References
Domain 13

---

## FR-IAUX-019 — Calendar Scope Adaptation

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Calendar  
**Primary Actor:** Provider-side user  
**Supporting Actors:** System  
**Scope:** Provider App Calendar

### Requirement
The system must limit Calendar visibility by role and scope: Professional sees own schedule by default; Reception sees authorised Branch context only.

### Business Purpose
Privacy and ops boundary.

### Preconditions
Calendar accessed.

### Trigger
User views schedule.

### Expected Outcome
Authorised appointments only.

### Rules and Constraints
No unrelated Professional calendars by default.

### Information Architecture, Flow, Privacy and Role Implications
No complaint evidence on Calendar.

### Related Scenarios
SCN-IAUX-024; SCN-IAUX-026

### Source References
Domain 10; Domain 13

---

## FR-IAUX-020 — Provider Setup Mode Priority

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Setup Mode  
**Primary Actor:** Provider-side user  
**Supporting Actors:** System  
**Scope:** Provider App

### Requirement
When Organisation is Draft, Pending Verification or Changes Requested the system must prioritise Provider Setup Mode with checklist and next actions over empty Live Operations dashboard.

### Business Purpose
Onboarding clarity.

### Preconditions
Org in setup state.

### Trigger
Provider opens app.

### Expected Outcome
Setup Mode primary.

### Rules and Constraints
No false live ops empty state.

### Information Architecture, Flow, Privacy and Role Implications
Transition to Live Ops when published and authorised.

### Related Scenarios
SCN-IAUX-020

### Source References
Domain 07; Domain 13

---

## FR-IAUX-021 — Business Role-Scope Adaptation

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Business  
**Primary Actor:** Provider-side user  
**Supporting Actors:** System  
**Scope:** Provider App Business

### Requirement
The system must limit Business settings by role: Reception no default high-risk settings; Professional own authorised capabilities; Finance Access no broad Business authority from finance summary visibility.

### Business Purpose
Prevents authority leakage.

### Preconditions
Business accessed.

### Trigger
User attempts configuration.

### Expected Outcome
Permitted settings only.

### Rules and Constraints
Finance summary does not grant team management.

### Information Architecture, Flow, Privacy and Role Implications
Reception restricted from service pricing by default.

### Related Scenarios
SCN-IAUX-025; SCN-IAUX-028

### Source References
Domain 09; Domain 13

---

## FR-IAUX-022 — Provider Live Operations Entry

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Live Operations  
**Primary Actor:** Provider-side user  
**Supporting Actors:** System  
**Scope:** Provider App

### Requirement
Live Operations Mode must be available only when Provider state and role scope permit published operational use.

### Business Purpose
State-aware navigation.

### Preconditions
Org published; role authorised.

### Trigger
Provider completes setup.

### Expected Outcome
Today/Calendar/Business operational.

### Rules and Constraints
Draft org not live-primary.

### Information Architecture, Flow, Privacy and Role Implications
Setup Mode blocks false operational entry.

### Related Scenarios
SCN-IAUX-021

### Source References
Domain 13

---

## FR-IAUX-023 — Cross-App Booking Ownership Separation

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Booking ownership  
**Primary Actor:** Customer  
**Supporting Actors:** Provider  
**Scope:** Cross-app

### Requirement
Customer App must own booking creation; Provider App must own Provider-side booking management; neither must duplicate the other's primary ownership.

### Business Purpose
Clear boundaries.

### Preconditions
Booking lifecycle active.

### Trigger
Create or manage booking.

### Expected Outcome
Correct app performs action.

### Rules and Constraints
Customer does not check-in; Provider does not substitute customer self-serve booking.

### Information Architecture, Flow, Privacy and Role Implications
Handoff at confirmation only.

### Related Scenarios
SCN-IAUX-005; SCN-IAUX-022

### Source References
Domain 10

---

## FR-IAUX-024 — Cross-App High-Risk Intervention Separation

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** High-risk intervention  
**Primary Actor:** Internal staff  
**Supporting Actors:** Customer; Provider  
**Scope:** Platform Operations Module

### Requirement
High-risk intervention including suspension, moderation and controlled finance review must belong to Platform Operations Module as case-based auditable workflow.

### Business Purpose
Governance integrity.

### Preconditions
Risk condition detected.

### Trigger
Escalation required.

### Expected Outcome
Operations handles; apps do not duplicate enforcement.

### Rules and Constraints
Provider App no platform-wide block.

### Information Architecture, Flow, Privacy and Role Implications
Customer protection via Operations not Customer App.

### Related Scenarios
SCN-IAUX-032; SCN-IAUX-034; SCN-IAUX-038

### Source References
Domain 14; Domain 15

---

## FR-IAUX-025 — Existing Next.js Host Application Preservation

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Host preservation  
**Primary Actor:** System  
**Supporting Actors:** Internal staff  
**Scope:** Host Application

### Requirement
The system must preserve existing Next.js Host Application unrelated capabilities and must not redesign or replace the host for Marketplace operations.

### Business Purpose
Protects live website.

### Preconditions
Host deployed.

### Trigger
Operations module added.

### Expected Outcome
Unrelated features intact.

### Rules and Constraints
No host redesign.

### Information Architecture, Flow, Privacy and Role Implications
Module bounded inside host.

### Related Scenarios
SCN-IAUX-029

### Source References
Domain 14

---

## FR-IAUX-026 — Platform Operations Module Bounded Visibility

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Operations module visibility  
**Primary Actor:** Internal staff  
**Supporting Actors:** System  
**Scope:** Platform Operations Module

### Requirement
Platform Operations Module must be visible only to authorised internal users; generic Host Application users must not see Marketplace internal operations by default.

### Business Purpose
Security boundary.

### Preconditions
User accesses Host.

### Trigger
Navigation rendered.

### Expected Outcome
Module hidden without entitlement.

### Rules and Constraints
No public ops link.

### Information Architecture, Flow, Privacy and Role Implications
Access denied for generic users.

### Related Scenarios
SCN-IAUX-029; SCN-IAUX-030

### Source References
Domain 14

---

## FR-IAUX-027 — No Direct Database Access From Host Application Module

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Module integration  
**Primary Actor:** Internal staff  
**Supporting Actors:** System  
**Scope:** Platform Operations Module

### Requirement
Platform Operations Module must act as authorised API client to Core Backend and must not directly access Marketplace database or duplicate decision logic.

### Business Purpose
Architecture integrity.

### Preconditions
Module action requested.

### Trigger
Staff performs operation.

### Expected Outcome
API-mediated outcome.

### Rules and Constraints
No direct DB.

### Information Architecture, Flow, Privacy and Role Implications
Host remains API client only.

### Related Scenarios
SCN-IAUX-031

### Source References
Domain 14

---

## FR-IAUX-028 — State-Aware Recovery Flow

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Recovery states  
**Primary Actor:** Customer; Provider; Internal  
**Supporting Actors:** System  
**Scope:** All surfaces

### Requirement
Every documented critical state must provide valid next action, recovery path or explanatory outcome without falsely implying success, availability or authority.

### Business Purpose
Trust and usability.

### Preconditions
Error or empty state triggered.

### Trigger
User encounters state.

### Expected Outcome
Recovery direction shown.

### Rules and Constraints
No false confirmation.

### Information Architecture, Flow, Privacy and Role Implications
Cross-app degraded mode coordinated.

### Related Scenarios
SCN-IAUX-007; SCN-IAUX-036; SCN-IAUX-037; SCN-IAUX-038

### Source References
Domain 17 state model

---

## FR-IAUX-029 — No-Result Recovery

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** No results  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Scope:** Customer App خدمات

### Requirement
When discovery returns no results the system must offer valid recovery such as adjust filters, change area or category without dead end.

### Business Purpose
Prevents abandonment.

### Preconditions
Search/filter applied.

### Trigger
Zero results.

### Expected Outcome
Recovery options presented.

### Rules and Constraints
No dead end.

### Information Architecture, Flow, Privacy and Role Implications
Low-supply uses widen-area guidance.

### Related Scenarios
SCN-IAUX-001; SCN-IAUX-002

### Source References
Domain 08; RISK-IAUX-019

---

## FR-IAUX-030 — No-Location-Permission Recovery

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Location fallback  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Scope:** Customer App خدمات

### Requirement
When location permission is unavailable discovery must follow Domain 08 fallback including last selected or default city.

### Business Purpose
Discovery without GPS.

### Preconditions
Permission denied.

### Trigger
Customer opens خدمات.

### Expected Outcome
City-based discovery continues.

### Rules and Constraints
Per Domain 08 rules.

### Information Architecture, Flow, Privacy and Role Implications
Map still usable with city centre.

### Related Scenarios
SCN-IAUX-001

### Source References
Domain 08

---

## FR-IAUX-031 — Unavailable Provider Recovery

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Unavailable Provider  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Scope:** Customer App

### Requirement
When Provider or offering is unavailable the system must show customer-appropriate unavailability without exposing internal suspension or moderation reasons.

### Business Purpose
Privacy and clarity.

### Preconditions
Unavailable entity selected.

### Trigger
Customer attempts book.

### Expected Outcome
Clear unavailability; no internal reason leak.

### Rules and Constraints
Customer-safe messaging.

### Information Architecture, Flow, Privacy and Role Implications
Paused Provider customer-visible state only where policy allows.

### Related Scenarios
SCN-IAUX-007

### Source References
Domain 15; RISK-IAUX-020

---

## FR-IAUX-032 — Stale Booking Context Recovery

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Stale context  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Scope:** Customer booking flow

### Requirement
When booking context becomes stale before confirmation the system must require revalidation and must not confirm on stale price, availability or eligibility.

### Business Purpose
Prevents wrong bookings.

### Preconditions
Context changed server-side.

### Trigger
Customer confirms.

### Expected Outcome
Revalidation or error.

### Rules and Constraints
No silent accept of stale data.

### Information Architecture, Flow, Privacy and Role Implications
Customer must re-select slot if taken.

### Related Scenarios
SCN-IAUX-035

### Source References
Domain 10

---

## FR-IAUX-033 — Unauthorised Role Recovery

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Permission denied  
**Primary Actor:** Provider-side user; Internal  
**Supporting Actors:** System  
**Scope:** Provider App; Operations Module

### Requirement
When user lacks role or scope for an action the system must deny with understandable outcome without exposing unauthorised data.

### Business Purpose
Access control.

### Preconditions
Insufficient permission.

### Trigger
User attempts action.

### Expected Outcome
Denied with recovery where applicable.

### Rules and Constraints
No data leak via error.

### Information Architecture, Flow, Privacy and Role Implications
Stale role permission must refresh.

### Related Scenarios
SCN-IAUX-024; SCN-IAUX-025; SCN-IAUX-031

### Source References
Domain 07; Domain 13

---

## FR-IAUX-034 — Core Backend Degraded-Mode Handling

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Connectivity degraded  
**Primary Actor:** All actors  
**Supporting Actors:** System  
**Scope:** All apps

### Requirement
When connectivity degrades or Core Backend unavailable the system must not show false success for booking, completion or high-risk actions.

### Business Purpose
Data integrity.

### Preconditions
Network or API failure.

### Trigger
User submits action.

### Expected Outcome
Retry or failure state; no false confirm.

### Rules and Constraints
No duplicate action on retry without idempotency awareness.

### Information Architecture, Flow, Privacy and Role Implications
Offline presentation OQ-IAUX-024.

### Related Scenarios
SCN-IAUX-036; SCN-IAUX-037; SCN-IAUX-038

### Source References
Domain 14

---

## FR-IAUX-035 — Role and Privacy Visibility Enforcement

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Privacy enforcement  
**Primary Actor:** Customer; Provider; Internal  
**Supporting Actors:** System  
**Scope:** All surfaces

### Requirement
Screens must enforce role and privacy boundaries: no internal Operations notes, complaint evidence or unrelated calendars in Customer or unauthorised Provider views.

### Business Purpose
Trust and compliance.

### Preconditions
Sensitive data exists.

### Trigger
User views surface.

### Expected Outcome
Only authorised categories visible.

### Rules and Constraints
Screen responsibility principle.

### Information Architecture, Flow, Privacy and Role Implications
Atlas defines per-surface boundaries.

### Related Scenarios
SCN-IAUX-024; SCN-IAUX-031

### Source References
Domain 15

---

## FR-IAUX-036 — Customer Service History Visibility

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Service History  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Scope:** Customer App من

### Requirement
The system must expose Service History within من as historical context below active sections not as primary tab.

### Business Purpose
IA placement.

### Preconditions
Past appointments exist.

### Trigger
Customer scrolls من.

### Expected Outcome
History section available.

### Rules and Constraints
Not primary tab.

### Information Architecture, Flow, Privacy and Role Implications
History supports Rebook entry.

### Related Scenarios
SCN-IAUX-010

### Source References
Domain 12

---

## FR-IAUX-037 — Results Bottom Sheet Comparison

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Results Bottom Sheet  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Scope:** Customer App خدمات

### Requirement
The system must use Results Bottom Sheet as primary comparison surface for multiple discovery matches.

### Business Purpose
Efficient comparison.

### Preconditions
Multiple results.

### Trigger
Customer refines search.

### Expected Outcome
Bottom Sheet lists comparable options.

### Rules and Constraints
Not pin-by-pin only.

### Information Architecture, Flow, Privacy and Role Implications
Sheet links to detail and booking entry.

### Related Scenarios
SCN-IAUX-003

### Source References
Domain 08

---

## FR-IAUX-038 — Public Discovery Eligibility Filter

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Discovery eligibility  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Scope:** Customer App خدمات

### Requirement
The system must exclude unpublished, suspended, invalid and non-bookable entities from Customer discovery surfaces.

### Business Purpose
Customer trust.

### Preconditions
Discovery query executed.

### Trigger
Results rendered.

### Expected Outcome
Only eligible entities shown.

### Rules and Constraints
No unpublished in results.

### Information Architecture, Flow, Privacy and Role Implications
Aligns with Domain 08 eligibility.

### Related Scenarios
SCN-IAUX-004

### Source References
Domain 08; Domain 09

---

## FR-IAUX-039 — Persian-First Customer Experience

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Persian-first  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Scope:** Customer App

### Requirement
Customer App must be Persian-first including tab labels and customer-facing date presentation per Domain 10 Jalali decisions where relevant.

### Business Purpose
Market fit.

### Preconditions
Customer uses app.

### Trigger
UI rendered.

### Expected Outcome
Persian-primary labels.

### Rules and Constraints
Jalali where applicable.

### Information Architecture, Flow, Privacy and Role Implications
Terminology glossary OQ-IAUX-026.

### Related Scenarios
SCN-IAUX-010

### Source References
Domain 10

---

## FR-IAUX-040 — Booking Credit Future Boundary

**Status:** `FUTURE_PHASE`  
**Criticality:** medium  
**Related Concepts:** Booking Credit  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Scope:** Customer App

### Requirement
Booking Credit payment context is future-phase; V1 booking flow must define payment-method context without assuming Booking Credit unless Domain 11 decides otherwise.

### Business Purpose
Future payment feature.

### Preconditions
V1 implementation.

### Trigger
Payment step reached.

### Expected Outcome
Payment per Domain 11 V1 scope.

### Rules and Constraints
FUTURE_PHASE for Booking Credit UI.

### Information Architecture, Flow, Privacy and Role Implications
Payment step in booking flow without premature Credit UX.

### Related Scenarios
SCN-IAUX-005

### Source References
Domain 11

---

