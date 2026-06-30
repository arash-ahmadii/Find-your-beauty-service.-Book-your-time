# Background Jobs, Expiry, Reminders and Asynchronous Processing Model

**Status:** `DECIDED`  
**Job category count:** 12

## Background Job Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Pending: Outbox committed
    Pending --> Processing: Worker claims
    Processing --> Completed: Success
    Processing --> Retry: Failure retryable
    Retry --> Processing: Backoff
    Processing --> DeadLetter: Max retries OQ
```

## Source-Event to Job Mapping

| Job ID | Category | Source |
|--------|----------|--------|
| JOB-ENG-001 | Notification Delivery | Outbox notification.requested |
| JOB-ENG-002 | Appointment Reminder | Scheduled from Booking |
| JOB-ENG-003 | Routine Reminder | Beauty Routine schedule |
| JOB-ENG-004 | Consultation Expiry | consultation.expired |
| JOB-ENG-005 | Waitlist Offer Expiry | waitlist.offer_expired |
| JOB-ENG-006 | Booking Credit Expiry | FUTURE_PHASE ledger rules |
| JOB-ENG-007 | Case Escalation Reminder | Case SLA |
| JOB-ENG-008 | Provider Readiness Follow-up | Setup state |
| JOB-ENG-009 | Moderation Follow-up | media.moderation_required |
| JOB-ENG-010 | Media Processing | media.upload_completed |
| JOB-ENG-011 | Outbox Dispatch | All committed outbox rows |
| JOB-ENG-012 | Audit Projection | Reconciliation tasks |

## Prohibited Asynchronous Processing Behaviours

1. Job before source transaction commit
2. Client direct BullMQ access
3. Notification failure rolling back booking
4. Non-idempotent worker side effects

