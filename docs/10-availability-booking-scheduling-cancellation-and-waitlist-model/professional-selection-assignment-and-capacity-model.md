# Professional Selection, Assignment and Capacity Model

**Status:** `DECIDED`  
**Related:** [Domain 09 — Professional Capability](../09-service-catalogue-pricing-client-eligibility-and-consultation-model/provider-branch-professional-service-configuration-model.md)

## Customer Selection Modes

| Mode | Customer specifies | System validates |
|------|-------------------|------------------|
| **Specific Professional** | Named professional | Capability, branch assignment, schedule, slot |
| **Any Suitable Professional** | No preference | Eligible pool; assigns one real professional before confirmation |

## Mandatory Real Professional Assignment

| Rule | Status |
|------|--------|
| Never confirm booking with unassigned or placeholder professional | `DECIDED` |
| Assigned professional visible in confirmed booking | `DECIDED` |
| System assignment auditable when customer did not choose | `DECIDED` |
| Assignment must not bypass eligibility, branch, availability | `DECIDED` |

Assignment ranking logic: `OPEN_DECISION` — [OQ-BOOK-018](booking-open-decisions.md#oq-book-018--exact-any-suitable-professional-assignment-ranking).

## Assignment Decision Flow

```mermaid
flowchart TD
    A[Booking request] --> B{Customer chose specific Pro?}
    B -->|Yes| C[Validate capability at branch]
    B -->|No| D[Build eligible professional pool]
    C --> E{Valid schedule + slot?}
    D --> F[Rank eligible pros - OQ-BOOK-018]
    F --> G[Select one real professional]
    G --> E
    E -->|Yes| H[Assign before confirmation]
    E -->|No| I[Block with recovery options]
```

## Professional Selection Comparison Table

| Attribute | Specific Professional | Any Suitable Professional |
|-----------|----------------------|---------------------------|
| Customer choice | Explicit | Delegated to system |
| Validation | That professional only | Pool then one assignee |
| Audit | Customer selection recorded | System assignment recorded |
| Failure | Suggest other times or pros | Suggest times or named alternatives |
| Disclosure | Name shown before confirm | Assigned name shown before confirm |

## Eligibility Validation Matrix

| Check | Specific Pro | Any Suitable |
|-------|--------------|--------------|
| Capability for all services/add-ons | Required | Required for assignee |
| Active branch assignment | Required | Required |
| Schedule covers slot | Required | Required |
| No overlapping booking/hold | Required | Required |
| Client eligibility | Required | Required |
| Service/booking mode valid | Required | Required |

## Assignment Failure Matrix

| Failure | Customer outcome |
|---------|------------------|
| Specific pro unavailable at slot | Conflict message; alternative slots |
| No eligible pro in pool | No booking; suggest different time |
| Pro loses capability mid-flow | Recheck fails at confirmation |
| Pro on leave | Excluded from pool |

## Professional-Specific Capacity Implications

V1: one continuous time block per professional per booking. Professional cannot be double-booked for overlapping intervals.

## Branch-Level Capacity Future Boundary

Multi-chair / parallel capacity per branch: `FUTURE_PHASE` / `OPEN_DECISION` — OQ-BOOK-003.

## V1 One-Professional Booking Rule

All services and add-ons in one booking delivered by same assigned professional — `DECIDED`.

## Customer Disclosure Requirements

Before confirmation: assigned professional name (whether customer-chosen or system-assigned), branch, time block, services.

## Assignment Failure Recovery

Offer valid alternative slots, alternate eligible professionals where policy allows, or abort with clear reason.

## Related Requirements

- [FR-BOOK-006](functional-requirements-catalog.md#fr-book-006--specific-professional-booking) through [FR-BOOK-008](functional-requirements-catalog.md#fr-book-008--real-professional-assignment)
- [SCN-BOOK-001](scenario-and-acceptance-catalog.md#scn-book-001--specific-professional-booking), [SCN-BOOK-002](scenario-and-acceptance-catalog.md#scn-book-002--any-suitable-professional), [SCN-BOOK-003](scenario-and-acceptance-catalog.md#scn-book-003--system-assigns-eligible-professional)
