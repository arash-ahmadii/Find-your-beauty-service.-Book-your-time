# Functional Requirements Catalog — Trust, Safety, Privacy, Abuse Prevention and Platform Governance

**Status:** `DECIDED` (catalog format)  
**ID Prefix:** `FR-TRUST-`  
**Domain:** `15-trust-safety-privacy-abuse-prevention-and-platform-governance-model`

---

## FR-TRUST-001 — Complaint and Safety Report Separation

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Complaint, Safety Report  
**Primary Actor:** System  
**Supporting Actors:** Customer, Provider, Support  
**Scope:** Report intake

### Requirement
The system must maintain Complaint and Safety Report as separate workflows with distinct classification, case handling and historical records, and must not treat a Complaint as a Safety Report without explicit escalation.

### Business Purpose
Prevents over-escalation and preserves appropriate resolution paths.

### Preconditions
Reporting channels available.

### Trigger
User or staff submits report.

### Expected Outcome
Complaint routes to Complaint workflow; Safety Report routes to Safety Case workflow.

### Rules and Constraints
Separate workflows — DECIDED; Safety Report not auto-punishment — DECIDED.

### Trust, Safety, Privacy and Audit Implications
Domain 12 Complaint boundary; audit on classification.

### Related Scenarios
SCN-TRUST-001, SCN-TRUST-002

### Source References
complaint-safety-report-and-incident-classification-model.md; SM-TRUST-001

---

## FR-TRUST-002 — Customer Safety Report Submission

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Customer Safety Report  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Scope:** Customer reporting

### Requirement
The system must allow Customers to submit structured Safety Reports concerning harassment, threat, fraud, impersonation, private-media misuse, child-safety concern and other policy-defined safety categories with limited structured explanation and evidence where permitted.

### Business Purpose
Enables customer protection reporting.

### Preconditions
Customer account active.

### Trigger
Customer initiates Safety Report.

### Expected Outcome
Safety Report recorded with structure and context attachment.

### Rules and Constraints
No automatic Provider penalty — DECIDED; categories OQ-TRUST-002.

### Trust, Safety, Privacy and Audit Implications
Rate limiting FR-TRUST-020; privacy minimisation.

### Related Scenarios
SCN-TRUST-002

### Source References
SM-TRUST-001; SM-TRUST-010

---

## FR-TRUST-003 — Provider Safety Report Submission

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Provider Safety Report  
**Primary Actor:** Provider-side user  
**Supporting Actors:** System  
**Scope:** Provider reporting

### Requirement
The system must allow authorised Provider-side users to submit structured Safety Reports concerning customer misconduct, harassment, unsafe behaviour and other policy-defined categories without creating automatic platform-wide Customer blocking.

### Business Purpose
Enables Provider safety reporting without vigilante blocking.

### Preconditions
Provider user authorised.

### Trigger
Provider submits Safety Report.

### Expected Outcome
Report recorded; no auto platform block — DECIDED.

### Rules and Constraints
Provider reporting must not auto-block Customer — DECIDED.

### Trust, Safety, Privacy and Audit Implications
Anti-retaliation review path.

### Related Scenarios
SCN-TRUST-003

### Source References
SM-TRUST-010

---

## FR-TRUST-004 — Report Context Attachment

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Report context  
**Primary Actor:** System  
**Supporting Actors:** Customer, Provider  
**Scope:** Safety and Complaint reports

### Requirement
The system must connect reports to relevant product context where possible including Booking, Provider Organisation, Branch, Professional, consultation, payment record, public Portfolio item, public Review and account-security event.

### Business Purpose
Improves triage accuracy and auditability.

### Preconditions
Relevant entities exist.

### Trigger
Report submitted with context selectors.

### Expected Outcome
Context links stored with report.

### Rules and Constraints
Context attachment — DECIDED.

### Trust, Safety, Privacy and Audit Implications
Case investigators see scoped context only.

### Related Scenarios
SCN-TRUST-002, SCN-TRUST-003

### Source References
complaint-safety-report-and-incident-classification-model.md

---

## FR-TRUST-005 — Report Classification

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Report classification  
**Primary Actor:** System, Support Agent  
**Supporting Actors:** Internal staff  
**Scope:** Report intake

### Requirement
The system must classify incoming reports into Complaint, Safety Report, moderation issue, identity-security incident, operational incident or payment concern per classification criteria.

### Business Purpose
Correct routing and proportionate response.

### Preconditions
Report received.

### Trigger
Intake or triage occurs.

### Expected Outcome
Classification recorded with auditable criteria.

### Rules and Constraints
False classification prevention — DECIDED; criteria OQ-TRUST-002.

### Trust, Safety, Privacy and Audit Implications
Misclassification risk RISK-TRUST-001, RISK-TRUST-002.

### Related Scenarios
SCN-TRUST-004, SCN-TRUST-005

### Source References
complaint-safety-report-and-incident-classification-model.md

---

## FR-TRUST-006 — Complaint-to-Safety Escalation

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Complaint escalation  
**Primary Actor:** Support Agent, Operations Admin  
**Supporting Actors:** System  
**Scope:** Complaint and Safety workflows

### Requirement
The system must support escalation of a Complaint into a Safety Report when classification criteria are met while preserving original Complaint type and history as historically traceable.

### Business Purpose
Maintains audit trail across workflow change.

### Preconditions
Active Complaint exists.

### Trigger
Escalation criteria met.

### Expected Outcome
Safety Case created with Complaint link preserved.

### Rules and Constraints
Original report type traceable — DECIDED.

### Trust, Safety, Privacy and Audit Implications
SM-TRUST-002.

### Related Scenarios
SCN-TRUST-005

### Source References
complaint-safety-report-and-incident-classification-model.md

---

## FR-TRUST-007 — Incident Severity Assignment

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Severity, Triage  
**Primary Actor:** Internal staff  
**Supporting Actors:** System  
**Scope:** Safety Cases

### Requirement
The system must assign one of Low, Medium, High or Critical severity to Safety Cases at triage per defined criteria influencing queue priority, access scope and protective-action eligibility.

### Business Purpose
Proportionate operational response.

### Preconditions
Safety Case opened.

### Trigger
Triage completed.

### Expected Outcome
Severity assigned and visible in routing.

### Rules and Constraints
Severity levels — DECIDED; criteria OQ-TRUST-003.

### Trust, Safety, Privacy and Audit Implications
SM-TRUST-003.

### Related Scenarios
SCN-TRUST-006, SCN-TRUST-007, SCN-TRUST-008, SCN-TRUST-009

### Source References
incident-severity-triage-escalation-and-case-routing-model.md

---

## FR-TRUST-008 — Severity Reassessment

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Severity reassessment  
**Primary Actor:** Internal staff  
**Supporting Actors:** System  
**Scope:** Safety Cases under review

### Requirement
The system must support severity reassessment when new credible evidence changes risk level with auditable history.

### Business Purpose
Prevents stale severity blocking correct response.

### Preconditions
Case under review.

### Trigger
New evidence received.

### Expected Outcome
Severity updated or confirmed with audit.

### Rules and Constraints
Reassessment path — DECIDED.

### Trust, Safety, Privacy and Audit Implications
Inconsistent severity risk RISK-TRUST-013.

### Related Scenarios
SCN-TRUST-008

### Source References
SM-TRUST-003

---

## FR-TRUST-009 — Safety Case Routing

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Case routing  
**Primary Actor:** System  
**Supporting Actors:** Internal staff  
**Scope:** Safety queues

### Requirement
The system must route Safety Cases to appropriate internal queues and role assignments based on severity, incident type and access requirements.

### Business Purpose
Ensures skilled handling of sensitive cases.

### Preconditions
Case classified with severity.

### Trigger
Routing rules applied.

### Expected Outcome
Case in correct queue with owner.

### Rules and Constraints
Dedicated T&S role OQ-TRUST-001; Ops assignment interim — DECIDED.

### Trust, Safety, Privacy and Audit Implications
Child cases stricter routing.

### Related Scenarios
SCN-TRUST-009

### Source References
incident-severity-triage-escalation-and-case-routing-model.md

---

## FR-TRUST-010 — Protective Action Creation

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Protective Action  
**Primary Actor:** Operations Admin  
**Supporting Actors:** System  
**Scope:** Safety Cases

### Requirement
The system must support creation of proportionate time-bounded Protective Actions linked to Safety Cases including pause of new bookings, visibility restrictions, Portfolio removal and session-security pathways where policy permits.

### Business Purpose
Reduces credible immediate risk during investigation.

### Preconditions
Safety Case with credible risk.

### Trigger
Authorised actor applies protective action.

### Expected Outcome
Protective Action active with reason, case link and audit.

### Rules and Constraints
Protective Action ≠ Final Enforcement — DECIDED.

### Trust, Safety, Privacy and Audit Implications
Must not silently cancel Confirmed Bookings — DECIDED.

### Related Scenarios
SCN-TRUST-012, SCN-TRUST-031

### Source References
SM-TRUST-004; protective-actions-enforcement-appeals-and-reinstatement-model.md

---

## FR-TRUST-011 — Protective Action Review

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Protective Action review  
**Primary Actor:** Internal staff  
**Supporting Actors:** System  
**Scope:** Active Protective Actions

### Requirement
The system must require review of active Protective Actions on expiry or material case update before extension or conversion to enforcement.

### Business Purpose
Prevents indefinite restriction without review.

### Preconditions
Protective Action active.

### Trigger
Expiry or review trigger.

### Expected Outcome
Review recorded; action extended, revoked or escalated to enforcement.

### Rules and Constraints
Time-bounded where appropriate — DECIDED; duration OQ-TRUST-008.

### Trust, Safety, Privacy and Audit Implications
Customer-protection workflow if bookings affected.

### Related Scenarios
SCN-TRUST-031

### Source References
SM-TRUST-004

---

## FR-TRUST-012 — No Automatic Permanent Punishment from One Report

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Enforcement boundary  
**Primary Actor:** System  
**Supporting Actors:** Internal staff  
**Scope:** Safety Cases

### Requirement
The system must not apply permanent suspension, account deletion, public allegation, automatic rating penalty or irreversible restriction from a single unreviewed Safety Report.

### Business Purpose
Fair treatment and abuse prevention — DECIDED.

### Preconditions
Single report submitted.

### Trigger
Any enforcement attempted.

### Expected Outcome
Enforcement blocked until review workflow completes.

### Rules and Constraints
One unreviewed report rule — DECIDED.

### Trust, Safety, Privacy and Audit Implications
RISK-TRUST-003.

### Related Scenarios
SCN-TRUST-011

### Source References
protective-actions-enforcement-appeals-and-reinstatement-model.md

---

## FR-TRUST-013 — Existing Booking Protection During Provider Restriction

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Booking protection  
**Primary Actor:** System  
**Supporting Actors:** Operations Admin  
**Scope:** Protective Action, suspension

### Requirement
The system must not silently cancel existing Confirmed Bookings as a direct effect of Protective Action or Provider restriction and must create customer-protection operational resolution when existing bookings are affected.

### Business Purpose
Protects customer commitments — DECIDED; Domain 10 alignment.

### Preconditions
Confirmed Bookings exist.

### Trigger
Protective restriction applied.

### Expected Outcome
Bookings preserved until explicit resolution; protection case if needed.

### Rules and Constraints
Domain 14 and 13 alignment.

### Trust, Safety, Privacy and Audit Implications
RISK-TRUST-011, RISK-TRUST-012.

### Related Scenarios
SCN-TRUST-012, SCN-TRUST-013

### Source References
SM-TRUST-004; Domain 10

---

## FR-TRUST-014 — Sensitive Evidence Classification

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Sensitive evidence  
**Primary Actor:** System  
**Supporting Actors:** Internal staff  
**Scope:** Evidence handling

### Requirement
The system must classify evidence as public, private, sensitive, Complaint, payment, identity or child-related classes with distinct access rules.

### Business Purpose
Purpose-limited evidence governance.

### Preconditions
Evidence submitted or referenced.

### Trigger
Classification applied.

### Expected Outcome
Evidence class determines access matrix.

### Rules and Constraints
Classification matrix — DECIDED.

### Trust, Safety, Privacy and Audit Implications
RISK-TRUST-004.

### Related Scenarios
SCN-TRUST-015

### Source References
sensitive-evidence-private-media-and-access-control-model.md

---

## FR-TRUST-015 — Sensitive Evidence Access Limitation

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Evidence access  
**Primary Actor:** System  
**Supporting Actors:** Internal staff  
**Scope:** Safety Cases

### Requirement
The system must limit sensitive evidence access to authorised internal roles with an active assigned Case or valid operational need and must log every access event.

### Business Purpose
Prevents unauthorised exposure.

### Preconditions
Evidence stored.

### Trigger
Internal user requests view.

### Expected Outcome
Access granted or denied per matrix; access logged.

### Rules and Constraints
Support and Moderator default restrictions — DECIDED.

### Trust, Safety, Privacy and Audit Implications
RISK-TRUST-004, RISK-TRUST-023; SCN-TRUST-035.

### Related Scenarios
SCN-TRUST-016, SCN-TRUST-034, SCN-TRUST-035

### Source References
SM-TRUST-008

---

## FR-TRUST-016 — Private Consultation Media Protection

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Consultation Media  
**Primary Actor:** System  
**Supporting Actors:** Provider, Moderator  
**Scope:** Media classes

### Requirement
The system must keep Private Consultation Media separate from public Portfolio content and must never automatically publish Consultation Media as public Portfolio.

### Business Purpose
Prevents consent violation — DECIDED.

### Preconditions
Consultation Media exists.

### Trigger
Portfolio publish or moderation attempted.

### Expected Outcome
Consultation Media blocked from public Portfolio without separate consent workflow.

### Rules and Constraints
Service consent ≠ Portfolio consent — DECIDED.

### Trust, Safety, Privacy and Audit Implications
RISK-TRUST-005.

### Related Scenarios
SCN-TRUST-017, SCN-TRUST-027

### Source References
public-portfolio-consent-media-misuse-and-removal-model.md; SM-TRUST-009

---

## FR-TRUST-017 — Public Portfolio Consent Separation

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Portfolio consent  
**Primary Actor:** System  
**Supporting Actors:** Provider, Moderator  
**Scope:** Public Portfolio

### Requirement
The system must require separate explicit consent basis for public Portfolio use and customer-identifiable public images distinct from service-delivery consent.

### Business Purpose
Legal and trust integrity for public media.

### Preconditions
Portfolio submission.

### Trigger
Publish or moderation review.

### Expected Outcome
Content without valid separate consent rejected or removed.

### Rules and Constraints
Consent wording OQ-TRUST-018; withdrawal OQ-TRUST-019.

### Trust, Safety, Privacy and Audit Implications
SCN-TRUST-018.

### Related Scenarios
SCN-TRUST-018

### Source References
SM-TRUST-009

---

## FR-TRUST-018 — Child Privacy Handling

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Child privacy  
**Primary Actor:** System  
**Supporting Actors:** Guardian, Provider  
**Scope:** Child Appointment Recipient

### Requirement
The system must limit child Appointment Recipient data collection and Provider visibility to the minimum necessary for safe booking and service delivery and must apply stricter internal access for child-related data.

### Business Purpose
Child protection by minimisation — DECIDED.

### Preconditions
Child booking context exists.

### Trigger
Data accessed or reported.

### Expected Outcome
Minimum necessary fields only; stricter case access.

### Rules and Constraints
Guardian-controlled account V1 — DECIDED.

### Trust, Safety, Privacy and Audit Implications
RISK-TRUST-006; OQ-TRUST-011, OQ-TRUST-012.

### Related Scenarios
SCN-TRUST-026

### Source References
child-guardian-and-vulnerable-user-safety-boundary.md

---

## FR-TRUST-019 — Child Safety Escalation

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Child safety  
**Primary Actor:** System  
**Supporting Actors:** Internal staff  
**Scope:** Child Safety Cases

### Requirement
The system must treat child-related Safety Reports with heightened severity handling, restricted access and urgent controlled escalation not as ordinary support tickets.

### Business Purpose
Prioritises credible child-safety risk — DECIDED.

### Preconditions
Child-related Safety Report received.

### Trigger
Triage classifies child safety.

### Expected Outcome
Critical or priority Safety Case with restricted handlers.

### Rules and Constraints
Not ordinary support — DECIDED; protocol OQ-TRUST-012.

### Trust, Safety, Privacy and Audit Implications
RISK-TRUST-006; SM-TRUST-015.

### Related Scenarios
SCN-TRUST-009, SCN-TRUST-027

### Source References
child-guardian-and-vulnerable-user-safety-boundary.md

---

## FR-TRUST-020 — Report Rate Limiting

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Rate limiting  
**Primary Actor:** System  
**Supporting Actors:** Customer, Provider  
**Scope:** Report submission

### Requirement
The system must apply context-aware rate limits to Safety Report submission to guard against spam and abusive reporting without suppressing legitimate safety reporting.

### Business Purpose
Report abuse prevention — DECIDED.

### Preconditions
User submits reports.

### Trigger
Rate threshold evaluated.

### Expected Outcome
Excess submissions blocked or queued for review; legitimate reports allowed.

### Rules and Constraints
Limits OQ-TRUST-020; must not suppress vulnerable users — DECIDED.

### Trust, Safety, Privacy and Audit Implications
RISK-TRUST-024.

### Related Scenarios
SCN-TRUST-022

### Source References
customer-provider-conduct-reporting-and-report-abuse-prevention-model.md

---

## FR-TRUST-021 — Report-abuse Review

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Report abuse  
**Primary Actor:** Internal staff  
**Supporting Actors:** System  
**Scope:** Reporting patterns

### Requirement
The system must support internal review of suspicious, retaliatory or bad-faith reporting patterns without automatically punishing reporters or blocking legitimate future reporting.

### Business Purpose
Balances abuse prevention and access to safety reporting.

### Preconditions
Pattern detected.

### Trigger
Review initiated.

### Expected Outcome
Outcome recorded; legitimate reporting preserved.

### Rules and Constraints
Separate from auto-punishment — DECIDED; threshold OQ-TRUST-021.

### Trust, Safety, Privacy and Audit Implications
RISK-TRUST-008, RISK-TRUST-009.

### Related Scenarios
SCN-TRUST-022

### Source References
SM-TRUST-011

---

## FR-TRUST-022 — Customer Hide

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Customer Hide  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Scope:** Personal discovery

### Requirement
The system must allow Customers to hide a Provider Organisation, public Branch or publicly discoverable Professional from personal discovery experience without affecting public visibility for other Customers or creating public allegations.

### Business Purpose
Customer control without platform penalty — DECIDED.

### Preconditions
Customer authenticated.

### Trigger
Customer hides entity.

### Expected Outcome
Entity hidden from Customer discovery only.

### Rules and Constraints
No Provider penalty — DECIDED; no public allegation — DECIDED.

### Trust, Safety, Privacy and Audit Implications
SM-TRUST-012.

### Related Scenarios
SCN-TRUST-019

### Source References
hide-restrict-safe-interaction-and-future-booking-boundary.md

---

## FR-TRUST-023 — Controlled Provider Future-booking Restriction

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Provider restriction  
**Primary Actor:** Provider-side user, Operations Admin  
**Supporting Actors:** System  
**Scope:** Future booking eligibility

### Requirement
The system must allow Provider-side future-booking restriction on a Customer only through controlled policy-defined workflow with documented serious misconduct and internal review, not as free platform-wide block.

### Business Purpose
Prevents discriminatory blocking — DECIDED.

### Preconditions
Restriction requested.

### Trigger
Workflow review completed.

### Expected Outcome
Restriction active per policy or denied.

### Rules and Constraints
No free platform block — DECIDED; policy OQ-TRUST-022.

### Trust, Safety, Privacy and Audit Implications
RISK-TRUST-007.

### Related Scenarios
SCN-TRUST-021

### Source References
SM-TRUST-013

---

## FR-TRUST-024 — Anti-retaliation Restriction

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Anti-retaliation  
**Primary Actor:** System  
**Supporting Actors:** Internal staff  
**Scope:** Provider restriction requests

### Requirement
The system must block Provider future-booking restrictions motivated by Complaint avoidance, retaliation or discrimination without documented safety justification.

### Business Purpose
Protects Customers from provider retaliation — DECIDED.

### Preconditions
Restriction request submitted.

### Trigger
Anti-retaliation check runs.

### Expected Outcome
Request denied if retaliatory; audit recorded.

### Rules and Constraints
OQ-TRUST-023.

### Trust, Safety, Privacy and Audit Implications
RISK-TRUST-007, RISK-TRUST-009.

### Related Scenarios
SCN-TRUST-020, SCN-TRUST-021

### Source References
hide-restrict-safe-interaction-and-future-booking-boundary.md

---

## FR-TRUST-025 — Impersonation Escalation

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Impersonation  
**Primary Actor:** System, Internal staff  
**Supporting Actors:** Customer, Provider  
**Scope:** Identity safety

### Requirement
The system must escalate suspected Provider or Professional impersonation and misleading identity to identity-security Case handling with publication and verification review.

### Business Purpose
Removes fraudulent discovery risk.

### Preconditions
Impersonation reported or detected.

### Trigger
Classification as identity incident.

### Expected Outcome
Identity Case opened; protective discovery action eligible.

### Rules and Constraints
Signal not guilt — DECIDED.

### Trust, Safety, Privacy and Audit Implications
RISK-TRUST-015.

### Related Scenarios
SCN-TRUST-023

### Source References
SM-TRUST-014

---

## FR-TRUST-026 — Account-compromise Escalation

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Account compromise  
**Primary Actor:** System, Internal staff  
**Supporting Actors:** Customer, Provider  
**Scope:** Account security

### Requirement
The system must escalate suspected account compromise to controlled security Case with session-review and authorised recovery workflow per Domain 14, separate from ordinary support.

### Business Purpose
Protects account integrity.

### Preconditions
Compromise signal or report.

### Trigger
Security classification.

### Expected Outcome
Security Case opened; recovery pathway available.

### Rules and Constraints
Not ordinary support — DECIDED; policy OQ-TRUST-025.

### Trust, Safety, Privacy and Audit Implications
RISK-TRUST-016.

### Related Scenarios
SCN-TRUST-025

### Source References
identity-impersonation-fraud-and-account-compromise-escalation-model.md

---

## FR-TRUST-027 — Identity-security Case Handling

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Identity-security Case  
**Primary Actor:** Internal staff  
**Supporting Actors:** System  
**Scope:** Identity incidents

### Requirement
The system must handle identity and account-security incidents as distinct Cases with fraud-signal limitation, proportionate Protective Action and preserved security evidence history.

### Business Purpose
Separates security from general support.

### Preconditions
Identity incident classified.

### Trigger
Case opened.

### Expected Outcome
Investigation and outcome with audit; no automated guilt.

### Rules and Constraints
Domain 14 identity workflows.

### Trust, Safety, Privacy and Audit Implications
RISK-TRUST-015, RISK-TRUST-016.

### Related Scenarios
SCN-TRUST-023, SCN-TRUST-025

### Source References
SM-TRUST-014

---

## FR-TRUST-028 — Privacy Retention Conflict Handling

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Privacy retention  
**Primary Actor:** Operations Admin  
**Supporting Actors:** System  
**Scope:** Deletion and access requests

### Requirement
The system must resolve privacy access, correction and deletion requests against Safety Case, booking, finance and audit retention requirements without destroying records that must be retained.

### Business Purpose
Legal and operational record integrity — DECIDED.

### Preconditions
Privacy request received.

### Trigger
Retention conflict detected.

### Expected Outcome
Partial or denied deletion with documented retention reason.

### Rules and Constraints
OQ-TRUST-027, OQ-TRUST-028.

### Trust, Safety, Privacy and Audit Implications
RISK-TRUST-019.

### Related Scenarios
SCN-TRUST-028

### Source References
SM-TRUST-016; Domain 14

---

## FR-TRUST-029 — Audit Record for Sensitive Action

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Audit  
**Primary Actor:** System  
**Supporting Actors:** Internal staff  
**Scope:** High-risk safety actions

### Requirement
The system must create immutable audit records for high-risk trust-and-safety actions including actor, role, scope, case, reason, timestamp and before-and-after context where relevant.

### Business Purpose
Accountability and misuse detection — DECIDED.

### Preconditions
Sensitive action performed.

### Trigger
Action completes.

### Expected Outcome
Audit record persisted.

### Rules and Constraints
Domain 14 alignment.

### Trust, Safety, Privacy and Audit Implications
RISK-TRUST-018; SCN-TRUST-035.

### Related Scenarios
SCN-TRUST-033, SCN-TRUST-035

### Source References
internal-trust-safety-access-audit-and-accountability-model.md

---

## FR-TRUST-030 — Internal Role and Case-scope Validation

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Access control  
**Primary Actor:** System  
**Supporting Actors:** Internal staff  
**Scope:** Safety Cases

### Requirement
The system must validate internal role and active Case assignment before granting Safety Case data, sensitive evidence access or Protective Action authority.

### Business Purpose
Least-privilege internal operations — DECIDED.

### Preconditions
Internal user requests access or action.

### Trigger
Authorisation check.

### Expected Outcome
Access or action permitted only when valid.

### Rules and Constraints
Support intake without full evidence — DECIDED.

### Trust, Safety, Privacy and Audit Implications
RISK-TRUST-004, RISK-TRUST-023.

### Related Scenarios
SCN-TRUST-016, SCN-TRUST-029

### Source References
internal-trust-safety-access-audit-and-accountability-model.md

---

## FR-TRUST-031 — Appeal and Reinstatement Boundary

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Appeal, Reinstatement  
**Primary Actor:** Appellant, Internal staff  
**Supporting Actors:** System  
**Scope:** Enforcement outcomes

### Requirement
The system must support recorded appeal and reinstatement consideration through controlled workflow without bypassing audit or enforcement history.

### Business Purpose
Fair process after enforcement — DECIDED.

### Preconditions
Enforcement outcome issued.

### Trigger
Appeal filed.

### Expected Outcome
Appeal reviewed; outcome recorded; reinstatement per conditions.

### Rules and Constraints
OQ-TRUST-011.

### Trust, Safety, Privacy and Audit Implications
SM-TRUST-006, SM-TRUST-007.

### Related Scenarios
SCN-TRUST-032

### Source References
protective-actions-enforcement-appeals-and-reinstatement-model.md

---

## FR-TRUST-032 — No Public Allegation Before Resolution

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** No public allegation  
**Primary Actor:** System  
**Supporting Actors:** All parties  
**Scope:** Public visibility

### Requirement
The system must not publicly accuse, shame or label a Customer, Provider or Professional based on an unresolved Safety Report or ongoing Safety Case.

### Business Purpose
Protects reputation pending review — DECIDED.

### Preconditions
Unresolved Safety Case exists.

### Trigger
Public display or notification evaluated.

### Expected Outcome
No public allegation from unresolved report.

### Rules and Constraints
No public naming — DECIDED.

### Trust, Safety, Privacy and Audit Implications
RISK-TRUST-010.

### Related Scenarios
SCN-TRUST-010

### Source References
trust-safety-principles-and-platform-governance-model.md

---

## FR-TRUST-033 — Historical Safety Case Preservation

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Historical preservation  
**Primary Actor:** System  
**Supporting Actors:** Internal staff  
**Scope:** Closed Safety Cases

### Requirement
The system must preserve historical Safety Case records, evidence-access logs, Protective Action history and enforcement outcomes after case closure.

### Business Purpose
Disputes, appeals and accountability.

### Preconditions
Case activity occurred.

### Trigger
Case closed or archived.

### Expected Outcome
Records retained per policy retrievable for authorised review.

### Rules and Constraints
Deletion conflicts FR-TRUST-028.

### Trust, Safety, Privacy and Audit Implications
SCN-TRUST-033.

### Related Scenarios
SCN-TRUST-033

### Source References
SM-TRUST-001, SM-TRUST-005, SM-TRUST-008

---

