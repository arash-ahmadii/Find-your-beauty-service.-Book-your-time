# Professional Membership and Assignment Model

**Status:** `DECIDED`  
**Related:** [provider-organisation-and-branch-model.md](provider-organisation-and-branch-model.md) | [roles-permissions-and-scope-model.md](roles-permissions-and-scope-model.md)

## Professional Definition

A **Professional** is a Person who performs one or more beauty services on the platform. Professional is a relationship between a Person and a Provider Organisation (and optionally specific Branches), not a separate Person record.

## Profession Versus Role Distinction

| Concept | Definition | Examples |
|---------|------------|----------|
| **Profession** | Service specialty label describing what services a person performs | Barber, Hair Stylist, Nail Artist, Makeup Artist, Lash Artist, Brow Specialist, Skin Specialist, Massage Therapist |
| **Role** | Permission assignment governing what actions a person may take | Owner, Manager, Reception, Professional, Finance Access |

**Profession is not a Role.** A Professional (role) may hold one or more Profession labels. An Owner may have zero Profession labels if they do not perform services.

## Membership Relationship

**Membership** is the association between a Person and a Provider Organisation as a team member. Membership carries:

- One or more role assignments (Owner, Manager, Reception, Professional, Finance Access)
- Scope (Organisation and/or Branch level)
- Status (invited, active, deactivated, removed)

## Professional Assignment to Organisation and Branch

A **Professional Assignment** is the specific linkage of a Professional to:

- A Provider Organisation
- One or more Branches within that organisation
- A set of services they may perform (service scope — future catalogue domain)
- Availability scope (future availability domain)
- Portfolio scope

Every professional-to-organisation or professional-to-branch relationship must have explicit:

| Dimension | Required |
|-----------|----------|
| Status | `DECIDED` |
| Role scope | `DECIDED` |
| Service scope | `DECIDED` |
| Availability scope | `DECIDED` |

## Assignment Status Model

See [SM-IDORG-005](identity-and-organisation-state-atlas.md#sm-idorg-005--professional-assignment-lifecycle).

| State | Meaning |
|-------|---------|
| Invited | Invitation sent; not yet accepted |
| Active | Performing services within scope |
| On Leave | Temporarily not accepting bookings; assignment preserved |
| Deactivated | No longer performing; historical data preserved |
| Removed | Membership ended; historical data preserved |

## Service Assignment Scope

Customers must only see bookable services valid for the **selected professional** and **selected branch** ([FR-IDORG-019](functional-requirements-catalog.md#fr-idorg-019--customer-sees-scoped-services-only)).

| Rule | Detail |
|------|--------|
| Service visible to customer | Professional has service in scope AND branch offers service AND organisation Published |
| Service not in professional scope | Not bookable for that professional |
| Service not in branch scope | Not bookable at that branch |

## Availability Scope

Professional availability is scoped to assigned branches. Availability rules defined in future Availability domain; scope boundary defined here.

## Portfolio Scope

| Rule | Detail |
|------|--------|
| Portfolio belongs to Professional within organisation context | `DECIDED` |
| Public portfolio requires organisation Published state | `DECIDED` |
| Portfolio portability on departure | `OPEN_DECISION` — [OQ-IDORG-015](identity-organisation-open-decisions.md#oq-idorg-015--portfolio-portability-rules) |

## Professional Public Visibility

| Condition | Publicly Visible |
|-----------|------------------|
| Organisation Published + Assignment Active + Professional has public profile | Yes, within branch/organisation page |
| Organisation Draft or not Published | No |
| Assignment Deactivated or Removed | No for new discovery; historical reviews may remain |

A Professional is never a separate Map Pin.

## Independent Professional Model

An Independent Professional operates as a Provider Organisation where:

- The Owner may also be the sole Professional
- One branch (bookable location) may exist
- V1 UI simplifies team management
- Data model supports future team growth

## Working in Multiple Branches or Organisations

| Capability | V1 | Future |
|------------|-----|--------|
| Multiple branches, same organisation | Data model supports | `DECIDED` |
| Multiple organisations | Data model supports | `FUTURE_PHASE` UI; explicit scope per assignment required |
| Cross-organisation without clear scope | Forbidden | [RISK-IDORG-014](identity-organisation-risk-register.md#risk-idorg-014--cross-organisation-scope-confusion) |

## V1 Simplification Boundaries

| Simplification | Data Model Must Still Support |
|----------------|------------------------------|
| Single-branch UI for independent professional | Multi-branch |
| Single-organisation UI | Multi-organisation assignment |
| Owner-as-only-professional default | Separate owner and professional members |

## Owner-Professional Dual Role

| Rule | Detail |
|------|--------|
| Owner may also hold Professional role | `DECIDED` |
| Owner may not perform services | `DECIDED` — valid state |
| Permissions are union of role assignments within scope | `DECIDED` |
| Owner-Professional sees both management and service delivery data within scope | `DECIDED` |

## Manager-Professional Dual Role

| Rule | Detail |
|------|--------|
| Manager may also be Professional | `DECIDED` |
| Manager access bounded by organisation/branch scope | `DECIDED` |
| Manager does not automatically receive Finance Access | `DECIDED` |

## Professional Leave, Deactivation, and Reassignment

| Action | New Bookings | Existing Future Bookings | Historical Bookings |
|--------|--------------|--------------------------|---------------------|
| On Leave | Blocked for professional | Preserved; reassignment policy — `ASSUMPTION` | Preserved |
| Deactivated | Blocked | Preserved with professional attribution | Preserved |
| Removed from branch | Blocked at branch | Preserved | Preserved |
| Leaves organisation | Blocked org-wide | Preserved | Preserved |

Historical appointments after professional departure remain valid and attributed to the professional who served ([FR-IDORG-020](functional-requirements-catalog.md#fr-idorg-020--historical-booking-preservation-on-departure)).

## Customer Visibility Implications

| Data | Visible to Customer After Deactivation |
|------|----------------------------------------|
| Professional name on past booking | Yes |
| Professional in discovery | No |
| Professional portfolio on public profile | No |
| Reviews of professional | Yes (historical) |

## Future Portability Considerations

| Topic | Status |
|-------|--------|
| Professional moves to new organisation | `FUTURE_PHASE` — reviews may stay with org |
| Portfolio follows professional | `OPEN_DECISION` |
| Employment history visible to customers | `OPEN_DECISION` — [OQ-IDORG-014](identity-organisation-open-decisions.md#oq-idorg-014--customer-visibility-of-employment-history) |

## Assignment Diagram

```mermaid
flowchart LR
    PER[Person]
    ACC[Account]
    PER --> ACC
    PER --> MEM[Organisation Membership]
    MEM --> PO[Provider Organisation]
    MEM --> ROLES[Roles: Owner / Manager / etc.]
    PER --> PA[Professional Assignment]
    PA --> PO
    PA --> B1[Branch A]
    PA --> B2[Branch B]
    PA --> PROF_LABELS[Profession Labels]
    PA --> SVC_SCOPE[Service Scope]
    PA --> AVAIL_SCOPE[Availability Scope]
```

## Membership Lifecycle State Diagram

```mermaid
stateDiagram-v2
    [*] --> Invited: Owner invites
    Invited --> Active: Member accepts
    Invited --> Expired: Invitation expires - OPEN_DECISION
    Active --> OnLeave: Member or manager sets leave
    OnLeave --> Active: Return from leave
    Active --> Deactivated: Deactivate
    Deactivated --> Active: Reactivate - ASSUMPTION
    Active --> Removed: Remove from organisation
    Deactivated --> Removed: Remove from organisation
    Removed --> [*]
```

## Professional Assignment Rules Table

| Rule ID | Rule | Status |
|---------|------|--------|
| PAR-001 | Assignment requires Active membership | `DECIDED` |
| PAR-002 | Assignment scoped to explicit branch list | `DECIDED` |
| PAR-003 | Service scope is subset of branch-available services | `DECIDED` |
| PAR-004 | Deactivated assignment removes professional from public discovery | `DECIDED` |
| PAR-005 | Historical bookings retain professional reference | `DECIDED` |
| PAR-006 | One person may have assignments in multiple organisations with independent scope | `DECIDED` |
| PAR-007 | Customer booking must specify professional and branch when required by service | `DECIDED` |
| PAR-008 | Map Pin never represents professional directly | `DECIDED` |

## Forbidden Assumptions

| Forbidden Assumption | Correct Model |
|---------------------|---------------|
| Every Professional is an Owner | Owner and Professional are separate role assignments |
| Every Owner performs services | Owner may have zero Profession labels |
| Every Provider Organisation has only one Branch | Multi-branch supported |
| Map Pin equals Professional | Map Pin equals Branch/location |
| Profession grants management permissions | Role grants permissions |
| Role grants service capability | Profession labels define service types |
| Removing professional deletes booking history | History preserved |
| Professional assignment implies Finance Access | Finance Access is separate role |
| Membership in organisation A grants access to organisation B | Scoped per organisation |
| Deactivation deletes audit records | Audit preserved |

## Related Requirements and Scenarios

- [FR-IDORG-018](functional-requirements-catalog.md#fr-idorg-018--professional-assignment) — Professional assignment
- [FR-IDORG-019](functional-requirements-catalog.md#fr-idorg-019--customer-sees-scoped-services-only) — Scoped visibility
- [FR-IDORG-020](functional-requirements-catalog.md#fr-idorg-020--historical-booking-preservation-on-departure) — Historical preservation
- [SCN-IDORG-013](scenario-and-acceptance-catalog.md#scn-idorg-013--owner-invites-professional) through [SCN-IDORG-018](scenario-and-acceptance-catalog.md#scn-idorg-018--professional-at-multiple-branches)
