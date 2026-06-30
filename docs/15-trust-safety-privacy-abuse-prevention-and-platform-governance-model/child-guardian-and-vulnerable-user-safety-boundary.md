# Child, Guardian and Vulnerable User Safety Boundary

**Status:** `DECIDED`  
**Related:** [Domain 07 — Identity](../07-identity-organisation-and-provider-model/) · [Domain 12](../12-customer-experience-notifications-reviews-complaints-and-retention-model/)

## Child Appointment Recipient Boundary

Child Appointment Recipients remain associated with **guardian-controlled Account context** in V1 — `DECIDED`. Child data collection limited to minimum necessary for safe booking and service delivery — `DECIDED`.

## Child-Data Visibility Matrix

| Data | Provider default | Internal Safety Case |
|------|------------------|----------------------|
| Booking necessity fields | Delivery minimum | Case-scoped |
| Child media | Not in public Portfolio — `DECIDED` | Stricter access — `DECIDED` |
| Personal details in reports | Minimised to Providers | Escalation only |

Child-related Safety Reports: stricter access, escalation handling, not ordinary support tickets — `DECIDED`. Child Safety Cases must not expose unnecessary details to Provider-side users — `DECIDED`.

## Child-Safety Escalation Table

| Severity | Handling |
|----------|----------|
| Critical child-safety | Urgent controlled escalation — SCN-TRUST-009; OQ-TRUST-012 |
| High child privacy | Priority Safety Case |
| Medium | Safety Case with minimisation |

## Permitted Versus Prohibited Child-Data Examples

| Permitted | Prohibited |
|-----------|------------|
| Age-appropriate service eligibility | Public Portfolio child media default |
| Guardian contact for booking | Provider-wide child history profiling |
| Safety Report without excess detail | Child case as generic support ticket |

## Unresolved Blockers

| Topic | Status |
|-------|--------|
| Guardian verification | OQ-TRUST-011 — potential `BLOCKER` |
| Child-data retention | OQ-TRUST-012 |
| Local legal obligations | OQ-TRUST-028 — `BLOCKER` for activation |

Public Customer-identifiable child content not default V1 — `DECIDED`.

## Related Requirements

- [FR-TRUST-018](functional-requirements-catalog.md#fr-trust-018--child-privacy-handling) · [FR-TRUST-019](functional-requirements-catalog.md#fr-trust-019--child-safety-escalation)
