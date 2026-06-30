# Customer Experience Open Decisions

**Status:** `OPEN_DECISION` (register)  
**Domain:** `12-customer-experience-notifications-reviews-complaints-and-retention-model`  
**Related:** [Open Questions — Technical](../00-governance/open-questions.md) | [Domain 10 — Booking](../10-availability-booking-scheduling-cancellation-and-waitlist-model/booking-open-decisions.md) | [Domain 11 — Payments](../11-payments-booking-credit-refunds-provider-revenue-and-finance-boundaries/payments-finance-open-decisions.md)

Unresolved product and operational customer-experience decisions requiring owner approval before implementation. Do not resolve without approval.

---

## OQ-CX-001 — Exact Active Customer Action Rules

| Field | Value |
|-------|-------|
| **ID** | OQ-CX-001 |
| **Question** | What exact rules govern which items appear in Active Requests and Actions, how long each active item type remains active before Expired state, how duplicate or superseded items are deduplicated, what prioritization order applies when multiple active items exist, and what customer-visible status labels each active item type must use? |
| **Why it matters** | Defines SM-CX-002 Active Customer Action lifecycle; prevents stale, duplicate or ambiguous action items that block booking, consultation, waitlist and support flows |
| **Affected systems** | Customer App My Beauty section, active-action aggregation service, notification module, Domain 09 consultation state, Domain 10 waitlist and booking-change events, Domain 11 payment-dispute visibility |
| **Blocking level** | High — blocks Active Requests section UX, expiry workers and action-required notification copy |
| **Decision owner** | Product Owner + Customer App lead |
| **Information required** | Active-action taxonomy from my-beauty model; consultation and waitlist expiry rules from Domains 09–10; support-case update cadence; operations triage expectations |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-CX-002, FR-CX-003, FR-CX-004 |
| **Related scenarios** | SCN-CX-003, SCN-CX-004, SCN-CX-005, SCN-CX-006 |

---

## OQ-CX-002 — Exact My Beauty Information Hierarchy and Appointment Status Wording

| Field | Value |
|-------|-------|
| **ID** | OQ-CX-002 |
| **Question** | What exact section order and information hierarchy applies within My Beauty when Next Appointment, Active Requests, Service History, Favourites and Routines are all present; which confirmed future booking is selected as Next Appointment when multiple exist; and what approved customer-visible status wording is used for upcoming, changed, payment-pending and action-required appointment states without exposing internal operational codes? |
| **Why it matters** | Defines SM-CX-001 Next Appointment visibility; incorrect hierarchy causes customers to miss urgent actions or treat history as future state |
| **Affected systems** | Customer App My Beauty layout logic, booking summary module (Domain 10), payment-status summary (Domain 11) |
| **Blocking level** | High — blocks My Beauty home composition and appointment card copy |
| **Decision owner** | Product Owner |
| **Information required** | Customer research on priority of sections; Domain 10 booking state vocabulary; payment-status display boundaries from Domain 11 |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-CX-001, FR-CX-005 |
| **Related scenarios** | SCN-CX-001, SCN-CX-002 |

---

## OQ-CX-003 — Exact Rebook Recommendation Logic

| Field | Value |
|-------|-------|
| **ID** | OQ-CX-003 |
| **Question** | When original Professional, Branch or Service Offering is unavailable during Rebook, what exact ranking and presentation rules determine which alternatives are offered first (same branch different professional, same provider different branch, similar service under template, geographically nearby favourite), how many alternatives are shown, and what explicit consent step is required before any substitute is pre-selected? |
| **Why it matters** | Implements no-silent-substitution rule; wrong ranking erodes trust or hides better valid options |
| **Affected systems** | Rebook flow in Customer App, discovery module (Domain 08), service catalogue validation (Domain 09), availability module (Domain 10) |
| **Blocking level** | High — blocks Rebook alternative-offer UX and recommendation service |
| **Decision owner** | Product Owner + Backend lead |
| **Information required** | Discovery ranking constraints from Domain 08; service-template similarity rules from Domain 09; branch and professional capability data model |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-CX-007, FR-CX-008, FR-CX-009 |
| **Related scenarios** | SCN-CX-008, SCN-CX-009, SCN-CX-010 |

---

## OQ-CX-004 — Favourite Retention and Archival Behaviour

| Field | Value |
|-------|-------|
| **ID** | OQ-CX-004 |
| **Question** | When a Customer removes a favourite, when a favourited entity is unpublished, archived or permanently unavailable, what retention period applies to favourite add/remove audit events, whether removed favourites remain visible in customer history, and how Invalidated favourites are displayed versus silently removed? |
| **Why it matters** | Defines SM-CX-004 Favourite lifecycle historical preservation; affects privacy, support investigation and customer confusion on stale shortcuts |
| **Affected systems** | favourites module, Customer App Favourites section, discovery entity status sync (Domains 07–08) |
| **Blocking level** | Medium — blocks favourite invalidation UX and data lifecycle jobs |
| **Decision owner** | Product Owner + Backend lead |
| **Information required** | Privacy retention policy from Domain 03; discovery unpublish behaviour from Domain 08 |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-CX-010, FR-CX-011, FR-CX-012, FR-CX-013 |
| **Related scenarios** | SCN-CX-011, SCN-CX-012, SCN-CX-013 |

---

## OQ-CX-005 — Service-Template Routine Interval Guidance

| Field | Value |
|-------|-------|
| **ID** | OQ-CX-005 |
| **Question** | What platform service-template routine interval guidance may be suggested to Customers after completed services (default intervals per template category, whether multiple intervals are offered, how suggestions are labelled as non-binding), and what controls prevent template guidance from overriding an explicit customer-selected interval? |
| **Why it matters** | Template guidance informs routine creation without becoming mandatory scheduling; incorrect defaults drive spam or missed rebooking opportunities |
| **Affected systems** | routines module, service template catalogue (Domain 09), Customer App routine setup flow |
| **Blocking level** | Medium — blocks routine suggestion engine and copy |
| **Decision owner** | Product Owner |
| **Information required** | Domain 09 service-template taxonomy; category-specific turnaround norms; customer-control rules from beauty-routines model |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-CX-014, FR-CX-015 |
| **Related scenarios** | SCN-CX-014, SCN-CX-016 |

---

## OQ-CX-006 — Provider-Suggested Reminder Rules

| Field | Value |
|-------|-------|
| **ID** | OQ-CX-006 |
| **Question** | May a Provider Organisation suggest a routine interval or reminder to a Customer who has completed a service with them, what explicit customer consent is required before any provider-suggested interval is applied, how provider suggestions are displayed relative to customer preference and platform template guidance, and what audit trail proves consent? |
| **Why it matters** | Prevents provider-initiated marketing disguised as care reminders; enforces customer-controlled routine rule and provider marketing restriction |
| **Affected systems** | routines module, Provider App suggestion boundary (future), Customer App consent UX, notification preference module |
| **Blocking level** | High — blocks any provider-suggested reminder feature |
| **Decision owner** | Product Owner + Operations lead |
| **Information required** | Provider marketing restrictions from beauty-routines model; consent patterns from Domain 03; SCN-CX-017 negative-check requirements |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-CX-016, FR-CX-017 |
| **Related scenarios** | SCN-CX-017 |

---

## OQ-CX-007 — Optional Notification Default Preferences and Operational Reminder Controls

| Field | Value |
|-------|-------|
| **ID** | OQ-CX-007 |
| **Question** | What default opt-in or opt-out state applies at account creation for Optional Retention and Marketing notifications and for Time-sensitive Operational reminders (appointment reminders, expiring consultation proposals, expiring waitlist offers), which operational reminder types may be partially disabled while preserving legally or operationally required transactional notices, and how preference changes apply to already-scheduled reminders? |
| **Why it matters** | Balances customer control with missed-appointment risk; defines preference matrix for SM-CX-006 notification delivery |
| **Affected systems** | notification preference module, Customer App settings, reminder schedulers (Domains 09–10), routines module |
| **Blocking level** | High — blocks notification preference defaults and operational reminder suppression rules |
| **Decision owner** | Product Owner + Legal counsel |
| **Information required** | Transactional protection rules from notification-classification model; legal constraints on required notices from Domain 03 |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-CX-018, FR-CX-019, FR-CX-020 |
| **Related scenarios** | SCN-CX-019, SCN-CX-020 |

---

## OQ-CX-008 — Notification Channel Selection

| Field | Value |
|-------|-------|
| **ID** | OQ-CX-008 |
| **Question** | Which delivery channels (push, SMS, email, in-app inbox only) are enabled per notification category at launch, what channel priority order applies when multiple channels are enabled, what customer account states (unverified, no push token, no email) trigger fallback, and what integration boundary defers provider selection to Domain 05 without blocking product classification rules? |
| **Why it matters** | Channel selection is an integration decision but product must define category-to-channel mapping before Customer App and notification service implementation |
| **Affected systems** | notification module, Customer App push registration, SMS and email adapters (Domain 05), in-app inbox module |
| **Blocking level** | `BLOCKER` for outbound notification delivery implementation beyond in-app inbox |
| **Decision owner** | Product Owner + Backend lead + Platform Operations lead |
| **Information required** | Domain 05 adapter policy; Iran-market deliverability constraints; transactional versus retention channel requirements |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-CX-019, FR-CX-020 |
| **Related scenarios** | SCN-CX-018, SCN-CX-019, SCN-CX-021 |

---

## OQ-CX-009 — Notification Retry Policy

| Field | Value |
|-------|-------|
| **ID** | OQ-CX-009 |
| **Question** | When push, SMS or email delivery fails for a notification, what retry count, backoff interval, channel fallback sequence and maximum retry window apply per category, and when must the system stop retrying while preserving the inbox record and source event? |
| **Why it matters** | Prevents silent loss of high-value events while avoiding duplicate spam; pairs with delivery-failure principle in notification-classification model |
| **Affected systems** | notification delivery workers, SMS and email adapters, SM-CX-006 Notification lifecycle, in-app inbox module |
| **Blocking level** | High — blocks delivery worker configuration and failure monitoring |
| **Decision owner** | Backend lead + Product Owner |
| **Information required** | Approved channel capabilities (OQ-CX-008); category priority rules; operations alert thresholds |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-CX-019, FR-CX-020, FR-CX-023 |
| **Related scenarios** | SCN-CX-021 |

---

## OQ-CX-010 — Notification and Inbox Retention Period

| Field | Value |
|-------|-------|
| **ID** | OQ-CX-010 |
| **Question** | How long are notification source events, delivery logs and in-app inbox items retained online before archive or purge, do retention periods differ by category (transactional, operational, retention), and what customer-facing behaviour applies when linked booking, consultation or support context is older than the retention window? |
| **Why it matters** | Defines SM-CX-006 and SM-CX-007 historical preservation; under-retention destroys support evidence; over-retention may conflict with privacy erasure requests |
| **Affected systems** | in-app inbox module, notification archive jobs, data lifecycle policy (Domain 03), Customer App inbox history views |
| **Blocking level** | High — blocks inbox archive jobs and expired-item UX |
| **Decision owner** | Product Owner + Legal counsel + Backend lead |
| **Information required** | Privacy retention rules from Domain 03; complaint and support retention (OQ-CX-024); operations investigation needs |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-CX-021, FR-CX-022, FR-CX-023 |
| **Related scenarios** | SCN-CX-021, SCN-CX-022 |

---

## OQ-CX-011 — Inbox Read-State Rules

| Field | Value |
|-------|-------|
| **ID** | OQ-CX-011 |
| **Question** | What exact events transition an inbox item from Unread to Read and from Read to Actioned, whether opening a linked destination without opening the inbox row counts as Read, whether bulk mark-all-read is supported, and how read-state interacts with action-required flags when the linked entity expires? |
| **Why it matters** | Read state must remain separate from delivery state; incorrect rules misrepresent customer acknowledgement and skew unread-badge metrics |
| **Affected systems** | in-app inbox module, Customer App inbox UI, unread-badge aggregation |
| **Blocking level** | Medium — blocks inbox state machine implementation |
| **Decision owner** | Product Owner + Customer App lead |
| **Information required** | SM-CX-007 lifecycle; delivery versus read distinction from in-app-notification-inbox model |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-CX-021, FR-CX-023 |
| **Related scenarios** | SCN-CX-021, SCN-CX-022 |

---

## OQ-CX-012 — Inbox Grouping and Sorting Policy

| Field | Value |
|-------|-------|
| **ID** | OQ-CX-012 |
| **Question** | How are inbox items grouped (by date, by category, by action-required, by source booking) and sorted by default, whether grouping is customer-configurable in V1, how unread and action-required items are elevated, and whether related notifications for the same booking are collapsed into a thread-like group without becoming a chat channel? |
| **Why it matters** | Poor grouping hides urgent operational items; thread-like collapse must not violate no-chat inbox rule |
| **Affected systems** | Customer App inbox UI, inbox query API, notification deduplication rules |
| **Blocking level** | Medium — blocks inbox list UX and query design |
| **Decision owner** | Product Owner + Customer App lead |
| **Information required** | Notification volume estimates; category taxonomy; deduplication principles from notification-classification model |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-CX-021, FR-CX-022 |
| **Related scenarios** | SCN-CX-021, SCN-CX-022 |

---

## OQ-CX-013 — Review Submission Window

| Field | Value |
|-------|-------|
| **ID** | OQ-CX-013 |
| **Question** | How long after Attendance Status `Completed` may a Customer submit a verified Review, does the window differ by service category or booking value, what reminders are sent before expiry, and what state transition applies when the window closes without submission? |
| **Why it matters** | Defines SM-CX-008 Eligible state duration; too long increases fraud risk; too short reduces legitimate review volume |
| **Affected systems** | review eligibility module, Customer App review entry points, notification module, attendance module (Domain 10) |
| **Blocking level** | High — blocks review eligibility worker and expiry notifications |
| **Decision owner** | Product Owner + Operations lead |
| **Information required** | Attendance completion rules from Domain 10; fraud-risk tolerance; moderation capacity |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-CX-024, FR-CX-025 |
| **Related scenarios** | SCN-CX-023, SCN-CX-025 |

---

## OQ-CX-014 — Review Editing Window

| Field | Value |
|-------|-------|
| **ID** | OQ-CX-014 |
| **Question** | After a Review is Published, how long may the Customer edit rating, tags or public text, what fields are editable versus locked, what constitutes a material change requiring re-moderation, and how are prior versions preserved in audit history when the edit window closes? |
| **Why it matters** | Prevents bait-and-switch reviews while allowing correction of genuine errors; defines EditedWithHistory transition in SM-CX-008 |
| **Affected systems** | review module, moderation queue, public review display, audit log |
| **Blocking level** | High — blocks post-publication edit UX and version history |
| **Decision owner** | Product Owner + Operations lead |
| **Information required** | Moderation policy (OQ-CX-016); public text policy (OQ-CX-017); legal defamation and consumer-protection guidance |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-CX-025, FR-CX-026 |
| **Related scenarios** | SCN-CX-025, SCN-CX-026 |

---

## OQ-CX-015 — Review Publication Timing

| Field | Value |
|-------|-------|
| **ID** | OQ-CX-015 |
| **Question** | Are Reviews published immediately on customer submission, only after automated checks pass, only after human moderation approval, or under a hybrid model; what maximum queue time applies before interim customer-visible status is shown; and how does publication timing differ for first-time reviewers versus established accounts? |
| **Why it matters** | Controls SM-CX-008 Submitted to Published transition; affects provider trust, fraud exposure and operations staffing |
| **Affected systems** | review module, moderation queue, public discovery surfaces (Domain 08), Provider profile display |
| **Blocking level** | High — blocks review publication pipeline |
| **Decision owner** | Product Owner + Operations lead |
| **Information required** | Moderation policy (OQ-CX-016); fraud detection rules (OQ-CX-019); operations moderation capacity |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-CX-025, FR-CX-026 |
| **Related scenarios** | SCN-CX-025, SCN-CX-027 |

---

## OQ-CX-016 — Review Moderation Policy

| Field | Value |
|-------|-------|
| **ID** | OQ-CX-016 |
| **Question** | What content, conduct and context rules cause a Review to be rejected, flagged for human review or published with redaction, who may perform moderation (automated rules only, Operations only, or hybrid), what provider dispute rights exist in V1, and what customer notification is sent on rejection versus publication? |
| **Why it matters** | Defines authoritative moderation standard referenced by publication timing and fraud controls; prevents inconsistent public display |
| **Affected systems** | moderation module, Operations Console, review module, Customer App review status |
| **Blocking level** | `BLOCKER` for public review go-live beyond minimal automated checks |
| **Decision owner** | Product Owner + Operations lead + Legal counsel |
| **Information required** | Trust and safety policy draft; coerced-review indicators (OQ-CX-019); complaint versus review separation rules |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-CX-025, FR-CX-026, FR-CX-027 |
| **Related scenarios** | SCN-CX-025, SCN-CX-027 |

---

## OQ-CX-017 — Public Review Text Policy

| Field | Value |
|-------|-------|
| **ID** | OQ-CX-017 |
| **Question** | What minimum and maximum length, language, profanity, personal-data, defamation and promotional-content rules apply to optional public written review text, whether structured tags alone may be submitted without text, and what redaction or rejection message the Customer receives when text violates policy? |
| **Why it matters** | Protects providers and customers from harmful or non-compliant public content; defines acceptable Published review body |
| **Affected systems** | review submission validation, moderation module, public review display |
| **Blocking level** | High — blocks review text validation and moderation rule engine |
| **Decision owner** | Product Owner + Legal counsel + Operations lead |
| **Information required** | Moderation policy (OQ-CX-016); privacy rules from Domain 03; locale and language support plan |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-CX-025, FR-CX-026 |
| **Related scenarios** | SCN-CX-025 |

---

## OQ-CX-018 — Professional-Level Public Rating Visibility Threshold

| Field | Value |
|-------|-------|
| **ID** | OQ-CX-018 |
| **Question** | What minimum published review count, time window and statistical confidence rules must be satisfied before a Professional-level public aggregate rating is displayed, how suppressed low-volume professionals are presented on public profiles, and what fraud or coercion signals reset or delay threshold activation? |
| **Why it matters** | V1 retains professional review data but public pro rating is optional; premature display creates low-volume unfairness (RISK-CX-012) |
| **Affected systems** | review aggregation module, Provider and Professional public profiles (Domain 08), moderation and fraud signals |
| **Blocking level** | Medium — blocks professional-level public rating feature activation |
| **Decision owner** | Product Owner + Operations lead |
| **Information required** | Fraud detection policy (OQ-CX-019); public display rules from verified-review model; provider fairness benchmarks |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-CX-026 |
| **Related scenarios** | SCN-CX-025, SCN-CX-027 |

---

## OQ-CX-019 — Review Fraud Detection Policy

| Field | Value |
|-------|-------|
| **ID** | OQ-CX-019 |
| **Question** | What automated and manual signals identify review fraud, coercion, incentive abuse, duplicate-account review rings and provider self-review attempts (IP/device patterns, completion timing anomalies, identical text clusters, provider-staff linkage), and what enforcement actions apply (reject, quarantine, account restriction, escalation to Operations) before publication? |
| **Why it matters** | Protects review integrity; coerced or fraudulent reviews destroy marketplace trust |
| **Affected systems** | review module, fraud detection service, moderation queue, identity module (Domain 07), Operations Console |
| **Blocking level** | High — blocks fraud checks on review submission pipeline |
| **Decision owner** | Product Owner + Operations lead + Backend lead |
| **Information required** | Moderation policy (OQ-CX-016); one-review-per-booking rule; identity deduplication from Domain 07 |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-CX-024, FR-CX-025, FR-CX-026 |
| **Related scenarios** | SCN-CX-023, SCN-CX-024, SCN-CX-026 |

---

## OQ-CX-020 — Complaint Evidence Type and Size Limits

| Field | Value |
|-------|-------|
| **ID** | OQ-CX-020 |
| **Question** | What evidence types may a Customer attach to a Complaint in V1 (structured text only, limited images, referenced booking or payment identifiers), per-type size and count limits, prohibited content (private third-party data, consultation media direct upload), virus scanning requirements, and what evidence subsets are visible to Provider versus Operations? |
| **Why it matters** | Balances dispute resolution quality with privacy, storage cost and unnecessary provider exposure to sensitive material |
| **Affected systems** | complaint module, media upload boundary (Domain 03), Provider App complaint view, Operations Console |
| **Blocking level** | High — blocks complaint submission validation and evidence access matrix |
| **Decision owner** | Product Owner + Operations lead + Legal counsel |
| **Information required** | Evidence handling table from complaint model; consultation media rules from Domain 09; payment dispute evidence from Domain 11 |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-CX-028, FR-CX-029, FR-CX-030 |
| **Related scenarios** | SCN-CX-028, SCN-CX-029, SCN-CX-030 |

---

## OQ-CX-021 — Complaint Response Deadline

| Field | Value |
|-------|-------|
| **ID** | OQ-CX-021 |
| **Question** | What service-level response deadlines apply from Complaint Submitted to first Operations acknowledgement, to Provider information request, and to Resolved state, do deadlines differ by complaint category (payment, conduct, hygiene), and what customer-visible messaging applies when a deadline is missed? |
| **Why it matters** | Sets customer expectations and Operations staffing; defines SM-CX-009 Under Review and Awaiting states timing |
| **Affected systems** | complaint module, Operations Console, Customer App case status, notification module |
| **Blocking level** | High — blocks SLA timers and escalation triggers |
| **Decision owner** | Product Owner + Operations lead |
| **Information required** | Support staffing model; escalation process (OQ-CX-022); category taxonomy from complaint model |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-CX-028, FR-CX-031, FR-CX-032 |
| **Related scenarios** | SCN-CX-028, SCN-CX-031 |

---

## OQ-CX-022 — Complaint Escalation Process

| Field | Value |
|-------|-------|
| **ID** | OQ-CX-022 |
| **Question** | What conditions escalate a Complaint from standard Operations handling to senior review, legal review, payment-dispute linkage (Domain 11), or provider-account review, who is notified at each escalation tier, and what case data must be attached before escalation is permitted? |
| **Why it matters** | Prevents premature provider sanctions and ensures payment or safety issues reach authorised reviewers |
| **Affected systems** | complaint module, Operations Console, payment dispute module (Domain 11), internal escalation notification |
| **Blocking level** | High — blocks escalation workflow and role routing |
| **Decision owner** | Operations lead + Product Owner |
| **Information required** | Response deadlines (OQ-CX-021); no-auto-suspension rule; finance dispute process from Domain 11 |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-CX-031, FR-CX-032, FR-CX-033 |
| **Related scenarios** | SCN-CX-028, SCN-CX-032, SCN-CX-033 |

---

## OQ-CX-023 — Complaint Appeal Process

| Field | Value |
|-------|-------|
| **ID** | OQ-CX-023 |
| **Question** | May a Customer or Provider appeal a Resolved or Closed Complaint outcome, within what time window, what new evidence may be submitted on appeal, which role adjudicates appeals distinct from the original resolver, and what outcomes are permitted without reopening public review content? |
| **Why it matters** | Provides fair redress without converting complaints into public disputes or automatic rating changes |
| **Affected systems** | complaint module, Operations Console, audit log, Customer App case history |
| **Blocking level** | Medium — blocks appeal submission UX and secondary review workflow |
| **Decision owner** | Operations lead + Product Owner + Legal counsel |
| **Information required** | Resolution outcome boundaries from complaint model; review moderation separation (FR-CX-027); retention policy (OQ-CX-024) |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-CX-031, FR-CX-032, FR-CX-033 |
| **Related scenarios** | SCN-CX-031, SCN-CX-033 |

---

## OQ-CX-024 — Internal Note and Complaint Record Retention Policy

| Field | Value |
|-------|-------|
| **ID** | OQ-CX-024 |
| **Question** | How long are Complaint cases, customer and provider submissions, Operations internal notes, moderation cross-references and resolution outcomes retained online and in archive, what legal hold or erasure exceptions apply under customer data-subject requests, and when may internal notes be purged while preserving case outcome audit trail? |
| **Why it matters** | Defines SM-CX-009 historical preservation; required for support traceability (RISK-CX-019) and privacy compliance |
| **Affected systems** | complaint module, Operations Console, audit log, data lifecycle jobs (Domain 03) |
| **Blocking level** | High — blocks complaint archive jobs and erasure workflow |
| **Decision owner** | Legal counsel + Operations lead + Backend lead |
| **Information required** | Privacy policy from Domain 03; inbox retention (OQ-CX-010); finance audit retention from Domain 11 |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-CX-028, FR-CX-031, FR-CX-032 |
| **Related scenarios** | SCN-CX-028, SCN-CX-031 |

---

## OQ-CX-025 — Customer Support Service-Level Expectations

| Field | Value |
|-------|-------|
| **ID** | OQ-CX-025 |
| **Question** | What customer-facing service-level expectations apply to support-case updates surfaced in Active Requests (maximum time before Update Available after Operations action, notification cadence for Awaiting Customer states, when Acknowledged clears the active badge), and how do these SLAs align with complaint response deadlines (OQ-CX-021) and payment-dispute updates from Domain 11? |
| **Why it matters** | Defines SM-CX-010 Support Case Update lifecycle customer visibility; inconsistent SLAs confuse Active Requests |
| **Affected systems** | support-case update module, Active Requests aggregation, notification module, payment dispute customer visibility (Domain 11) |
| **Blocking level** | Medium — blocks support-update notification scheduling and active-badge rules |
| **Decision owner** | Product Owner + Operations lead |
| **Information required** | Complaint response deadlines (OQ-CX-021); payment dispute customer communications from Domain 11; active-action rules (OQ-CX-001) |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-CX-002, FR-CX-028, FR-CX-031 |
| **Related scenarios** | SCN-CX-006, SCN-CX-028, SCN-CX-031 |

---

## OQ-CX-026 — Future Provider Review Response Policy

| Field | Value |
|-------|-------|
| **ID** | OQ-CX-026 |
| **Question** | When Provider public review reply is enabled beyond V1 `OUT_OF_SCOPE`, what reply eligibility, moderation, edit, dispute and publication rules apply, how provider responses are labelled relative to verified customer reviews, and what prevents reply from becoming unrestricted public argument or marketing? |
| **Why it matters** | V1 explicitly excludes provider public reply; future activation requires predefined trust boundaries to avoid rushed implementation |
| **Affected systems** | review module, Provider App public response boundary, moderation module, public profile display (Domain 08) |
| **Blocking level** | `BLOCKER` for provider public review reply feature activation |
| **Decision owner** | Product Owner + Operations lead + Legal counsel |
| **Information required** | V1 review model; moderation policy (OQ-CX-016); complaint versus review separation |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-CX-026 |
| **Related scenarios** | SCN-CX-027 |

---

## OQ-CX-027 — Future Saved-Search and Favourite Availability Notification Policy

| Field | Value |
|-------|-------|
| **ID** | OQ-CX-027 |
| **Question** | When saved-search alerts and favourite-availability notifications are enabled beyond V1 `FUTURE_PHASE`, what opt-in consent, frequency caps, category classification (retention versus operational), deduplication with routine reminders and geographic relevance rules apply before a customer receives an alert? |
| **Why it matters** | Favourite and saved-search features can become spam or disguised paid ranking without explicit policy |
| **Affected systems** | favourites module, discovery saved-search (Domain 08), notification preference module, retention notification scheduler |
| **Blocking level** | `BLOCKER` for favourite-availability and saved-search notification features |
| **Decision owner** | Product Owner |
| **Information required** | Favourites model V1 boundaries; notification classification rules; paid ranking prohibition (RISK-CX-022) |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-CX-013, FR-CX-018, FR-CX-019 |
| **Related scenarios** | SCN-CX-011, SCN-CX-020 |

---

## OQ-CX-028 — Future Loyalty, Referral and Promotion Integration Rules

| Field | Value |
|-------|-------|
| **ID** | OQ-CX-028 |
| **Question** | When loyalty, referral and promotion capabilities integrate from the future Growth domain, what rules prevent retention notifications, routines, favourites and My Beauty surfaces from mixing undisclosed promotional content with transactional messages, how promotional eligibility is disclosed, and what finance boundaries from Domain 11 must remain isolated from promotional credit? |
| **Why it matters** | Growth features can corrupt trust boundaries and financial concept separation if integrated without explicit rules |
| **Affected systems** | notification module, My Beauty sections, Booking Credit boundary (Domain 11), future Growth domain integration points |
| **Blocking level** | `BLOCKER` for loyalty, referral or promotion features in customer experience surfaces |
| **Decision owner** | Product Owner + Finance lead + Legal counsel |
| **Information required** | Customer trust boundaries document; no marketing bundling rule; Domain 11 financial concept separation |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-CX-018, FR-CX-019, FR-CX-020 |
| **Related scenarios** | SCN-CX-020 |

---
