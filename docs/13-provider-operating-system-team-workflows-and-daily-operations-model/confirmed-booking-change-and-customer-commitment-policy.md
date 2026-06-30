# Confirmed Booking Change and Customer Commitment Policy

**Status:** `DECIDED`  
**Related:** [Domain 10 — Changes](../10-availability-booking-scheduling-cancellation-and-waitlist-model/provider-initiated-booking-change-and-cancellation-model.md)

## Confirmed Customer Commitment

A Confirmed Booking represents a customer-visible commitment. Provider-side users must not silently change it — `DECIDED`.

## Material Change Definition

| Material change | Customer impact |
|-----------------|-----------------|
| Assigned Professional | Delivery identity |
| Date | Commitment time |
| Time | Commitment time |
| Branch | Location |
| Service composition | Delivered service |
| Duration (material) | End time / commitment |

## Material Change Requirements

Every material change must create:

1. Customer-visible change event
2. Audit event
3. Valid notification pathway
4. Policy-compliant customer action or acknowledgement where required — `DECIDED`

## Professional Reassignment

"Any Suitable Professional" does not allow silent post-confirmation substitution — `DECIDED`.

## Date, Time, Branch Changes

Require customer acceptance where policy requires, authorised cancellation/rebooking, or approved policy-defined resolution — `DECIDED`. Exact acceptance policy: OQ-PROVOPS-009.

## Material Change Decision Flow

```mermaid
flowchart TD
    START[Proposed Change] --> Q{Material?}
    Q -->|No| LOG[Audit if policy requires]
    Q -->|Yes| CVE[Customer-visible event]
    CVE --> NOTIFY[Notification]
    NOTIFY --> ACCEPT{Acceptance required?}
    ACCEPT -->|Yes| WAIT[Customer action]
    ACCEPT -->|No| APPLY[Apply per policy]
    WAIT --> APPLY
```

## Valid vs Prohibited Examples

| Valid | Prohibited |
|-------|------------|
| Manager changes time with customer notification | Manager changes time with no customer event |
| Owner reassigns Pro with change workflow | Silent Pro swap on confirmed booking |
| Emergency cancel + rebook path | Schedule block auto-cancels booking |

Emergency policy: OQ-PROVOPS-010. Notification timing: OQ-PROVOPS-011.

## Related Requirements

- [FR-PROVOPS-026](functional-requirements-catalog.md#fr-provops-026--material-confirmed-booking-change-detection) through [FR-PROVOPS-028](functional-requirements-catalog.md#fr-provops-028--no-silent-professional-reassignment)
