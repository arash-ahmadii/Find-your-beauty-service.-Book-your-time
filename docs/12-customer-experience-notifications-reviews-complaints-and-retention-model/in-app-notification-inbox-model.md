# In-app Notification Inbox Model

**Status:** `DECIDED`  
**Related:** [notification-classification-delivery-and-preference-model.md](notification-classification-delivery-and-preference-model.md)

## Inbox Purpose

Durable customer-visible record of relevant notifications — V1 product scope — `DECIDED`.

## Notification Item Structure (Product Level)

| Element | Required |
|---------|----------|
| Source event reference | Yes |
| Category | Yes |
| Title/summary — customer language | Yes |
| Timestamp | Yes |
| Context link | Where valid |
| Read state | Yes |
| Delivery state | Separate from read |
| Action required flag | When applicable |

## Context Link Rules

Link to valid product context: Booking, Consultation, Waitlist Offer, payment/credit status, review entry, routine/rebook flow, support case — `DECIDED`.

## Read-State Versus Delivery-State

| Concept | Meaning |
|---------|---------|
| Delivery state | Push/SMS/email sent/failed |
| Read state | Customer opened inbox item |

Separate concepts — `DECIDED`. Delivery ≠ acknowledgement.

## Inbox Item Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Unread
    Unread --> Read: customer opens
    Read --> Actioned: customer completes linked action
    Unread --> Expired: linked context expired
    Read --> Expired
    Expired --> Archived: retention policy
    Archived --> [*]
```

Retention, grouping, sorting: `OPEN_DECISION` — OQ-CX-010, OQ-CX-011, OQ-CX-012.

## Inbox-State Matrix

| Item state | Action link | Display |
|------------|-------------|---------|
| Unread, valid context | Active | Prominent |
| Read, valid context | Active | Normal |
| Expired context | Disabled with message | Historical |
| Archived | Read-only | History |

## Expired-Action Handling

| Linked entity | Inbox behaviour |
|---------------|-----------------|
| Expired waitlist offer | Show expired; no book action |
| Past appointment reminder | Informational only |
| Resolved support case | Link to case summary |

## Privacy and No-Chat Rule

No internal operational notes. Inbox must not become free chat channel — `DECIDED`.

## Invalid Inbox Behaviours

1. Internal staff notes in customer inbox body
2. Reply thread to provider via inbox
3. Marketing-only item without category label
4. Missing link for action-required transactional item

## Related Requirements

- [FR-CX-021](functional-requirements-catalog.md#fr-cx-021--in-app-notification-inbox)
- [FR-CX-022](functional-requirements-catalog.md#fr-cx-022--inbox-action-linking)
- [FR-CX-023](functional-requirements-catalog.md#fr-cx-023--delivery-read-state-separation)
- [SM-CX-007](customer-experience-state-atlas.md#sm-cx-007--in-app-inbox-item-lifecycle)
