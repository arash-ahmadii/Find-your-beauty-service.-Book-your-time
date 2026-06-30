# Internal Roles, Scope and Case-driven Access Model

**Status:** `DECIDED`  
**Related:** [Domain 07 — Identity](../07-identity-organisation-and-provider-model/) · [Domain 13 — Provider roles](../13-provider-operating-system-team-workflows-and-daily-operations-model/role-adaptive-provider-app-and-branch-scope-model.md)

## Platform Internal Roles

| Role | Primary purpose |
|------|-----------------|
| **Super Admin** | Emergency break-glass; highest accountability |
| **Operations Admin** | Publication, suspension, taxonomy, controlled config |
| **Provider Verification Reviewer** | Verification evidence review |
| **Support Agent** | Assigned support and complaint cases |
| **Finance Operations** | Financial dispute and adjustment cases |
| **Content and Review Moderator** | Public content moderation |
| **Read-only Analyst** | Aggregated reporting only |

Platform roles remain **separate from Provider-side roles** — `DECIDED`. Provider roles do not grant module access; platform roles do not grant Provider App ownership — `DECIDED`.

## Role Versus Scope

- **Role** — capability class (what actions are possible in principle)
- **Scope** — case assignment, queue membership, entity context (what data is visible now)
- **Purpose** — explicit business reason for access

Internal users access only data and actions necessary for assigned duties — `DECIDED`.

## Internal-Role Capability Matrix (Summary)

| Capability | Super Admin | Ops Admin | Verif. Reviewer | Support | Finance | Moderator | Analyst |
|------------|-------------|-----------|-----------------|---------|---------|-----------|---------|
| Break-glass | Yes — limited | No | No | No | No | No | No |
| Publish Provider | No default | Yes — scope | No | No | No | No | No |
| Approve verification | No | Oversight | Yes | No | No | No | No |
| Support case work | Emergency only | Escalation | No | Yes — assigned | No | No | No |
| Finance adjustment | No | No | No | No | Yes — case | No | No |
| Public moderation | No | Policy | No | No | No | Yes | No |
| Aggregate reports | Yes | Yes | No | No | Limited | No | Yes |

Queue membership does not imply all actions in queue — `DECIDED`.

## Data Classification Access Matrix

| Data class | Typical roles | Default denied |
|------------|---------------|----------------|
| Verification documents | Verif. Reviewer, Ops Admin | Support, Moderator, Analyst |
| Private consultation media | None in moderation | Moderator, Support default |
| Settlement / ledger detail | Finance Operations | Support, Moderator |
| Complaint internal evidence | Support — case scoped | Moderator full evidence |
| Customer PII | Support — case scoped | Analyst default |
| Aggregated metrics | Analyst | Raw PII export |

## High-Risk Action Authority Table

| Action | Authorised roles | Case required |
|--------|------------------|---------------|
| Provider suspension | Operations Admin | Yes |
| Provider publication | Operations Admin | Yes — readiness |
| Booking Credit adjustment | Finance Operations | Yes — future |
| Account merge | Operations Admin / dedicated | Yes |
| Break-glass | Super Admin | Yes — reason |
| Policy version publish | Operations Admin | Yes — workflow |

## Prohibited Role Combinations or Escalation Examples

1. Support Agent suspends Provider without role
2. Moderator accesses finance dispute ledger
3. Generic Host user inherits Operations Admin via Host login alone
4. Verification Reviewer publishes Provider to public discovery
5. Analyst exports customer phone numbers by default

## Access-Denied Behaviour

Denied access must not expose existence of restricted records where policy requires minimisation — `ASSUMPTION` aligned Domain 03.

## Related Requirements

- [FR-OPS-007](functional-requirements-catalog.md#fr-ops-007--internal-role-scope-validation) through [FR-OPS-009](functional-requirements-catalog.md#fr-ops-009--case-based-access-enforcement)
