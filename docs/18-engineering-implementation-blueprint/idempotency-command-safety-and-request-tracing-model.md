# Idempotency, Command Safety and Request Tracing Model

**Status:** `DECIDED` (requirement); key format `OPEN_DECISION`

## Idempotency-Required Commands

Booking creation, confirmation, consultation submit/accept, Waitlist accept, payment record, Review, Complaint, Safety Report, role invitation, high-risk internal actions — `DECIDED`.

## Command Idempotency Matrix

| Command | Scope key includes | Duplicate behaviour |
|---------|-------------------|-------------------|
| Booking confirm | Account + operation + idempotency key | Return original outcome |
| Review submit | Account + booking + key | Reject duplicate |
| Complaint submit | Account + key | Return original |

## Request Tracing

- `correlation_id` and `request_trace_id` propagated API → audit → outbox — `DECIDED`
- Exact header names — `OPEN_DECISION` OQ-ENG-005

## Prohibited Command-Retry Behaviours

1. New idempotency key on intentional retry of same intent
2. Duplicate booking on network replay
3. Worker handler without deduplication key

