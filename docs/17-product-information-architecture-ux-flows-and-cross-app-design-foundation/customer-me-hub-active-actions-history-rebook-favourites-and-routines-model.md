# Customer `من` Hub — Active Actions, History, Rebook, Favourites and Routines Model

**Status:** `DECIDED`  
**Related:** [Domain 12](../12-customer-experience-notifications-reviews-complaints-and-retention-model/)

## Purpose of `من`

`من` is an **action-first** personal hub — not a generic profile page, not history-first, not a CRM or social feed — `DECIDED`.

## Content Priority Model

```text
1. Next Appointment
2. Active Requests and Actions
3. Rebook and relevant return actions
4. Service History
5. Favourites
6. Beauty Routines and Reminders
```

## Action Priority Matrix

| Element | Priority | Active vs historical |
|---------|----------|----------------------|
| Next Appointment | Highest | Active |
| Booking change requiring review | High | Active |
| Consultation proposal | High | Active |
| Waitlist Offer | High when valid; expired → historical |
| Support case update | High | Active |
| Review eligibility | Medium | Active window |
| Rebook | Medium | Action from history |
| Service History | Lower section | Historical |
| Favourites | Lower section | Persistent preference |
| Routines | Lower section | Customer-controlled |

## Active Versus Historical Context

| Active in `من` | Historical only |
|----------------|-----------------|
| Future confirmed appointment | Past completed visits |
| Open consultation proposal | Expired Waitlist Offer |
| Action-required support update | Resolved case archive |
| Valid Waitlist Offer | — |

Expired Waitlist Offer must not remain in Active section — SCN-IAUX-012.

## Account Settings Separation

`من` must not duplicate `حساب کاربری` settings. Must not expose internal Provider, Operations, finance or trust-and-safety data — `DECIDED`.

## Empty States

| State | Valid outcome |
|-------|---------------|
| No upcoming appointment | Clear empty with discovery path to `خدمات` |
| No history | First-use guidance |
| No favourites | Empty with discovery encouragement |
| No routines | Optional setup prompt |

## Invalid `من` Behaviours

1. Marketing feed or unrestricted messaging inbox
2. Primary appointment history above Next Appointment
3. Account password change as main content
4. Provider internal notes

## Related Requirements

- [FR-IAUX-002](functional-requirements-catalog.md#fr-iaux-002--me-hub-action-first-priority) through [FR-IAUX-011](functional-requirements-catalog.md#fr-iaux-011--customer-routines-entry)
