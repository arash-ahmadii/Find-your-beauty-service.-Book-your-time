# Background Jobs and Eventing

**Status:** `DECIDED`  
**Related ADRs:** [ADR-007](../00-governance/decision-register.md#adr-007--redis-for-cache-and-queue-infrastructure), [ADR-011](../00-governance/decision-register.md#adr-011--separate-api-and-background-worker-runtime)  
**Related:** [Backend Architecture Baseline](backend-architecture-baseline.md) | [Environment and Deployment Baseline](../04-infrastructure-and-operations/environment-and-deployment-baseline.md)

## Worker Separation from API Runtime

| Rule | Detail |
|------|--------|
| Prohibition | No ad hoc cron logic inside web/API processes |
| Enqueueing | API enqueues jobs to BullMQ; Worker consumes |
| Deployment | Separate Docker container/process for Worker |
| Scaling | Worker scaled independently of API when needed |
| Health | Worker exposes health check; queue depth monitored |

## Queue Naming Principles

| Pattern | Example |
|---------|---------|
| `{domain}.{action}` | `bookings.hold-expiry` |
| Retry queues | Managed by BullMQ retry config, not separate queue per retry |
| Dead-letter | `{domain}.{action}.failed` or BullMQ failed set |
| Priority queues | Separate queue per priority tier where needed |

Queue names are stable; renaming requires migration plan.

## Dead-Letter and Failed Job Handling

| Rule | Detail |
|------|--------|
| Max retries | Configured per job category |
| Failed job storage | BullMQ failed job retention |
| Alerting | Failed job count threshold triggers operations alert |
| Manual replay | Operations tooling for safe replay with idempotency |
| Non-retryable failures | Marked explicitly; moved to dead-letter immediately |

## Observability Expectations

| Signal | Requirement |
|--------|-------------|
| Queue depth | Monitored per queue |
| Job duration | Logged with job ID and correlation ID |
| Failure rate | Alerted on threshold |
| Worker health | Health check endpoint |

Monitoring provider: `OPEN_DECISION` ([OQ-TECH-017](../00-governance/open-questions.md#oq-tech-017--application-and-infrastructure-monitoring)).

---

## Job Categories

### booking.hold-expiry

| Attribute | Value |
|-----------|-------|
| **Triggering event** | Booking hold created without confirmation within timeout |
| **Job owner** | bookings module |
| **Retry expectations** | Retry up to 3 times with backoff |
| **Idempotency expectations** | Must be idempotent; expired hold is no-op on replay |
| **Failure visibility** | Log + metric; alert if hold inventory diverges |
| **User impact if delayed** | Slot remains unavailable longer than intended |
| **Priority** | High |
| **Status** | `DECIDED` |

### bookings.appointment-reminder

| Attribute | Value |
|-----------|-------|
| **Triggering event** | Scheduled time before confirmed appointment |
| **Job owner** | bookings module → notifications module |
| **Retry expectations** | Retry delivery via notifications retries |
| **Idempotency expectations** | One reminder per booking per reminder window |
| **Failure visibility** | Notification delivery status |
| **User impact if delayed** | Customer/provider misses reminder |
| **Priority** | Medium |
| **Status** | `DECIDED` |

### customers.beauty-routine-reminder

| Attribute | Value |
|-----------|-------|
| **Triggering event** | Scheduled based on customer routine preferences |
| **Job owner** | customers module → notifications module |
| **Retry expectations** | Standard notification retry |
| **Idempotency expectations** | One reminder per routine period |
| **Failure visibility** | Notification delivery status |
| **User impact if delayed** | Missed marketing/engagement reminder |
| **Priority** | Low |
| **Status** | `ASSUMPTION` — depends on product feature confirmation |

### reviews.review-reminder

| Attribute | Value |
|-----------|-------|
| **Triggering event** | Configurable period after completed appointment |
| **Job owner** | reviews module → notifications module |
| **Retry expectations** | Standard notification retry |
| **Idempotency expectations** | One reminder per completed booking |
| **Failure visibility** | Notification delivery status |
| **User impact if delayed** | Lower review collection rate |
| **Priority** | Low |
| **Status** | `DECIDED` |

### notifications.retry

| Attribute | Value |
|-----------|-------|
| **Triggering event** | Failed push, SMS, or email delivery |
| **Job owner** | notifications module |
| **Retry expectations** | Exponential backoff; max attempts per channel policy |
| **Idempotency expectations** | Deduplication by notification ID |
| **Failure visibility** | Failed after max retries → dead-letter + alert |
| **User impact if delayed** | User does not receive notification |
| **Priority** | Medium |
| **Status** | `DECIDED` |

### notifications.sms-retry

| Attribute | Value |
|-----------|-------|
| **Triggering event** | Failed SMS delivery (including OTP follow-up where applicable) |
| **Job owner** | notifications module |
| **Retry expectations** | Limited retries; OTP may have shorter window |
| **Idempotency expectations** | Provider message ID deduplication |
| **Failure visibility** | Alert on OTP delivery failure rate |
| **User impact if delayed** | User cannot authenticate or misses critical message |
| **Priority** | High |
| **Status** | `DECIDED` |

### notifications.email-retry

| Attribute | Value |
|-----------|-------|
| **Triggering event** | Failed email delivery |
| **Job owner** | notifications module |
| **Retry expectations** | Standard exponential backoff |
| **Idempotency expectations** | Message ID deduplication |
| **Failure visibility** | Dead-letter after max retries |
| **User impact if delayed** | User misses email notification |
| **Priority** | Medium |
| **Status** | `DECIDED` |

### media.processing

| Attribute | Value |
|-----------|-------|
| **Triggering event** | Media upload completed |
| **Job owner** | media module |
| **Retry expectations** | Retry on transient storage errors |
| **Idempotency expectations** | Processing keyed by media ID |
| **Failure visibility** | Upload status remains pending; alert on backlog |
| **User impact if delayed** | Media not visible until processed |
| **Priority** | Medium |
| **Status** | `DECIDED` |

### provider-verification.follow-up

| Attribute | Value |
|-----------|-------|
| **Triggering event** | Verification submission incomplete or pending review beyond SLA |
| **Job owner** | provider-verification module |
| **Retry expectations** | Scheduled re-check; not error retry |
| **Idempotency expectations** | One follow-up per submission per period |
| **Failure visibility** | Operations dashboard |
| **User impact if delayed** | Provider waits longer for approval |
| **Priority** | Medium |
| **Status** | `DECIDED` |

### availability.empty-slot-campaign

| Attribute | Value |
|-----------|-------|
| **Triggering event** | Empty slots detected in provider schedule |
| **Job owner** | availability module → notifications module |
| **Retry expectations** | Standard notification retry |
| **Idempotency expectations** | Campaign batch ID deduplication |
| **Failure visibility** | Campaign delivery metrics |
| **User impact if delayed** | Reduced fill rate for empty slots |
| **Priority** | Low |
| **Status** | `ASSUMPTION` — depends on product feature confirmation |

### finance.scheduled-report

| Attribute | Value |
|-----------|-------|
| **Triggering event** | Scheduled cron (daily/weekly/monthly) |
| **Job owner** | finance module |
| **Retry expectations** | Retry on transient failure |
| **Idempotency expectations** | Report run ID |
| **Failure visibility** | Alert finance operations |
| **User impact if delayed** | Internal reporting delayed |
| **Priority** | Medium |
| **Status** | `DECIDED` |

### operations.scheduled-report

| Attribute | Value |
|-----------|-------|
| **Triggering event** | Scheduled cron |
| **Job owner** | operations module |
| **Retry expectations** | Retry on transient failure |
| **Idempotency expectations** | Report run ID |
| **Failure visibility** | Alert operations team |
| **User impact if delayed** | Internal visibility delayed |
| **Priority** | Low |
| **Status** | `DECIDED` |

### maintenance.cleanup-retention

| Attribute | Value |
|-----------|-------|
| **Triggering event** | Scheduled cron |
| **Job owner** | Cross-cutting; orchestrated by owning modules |
| **Retry expectations** | Retry on transient DB/storage errors |
| **Idempotency expectations** | Batch cursor-based; safe to resume |
| **Failure visibility** | Alert on cleanup failure |
| **User impact if delayed** | Data retained longer than policy (once policy decided) |
| **Priority** | Medium |
| **Status** | `OPEN_DECISION` — retention policy required ([OQ-TECH-019](../00-governance/open-questions.md#oq-tech-019--platform-wide-data-retention-periods)) |

### audit.integrity-check

| Attribute | Value |
|-----------|-------|
| **Triggering event** | Scheduled cron |
| **Job owner** | audit module |
| **Retry expectations** | Retry on transient failure |
| **Idempotency expectations** | Check run ID |
| **Failure visibility** | Alert security/operations immediately |
| **User impact if delayed** | Audit gap detection delayed |
| **Priority** | High |
| **Status** | `DECIDED` |

### payments.callback-reconciliation

| Attribute | Value |
|-----------|-------|
| **Triggering event** | Payment webhook received or reconciliation schedule |
| **Job owner** | payments module |
| **Retry expectations** | Retry on transient errors |
| **Idempotency expectations** | Payment provider transaction ID |
| **Failure visibility** | Alert on unreconciled payments |
| **User impact if delayed** | Credit not applied; booking payment state stale |
| **Priority** | High |
| **Status** | `DECIDED` |

---

## Eventing vs Job Enqueueing

| Pattern | Use When |
|---------|----------|
| Domain event → job | Side effect can be eventual (notification, index update) |
| Synchronous transaction | Invariant must hold immediately (booking slot lock) |
| Outbox pattern | `ASSUMPTION` — recommended for reliable event delivery; confirm at implementation |

## Related Risks

- [RISK-TECH-009](../06-technical-risks-and-readiness/technical-risk-register.md#risk-tech-009--notification-delivery-failures) — Notification failures
- [RISK-TECH-008](../06-technical-risks-and-readiness/technical-risk-register.md#risk-tech-008--sms-delivery-failures) — SMS failures
- [RISK-TECH-002](../06-technical-risks-and-readiness/technical-risk-register.md#risk-tech-002--server-capacity-limits) — Worker resource usage on constrained server
