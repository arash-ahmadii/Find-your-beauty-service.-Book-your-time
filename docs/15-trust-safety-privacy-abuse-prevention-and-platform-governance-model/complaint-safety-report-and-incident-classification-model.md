# Complaint, Safety Report and Incident Classification Model

**Status:** `DECIDED`  
**Related:** [Domain 12 — Complaints](../12-customer-experience-notifications-reviews-complaints-and-retention-model/complaint-support-case-and-private-resolution-model.md)

## Complaint Versus Safety Report

| Aspect | Complaint | Safety Report |
|--------|-----------|---------------|
| Purpose | Support/resolution for booking, payment, service quality | Abuse, threat, fraud, impersonation, child safety, serious misconduct |
| Workflow | Private support path Domain 12 | Structured Safety Case |
| Escalation | May escalate to Safety Report | Origin preserved in history |
| Public effect | None by default | None; not a public Review — `DECIDED` |
| Auto-punishment | None | None from single report — `DECIDED` |

Complaint and Safety Report are **separate workflows** — `DECIDED`. Negative Review must not automatically become Safety Report — `DECIDED`.

## Incident Type Taxonomy

| Type | Examples |
|------|----------|
| Ordinary support issue | Minor booking query |
| Complaint | Service quality, payment dispute |
| Safety Report | Harassment, threat, private-media misuse |
| Operational incident | Provider cancellation harm — Domain 13/14 |
| Moderation issue | Public Portfolio, Review integrity |
| Identity/security incident | Impersonation, account compromise |
| Payment/fraud concern | Fraud attempt — future phases Domain 11 |

## Report Classification Decision Flow

```mermaid
flowchart TD
    IN[Report received] --> Q{Safety criteria met?}
    Q -->|No| COMP[Complaint workflow]
    Q -->|Yes| SAFE[Safety Report workflow]
    COMP --> ESC{Escalation criteria?}
    ESC -->|Yes| SAFE
    ESC -->|No| RES[Complaint resolution]
    SAFE --> CASE[Safety Case with severity]
```

## Report Context Matrix

Reports must connect to relevant context where possible — `DECIDED`:

| Context | Attachable |
|---------|------------|
| Booking | Yes |
| Provider Organisation, Branch, Professional | Yes |
| Consultation | Yes — scoped |
| Payment record | Yes — finance case path |
| Public Portfolio item | Yes |
| Public Review | Yes — separate from auto-Safety |
| Account-security event | Yes |

## Invalid Classification Examples

1. Safety Report used as unrestricted chat channel
2. Complaint auto-suspends Provider without Safety Case
3. Negative Review auto-creates Safety Report
4. Safety Report published as public allegation

Exact categories — OQ-TRUST-002.

## Related Requirements

- [FR-TRUST-001](functional-requirements-catalog.md#fr-trust-001--complaint-and-safety-report-separation) through [FR-TRUST-006](functional-requirements-catalog.md#fr-trust-006--complaint-to-safety-escalation)
