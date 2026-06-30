# Access Responsibility Matrix

**Status:** `DECIDED`  
**Related:** [roles-permissions-and-scope-model.md](roles-permissions-and-scope-model.md) | [platform-team-and-internal-access-model.md](platform-team-and-internal-access-model.md)

Permission values used in this document:

| Value | Meaning |
|-------|---------|
| VIEW | Read access within scope |
| CREATE | Create new records within scope |
| UPDATE | Modify existing records within scope |
| APPROVE | Approve or authorise within scope |
| OVERRIDE | Override normal policy (platform or owner) |
| EXPORT | Export data (always audited) |
| AUDIT | View audit trail |
| NO_ACCESS | Explicitly denied |
| UNVERIFIED | Access gated on verification state; not available until Approved |

Scope note: All provider roles are limited to assigned organisation/branch scope unless stated.

---

## Provider-Side Role Matrix

| Capability Area | Owner | Manager | Reception | Professional | Finance Access | Notes |
| --------------- | ----- | ------- | --------- | ------------ | -------------- | ----- |
| organisation profile | UPDATE | VIEW | VIEW | NO_ACCESS | NO_ACCESS | Manager UPDATE in assigned scope only |
| branch profile | UPDATE | UPDATE | VIEW | VIEW | NO_ACCESS | Professional VIEW assigned branches only |
| public visibility | UPDATE | NO_ACCESS | NO_ACCESS | NO_ACCESS | NO_ACCESS | Owner publishes/pauses |
| services | UPDATE | UPDATE | VIEW | VIEW | NO_ACCESS | Future Service Catalogue domain |
| pricing | UPDATE | UPDATE | VIEW | NO_ACCESS | VIEW | Finance VIEW only |
| availability | UPDATE | UPDATE | VIEW | UPDATE | NO_ACCESS | Professional UPDATE own availability only |
| team membership | CREATE | CREATE | NO_ACCESS | NO_ACCESS | NO_ACCESS | Manager CREATE if delegated — ASSUMPTION |
| role assignment | UPDATE | UNVERIFIED | NO_ACCESS | NO_ACCESS | NO_ACCESS | Owner only in V1 |
| booking creation | CREATE | CREATE | CREATE | VIEW | NO_ACCESS | Professional VIEW own schedule |
| booking modification | UPDATE | UPDATE | UPDATE | UPDATE | NO_ACCESS | Professional UPDATE own assigned only |
| cancellation | UPDATE | UPDATE | UPDATE | UNVERIFIED | NO_ACCESS | Professional cancellation policy — ASSUMPTION |
| check-in | UPDATE | UPDATE | UPDATE | UPDATE | NO_ACCESS | |
| completion | UPDATE | UPDATE | VIEW | UPDATE | NO_ACCESS | Professional UPDATE own assigned |
| customer details | VIEW | VIEW | VIEW | VIEW | VIEW | Scoped; Finance minimum necessary |
| customer history | VIEW | VIEW | VIEW | NO_ACCESS | NO_ACCESS | Professional NO cross-booking history |
| portfolio | UPDATE | VIEW | NO_ACCESS | UPDATE | NO_ACCESS | Professional UPDATE own only |
| reviews | VIEW | VIEW | VIEW | VIEW | NO_ACCESS | Professional VIEW own reviews |
| complaints | VIEW | VIEW | CREATE | UNVERIFIED | NO_ACCESS | Professional escalate only |
| financial dashboard | VIEW | NO_ACCESS | NO_ACCESS | NO_ACCESS | VIEW | |
| settlement | VIEW | NO_ACCESS | NO_ACCESS | NO_ACCESS | VIEW | |
| payout settings | UPDATE | NO_ACCESS | NO_ACCESS | NO_ACCESS | UPDATE | |
| verification documents | CREATE | NO_ACCESS | NO_ACCESS | NO_ACCESS | NO_ACCESS | Owner submits; platform reviews |
| reports | VIEW | VIEW | NO_ACCESS | NO_ACCESS | VIEW | Manager operational reports only |
| exports | EXPORT | UNVERIFIED | NO_ACCESS | NO_ACCESS | EXPORT | Manager export requires Owner — ASSUMPTION |
| audit history | AUDIT | UNVERIFIED | NO_ACCESS | NO_ACCESS | AUDIT | Finance AUDIT finance events only |

---

## Platform-Side Role Matrix

| Capability Area | Super Admin | Operations Admin | Verification Reviewer | Support Agent | Finance Operations | Moderator | Analyst | Notes |
| --------------- | ----------- | ---------------- | --------------------- | ------------- | ------------------ | --------- | ------- | ----- |
| organisation profile | VIEW | VIEW | VIEW | VIEW | VIEW | VIEW | VIEW | Support VIEW case-scoped |
| branch profile | VIEW | VIEW | VIEW | VIEW | VIEW | VIEW | VIEW | |
| public visibility | OVERRIDE | UPDATE | NO_ACCESS | NO_ACCESS | NO_ACCESS | NO_ACCESS | NO_ACCESS | Platform suspension |
| services | VIEW | VIEW | NO_ACCESS | VIEW | VIEW | VIEW | VIEW | |
| pricing | VIEW | VIEW | NO_ACCESS | VIEW | VIEW | NO_ACCESS | VIEW | |
| availability | VIEW | VIEW | NO_ACCESS | VIEW | NO_ACCESS | NO_ACCESS | VIEW | |
| team membership | VIEW | VIEW | NO_ACCESS | VIEW | NO_ACCESS | NO_ACCESS | NO_ACCESS | |
| role assignment | OVERRIDE | NO_ACCESS | NO_ACCESS | NO_ACCESS | NO_ACCESS | NO_ACCESS | NO_ACCESS | |
| booking creation | NO_ACCESS | NO_ACCESS | NO_ACCESS | NO_ACCESS | NO_ACCESS | NO_ACCESS | NO_ACCESS | Platform does not book |
| booking modification | OVERRIDE | UPDATE | NO_ACCESS | UPDATE | NO_ACCESS | NO_ACCESS | NO_ACCESS | Support case-scoped |
| cancellation | OVERRIDE | UPDATE | NO_ACCESS | UPDATE | NO_ACCESS | NO_ACCESS | NO_ACCESS | |
| check-in | NO_ACCESS | NO_ACCESS | NO_ACCESS | NO_ACCESS | NO_ACCESS | NO_ACCESS | NO_ACCESS | |
| completion | NO_ACCESS | NO_ACCESS | NO_ACCESS | NO_ACCESS | NO_ACCESS | NO_ACCESS | NO_ACCESS | |
| customer details | VIEW | VIEW | NO_ACCESS | VIEW | VIEW | NO_ACCESS | NO_ACCESS | Support case-scoped |
| customer history | VIEW | VIEW | NO_ACCESS | VIEW | VIEW | NO_ACCESS | NO_ACCESS | |
| portfolio | VIEW | VIEW | NO_ACCESS | VIEW | NO_ACCESS | UPDATE | NO_ACCESS | Moderator moderates |
| reviews | VIEW | VIEW | NO_ACCESS | VIEW | NO_ACCESS | UPDATE | VIEW | |
| complaints | VIEW | VIEW | NO_ACCESS | UPDATE | VIEW | UPDATE | NO_ACCESS | |
| financial dashboard | VIEW | VIEW | NO_ACCESS | NO_ACCESS | VIEW | NO_ACCESS | VIEW | Analyst aggregate |
| settlement | UPDATE | VIEW | NO_ACCESS | NO_ACCESS | UPDATE | NO_ACCESS | VIEW | |
| payout settings | UPDATE | VIEW | NO_ACCESS | NO_ACCESS | UPDATE | NO_ACCESS | NO_ACCESS | |
| verification documents | VIEW | VIEW | VIEW | UNVERIFIED | NO_ACCESS | NO_ACCESS | NO_ACCESS | Support UNVERIFIED unless case |
| reports | VIEW | VIEW | VIEW | VIEW | VIEW | VIEW | VIEW | |
| exports | EXPORT | EXPORT | NO_ACCESS | NO_ACCESS | EXPORT | NO_ACCESS | NO_ACCESS | All exports audited |
| audit history | AUDIT | AUDIT | AUDIT | AUDIT | AUDIT | AUDIT | NO_ACCESS | Analyst NO raw audit |

---

## Data-Classification Access Matrix

| Data Category | Customer | Provider Owner | Manager | Reception | Professional | Finance Access | Platform Roles | Notes |
| ------------- | -------- | -------------- | ------- | --------- | ------------ | -------------- | -------------- | ----- |
| public marketplace data | VIEW | VIEW | VIEW | VIEW | VIEW | VIEW | VIEW | Unauthenticated browse for public subset |
| operational data | NO_ACCESS | VIEW | VIEW | VIEW | VIEW | VIEW | VIEW | Scoped to org/branch |
| customer personal data | VIEW | VIEW | VIEW | VIEW | VIEW | VIEW | VIEW | Platform case-scoped; Finance minimum |
| provider verification data | NO_ACCESS | CREATE | NO_ACCESS | NO_ACCESS | NO_ACCESS | NO_ACCESS | VIEW | Reviewer VIEW assigned queue |
| sensitive consultation media | VIEW | NO_ACCESS | UNVERIFIED | NO_ACCESS | VIEW | NO_ACCESS | UNVERIFIED | Assigned professional only |
| finance-sensitive data | VIEW | VIEW | NO_ACCESS | NO_ACCESS | NO_ACCESS | VIEW | VIEW | Customer VIEW own only |
| audit data | NO_ACCESS | AUDIT | UNVERIFIED | NO_ACCESS | NO_ACCESS | AUDIT | AUDIT | Customer NO audit access |

---

## Related Documents

- [functional-requirements-catalog.md](functional-requirements-catalog.md) — FR-IDORG-015 through FR-IDORG-028
- [identity-organisation-risk-register.md](identity-organisation-risk-register.md) — RISK-IDORG-002 through RISK-IDORG-005
