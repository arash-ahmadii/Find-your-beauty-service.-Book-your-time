# Provider Verification, Publication and Location Governance Model

**Status:** `DECIDED`  
**Related:** [Domain 07](../07-identity-organisation-and-provider-model/) · [Domain 08](../08-map-search-and-discovery/) · [Domain 13](../13-provider-operating-system-team-workflows-and-daily-operations-model/provider-setup-readiness-and-live-operations-model.md)

## Verification Versus Publication Separation

| Process | Owner action | Public discovery |
|---------|--------------|------------------|
| **Verification** | Verif. Reviewer approves evidence | No effect alone |
| **Publication** | Ops Admin publishes eligible Provider/Branch | Required for discovery |

Verification approval does **not** automatically publish — `DECIDED`. Provider may be verification-approved but not yet published — `DECIDED`.

## Verification-to-Publication State Diagram

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> PendingVerification: Provider submits
    PendingVerification --> ChangesRequested: reviewer requests changes
    ChangesRequested --> PendingVerification: resubmit
    PendingVerification --> VerificationApproved: Verif. Reviewer approves
    VerificationApproved --> PublicationReady: readiness met
    PublicationReady --> Published: Ops Admin publishes
    Published --> [*]
    PendingVerification --> VerificationRejected: reject
```

## Verification Versus Publication Comparison

| Aspect | Verification | Publication |
|--------|--------------|-------------|
| Primary actor | Verif. Reviewer | Operations Admin |
| Evidence focus | Legal/identity documents | Operational readiness |
| Customer visibility | None | Public discovery |
| Reversible | Changes Requested path | Pause/suspension separate |

## Publication Readiness Matrix

| Item | Required for publication — ASSUMPTION pending OQ-OPS-012 |
|------|----------------------------------------------------------|
| Provider Organisation approved state | Yes |
| Eligible public Branch or location | Yes |
| Valid public-location rules | Yes |
| Active eligible services | Yes |
| Valid Professional assignment where required | Yes |
| Bookable schedule readiness | Yes |
| Public-profile completeness | Yes |
| Valid booking policies | Yes |

Exact checklist — OQ-OPS-012. Verification documents — OQ-OPS-011.

## Public-Location Governance Matrix

| Rule | Detail |
|------|--------|
| Map eligibility | Public coordinates per Domain 08 rules |
| Privacy | Private residence not exposed as public bookable location |
| Branch accuracy | Location governance queue for disputes |
| Discovery impact | Unpublished or invalid location excluded |

## Invalid Publication States

1. Published before verification approval
2. Public discovery with incomplete location privacy rules
3. Verif. Reviewer triggers publication directly
4. Branch published without bookable readiness

## Related Requirements

- [FR-OPS-014](functional-requirements-catalog.md#fr-ops-014--provider-verification-review) through [FR-OPS-018](functional-requirements-catalog.md#fr-ops-018--branch-public-location-review)
