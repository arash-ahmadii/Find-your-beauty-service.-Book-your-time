# Team Invitation, Role Delegation and Offboarding Model

**Status:** `DECIDED`  
**Related:** [Domain 07 — Membership](../07-identity-organisation-and-provider-model/provider-team-membership-and-invitation-model.md)

## Invitation and Offboarding Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Invited
    Invited --> Accepted: user accepts
    Invited --> Expired: expiry boundary
    Invited --> Revoked: owner revokes
    Accepted --> Active
    Active --> Offboarding: removal initiated
    Offboarding --> Removed: access stopped
    Removed --> [*]: history preserved
```

## Role Delegation Matrix

| Action | Owner | Manager | Reception | Professional |
|--------|-------|---------|-----------|--------------|
| Invite Manager | Yes | No default | No | No |
| Invite Finance Access | Yes | No default | No | No |
| Invite Reception | Yes | Delegated | No | No |
| Invite Professional | Yes | Delegated | No | No |
| Grant Finance Access | Yes | No default | No | No |
| Revoke roles | Yes | Delegated limits | No | No |

High-risk roles: Manager, Finance Access, organisation-level delegation — `DECIDED`.

## Invitation Content Requirements

Every invitation includes: Organisation, Branch scope, role, permission scope, invited-by, status, expiration/invalidation — `DECIDED`. Expiry rules: OQ-PROVOPS-013.

## Offboarding Impact Matrix

| Impact | Required |
|--------|----------|
| Stop future availability | Yes |
| Stop unauthorised access | Yes |
| Preserve historical records | Yes |
| Protect confirmed bookings | Yes |
| Create operational conflicts if needed | Yes |

Removing Professional must not erase historical service records — `DECIDED`. Ownership transfer: `FUTURE_PHASE` — OQ-PROVOPS-014.

## Prohibited Delegation Examples

1. Manager grants Finance Access without Owner delegation
2. Reception invites Manager
3. Professional alters colleague permissions
4. Offboarding without access revocation

## Related Requirements

- [FR-PROVOPS-032](functional-requirements-catalog.md#fr-provops-032--team-invitation) through [FR-PROVOPS-036](functional-requirements-catalog.md#fr-provops-036--professional-offboarding)
