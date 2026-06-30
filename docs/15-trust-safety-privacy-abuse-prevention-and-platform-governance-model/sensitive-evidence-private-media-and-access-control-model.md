# Sensitive Evidence, Private Media and Access Control Model

**Status:** `DECIDED`  
**Related:** [Domain 09 — Consultation](../09-service-catalogue-pricing-client-eligibility-and-consultation-model/) · [Domain 14](../14-platform-operations-module-inside-existing-nextjs-website/sensitive-evidence-private-media-and-access-control-model.md)

## Evidence Classification Matrix

| Class | Examples | Default access |
|-------|----------|----------------|
| Public evidence | Public Review, public Portfolio reference | Moderation roles |
| Private evidence | Booking context, limited screenshots | Case-scoped |
| Sensitive evidence | Private Consultation Media, identity docs, child-related | Strict case-linked |
| Complaint evidence | Domain 12 private complaint material | Support case-scoped |
| Payment receipts | Pay at Venue proof | Finance case path |

## Evidence Access Matrix

| Role | Public | Private | Sensitive |
|------|--------|---------|-----------|
| Support Agent | Case context | Assigned case only | No unrestricted — `DECIDED` |
| Moderator | Public content | No Complaint evidence default | No Consultation Media — `DECIDED` |
| Finance Operations | Payment receipt in finance case | Case minimum | No child media default |
| Operations Admin | Safety Case scoped | Safety Case scoped | Active Safety Case — OQ-TRUST-001 |
| Super Admin | Break-glass only Domain 14 | Emergency documented | Emergency documented |

## Case-Linked Access Decision Flow

```mermaid
flowchart TD
    REQ[Access request] --> CASE{Active assigned Case?}
    CASE -->|No| DENY[Denied]
    CASE -->|Yes| ROLE{Role authorised for evidence class?}
    ROLE -->|No| DENY
    ROLE -->|Yes| LOG[Access logged]
    LOG --> GRANT[Limited view]
```

Sensitive evidence: purpose-limited, access-scoped, auditable, retention-controlled, protected from public reuse — `DECIDED`. Evidence must not be reused for marketing, training or public examples without separate policy — `DECIDED`.

## Prohibited Evidence Handling

1. Consultation Media in public Portfolio — SCN-TRUST-017
2. Support browses sensitive evidence without case — SCN-TRUST-016
3. Internal publish of private evidence — SCN-TRUST-034
4. Indefinite retention without policy — OQ-TRUST-016

Retention, deletion, redaction — OQ-TRUST-015, OQ-TRUST-016, OQ-TRUST-017.

## Related Requirements

- [FR-TRUST-015](functional-requirements-catalog.md#fr-trust-015--sensitive-evidence-classification) through [FR-TRUST-017](functional-requirements-catalog.md#fr-trust-017--private-consultation-media-protection)
