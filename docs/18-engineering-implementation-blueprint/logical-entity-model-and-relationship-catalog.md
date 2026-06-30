# Logical Entity Model and Relationship Catalog

**Status:** `DECIDED`  
**Entity count:** 55

**This is not executable database schema. No SQL DDL. No ORM models.**

## Logical Entity Relationship Overview

```mermaid
erDiagram
    Account ||--o{ PersonContext : has
    ProviderOrganisation ||--|{ Branch : has
    Branch ||--o{ Professional : employs
    ProviderOrganisation ||--o{ ProviderServiceOffering : offers
    Booking }o--|| ProviderOrganisation : at
    Booking }o--|| Branch : at
    Booking ||--|{ BookingLineItem : contains
    Booking ||--|| PriceSnapshot : captures
    ConsultationRequest ||--o| ConsultationProposal : may_have
    MediaAsset ||--o{ MediaAttachment : attached
```

## Entity Ownership Table

| Entity ID | Entity | Owning module | Privacy class |
|-----------|--------|---------------|---------------|
| ENT-ENG-001 | Account | MOD-ENG-001 | PII |
| ENT-ENG-002 | Person Context | MOD-ENG-002 | PII |
| ENT-ENG-003 | Linked Sign-in Method | MOD-ENG-001 | Sensitive |
| ENT-ENG-004 | Session Context | MOD-ENG-001 | Sensitive |
| ENT-ENG-005 | Internal Role Assignment | MOD-ENG-004 | Internal |
| ENT-ENG-006 | Provider Role Assignment | MOD-ENG-004 | Operational |
| ENT-ENG-007 | Permission Scope | MOD-ENG-004 | Internal |
| ENT-ENG-008 | Provider Organisation | MOD-ENG-003 | Business |
| ENT-ENG-009 | Branch | MOD-ENG-003 | Business+Location |
| ENT-ENG-010 | Professional | MOD-ENG-003 | PII+Public |
| ENT-ENG-011 | Team Membership | MOD-ENG-003 | Operational |
| ENT-ENG-012 | Invitation | MOD-ENG-003 | Operational |
| ENT-ENG-013 | Service Taxonomy | MOD-ENG-018 | Public |
| ENT-ENG-014 | Service Template | MOD-ENG-005 | Public |
| ENT-ENG-015 | Provider Service Offering | MOD-ENG-005 | Business |
| ENT-ENG-016 | Add-on | MOD-ENG-005 | Business |
| ENT-ENG-017 | Professional Capability | MOD-ENG-006 | Operational |
| ENT-ENG-018 | Professional Schedule | MOD-ENG-006 | Operational |
| ENT-ENG-019 | Availability Rule | MOD-ENG-006 | Operational |
| ENT-ENG-020 | Leave | MOD-ENG-006 | Operational |
| ENT-ENG-021 | Blocked Time | MOD-ENG-006 | Operational |
| ENT-ENG-022 | Searchable Discovery Record | MOD-ENG-007 | Public |
| ENT-ENG-023 | Booking | MOD-ENG-008 | PII+Financial |
| ENT-ENG-024 | Booking Line Item | MOD-ENG-008 | Financial |
| ENT-ENG-025 | Price Snapshot | MOD-ENG-008 | Financial |
| ENT-ENG-026 | Duration Snapshot | MOD-ENG-008 | Operational |
| ENT-ENG-027 | Policy Snapshot | MOD-ENG-008 | Operational |
| ENT-ENG-028 | Attendance State | MOD-ENG-008 | Operational |
| ENT-ENG-029 | Consultation Request | MOD-ENG-009 | PII+Private media |
| ENT-ENG-030 | Consultation Proposal | MOD-ENG-009 | Business |
| ENT-ENG-031 | Favourite | MOD-ENG-011 | Preference |
| ENT-ENG-032 | Beauty Routine | MOD-ENG-011 | Preference |
| ENT-ENG-033 | Notification | MOD-ENG-011 | Operational |
| ENT-ENG-034 | Waitlist Entry | MOD-ENG-011 | Operational |
| ENT-ENG-035 | Waitlist Offer | MOD-ENG-011 | Operational |
| ENT-ENG-036 | Review | MOD-ENG-012 | Public+PII |
| ENT-ENG-037 | Complaint | MOD-ENG-012 | Sensitive |
| ENT-ENG-038 | Support Case | MOD-ENG-012 | Sensitive |
| ENT-ENG-039 | Safety Report | MOD-ENG-013 | Highly sensitive |
| ENT-ENG-040 | Trust and Safety Case | MOD-ENG-013 | Highly sensitive |
| ENT-ENG-041 | Moderation Case | MOD-ENG-013 | Sensitive |
| ENT-ENG-042 | Protective Action | MOD-ENG-013 | Internal |
| ENT-ENG-043 | Platform Operations Case | MOD-ENG-014 | Internal |
| ENT-ENG-044 | Verification Review | MOD-ENG-014 | Sensitive docs |
| ENT-ENG-045 | Payment Obligation | MOD-ENG-010 | Financial |
| ENT-ENG-046 | Booking Credit Ledger Entry | MOD-ENG-010 | Financial |
| ENT-ENG-047 | Refund Review | MOD-ENG-010 | Financial |
| ENT-ENG-048 | Audit Event | MOD-ENG-016 | Internal |
| ENT-ENG-049 | Domain Event | MOD-ENG-016 | Internal |
| ENT-ENG-050 | Transactional Outbox Event | MOD-ENG-016 | Internal |
| ENT-ENG-051 | Idempotency Record | MOD-ENG-016 | Internal |
| ENT-ENG-052 | Media Asset | MOD-ENG-015 | Varies by class |
| ENT-ENG-053 | Media Attachment | MOD-ENG-015 | Varies |
| ENT-ENG-054 | Upload Authorisation | MOD-ENG-015 | Sensitive |
| ENT-ENG-055 | Policy Version | MOD-ENG-018 | Public/Internal |

---

## Entity Catalog

### ENT-ENG-001 — Account

| Field | Value |
|-------|-------|
| **Owning module** | MOD-ENG-001 |
| **Lifecycle owner** | MOD-ENG-001 |
| **Privacy classification** | PII |
| **Retention direction** | Revocation not hard-delete |
| **Client exposure** | Customer; Provider; Internal |
| **Audit sensitivity** | High if financial, trust, or identity |
| **Immutable snapshots** | Price, duration, policy on Booking — see date-time contract |

### ENT-ENG-002 — Person Context

| Field | Value |
|-------|-------|
| **Owning module** | MOD-ENG-002 |
| **Lifecycle owner** | MOD-ENG-002 |
| **Privacy classification** | PII |
| **Retention direction** | Policy-controlled |
| **Client exposure** | Customer API |
| **Audit sensitivity** | High if financial, trust, or identity |
| **Immutable snapshots** | Price, duration, policy on Booking — see date-time contract |

### ENT-ENG-003 — Linked Sign-in Method

| Field | Value |
|-------|-------|
| **Owning module** | MOD-ENG-001 |
| **Lifecycle owner** | MOD-ENG-001 |
| **Privacy classification** | Sensitive |
| **Retention direction** | Revoke not delete |
| **Client exposure** | Account owner |
| **Audit sensitivity** | High if financial, trust, or identity |
| **Immutable snapshots** | Price, duration, policy on Booking — see date-time contract |

### ENT-ENG-004 — Session Context

| Field | Value |
|-------|-------|
| **Owning module** | MOD-ENG-001 |
| **Lifecycle owner** | MOD-ENG-001 |
| **Privacy classification** | Sensitive |
| **Retention direction** | Expire |
| **Client exposure** | Self |
| **Audit sensitivity** | High if financial, trust, or identity |
| **Immutable snapshots** | Price, duration, policy on Booking — see date-time contract |

### ENT-ENG-005 — Internal Role Assignment

| Field | Value |
|-------|-------|
| **Owning module** | MOD-ENG-004 |
| **Lifecycle owner** | MOD-ENG-004 |
| **Privacy classification** | Internal |
| **Retention direction** | Append history |
| **Client exposure** | Internal API |
| **Audit sensitivity** | High if financial, trust, or identity |
| **Immutable snapshots** | Price, duration, policy on Booking — see date-time contract |

### ENT-ENG-006 — Provider Role Assignment

| Field | Value |
|-------|-------|
| **Owning module** | MOD-ENG-004 |
| **Lifecycle owner** | MOD-ENG-004 |
| **Privacy classification** | Operational |
| **Retention direction** | Append history |
| **Client exposure** | Provider API |
| **Audit sensitivity** | High if financial, trust, or identity |
| **Immutable snapshots** | Price, duration, policy on Booking — see date-time contract |

### ENT-ENG-007 — Permission Scope

| Field | Value |
|-------|-------|
| **Owning module** | MOD-ENG-004 |
| **Lifecycle owner** | MOD-ENG-004 |
| **Privacy classification** | Internal |
| **Retention direction** | Versioned |
| **Client exposure** | Backend only |
| **Audit sensitivity** | High if financial, trust, or identity |
| **Immutable snapshots** | Price, duration, policy on Booking — see date-time contract |

### ENT-ENG-008 — Provider Organisation

| Field | Value |
|-------|-------|
| **Owning module** | MOD-ENG-003 |
| **Lifecycle owner** | MOD-ENG-003 |
| **Privacy classification** | Business |
| **Retention direction** | Archive not casual delete |
| **Client exposure** | Discovery; Provider |
| **Audit sensitivity** | High if financial, trust, or identity |
| **Immutable snapshots** | Price, duration, policy on Booking — see date-time contract |

### ENT-ENG-009 — Branch

| Field | Value |
|-------|-------|
| **Owning module** | MOD-ENG-003 |
| **Lifecycle owner** | MOD-ENG-003 |
| **Privacy classification** | Business+Location |
| **Retention direction** | Archive |
| **Client exposure** | Discovery; Provider |
| **Audit sensitivity** | High if financial, trust, or identity |
| **Immutable snapshots** | Price, duration, policy on Booking — see date-time contract |

### ENT-ENG-010 — Professional

| Field | Value |
|-------|-------|
| **Owning module** | MOD-ENG-003 |
| **Lifecycle owner** | MOD-ENG-003 |
| **Privacy classification** | PII+Public |
| **Retention direction** | Deactivate |
| **Client exposure** | Discovery; Provider |
| **Audit sensitivity** | High if financial, trust, or identity |
| **Immutable snapshots** | Price, duration, policy on Booking — see date-time contract |

### ENT-ENG-011 — Team Membership

| Field | Value |
|-------|-------|
| **Owning module** | MOD-ENG-003 |
| **Lifecycle owner** | MOD-ENG-003 |
| **Privacy classification** | Operational |
| **Retention direction** | Revoke |
| **Client exposure** | Provider |
| **Audit sensitivity** | High if financial, trust, or identity |
| **Immutable snapshots** | Price, duration, policy on Booking — see date-time contract |

### ENT-ENG-012 — Invitation

| Field | Value |
|-------|-------|
| **Owning module** | MOD-ENG-003 |
| **Lifecycle owner** | MOD-ENG-003 |
| **Privacy classification** | Operational |
| **Retention direction** | Expire |
| **Client exposure** | Provider |
| **Audit sensitivity** | High if financial, trust, or identity |
| **Immutable snapshots** | Price, duration, policy on Booking — see date-time contract |

### ENT-ENG-013 — Service Taxonomy

| Field | Value |
|-------|-------|
| **Owning module** | MOD-ENG-018 |
| **Lifecycle owner** | MOD-ENG-018 |
| **Privacy classification** | Public |
| **Retention direction** | Versioned |
| **Client exposure** | Discovery |
| **Audit sensitivity** | High if financial, trust, or identity |
| **Immutable snapshots** | Price, duration, policy on Booking — see date-time contract |

### ENT-ENG-014 — Service Template

| Field | Value |
|-------|-------|
| **Owning module** | MOD-ENG-005 |
| **Lifecycle owner** | MOD-ENG-005 |
| **Privacy classification** | Public |
| **Retention direction** | Versioned |
| **Client exposure** | Discovery |
| **Audit sensitivity** | High if financial, trust, or identity |
| **Immutable snapshots** | Price, duration, policy on Booking — see date-time contract |

### ENT-ENG-015 — Provider Service Offering

| Field | Value |
|-------|-------|
| **Owning module** | MOD-ENG-005 |
| **Lifecycle owner** | MOD-ENG-005 |
| **Privacy classification** | Business |
| **Retention direction** | Unpublish |
| **Client exposure** | Discovery; Booking |
| **Audit sensitivity** | High if financial, trust, or identity |
| **Immutable snapshots** | Price, duration, policy on Booking — see date-time contract |

### ENT-ENG-016 — Add-on

| Field | Value |
|-------|-------|
| **Owning module** | MOD-ENG-005 |
| **Lifecycle owner** | MOD-ENG-005 |
| **Privacy classification** | Business |
| **Retention direction** | Unpublish |
| **Client exposure** | Booking |
| **Audit sensitivity** | High if financial, trust, or identity |
| **Immutable snapshots** | Price, duration, policy on Booking — see date-time contract |

### ENT-ENG-017 — Professional Capability

| Field | Value |
|-------|-------|
| **Owning module** | MOD-ENG-006 |
| **Lifecycle owner** | MOD-ENG-006 |
| **Privacy classification** | Operational |
| **Retention direction** | Mutable |
| **Client exposure** | Provider |
| **Audit sensitivity** | High if financial, trust, or identity |
| **Immutable snapshots** | Price, duration, policy on Booking — see date-time contract |

### ENT-ENG-018 — Professional Schedule

| Field | Value |
|-------|-------|
| **Owning module** | MOD-ENG-006 |
| **Lifecycle owner** | MOD-ENG-006 |
| **Privacy classification** | Operational |
| **Retention direction** | Mutable |
| **Client exposure** | Provider |
| **Audit sensitivity** | High if financial, trust, or identity |
| **Immutable snapshots** | Price, duration, policy on Booking — see date-time contract |

### ENT-ENG-019 — Availability Rule

| Field | Value |
|-------|-------|
| **Owning module** | MOD-ENG-006 |
| **Lifecycle owner** | MOD-ENG-006 |
| **Privacy classification** | Operational |
| **Retention direction** | Mutable |
| **Client exposure** | API query |
| **Audit sensitivity** | High if financial, trust, or identity |
| **Immutable snapshots** | Price, duration, policy on Booking — see date-time contract |

### ENT-ENG-020 — Leave

| Field | Value |
|-------|-------|
| **Owning module** | MOD-ENG-006 |
| **Lifecycle owner** | MOD-ENG-006 |
| **Privacy classification** | Operational |
| **Retention direction** | Mutable |
| **Client exposure** | Provider |
| **Audit sensitivity** | High if financial, trust, or identity |
| **Immutable snapshots** | Price, duration, policy on Booking — see date-time contract |

### ENT-ENG-021 — Blocked Time

| Field | Value |
|-------|-------|
| **Owning module** | MOD-ENG-006 |
| **Lifecycle owner** | MOD-ENG-006 |
| **Privacy classification** | Operational |
| **Retention direction** | Mutable |
| **Client exposure** | Provider |
| **Audit sensitivity** | High if financial, trust, or identity |
| **Immutable snapshots** | Price, duration, policy on Booking — see date-time contract |

### ENT-ENG-022 — Searchable Discovery Record

| Field | Value |
|-------|-------|
| **Owning module** | MOD-ENG-007 |
| **Lifecycle owner** | MOD-ENG-007 |
| **Privacy classification** | Public |
| **Retention direction** | Derived index |
| **Client exposure** | Customer API |
| **Audit sensitivity** | High if financial, trust, or identity |
| **Immutable snapshots** | Price, duration, policy on Booking — see date-time contract |

### ENT-ENG-023 — Booking

| Field | Value |
|-------|-------|
| **Owning module** | MOD-ENG-008 |
| **Lifecycle owner** | MOD-ENG-008 |
| **Privacy classification** | PII+Financial |
| **Retention direction** | No hard-delete |
| **Client exposure** | Customer; Provider |
| **Audit sensitivity** | High if financial, trust, or identity |
| **Immutable snapshots** | Price, duration, policy on Booking — see date-time contract |

### ENT-ENG-024 — Booking Line Item

| Field | Value |
|-------|-------|
| **Owning module** | MOD-ENG-008 |
| **Lifecycle owner** | MOD-ENG-008 |
| **Privacy classification** | Financial |
| **Retention direction** | Immutable with booking |
| **Client exposure** | Scoped API |
| **Audit sensitivity** | High if financial, trust, or identity |
| **Immutable snapshots** | Price, duration, policy on Booking — see date-time contract |

### ENT-ENG-025 — Price Snapshot

| Field | Value |
|-------|-------|
| **Owning module** | MOD-ENG-008 |
| **Lifecycle owner** | MOD-ENG-008 |
| **Privacy classification** | Financial |
| **Retention direction** | Immutable |
| **Client exposure** | Booking detail |
| **Audit sensitivity** | High if financial, trust, or identity |
| **Immutable snapshots** | Price, duration, policy on Booking — see date-time contract |

### ENT-ENG-026 — Duration Snapshot

| Field | Value |
|-------|-------|
| **Owning module** | MOD-ENG-008 |
| **Lifecycle owner** | MOD-ENG-008 |
| **Privacy classification** | Operational |
| **Retention direction** | Immutable |
| **Client exposure** | Booking detail |
| **Audit sensitivity** | High if financial, trust, or identity |
| **Immutable snapshots** | Price, duration, policy on Booking — see date-time contract |

### ENT-ENG-027 — Policy Snapshot

| Field | Value |
|-------|-------|
| **Owning module** | MOD-ENG-008 |
| **Lifecycle owner** | MOD-ENG-008 |
| **Privacy classification** | Operational |
| **Retention direction** | Immutable |
| **Client exposure** | Booking detail |
| **Audit sensitivity** | High if financial, trust, or identity |
| **Immutable snapshots** | Price, duration, policy on Booking — see date-time contract |

### ENT-ENG-028 — Attendance State

| Field | Value |
|-------|-------|
| **Owning module** | MOD-ENG-008 |
| **Lifecycle owner** | MOD-ENG-008 |
| **Privacy classification** | Operational |
| **Retention direction** | Transition only |
| **Client exposure** | Provider |
| **Audit sensitivity** | High if financial, trust, or identity |
| **Immutable snapshots** | Price, duration, policy on Booking — see date-time contract |

### ENT-ENG-029 — Consultation Request

| Field | Value |
|-------|-------|
| **Owning module** | MOD-ENG-009 |
| **Lifecycle owner** | MOD-ENG-009 |
| **Privacy classification** | PII+Private media |
| **Retention direction** | Retain per policy |
| **Client exposure** | Customer; Provider |
| **Audit sensitivity** | High if financial, trust, or identity |
| **Immutable snapshots** | Price, duration, policy on Booking — see date-time contract |

### ENT-ENG-030 — Consultation Proposal

| Field | Value |
|-------|-------|
| **Owning module** | MOD-ENG-009 |
| **Lifecycle owner** | MOD-ENG-009 |
| **Privacy classification** | Business |
| **Retention direction** | Expire |
| **Client exposure** | Customer; Provider |
| **Audit sensitivity** | High if financial, trust, or identity |
| **Immutable snapshots** | Price, duration, policy on Booking — see date-time contract |

### ENT-ENG-031 — Favourite

| Field | Value |
|-------|-------|
| **Owning module** | MOD-ENG-011 |
| **Lifecycle owner** | MOD-ENG-011 |
| **Privacy classification** | Preference |
| **Retention direction** | Delete allowed |
| **Client exposure** | Customer |
| **Audit sensitivity** | High if financial, trust, or identity |
| **Immutable snapshots** | Price, duration, policy on Booking — see date-time contract |

### ENT-ENG-032 — Beauty Routine

| Field | Value |
|-------|-------|
| **Owning module** | MOD-ENG-011 |
| **Lifecycle owner** | MOD-ENG-011 |
| **Privacy classification** | Preference |
| **Retention direction** | Delete allowed |
| **Client exposure** | Customer |
| **Audit sensitivity** | High if financial, trust, or identity |
| **Immutable snapshots** | Price, duration, policy on Booking — see date-time contract |

### ENT-ENG-033 — Notification

| Field | Value |
|-------|-------|
| **Owning module** | MOD-ENG-011 |
| **Lifecycle owner** | MOD-ENG-011 |
| **Privacy classification** | Operational |
| **Retention direction** | Retain window |
| **Client exposure** | Customer; Provider |
| **Audit sensitivity** | High if financial, trust, or identity |
| **Immutable snapshots** | Price, duration, policy on Booking — see date-time contract |

### ENT-ENG-034 — Waitlist Entry

| Field | Value |
|-------|-------|
| **Owning module** | MOD-ENG-011 |
| **Lifecycle owner** | MOD-ENG-011 |
| **Privacy classification** | Operational |
| **Retention direction** | Expire |
| **Client exposure** | Customer |
| **Audit sensitivity** | High if financial, trust, or identity |
| **Immutable snapshots** | Price, duration, policy on Booking — see date-time contract |

### ENT-ENG-035 — Waitlist Offer

| Field | Value |
|-------|-------|
| **Owning module** | MOD-ENG-011 |
| **Lifecycle owner** | MOD-ENG-011 |
| **Privacy classification** | Operational |
| **Retention direction** | Expire |
| **Client exposure** | Customer |
| **Audit sensitivity** | High if financial, trust, or identity |
| **Immutable snapshots** | Price, duration, policy on Booking — see date-time contract |

### ENT-ENG-036 — Review

| Field | Value |
|-------|-------|
| **Owning module** | MOD-ENG-012 |
| **Lifecycle owner** | MOD-ENG-012 |
| **Privacy classification** | Public+PII |
| **Retention direction** | Moderation |
| **Client exposure** | Public read |
| **Audit sensitivity** | High if financial, trust, or identity |
| **Immutable snapshots** | Price, duration, policy on Booking — see date-time contract |

### ENT-ENG-037 — Complaint

| Field | Value |
|-------|-------|
| **Owning module** | MOD-ENG-012 |
| **Lifecycle owner** | MOD-ENG-012 |
| **Privacy classification** | Sensitive |
| **Retention direction** | Retain |
| **Client exposure** | Customer; Case |
| **Audit sensitivity** | High if financial, trust, or identity |
| **Immutable snapshots** | Price, duration, policy on Booking — see date-time contract |

### ENT-ENG-038 — Support Case

| Field | Value |
|-------|-------|
| **Owning module** | MOD-ENG-012 |
| **Lifecycle owner** | MOD-ENG-012 |
| **Privacy classification** | Sensitive |
| **Retention direction** | Retain |
| **Client exposure** | Customer; Ops |
| **Audit sensitivity** | High if financial, trust, or identity |
| **Immutable snapshots** | Price, duration, policy on Booking — see date-time contract |

### ENT-ENG-039 — Safety Report

| Field | Value |
|-------|-------|
| **Owning module** | MOD-ENG-013 |
| **Lifecycle owner** | MOD-ENG-013 |
| **Privacy classification** | Highly sensitive |
| **Retention direction** | Retain |
| **Client exposure** | Case handlers |
| **Audit sensitivity** | High if financial, trust, or identity |
| **Immutable snapshots** | Price, duration, policy on Booking — see date-time contract |

### ENT-ENG-040 — Trust and Safety Case

| Field | Value |
|-------|-------|
| **Owning module** | MOD-ENG-013 |
| **Lifecycle owner** | MOD-ENG-013 |
| **Privacy classification** | Highly sensitive |
| **Retention direction** | Retain |
| **Client exposure** | Internal |
| **Audit sensitivity** | High if financial, trust, or identity |
| **Immutable snapshots** | Price, duration, policy on Booking — see date-time contract |

### ENT-ENG-041 — Moderation Case

| Field | Value |
|-------|-------|
| **Owning module** | MOD-ENG-013 |
| **Lifecycle owner** | MOD-ENG-013 |
| **Privacy classification** | Sensitive |
| **Retention direction** | Retain |
| **Client exposure** | Internal |
| **Audit sensitivity** | High if financial, trust, or identity |
| **Immutable snapshots** | Price, duration, policy on Booking — see date-time contract |

### ENT-ENG-042 — Protective Action

| Field | Value |
|-------|-------|
| **Owning module** | MOD-ENG-013 |
| **Lifecycle owner** | MOD-ENG-013 |
| **Privacy classification** | Internal |
| **Retention direction** | Append-only outcome |
| **Client exposure** | Internal |
| **Audit sensitivity** | High if financial, trust, or identity |
| **Immutable snapshots** | Price, duration, policy on Booking — see date-time contract |

### ENT-ENG-043 — Platform Operations Case

| Field | Value |
|-------|-------|
| **Owning module** | MOD-ENG-014 |
| **Lifecycle owner** | MOD-ENG-014 |
| **Privacy classification** | Internal |
| **Retention direction** | Retain |
| **Client exposure** | Internal |
| **Audit sensitivity** | High if financial, trust, or identity |
| **Immutable snapshots** | Price, duration, policy on Booking — see date-time contract |

### ENT-ENG-044 — Verification Review

| Field | Value |
|-------|-------|
| **Owning module** | MOD-ENG-014 |
| **Lifecycle owner** | MOD-ENG-014 |
| **Privacy classification** | Sensitive docs |
| **Retention direction** | Retain |
| **Client exposure** | Internal |
| **Audit sensitivity** | High if financial, trust, or identity |
| **Immutable snapshots** | Price, duration, policy on Booking — see date-time contract |

### ENT-ENG-045 — Payment Obligation

| Field | Value |
|-------|-------|
| **Owning module** | MOD-ENG-010 |
| **Lifecycle owner** | MOD-ENG-010 |
| **Privacy classification** | Financial |
| **Retention direction** | No hard-delete |
| **Client exposure** | Scoped |
| **Audit sensitivity** | High if financial, trust, or identity |
| **Immutable snapshots** | Price, duration, policy on Booking — see date-time contract |

### ENT-ENG-046 — Booking Credit Ledger Entry

| Field | Value |
|-------|-------|
| **Owning module** | MOD-ENG-010 |
| **Lifecycle owner** | MOD-ENG-010 |
| **Privacy classification** | Financial |
| **Retention direction** | Append-only |
| **Client exposure** | Customer; Ops |
| **Audit sensitivity** | High if financial, trust, or identity |
| **Immutable snapshots** | Price, duration, policy on Booking — see date-time contract |

### ENT-ENG-047 — Refund Review

| Field | Value |
|-------|-------|
| **Owning module** | MOD-ENG-010 |
| **Lifecycle owner** | MOD-ENG-010 |
| **Privacy classification** | Financial |
| **Retention direction** | Retain |
| **Client exposure** | Internal |
| **Audit sensitivity** | High if financial, trust, or identity |
| **Immutable snapshots** | Price, duration, policy on Booking — see date-time contract |

### ENT-ENG-048 — Audit Event

| Field | Value |
|-------|-------|
| **Owning module** | MOD-ENG-016 |
| **Lifecycle owner** | MOD-ENG-016 |
| **Privacy classification** | Internal |
| **Retention direction** | Append-only |
| **Client exposure** | Internal audit API |
| **Audit sensitivity** | High if financial, trust, or identity |
| **Immutable snapshots** | Price, duration, policy on Booking — see date-time contract |

### ENT-ENG-049 — Domain Event

| Field | Value |
|-------|-------|
| **Owning module** | MOD-ENG-016 |
| **Lifecycle owner** | MOD-ENG-016 |
| **Privacy classification** | Internal |
| **Retention direction** | Append-only |
| **Client exposure** | Internal |
| **Audit sensitivity** | High if financial, trust, or identity |
| **Immutable snapshots** | Price, duration, policy on Booking — see date-time contract |

### ENT-ENG-050 — Transactional Outbox Event

| Field | Value |
|-------|-------|
| **Owning module** | MOD-ENG-016 |
| **Lifecycle owner** | MOD-ENG-016 |
| **Privacy classification** | Internal |
| **Retention direction** | Process then archive |
| **Client exposure** | Worker |
| **Audit sensitivity** | High if financial, trust, or identity |
| **Immutable snapshots** | Price, duration, policy on Booking — see date-time contract |

### ENT-ENG-051 — Idempotency Record

| Field | Value |
|-------|-------|
| **Owning module** | MOD-ENG-016 |
| **Lifecycle owner** | MOD-ENG-016 |
| **Privacy classification** | Internal |
| **Retention direction** | TTL — OQ-ENG-005 |
| **Client exposure** | API |
| **Audit sensitivity** | High if financial, trust, or identity |
| **Immutable snapshots** | Price, duration, policy on Booking — see date-time contract |

### ENT-ENG-052 — Media Asset

| Field | Value |
|-------|-------|
| **Owning module** | MOD-ENG-015 |
| **Lifecycle owner** | MOD-ENG-015 |
| **Privacy classification** | Varies by class |
| **Retention direction** | Class policy |
| **Client exposure** | Grant-based |
| **Audit sensitivity** | High if financial, trust, or identity |
| **Immutable snapshots** | Price, duration, policy on Booking — see date-time contract |

### ENT-ENG-053 — Media Attachment

| Field | Value |
|-------|-------|
| **Owning module** | MOD-ENG-015 |
| **Lifecycle owner** | MOD-ENG-015 |
| **Privacy classification** | Varies |
| **Retention direction** | Unlink not orphan private |
| **Client exposure** | Scoped |
| **Audit sensitivity** | High if financial, trust, or identity |
| **Immutable snapshots** | Price, duration, policy on Booking — see date-time contract |

### ENT-ENG-054 — Upload Authorisation

| Field | Value |
|-------|-------|
| **Owning module** | MOD-ENG-015 |
| **Lifecycle owner** | MOD-ENG-015 |
| **Privacy classification** | Sensitive |
| **Retention direction** | Short TTL |
| **Client exposure** | Upload flow |
| **Audit sensitivity** | High if financial, trust, or identity |
| **Immutable snapshots** | Price, duration, policy on Booking — see date-time contract |

### ENT-ENG-055 — Policy Version

| Field | Value |
|-------|-------|
| **Owning module** | MOD-ENG-018 |
| **Lifecycle owner** | MOD-ENG-018 |
| **Privacy classification** | Public/Internal |
| **Retention direction** | Versioned |
| **Client exposure** | API read |
| **Audit sensitivity** | High if financial, trust, or identity |
| **Immutable snapshots** | Price, duration, policy on Booking — see date-time contract |

## Prohibited Relationship Examples

1. Consultation private media linked to public Portfolio without moderation gate
2. Customer direct reference to internal Case notes
3. Hard-delete of Booking or Payment Obligation
4. Discovery record exposing unpublished Provider

