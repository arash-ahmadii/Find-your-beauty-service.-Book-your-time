# Customer Context, Operational Notes and Data Minimisation Model

**Status:** `DECIDED`  
**Related:** [Domain 03 — Privacy](../03-data-security-and-privacy/) · [Domain 12 — Complaints](../12-customer-experience-notifications-reviews-complaints-and-retention-model/complaint-intake-triage-and-resolution-model.md)

## Purpose-Limited Customer Access

Provider App customer access is purpose-limited — not unrestricted CRM — `DECIDED`.

## Customer Data Visibility Matrix

| Data | Owner | Manager | Reception | Professional |
|------|-------|---------|-----------|--------------|
| Current appointment context | Yes | Yes | Yes | Yes — own |
| Branch booking history | Operational need | Operational need | Coordination need | Own prior same org |
| Cross-provider history | No | No | No | No |
| Complaint internal notes | No | No | No | No |
| Consultation private media | Valid service context only | Same | Limited | Same |
| Platform risk records | No | No | No | No |

## Operational Notes — V1 Rules

V1 must not permit unrestricted free-form customer profiling — `DECIDED`. Purpose-limited operational notes only.

### Valid Note Requirements

- Booking-specific or service-preparation-specific
- Relevant to delivery or accessibility
- Attributable, timestamped
- Visible only to relevant roles and scopes

### Valid Examples

- Customer requested quiet appointment
- Accessibility entry requirement
- Add-on clarification
- Confirmation before particular action

### Invalid Patterns

- Subjective customer labels
- Unverified behavioural judgments
- Discriminatory comments
- Unrelated personal information
- Finance or dispute speculation

Retention and edit policy: OQ-PROVOPS-012.

## Note Eligibility Decision Table

| Content | Allowed |
|---------|---------|
| Wheelchair access at venue | Yes |
| "Difficult customer" | No |
| Allergy disclosed for service | Yes — if authorised collection |
| Payment dispute opinion | No |

## Privacy Risk Table

| Risk | Mitigation |
|------|------------|
| Profiling notes | Block invalid patterns |
| Cross-provider leakage | Hard boundary |
| Complaint evidence exposure | Separate workflow |

## Related Requirements

- [FR-PROVOPS-030](functional-requirements-catalog.md#fr-provops-030--customer-context-visibility-limitation) through [FR-PROVOPS-031](functional-requirements-catalog.md#fr-provops-031--purpose-limited-operational-notes)
