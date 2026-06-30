# Cross-App Journeys, Handoffs and Responsibility Boundaries

**Status:** `DECIDED`  
**Related:** All Domain 17 concept documents

## Cross-App Journey Map

```mermaid
flowchart LR
    CUST[Customer App]
    PROV[Provider App]
    OPS[Platform Operations Module]
    CUST -->|booking created| PROV
    PROV -->|change proposal| CUST
    CUST -->|complaint| OPS
    PROV -->|verification| OPS
    OPS -->|suspension| PROV
    OPS -->|customer protection| CUST
```

## Journey Catalog

### JRN-IAUX-001 — Customer Discovers and Books

| Field | Value |
|-------|-------|
| Primary actor | Customer |
| Start surface | `خدمات` |
| Handoffs | Customer App only until confirmation → `من` |
| Customer visibility | Full selected context |
| Provider visibility | New appointment after confirm |
| Internal visibility | Audit only |
| Related | SCN-IAUX-001–007, FR-IAUX-003, FR-IAUX-012 |

### JRN-IAUX-002 — Provider Receives and Manages Appointment

| Field | Value |
|-------|-------|
| Primary actor | Provider-side user |
| Start surface | Today / Calendar |
| Handoffs | Provider App |
| Related | SCN-IAUX-021–023, FR-IAUX-023 |

### JRN-IAUX-003 — Reception Checks Customer In

| Field | Value |
|-------|-------|
| Primary actor | Reception |
| Start surface | Reception Desk |
| Handoffs | Provider App |
| Related | SCN-IAUX-022, FR-IAUX-018 |

### JRN-IAUX-004 — Professional Completes Service

| Field | Value |
|-------|-------|
| Primary actor | Professional |
| Start surface | My Day |
| Handoffs | Provider App → Customer review eligibility |
| Related | SCN-IAUX-023, SCN-IAUX-010 |

### JRN-IAUX-005 — Customer Rebooks Prior Service

| Field | Value |
|-------|-------|
| Primary actor | Customer |
| Start surface | `من` |
| Handoffs | `من` → `خدمات` or in-flow revalidation |
| Related | SCN-IAUX-013–014, FR-IAUX-009 |

### JRN-IAUX-006 — Consultation Request and Response

| Field | Value |
|-------|-------|
| Primary actor | Customer, Provider |
| Handoffs | Customer submit → Provider Business/Today → Customer proposal review |
| Related | SCN-IAUX-008–009, FR-IAUX-013 |

### JRN-IAUX-007 — Provider Booking Change

| Field | Value |
|-------|-------|
| Primary actor | Provider, Customer |
| Handoffs | Provider App → Customer `من` active action |
| Related | SCN-IAUX-011, FR-IAUX-014 |

### JRN-IAUX-008 — Customer Reports Issue

| Field | Value |
|-------|-------|
| Primary actor | Customer |
| Handoffs | Customer App → Operations Case when escalated |
| Related | SCN-IAUX-019, Domain 12/15 |

### JRN-IAUX-009 — Trust/Safety Escalation

| Field | Value |
|-------|-------|
| Primary actor | Internal staff |
| Start surface | Platform Operations Module |
| High-risk rule | Case-based, auditable |
| Related | SCN-IAUX-031, FR-IAUX-024 |

### JRN-IAUX-010 — Provider Suspension with Future Bookings

| Field | Value |
|-------|-------|
| Primary actor | Internal staff |
| Handoffs | Operations → customer-protection workflow; not duplicated in apps |
| Related | SCN-IAUX-034, FR-IAUX-024, FR-IAUX-030 |

### JRN-IAUX-011 — Provider Onboarding Draft to Published

| Field | Value |
|-------|-------|
| Primary actor | Owner |
| Handoffs | Provider Setup Mode ↔ Operations verification |
| Related | SCN-IAUX-020, FR-IAUX-020 |

### JRN-IAUX-012 — Team Invitation and Role Assignment

| Field | Value |
|-------|-------|
| Primary actor | Owner/Manager |
| Surface | Business |
| Related | Domain 07/13 |

### JRN-IAUX-013 — Notification to Valid Action Context

| Field | Value |
|-------|-------|
| Primary actor | Customer |
| Handoffs | Notification → `من` or booking/consultation context |
| Related | SCN-IAUX-033, FR-IAUX-015 |

### JRN-IAUX-014 — Account Compromise Identity Action

| Field | Value |
|-------|-------|
| Primary actor | Customer, Internal staff |
| Handoffs | `حساب کاربری` → controlled Operations workflow |
| Related | SCN-IAUX-018, Domain 14/15 |

### JRN-IAUX-015 — Schedule Conflict Escalation

| Field | Value |
|-------|-------|
| Primary actor | Manager |
| Surface | Calendar |
| Related | SCN-IAUX-026 |

### JRN-IAUX-016 — Walk-in Creation

| Field | Value |
|-------|-------|
| Primary actor | Reception |
| Related | SCN-IAUX-027 |

### JRN-IAUX-017 — Operations Customer-Protection Resolution

| Field | Value |
|-------|-------|
| Primary actor | Internal staff |
| Related | SCN-IAUX-034 |

### JRN-IAUX-018 — Core Backend Denies High-Risk Action

| Field | Value |
|-------|-------|
| Primary actor | Internal staff |
| Related | SCN-IAUX-032, FR-IAUX-035 |

## Handoff Responsibility Matrix

| Action | Owner | Must not duplicate in |
|--------|-------|----------------------|
| Booking creation | Customer App | Provider, Ops |
| Check-in | Provider App | Customer, Ops |
| Suspension | Operations Module | Customer, Provider enforcement |
| Consultation submit | Customer App | Provider as customer |
| Verification | Operations Module | Provider self-approve |

## Invalid Handoff Examples

1. Customer App suspends Provider
2. Provider App resolves platform-wide safety case without Case
3. Operations Module books on behalf of Customer as routine
4. Notification deep link to unauthorised Provider calendar

## Related Requirements

- [FR-IAUX-023](functional-requirements-catalog.md#fr-iaux-023--cross-app-booking-ownership-separation) through [FR-IAUX-030](functional-requirements-catalog.md#fr-iaux-030--cross-app-high-risk-intervention-separation)
