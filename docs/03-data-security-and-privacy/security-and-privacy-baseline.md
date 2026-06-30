# Security and Privacy Baseline

**Status:** `DECIDED` (baseline requirements); legal compliance `OPEN_DECISION`  
**Related ADRs:** [ADR-013](../00-governance/decision-register.md#adr-013--public-browse-before-login), [ADR-014](../00-governance/decision-register.md#adr-014--otp-first-authentication-with-optional-linked-identities), [ADR-021](../00-governance/decision-register.md#adr-021--production-and-staging-logical-isolation), [ADR-022](../00-governance/decision-register.md#adr-022--backup-and-restore-baseline)  
**Related:** [Data and Storage Baseline](../01-technical-foundation/data-and-storage-baseline.md) | [External Provider Adapter Policy](../05-integration-boundaries/external-provider-adapter-policy.md)

**This document does not claim legal compliance.** Iranian regulatory requirements remain `OPEN_DECISION` pending legal review.

---

## Secret Handling

| Requirement | Status |
|-------------|--------|
| No secrets in Git | `DECIDED` |
| Secrets stored in environment variables or dedicated secret manager | `DECIDED` |
| Secret rotation supported without code deployment | `DECIDED` — rotation procedure at implementation |
| Production secrets distinct from staging and development | `DECIDED` |
| Secret access logged | `DECIDED` |

## Environment Variable Policy

| Rule | Detail |
|------|--------|
| `.env` files | Local development only; never committed |
| `.env.example` | May list variable names without values at implementation |
| Production secrets | Injected at deployment; not in container images |
| Secret naming | Consistent prefix per service |

## Access Control Principle

| Rule | Detail |
|------|--------|
| Default deny | All API endpoints require explicit authorization unless classified public |
| Server-side enforcement | Authorization in Core Backend API only |
| Role-based access | roles-and-permissions module |
| Resource ownership | Mutations validate actor relationship to resource |

## Least-Privilege Principle

| Actor | Access Scope |
|-------|-------------|
| Customer | Own account, own bookings, public marketplace |
| Provider staff | Own organisation data only |
| Platform staff | Role-scoped operational access |
| Worker process | Database and storage credentials scoped to required operations |
| Operations Console | No elevated access beyond staff role via API |

## Customer Data Visibility Boundary

| Data | Visible To |
|------|-----------|
| Customer profile | Customer, authorised staff |
| Booking history | Customer, assigned provider (own bookings), authorised staff |
| Favourites | Customer only |
| Consultation media | Customer, assigned provider, authorised staff — never public |

## Provider Team Data Visibility Boundary

| Data | Visible To |
|------|-----------|
| Organisation settings | Provider organisation members with permission |
| Verification documents | Provider, verification staff — not other providers |
| Settlement data | Provider finance role, platform finance staff |
| Other providers' data | Never |

## Finance Data Visibility Boundary

| Data | Visible To |
|------|-----------|
| Booking credit ledger | Customer (own), finance staff |
| Settlement records | Provider (own), finance staff |
| Platform revenue | Finance staff only |
| Payment provider credentials | Infrastructure only; never in application logs |

## Sensitive Media Access Boundary

| Rule | Detail |
|------|--------|
| Consultation images | Optional; sensitive private data |
| Access method | Controlled access via signed URL or streaming proxy — not public permanent URLs |
| Consent | Public portfolio requires separate explicit consent ([OQ-TECH-028](../00-governance/open-questions.md#oq-tech-028--portfolio-consent-workflow)) |
| Verification documents | Stored separately from public portfolio media |
| Before-and-after photos | `OUT_OF_SCOPE` V1 |

See [RISK-TECH-005](../06-technical-risks-and-readiness/technical-risk-register.md#risk-tech-005--sensitive-customer-images), [RISK-TECH-017](../06-technical-risks-and-readiness/technical-risk-register.md#risk-tech-017--accidental-public-media-access).

## Signed URL Direction

| Attribute | Value |
|-----------|-------|
| **Status** | `DECIDED` (direction); TTL values `OPEN_DECISION` at implementation |
| Sensitive media access | Time-limited signed URLs generated server-side |
| URL expiry | Short TTL for consultation media; longer for public portfolio |
| Direct bucket access | Prohibited for sensitive media |
| URL regeneration | Client requests new URL when expired |

## Audit Requirement for High-Risk Actions

These actions must produce audit events (see audit module):

- Provider approval/rejection
- Booking cancellation by staff
- Payment and credit mutations
- Verification document access
- Permission and role changes
- Account deletion initiation
- Manual ledger adjustments

## Session Revocation Principle

| Requirement | Status |
|-------------|--------|
| Sessions are revocable server-side | `DECIDED` |
| Device-aware sessions | `DECIDED` |
| Logout invalidates session | `DECIDED` |
| Staff session revocation | `DECIDED` |
| Exact token mechanics | `OPEN_DECISION` — [OQ-TECH-025](../00-governance/open-questions.md#oq-tech-025--session-and-token-format) |

## Logging Hygiene

| Rule | Detail |
|------|--------|
| No PII in logs by default | Phone numbers, emails masked or omitted |
| No secrets in logs | API keys, tokens, OTP codes never logged |
| Request correlation ID | Required on all API requests |
| Consultation media paths | Not logged in access logs accessible to broad staff |
| Log retention | `OPEN_DECISION` — [OQ-TECH-019](../00-governance/open-questions.md#oq-tech-019--platform-wide-data-retention-periods) |

## Staging Data Anonymisation

| Requirement | Status |
|-------------|--------|
| Production data never copied to staging without anonymisation | `DECIDED` |
| Anonymisation procedure | `OPEN_DECISION` at implementation |
| Staging uses synthetic or anonymised data for testing | `DECIDED` |

See [RISK-TECH-012](../06-technical-risks-and-readiness/technical-risk-register.md#risk-tech-012--staging-and-production-contamination).

## Backup Encryption

| Requirement | Status |
|-------------|--------|
| Database backups encrypted at rest | `DECIDED` |
| Offsite backup storage | `DECIDED` |
| Backup access restricted | `DECIDED` |
| Object storage backup encryption | `DECIDED` |

See [backup-disaster-recovery-baseline.md](../04-infrastructure-and-operations/backup-disaster-recovery-baseline.md).

## Incident Response Direction

| Phase | Direction |
|-------|-----------|
| Detection | Monitoring alerts, audit anomalies, user reports |
| Triage | Severity classification (see backup-disaster-recovery-baseline.md) |
| Containment | Session revocation, access restriction, service isolation |
| Recovery | Restore from backup; verify integrity |
| Post-incident | Root cause documentation; ADR or risk register update |

Detailed incident response playbook: `OPEN_DECISION` at operations documentation phase.

## Account Deletion and Retention

| Topic | Status |
|-------|--------|
| Account deletion scope | `OPEN_DECISION` — [OQ-TECH-020](../00-governance/open-questions.md#oq-tech-020--account-deletion-scope-and-timeline) |
| Financial record retention after deletion | `OPEN_DECISION` — legal review required |
| Consultation media deletion | `OPEN_DECISION` — [OQ-TECH-027](../00-governance/open-questions.md#oq-tech-027--consultation-media-retention-period) |
| Audit log retention after deletion | `OPEN_DECISION` |

## Consent Boundary

| Consent Type | Status |
|--------------|--------|
| Consultation image upload | Implicit consent for provider consultation; not public |
| Public portfolio use of customer-related content | Explicit separate consent required |
| Marketing notifications | Opt-in preference |
| Terms of service acceptance | Required at registration |

Legal wording for consent flows: `OPEN_DECISION` — legal review required.

## Iranian Regulatory Review

| Topic | Status |
|-------|--------|
| Data localisation requirements | `OPEN_DECISION` |
| Financial services regulation for booking credit | `OPEN_DECISION` — [OQ-TECH-009](../00-governance/open-questions.md#oq-tech-009--booking-credit-legal-classification) |
| Tax and invoicing | `OPEN_DECISION` — [OQ-TECH-023](../00-governance/open-questions.md#oq-tech-023--iranian-tax-and-invoicing-requirements) |
| Consumer protection | `OPEN_DECISION` |

## Related Risks

- [RISK-TECH-014](../06-technical-risks-and-readiness/technical-risk-register.md#risk-tech-014--weak-authorization-boundaries)
- [RISK-TECH-004](../06-technical-risks-and-readiness/technical-risk-register.md#risk-tech-004--payment-and-credit-legal-uncertainty)
- [RISK-TECH-006](../06-technical-risks-and-readiness/technical-risk-register.md#risk-tech-006--provider-verification-fraud)
