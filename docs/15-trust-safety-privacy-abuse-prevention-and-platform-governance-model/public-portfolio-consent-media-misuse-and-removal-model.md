# Public Portfolio, Consent, Media Misuse and Removal Model

**Status:** `DECIDED`  
**Related:** [Domain 09 — Portfolio](../09-service-catalogue-pricing-client-eligibility-and-consultation-model/) · [Domain 13](../13-provider-operating-system-team-workflows-and-daily-operations-model/provider-service-portfolio-and-public-profile-operations-model.md)

## Media Class Separation

| Class | Consent basis |
|-------|---------------|
| Private Consultation Media | Service delivery — Domain 09 |
| Public Portfolio content | Separate explicit public Portfolio consent — `DECIDED` |
| Customer-identifiable public image | Separate explicit consent — `DECIDED` |

Service-delivery consent does **not** equal public Portfolio consent — `DECIDED`. Consultation Media must never automatically become public — `DECIDED`.

## Consent and Media-Classification Matrix

| Content | Public Portfolio eligible |
|---------|---------------------------|
| Before/after with separate Portfolio consent | Yes — if approved |
| Consultation session image | No default |
| Complaint evidence screenshot | No |
| Payment receipt | No |
| Identity document | No |
| Child media without approved policy | No — `DECIDED` |

## Public-Media Eligibility Decision Flow

```mermaid
flowchart TD
    SUB[Portfolio submit] --> CLASS{Media class?}
    CLASS -->|Consultation private| REJECT[Reject or separate workflow]
    CLASS -->|Public candidate| CONSENT{Separate consent on file?}
    CONSENT -->|No| REJECT
    CONSENT -->|Yes| MOD[Moderation review]
    MOD --> PUB[Published] 
```

## Media-Misuse Removal Lifecycle

Report → severity assessment → rapid protective removal where warranted — SCN-TRUST-008 → final moderation outcome with historical trace — `DECIDED`.

Consent withdrawal — OQ-TRUST-019. Consent wording and lifespan — OQ-TRUST-018.

## Prohibited Portfolio Behaviours

1. Private consultation images published without consent
2. Customer-identifiable image without separate consent — SCN-TRUST-018
3. Child media in public Portfolio — SCN-TRUST-027

## Related Requirements

- [FR-TRUST-016](functional-requirements-catalog.md#fr-trust-016--public-portfolio-consent-separation)
