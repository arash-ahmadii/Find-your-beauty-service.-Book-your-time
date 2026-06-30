# Notification Classification, Delivery and Preference Model

**Status:** `DECIDED`  
**Related:** [in-app-notification-inbox-model.md](in-app-notification-inbox-model.md)

## Notification Categories

| Category | Purpose | Preference control |
|----------|---------|-------------------|
| **Transactional** | Booking, consultation, payment, support facts | Cannot disable core transactional — `ASSUMPTION` |
| **Time-sensitive Operational** | Reminders, expiring actions | Partial control — OQ-CX-007 |
| **Optional Retention and Marketing** | Routines, rebook, future alerts | Full customer control — `DECIDED` |

## Transactional Notifications (Examples)

Booking confirmed, cancelled, rescheduled; provider booking change; consultation submitted/response; payment-status update; support-case update — `DECIDED`.

## Time-Sensitive Operational (Examples)

Appointment reminder; consultation proposal expiring; Waitlist Offer expiring; customer action required — `DECIDED`.

## Optional Retention and Marketing (Examples)

Routine reminder; rebook reminder; future favourite availability; future saved-search alert — `DECIDED`.

## Classification Matrix

| Event | Category | Marketing bundle allowed |
|-------|----------|--------------------------|
| Booking confirmed | Transactional | No |
| Appointment reminder | Operational | No |
| Routine reminder | Retention | No transactional bundle |
| Promotional campaign | Retention | Separate only |

## No Marketing Bundling Rule

Transactional notifications must never be bundled with marketing, upsell or promotional content — `DECIDED`.

## Notification Structure Requirements

Every notification must have: source event, category, recipient, reason, delivery destination, customer action/destination where applicable — `DECIDED`.

## Delivery Channel Abstraction

Push, SMS, email are integration decisions — `OPEN_DECISION` OQ-CX-008. Product defines category and content rules; not provider selection in this pass.

## Delivery Failure Principle

Delivery failure must not erase underlying product event — `DECIDED`. High-value transactional events visible in In-app Inbox even if push/SMS/email fails — `DECIDED`.

## Source-Event to Notification Mapping (Sample)

| Source event | Category | Inbox required |
|--------------|----------|----------------|
| Booking confirmed | Transactional | Yes |
| Consultation proposal | Transactional/Operational | Yes |
| Waitlist offer | Operational | Yes |
| Routine due | Retention | If enabled |
| Payment recorded — Domain 11 | Transactional | Yes |

## Preference Control Matrix

| Category | Customer can disable |
|----------|---------------------|
| Transactional core | No — ASSUMPTION |
| Operational reminders | Partial — OQ-CX-007 |
| Retention/marketing | Yes |

## Notification Failure and Recovery Table

| Failure | System behaviour |
|---------|------------------|
| Push fails | Inbox item created |
| SMS fails | Inbox + retry policy — OQ-CX-009 |
| Email fails | Inbox + retry policy |
| All channels fail | Inbox still shows event |

## Prohibited Notification Behaviours

1. Marketing inside booking confirmation
2. Treating delivery as payment acknowledgement
3. Treating delivery as customer acknowledgement of dispute resolution
4. Provider-initiated bulk marketing without consent
5. Undisclosed paid content in retention notifications

## Related Requirements

- [FR-CX-018](functional-requirements-catalog.md#fr-cx-018--notification-preference-control) through [FR-CX-020](functional-requirements-catalog.md#fr-cx-020--transactional-notification-protection)
- [SM-CX-006](customer-experience-state-atlas.md#sm-cx-006--notification-lifecycle)
