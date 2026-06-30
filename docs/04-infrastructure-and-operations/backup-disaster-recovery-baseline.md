# Backup and Disaster Recovery Baseline

**Status:** `DECIDED` (policy direction); RPO/RTO `OPEN_DECISION`  
**Related ADRs:** [ADR-022](../00-governance/decision-register.md#adr-022--backup-and-restore-baseline)  
**Related:** [Environment and Deployment Baseline](environment-and-deployment-baseline.md) | [Data and Storage Baseline](../01-technical-foundation/data-and-storage-baseline.md)

## Critical Statement

**Backup is incomplete until restore testing has been performed and verified.** An untested backup is a `RISK`, not a recovery capability.

---

## Database Backup Policy

| Requirement | Status |
|-------------|--------|
| Encrypted daily database backups | `DECIDED` |
| Offsite backup storage (separate from primary server) | `DECIDED` |
| Point-in-time recovery (PITR) planning | `DECIDED` |
| Backup retention period | `OPEN_DECISION` at implementation |
| Backup monitoring and failure alerting | `DECIDED` |
| Backup access restricted and audited | `DECIDED` |

### PITR Direction

- WAL archiving or equivalent continuous backup mechanism
- Target recovery granularity: `OPEN_DECISION` (RPO — see below)
- PITR tested as part of monthly restore tests

## Object Storage Backup Policy

| Requirement | Status |
|-------------|--------|
| Separate backup policy from database | `DECIDED` |
| Versioning or cross-region replication | `OPEN_DECISION` — depends on provider ([OQ-TECH-013](../00-governance/open-questions.md#oq-tech-013--s3-compatible-object-storage-provider)) |
| Verification documents and consultation media included | `DECIDED` |
| Public portfolio media included | `DECIDED` |
| Restore procedure documented | Required before production |

## Secret Backup Policy

| Requirement | Status |
|-------------|--------|
| Secrets not backed up in database dumps | `DECIDED` |
| Secret manager or secure vault backup | `DECIDED` |
| Recovery procedure for secret loss | Documented at implementation |
| Secrets never in Git | `DECIDED` |

## Offsite Backup Requirement

| Requirement | Status |
|-------------|--------|
| Backups stored off primary server | `DECIDED` |
| Offsite location physically/logically separate | `DECIDED` |
| Offsite access credentials distinct from production | `DECIDED` |
| Offsite provider selection | `OPEN_DECISION` |

## Restore Test Policy

| Requirement | Status |
|-------------|--------|
| Monthly restore tests | `DECIDED` |
| Restore to isolated environment (not production) | `DECIDED` |
| Verify data integrity after restore | `DECIDED` |
| Document restore duration | `DECIDED` |
| Test failure triggers `RISK` escalation | `DECIDED` |

See [RISK-TECH-011](../06-technical-risks-and-readiness/technical-risk-register.md#risk-tech-011--data-loss-without-restore-tests).

## Recovery Objectives

| Objective | Status | Notes |
|-----------|--------|-------|
| Recovery Point Objective (RPO) | `OPEN_DECISION` | Maximum acceptable data loss window |
| Recovery Time Objective (RTO) | `OPEN_DECISION` | Maximum acceptable downtime |
| Tiered objectives by severity | `OPEN_DECISION` | Booking/payment data may require tighter RPO than analytics |

RPO and RTO require product and operations input before production launch.

## Incident Severity Categories

| Severity | Definition | Example |
|----------|------------|---------|
| Critical (SEV-1) | Complete service outage or active data breach | Database unrecoverable, public exposure of consultation media |
| High (SEV-2) | Major feature unavailable or partial data integrity issue | Booking creation down, payment reconciliation failure |
| Medium (SEV-3) | Degraded service or non-critical feature failure | Search slow, notification delays |
| Low (SEV-4) | Minor issue with workaround | Non-critical report delay |

Response time targets: `OPEN_DECISION` at operations documentation phase.

## Disaster Recovery Playbook Outline

### Phase 1 — Detection and Assessment

1. Confirm incident via monitoring alert or report
2. Classify severity (SEV-1 through SEV-4)
3. Assign incident lead
4. Determine scope: data loss, service outage, security breach

### Phase 2 — Containment

1. Isolate affected services if security breach
2. Revoke compromised credentials
3. Block public access if data exposure suspected
4. Preserve logs and audit trail for investigation

### Phase 3 — Recovery

1. Identify most recent verified backup or PITR point
2. Restore database to isolated environment first
3. Verify data integrity (row counts, ledger balance checks, sample queries)
4. Restore object storage if affected
5. Restore application services
6. Run smoke tests on critical paths (auth, booking query, payment ledger read)

### Phase 4 — Restoration of Service

1. Redirect traffic to recovered services
2. Monitor error rates and queue backlogs
3. Communicate status to stakeholders

### Phase 5 — Post-Incident

1. Root cause analysis document
2. Update risk register if new risk identified
3. Update ADR or backup policy if gap found
4. Schedule follow-up restore test if backup was involved

Detailed runbooks per failure mode: `OPEN_DECISION` at operations documentation phase.

## Redis Recovery

| Approach | Status |
|----------|--------|
| Redis data rebuilt from PostgreSQL and re-enqueued jobs | `ASSUMPTION` |
| Redis persistence (RDB/AOF) | `OPEN_DECISION` at implementation |
| Redis backup lower priority than PostgreSQL | `DECIDED` |

## What Cannot Be Recovered From Database Backup Alone

| Data | Recovery Source |
|------|----------------|
| Media file bytes | Object storage backup |
| In-flight queue jobs | Re-enqueued from outbox or lost (design at implementation) |
| Secrets | Secret manager backup |
| Client-side cached data | Not recoverable; clients refresh from API |

## Related Risks

- [RISK-TECH-011](../06-technical-risks-and-readiness/technical-risk-register.md#risk-tech-011--data-loss-without-restore-tests)
- [RISK-TECH-012](../06-technical-risks-and-readiness/technical-risk-register.md#risk-tech-012--staging-and-production-contamination)
- [RISK-TECH-018](../06-technical-risks-and-readiness/technical-risk-register.md#risk-tech-018--financial-ledger-inconsistency)
