# Module Ownership, Dependency and Responsibility Map

**Status:** `DECIDED`  
**Module count:** 18

## Module Dependency Diagram

```mermaid
flowchart TB
    M001[MOD-ENG-001 Identity]
    M004[MOD-ENG-004 Role Scope]
    M003[MOD-ENG-003 Provider Org]
    M005[MOD-ENG-005 Services]
    M006[MOD-ENG-006 Scheduling]
    M007[MOD-ENG-007 Discovery]
    M008[MOD-ENG-008 Booking]
    M016[MOD-ENG-016 Audit Outbox]
    M017[MOD-ENG-017 Adapters]
    M001 --> M004
    M004 --> M003
    M003 --> M005
    M005 --> M006
    M006 --> M007
    M006 --> M008
    M008 --> M016
    M016 --> M017
```

## Circular-Dependency Prevention Rules

1. Modules communicate through domain services or application layer — not direct persistence cross-writes.
2. MOD-ENG-016 consumes events; command modules emit via outbox only.
3. MOD-ENG-017 never owns business state.
4. Discovery module reads published projections; does not mutate Booking.

---

### MOD-ENG-001 — Identity and Access

| Field | Value |
|-------|-------|
| **Purpose** | Authentication boundary, sessions, linked sign-in |
| **Owned concepts** | Account; Session; Linked sign-in method |
| **Inbound dependencies** | MOD-ENG-002; MOD-ENG-004 |
| **Outbound dependencies** | MOD-ENG-016 |
| **Implementation priority** | critical |
| **Related domains** | Domain 07 |
| **Prohibited ownership** | Other modules' authoritative state |
| **API responsibility** | Operations in api-operation-catalog for this module |
| **Event responsibility** | Emit via outbox on state change |
| **Audit responsibility** | High-risk commands audited |

### MOD-ENG-002 — Accounts and Person Context

| Field | Value |
|-------|-------|
| **Purpose** | Customer and person profile context |
| **Owned concepts** | Person context; Customer profile |
| **Inbound dependencies** | MOD-ENG-001 |
| **Outbound dependencies** | MOD-ENG-011; MOD-ENG-012 |
| **Implementation priority** | critical |
| **Related domains** | Domain 07; Domain 12 |
| **Prohibited ownership** | Other modules' authoritative state |
| **API responsibility** | Operations in api-operation-catalog for this module |
| **Event responsibility** | Emit via outbox on state change |
| **Audit responsibility** | High-risk commands audited |

### MOD-ENG-003 — Provider Organisation, Branch and Team

| Field | Value |
|-------|-------|
| **Purpose** | Provider org structure and publication readiness |
| **Owned concepts** | Provider Organisation; Branch; Team membership; Invitation |
| **Inbound dependencies** | MOD-ENG-001; MOD-ENG-004 |
| **Outbound dependencies** | MOD-ENG-005; MOD-ENG-006; MOD-ENG-007; MOD-ENG-008 |
| **Implementation priority** | critical |
| **Related domains** | Domain 07; Domain 13 |
| **Prohibited ownership** | Other modules' authoritative state |
| **API responsibility** | Operations in api-operation-catalog for this module |
| **Event responsibility** | Emit via outbox on state change |
| **Audit responsibility** | High-risk commands audited |

### MOD-ENG-004 — Role, Scope and Permission

| Field | Value |
|-------|-------|
| **Purpose** | Role assignments and permission enforcement |
| **Owned concepts** | Role assignment; Permission scope |
| **Inbound dependencies** | MOD-ENG-001; MOD-ENG-003 |
| **Outbound dependencies** | All operational modules |
| **Implementation priority** | critical |
| **Related domains** | Domain 07 |
| **Prohibited ownership** | Other modules' authoritative state |
| **API responsibility** | Operations in api-operation-catalog for this module |
| **Event responsibility** | Emit via outbox on state change |
| **Audit responsibility** | High-risk commands audited |

### MOD-ENG-005 — Service Taxonomy, Templates and Offerings

| Field | Value |
|-------|-------|
| **Purpose** | Catalogue and Provider offerings |
| **Owned concepts** | Service Taxonomy; Service Template; Provider Service Offering; Add-on |
| **Inbound dependencies** | MOD-ENG-018 |
| **Outbound dependencies** | MOD-ENG-006; MOD-ENG-007; MOD-ENG-008; MOD-ENG-009 |
| **Implementation priority** | critical |
| **Related domains** | Domain 09 |
| **Prohibited ownership** | Other modules' authoritative state |
| **API responsibility** | Operations in api-operation-catalog for this module |
| **Event responsibility** | Emit via outbox on state change |
| **Audit responsibility** | High-risk commands audited |

### MOD-ENG-006 — Professional Capability, Availability and Scheduling

| Field | Value |
|-------|-------|
| **Purpose** | Schedules, availability, leave, blocked time |
| **Owned concepts** | Professional schedule; Availability rule; Leave; Blocked time |
| **Inbound dependencies** | MOD-ENG-003; MOD-ENG-005 |
| **Outbound dependencies** | MOD-ENG-007; MOD-ENG-008 |
| **Implementation priority** | critical |
| **Related domains** | Domain 10 |
| **Prohibited ownership** | Other modules' authoritative state |
| **API responsibility** | Operations in api-operation-catalog for this module |
| **Event responsibility** | Emit via outbox on state change |
| **Audit responsibility** | High-risk commands audited |

### MOD-ENG-007 — Discovery, Search and Geographic Context

| Field | Value |
|-------|-------|
| **Purpose** | Public discovery and map search |
| **Owned concepts** | Searchable discovery record; Geographic context |
| **Inbound dependencies** | MOD-ENG-003; MOD-ENG-005; MOD-ENG-006 |
| **Outbound dependencies** | MOD-ENG-008 |
| **Implementation priority** | critical |
| **Related domains** | Domain 08 |
| **Prohibited ownership** | Other modules' authoritative state |
| **API responsibility** | Operations in api-operation-catalog for this module |
| **Event responsibility** | Emit via outbox on state change |
| **Audit responsibility** | High-risk commands audited |

### MOD-ENG-008 — Booking, Reservation and Attendance

| Field | Value |
|-------|-------|
| **Purpose** | Atomic booking, attendance, walk-in |
| **Owned concepts** | Booking; Reservation; Attendance; Walk-in; Snapshots |
| **Inbound dependencies** | MOD-ENG-003; MOD-ENG-005; MOD-ENG-006; MOD-ENG-004 |
| **Outbound dependencies** | MOD-ENG-010; MOD-ENG-011; MOD-ENG-016 |
| **Implementation priority** | critical |
| **Related domains** | Domain 10 |
| **Prohibited ownership** | Other modules' authoritative state |
| **API responsibility** | Operations in api-operation-catalog for this module |
| **Event responsibility** | Emit via outbox on state change |
| **Audit responsibility** | High-risk commands audited |

### MOD-ENG-009 — Consultation

| Field | Value |
|-------|-------|
| **Purpose** | Consultation request and proposal workflow |
| **Owned concepts** | Consultation Request; Consultation Proposal |
| **Inbound dependencies** | MOD-ENG-005; MOD-ENG-003; MOD-ENG-015 |
| **Outbound dependencies** | MOD-ENG-008; MOD-ENG-011 |
| **Implementation priority** | critical |
| **Related domains** | Domain 09 |
| **Prohibited ownership** | Other modules' authoritative state |
| **API responsibility** | Operations in api-operation-catalog for this module |
| **Event responsibility** | Emit via outbox on state change |
| **Audit responsibility** | High-risk commands audited |

### MOD-ENG-010 — Payment, Booking Credit, Refund and Finance Boundaries

| Field | Value |
|-------|-------|
| **Purpose** | Payment obligations and finance boundaries |
| **Owned concepts** | Payment Obligation; Booking Credit ledger; Refund review |
| **Inbound dependencies** | MOD-ENG-008 |
| **Outbound dependencies** | MOD-ENG-014; MOD-ENG-016; MOD-ENG-017 |
| **Implementation priority** | critical |
| **Related domains** | Domain 11 |
| **Prohibited ownership** | Other modules' authoritative state |
| **API responsibility** | Operations in api-operation-catalog for this module |
| **Event responsibility** | Emit via outbox on state change |
| **Audit responsibility** | High-risk commands audited |

### MOD-ENG-011 — Customer Experience, Favourites, Routines and Notifications

| Field | Value |
|-------|-------|
| **Purpose** | CX continuity and notification orchestration |
| **Owned concepts** | Favourite; Beauty Routine; Notification; Waitlist |
| **Inbound dependencies** | MOD-ENG-002; MOD-ENG-008; MOD-ENG-009 |
| **Outbound dependencies** | MOD-ENG-016; MOD-ENG-017 |
| **Implementation priority** | high |
| **Related domains** | Domain 12 |
| **Prohibited ownership** | Other modules' authoritative state |
| **API responsibility** | Operations in api-operation-catalog for this module |
| **Event responsibility** | Emit via outbox on state change |
| **Audit responsibility** | High-risk commands audited |

### MOD-ENG-012 — Reviews, Complaints and Support Cases

| Field | Value |
|-------|-------|
| **Purpose** | Reviews and support intake |
| **Owned concepts** | Review; Complaint; Support Case |
| **Inbound dependencies** | MOD-ENG-002; MOD-ENG-008 |
| **Outbound dependencies** | MOD-ENG-013; MOD-ENG-014 |
| **Implementation priority** | high |
| **Related domains** | Domain 12 |
| **Prohibited ownership** | Other modules' authoritative state |
| **API responsibility** | Operations in api-operation-catalog for this module |
| **Event responsibility** | Emit via outbox on state change |
| **Audit responsibility** | High-risk commands audited |

### MOD-ENG-013 — Trust, Safety, Moderation and Protective Actions

| Field | Value |
|-------|-------|
| **Purpose** | Safety, moderation, protective enforcement |
| **Owned concepts** | Safety Report; Moderation case; Protective Action |
| **Inbound dependencies** | MOD-ENG-012; MOD-ENG-015 |
| **Outbound dependencies** | MOD-ENG-014; MOD-ENG-016 |
| **Implementation priority** | critical |
| **Related domains** | Domain 15 |
| **Prohibited ownership** | Other modules' authoritative state |
| **API responsibility** | Operations in api-operation-catalog for this module |
| **Event responsibility** | Emit via outbox on state change |
| **Audit responsibility** | High-risk commands audited |

### MOD-ENG-014 — Platform Operations and Controlled Administration

| Field | Value |
|-------|-------|
| **Purpose** | Internal ops cases and governance |
| **Owned concepts** | Platform operations Case; Verification review |
| **Inbound dependencies** | MOD-ENG-004; MOD-ENG-013 |
| **Outbound dependencies** | MOD-ENG-016 |
| **Implementation priority** | critical |
| **Related domains** | Domain 14 |
| **Prohibited ownership** | Other modules' authoritative state |
| **API responsibility** | Operations in api-operation-catalog for this module |
| **Event responsibility** | Emit via outbox on state change |
| **Audit responsibility** | High-risk commands audited |

### MOD-ENG-015 — Media and Secure File Access

| Field | Value |
|-------|-------|
| **Purpose** | Upload auth, metadata, access grants |
| **Owned concepts** | Media asset; Media attachment; Upload authorisation |
| **Inbound dependencies** | MOD-ENG-004 |
| **Outbound dependencies** | MOD-ENG-009; MOD-ENG-012; MOD-ENG-013; MOD-ENG-017 |
| **Implementation priority** | critical |
| **Related domains** | Domain 15 |
| **Prohibited ownership** | Other modules' authoritative state |
| **API responsibility** | Operations in api-operation-catalog for this module |
| **Event responsibility** | Emit via outbox on state change |
| **Audit responsibility** | High-risk commands audited |

### MOD-ENG-016 — Audit, Domain Events, Outbox and Background Jobs

| Field | Value |
|-------|-------|
| **Purpose** | Append-only audit, outbox, job orchestration |
| **Owned concepts** | Audit Event; Domain Event; Outbox; Idempotency record |
| **Inbound dependencies** | All command modules |
| **Outbound dependencies** | MOD-ENG-017 |
| **Implementation priority** | critical |
| **Related domains** | Domain 15 |
| **Prohibited ownership** | Other modules' authoritative state |
| **API responsibility** | Operations in api-operation-catalog for this module |
| **Event responsibility** | Emit via outbox on state change |
| **Audit responsibility** | High-risk commands audited |

### MOD-ENG-017 — External Integration Adapters

| Field | Value |
|-------|-------|
| **Purpose** | SMS, push, email, payment, storage adapters |
| **Owned concepts** | External provider delivery reference |
| **Inbound dependencies** | MOD-ENG-016 |
| **Outbound dependencies** | None outbound to domain |
| **Implementation priority** | high |
| **Related domains** | Domain 05 |
| **Prohibited ownership** | Other modules' authoritative state |
| **API responsibility** | Operations in api-operation-catalog for this module |
| **Event responsibility** | Emit via outbox on state change |
| **Audit responsibility** | High-risk commands audited |

### MOD-ENG-018 — Reference Data, Policy Versions and Controlled Configuration

| Field | Value |
|-------|-------|
| **Purpose** | Taxonomy seeds and policy versions |
| **Owned concepts** | Policy version; Controlled configuration |
| **Inbound dependencies** | None |
| **Outbound dependencies** | MOD-ENG-005; MOD-ENG-013; MOD-ENG-014 |
| **Implementation priority** | high |
| **Related domains** | Domain 09 |
| **Prohibited ownership** | Other modules' authoritative state |
| **API responsibility** | Operations in api-operation-catalog for this module |
| **Event responsibility** | Emit via outbox on state change |
| **Audit responsibility** | High-risk commands audited |

## Prohibited Module-Coupling Examples

1. MOD-ENG-007 writing Booking rows directly
2. MOD-ENG-017 storing payment truth in adapter logs only
3. MOD-ENG-011 bypassing MOD-ENG-008 for confirmation
4. Client modules — none exist; apps are not backend modules

