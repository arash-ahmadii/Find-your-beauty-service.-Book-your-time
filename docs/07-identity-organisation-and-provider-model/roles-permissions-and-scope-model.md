# Roles, Permissions and Scope Model

**Status:** `DECIDED`  
**Related:** [platform-team-and-internal-access-model.md](platform-team-and-internal-access-model.md) | [access-responsibility-matrix.md](access-responsibility-matrix.md)

## Core Principles

| Principle | Status |
|-----------|--------|
| Role is not Profession | `DECIDED` |
| Permissions must be scoped | `DECIDED` |
| Role assignment never applies globally across all organisations/branches | `DECIDED` |
| Finance Access is a permission scope and provider-side role, not a separate app | `DECIDED` |
| High-risk access changes require audit events | `DECIDED` |

## Scope Levels

| Scope | Code | Meaning |
|-------|------|---------|
| Self | `SELF` | Actor's own data only |
| Assigned Professional | `ASSIGNED_PROFESSIONAL` | Bookings and customers for services the actor performs |
| Branch | `BRANCH` | All data within a specific branch |
| Organisation | `ORGANISATION` | All data within the provider organisation |
| Platform | `PLATFORM` | Platform-wide internal access (platform roles only) |
| None | `NONE` | Explicitly no access |

## Foundational Rule

> **A role assignment is valid only within its assigned scope and does not imply access outside that scope.**

Every permission check must evaluate: **Role + Scope + Context + Resource ownership**.

---

## Provider-Side Roles

### Owner

| Attribute | Value |
|-----------|-------|
| **Purpose** | Full organisational authority within the Provider Organisation |
| **Default capabilities** | All organisation and branch management; team invitation; role assignment; publication (after Approved); finance access by default; verification submission |
| **Prohibited capabilities** | Platform administration; access to other organisations; bypass platform suspension |
| **Allowed scope** | `ORGANISATION` (may be restricted to specific branches if configured — `ASSUMPTION`) |
| **Branch scope** | All branches in organisation |
| **Organisation scope** | Full organisation |
| **Customer-data visibility** | All customers with bookings at organisation |
| **Booking-data visibility** | All bookings at organisation |
| **Finance-data visibility** | Full organisation finance |
| **Settings visibility** | Full organisation and branch settings |
| **Audit-sensitive actions** | Role grants/revokes; publication; ownership settings; finance access delegation |
| **Escalation requirements** | Platform suspension requires platform action |
| **Future configurable permissions** | `OPEN_DECISION` — [OQ-IDORG-011](identity-organisation-open-decisions.md#oq-idorg-011--configurable-permission-model) |

### Manager

| Attribute | Value |
|-----------|-------|
| **Purpose** | Operational management within assigned scope |
| **Default capabilities** | Branch operations; team coordination; booking management; schedule management (future domain); limited settings |
| **Prohibited capabilities** | Ownership transfer; Finance Access grant (unless also Owner); verification document access; settlement configuration |
| **Allowed scope** | `BRANCH` or `ORGANISATION` as assigned by Owner |
| **Branch scope** | Assigned branch(es) only |
| **Organisation scope** | Only if explicitly assigned at organisation level |
| **Customer-data visibility** | Customers with bookings in scope |
| **Booking-data visibility** | All bookings in scope |
| **Finance-data visibility** | `NONE` by default |
| **Settings visibility** | Branch settings in scope; not ownership settings |
| **Audit-sensitive actions** | Role assignment within delegated authority — `OPEN_DECISION` |
| **Escalation requirements** | Finance or ownership changes require Owner |
| **Future configurable permissions** | `DECIDED` — Owner may configure bounded manager permissions |

### Reception

| Attribute | Value |
|-----------|-------|
| **Purpose** | Front-desk booking operations and customer check-in |
| **Default capabilities** | Create/modify bookings; check-in; view customer contact for today's appointments; view schedule |
| **Prohibited capabilities** | Financial reports; settlement data; ownership settings; verification documents; role assignment; pricing changes — `ASSUMPTION` |
| **Allowed scope** | `BRANCH` as assigned |
| **Branch scope** | Assigned branch(es) |
| **Organisation scope** | `NONE` |
| **Customer-data visibility** | Customers with active/upcoming bookings at branch |
| **Booking-data visibility** | Branch bookings |
| **Finance-data visibility** | `NONE` |
| **Settings visibility** | `NONE` |
| **Audit-sensitive actions** | Booking modifications; check-in |
| **Escalation requirements** | Cancellations outside policy require Manager — `ASSUMPTION` |
| **Future configurable permissions** | Limited |

### Professional

| Attribute | Value |
|-----------|-------|
| **Purpose** | Service delivery |
| **Default capabilities** | View assigned bookings; view customer info necessary for service; mark completion; manage own availability (future domain); manage own portfolio |
| **Prohibited capabilities** | Other professionals' bookings; organisation settings; financial data; team management; verification documents |
| **Allowed scope** | `ASSIGNED_PROFESSIONAL` |
| **Branch scope** | Branches where assigned |
| **Organisation scope** | `NONE` for management; assignment context only |
| **Customer-data visibility** | Customers for assigned bookings only |
| **Booking-data visibility** | Own assigned bookings only |
| **Finance-data visibility** | `NONE` |
| **Settings visibility** | Own professional profile only |
| **Audit-sensitive actions** | Booking completion; consultation media access |
| **Escalation requirements** | Booking disputes to Manager |
| **Future configurable permissions** | Minimal |

### Finance Access

| Attribute | Value |
|-----------|-------|
| **Purpose** | Financial visibility and operations within organisation |
| **Default capabilities** | View financial dashboard; view settlement data; export financial reports (if granted) |
| **Prohibited capabilities** | Ownership settings; role assignment; verification documents; unrelated customer PII beyond finance necessity |
| **Allowed scope** | `ORGANISATION` as granted by Owner |
| **Branch scope** | Organisation-wide finance (not branch-scoped in V1) — `ASSUMPTION` |
| **Organisation scope** | As granted |
| **Customer-data visibility** | Minimum necessary for financial reconciliation |
| **Booking-data visibility** | Bookings with financial impact |
| **Finance-data visibility** | Full organisation finance within grant |
| **Settings visibility** | Payout/settlement settings — `ASSUMPTION` |
| **Audit-sensitive actions** | Export; payout configuration changes |
| **Escalation requirements** | Owner grants and revokes Finance Access |
| **Future configurable permissions** | `OPEN_DECISION` |

---

## Capability Matrix (Summary)

| Capability | Owner | Manager | Reception | Professional | Finance Access |
|------------|-------|---------|-----------|--------------|----------------|
| Organisation profile | Full | View/Update in scope | View | None | None |
| Branch profile | Full | Update in scope | View | View assigned | None |
| Public visibility control | Yes | No | No | No | No |
| Team invitation | Yes | Delegated — `ASSUMPTION` | No | No | No |
| Role assignment | Yes | Limited — `OPEN_DECISION` | No | No | No |
| Finance Access grant | Yes | No | No | No | No |
| Booking create/modify | Yes | In scope | In scope | Own only | None |
| Customer details | Org-wide | In scope | Branch bookings | Assigned only | Minimum |
| Financial dashboard | Yes | No | No | No | Yes |
| Settlement | Yes | No | No | No | Yes |
| Verification documents | Submit | No | No | No | No |
| Audit history | Yes | Limited | No | No | Finance only |

Full matrix: [access-responsibility-matrix.md](access-responsibility-matrix.md).

## Permission Escalation Matrix

| Action | Minimum Role | Audit Required |
|--------|-------------|----------------|
| Grant Owner role | Owner (or platform for initial creation) | Yes |
| Grant Finance Access | Owner | Yes |
| Grant Manager role | Owner | Yes |
| Revoke any role | Owner | Yes |
| Publish organisation | Owner (after Approved) | Yes |
| Pause organisation | Owner | Yes |
| View verification documents | Owner (submit), Platform reviewer | Yes |
| Export customer data | Owner | Yes |
| Export financial data | Owner or Finance Access | Yes |

## High-Risk Action Matrix

| Action | Risk | Mitigation |
|--------|------|------------|
| Grant Finance Access | Improper delegation — [RISK-IDORG-013](identity-organisation-risk-register.md#risk-idorg-013--improper-finance-access-delegation) | Owner-only grant; audit |
| Reception views finance | Data leakage — [RISK-IDORG-004](identity-organisation-risk-register.md#risk-idorg-004--reception-accessing-finance-data) | Default `NONE`; permission check |
| Manager exports customer list | PII exposure | Owner approval — `ASSUMPTION` |
| Role scope expansion | Escalation — [RISK-IDORG-002](identity-organisation-risk-register.md#risk-idorg-002--role-escalation) | Explicit scope on assignment |
| Cross-organisation access | Data leakage — [RISK-IDORG-014](identity-organisation-risk-register.md#risk-idorg-014--cross-organisation-data-leakage) | Organisation-scoped queries |

## Finance Visibility Matrix

| Data | Owner | Manager | Reception | Professional | Finance Access |
|------|-------|---------|-----------|--------------|----------------|
| Booking payment status | Yes | View in scope | View for checkout — `ASSUMPTION` | Own bookings | Yes |
| Settlement reports | Yes | No | No | No | Yes |
| Platform commission | Yes | No | No | No | Yes |
| Payout settings | Yes | No | No | No | View/Update — `ASSUMPTION` |
| Credit ledger (customer) | No | No | No | No | No |

## Audit Event Requirements

| Event | Required Fields |
|-------|-----------------|
| Role granted | Actor, target, role, scope, timestamp |
| Role revoked | Actor, target, role, scope, timestamp |
| Finance Access granted/revoked | Actor, target, scope, timestamp |
| Scope changed | Actor, target, old scope, new scope, timestamp |
| Organisation published/paused | Actor, organisation, new state, timestamp |

## Prohibited Permission Combinations

| Combination | Status | Reason |
|-------------|--------|--------|
| Reception + Finance Access without Owner intent | Discouraged | Separation of duties — `ASSUMPTION` |
| Professional role with Organisation scope for customer data | Forbidden | Professional limited to `ASSIGNED_PROFESSIONAL` |
| Platform role + Provider Owner role | Allowed but independent | Permissions do not cross boundaries |
| Finance Access without organisation scope | Invalid | Scope required |

## Dangerous Combinations Requiring Review

| Combination | Review Trigger |
|-------------|----------------|
| Single person holds Owner + only Finance Access on same org | Unusual; valid but audit |
| Manager with Organisation scope + Professional | Valid; ensure scope checks |
| Owner who is not Professional accessing customer consultation media | Requires service-delivery justification |

## Related Requirements

- [FR-IDORG-015](functional-requirements-catalog.md#fr-idorg-015--scoped-role-assignment) through [FR-IDORG-017](functional-requirements-catalog.md#fr-idorg-017--finance-access-delegation)
- [FR-IDORG-028](functional-requirements-catalog.md#fr-idorg-028--audit-trail-for-access-changes)
- [SCN-IDORG-014](scenario-and-acceptance-catalog.md#scn-idorg-014--owner-assigns-finance-access) through [SCN-IDORG-016](scenario-and-acceptance-catalog.md#scn-idorg-016--professional-sees-assigned-bookings-only)
