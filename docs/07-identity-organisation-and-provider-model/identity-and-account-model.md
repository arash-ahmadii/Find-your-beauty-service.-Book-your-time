# Identity and Account Model

**Status:** `DECIDED`  
**Related ADRs:** [ADR-013](../00-governance/decision-register.md#adr-013--public-browse-before-login), [ADR-014](../00-governance/decision-register.md#adr-014--otp-first-authentication-with-optional-linked-identities)  
**Related:** [roles-permissions-and-scope-model.md](roles-permissions-and-scope-model.md) | [customer-and-appointment-recipient-model.md](customer-and-appointment-recipient-model.md)

## Account Definition

An **Account** is the authentication and session identity of a person on the platform. It is the unit that:

- Authenticates via mobile number and OTP (primary method)
- Maintains active sessions across devices
- Links optional secondary identity methods
- Holds references to all product contexts the person may act in

An Account is not a business entity, a booking, or a provider organisation.

## Person Definition

A **Person** is the real human represented by an Account. Person attributes include identity and contact information necessary for platform operation (e.g., display name, mobile number).

**Customer, Provider Organisation Owner, and Professional are not separate Person records.** They are product contexts or relationships that a single Person (via one Account) may hold.

## Account-to-Person Relationship

| Rule | Status |
|------|--------|
| One Account maps to exactly one Person | `DECIDED` |
| One Person has exactly one Account in V1 | `DECIDED` |
| Duplicate accounts for the same person must be prevented or merged | `OPEN_DECISION` — [OQ-IDORG-002](identity-organisation-open-decisions.md#oq-idorg-002--duplicate-account-merge-policy) |

## Linked Identity Methods

| Method | Status |
|--------|--------|
| Mobile number + OTP | `DECIDED` — primary |
| Sign in with Apple | `DECIDED` — optional linked identity to existing Account |
| Verified email | `DECIDED` — optional linked identity |
| Google Sign-In | `FUTURE_PHASE` |

Linked identities attach to an existing Account; they do not create a separate Person.

## Product Contexts

A single Account may act in multiple contexts simultaneously:

| Context | Description |
|---------|-------------|
| **Customer** | Browses marketplace, books services, manages favourites and reviews |
| **Provider Organisation Owner** | Owns and administers a Provider Organisation |
| **Professional** | Performs beauty services within an organisation/branch assignment |
| **Manager** | Operational management within scoped organisation/branch |
| **Reception Operator** | Front-desk booking and check-in within scope |
| **Finance Access Member** | Financial visibility within scoped organisation |
| **Platform Team Member** | Internal staff role with platform-scoped permissions |

The system must **not** create separate accounts merely because one person has multiple roles ([FR-IDORG-001](functional-requirements-catalog.md#fr-idorg-001--one-account-multiple-contexts)).

## One-Account Multi-Context Rule

| Rule | Detail |
|------|--------|
| Context switching | Person selects active context in Provider App or Operations Console; Customer App uses customer context |
| Permission evaluation | Evaluated per active context and scoped role assignment |
| Data isolation | Actions in one context do not grant access in another without explicit role |
| Audit | Context and role recorded on high-risk actions |

## Account Lifecycle

See [SM-IDORG-001](identity-and-organisation-state-atlas.md#sm-idorg-001--account-lifecycle) for full state machine.

| State | Meaning |
|-------|---------|
| Unregistered | Person has browsed publicly but has no Account |
| Active | Account created and usable |
| Suspended | Account restricted by platform action |
| Deletion Requested | Account holder initiated deletion; retention rules apply |
| Anonymised | Personal identifiers removed per policy; historical records preserved where required |
| Closed | Account no longer usable |

Exact deletion and anonymisation rules: `OPEN_DECISION` — [OQ-IDORG-001](identity-organisation-open-decisions.md#oq-idorg-001--account-deletion-policy), [OQ-TECH-020](../00-governance/open-questions.md#oq-tech-020--account-deletion-scope-and-timeline).

## Login Versus Authorisation Distinction

| Concern | Definition |
|---------|------------|
| **Authentication (login)** | Proves the Account holder is who they claim to be |
| **Authorisation** | Determines what the authenticated Account may do in the active context and scope |

Public browsing requires neither authentication nor authorisation for public marketplace data ([ADR-013](../00-governance/decision-register.md#adr-013--public-browse-before-login)).

Login is required for: bookings, favourites, reviews, payment or credit actions, consultation uploads, complaints, and private account data.

## Public Browsing Versus Authenticated Actions

| Action Category | Login Required |
|-----------------|----------------|
| View map pins, public provider profiles, public services | No |
| Search and filter public discovery | No |
| Create booking | Yes |
| Manage favourites | Yes |
| Submit review | Yes |
| Payment or credit actions | Yes |
| Upload consultation images | Yes |
| Submit complaint | Yes |
| View private account data | Yes |

## Session and Device Management (Product Level)

| Responsibility | Owner |
|----------------|-------|
| Session creation after successful OTP | Platform |
| Device-aware sessions | Platform — `DECIDED` |
| Session revocation (logout, security action) | Platform |
| View active sessions | Account holder — `ASSUMPTION` for V1 |
| Remote session revocation | Account holder — `ASSUMPTION` for V1 |

Exact token format, rotation, and storage: `OPEN_DECISION` — [OQ-TECH-025](../00-governance/open-questions.md#oq-tech-025--session-and-token-format) (technical domain).

## Account Recovery Boundaries

| Scenario | Direction |
|----------|-----------|
| Lost device | Re-authenticate via OTP on new device |
| Lost phone number access | `OPEN_DECISION` — [OQ-IDORG-003](identity-organisation-open-decisions.md#oq-idorg-003--account-ownership-recovery-policy) |
| Linked Apple identity recovery | Use Apple Sign-In to re-link after OTP verification |
| Owner account loss for Provider Organisation | `RISK` — [RISK-IDORG-012](identity-organisation-risk-register.md#risk-idorg-012--owner-account-loss) |

## Account Deletion and Anonymisation

| Topic | Status |
|-------|--------|
| Deletion scope (what is deleted vs retained) | `OPEN_DECISION` |
| Financial record retention after deletion | `OPEN_DECISION` |
| Booking history after deletion | `OPEN_DECISION` |
| Audit log retention after deletion | `OPEN_DECISION` |

See [OQ-IDORG-001](identity-organisation-open-decisions.md#oq-idorg-001--account-deletion-policy).

## Duplicate Account and Identity-Linking Risks

| Risk | ID |
|------|-----|
| Same person creates multiple accounts with different numbers | [RISK-IDORG-001](identity-organisation-risk-register.md#risk-idorg-001--duplicate-accounts) |
| Apple identity linked to wrong Account | [RISK-IDORG-001](identity-organisation-risk-register.md#risk-idorg-001--duplicate-accounts) |
| OTP sent to wrong number during registration | Prevention via verification step |

## Minimum Required Data Principles

| Principle | Detail |
|-----------|--------|
| Collect minimum necessary | Only data required for stated purpose |
| No sensitive health data by default | Body, face, or health data not collected unless specific product requirement and consent |
| Mobile number required for Account | `DECIDED` |
| Display name | Required for customer-facing interactions — `ASSUMPTION` |
| Email not required for Account creation | `DECIDED` — optional linked identity |

## Privacy-Sensitive Data Boundaries

| Data | Classification | Access |
|------|----------------|--------|
| Mobile number | Customer personal data | Account holder, authorised staff |
| Linked email | Customer personal data | Account holder |
| Session metadata | Operational data | Platform security staff only |
| Account deletion request | Operational data | Account holder, support with case scope |

## Conceptual Diagram

```mermaid
flowchart TB
    subgraph identity [Identity Layer]
        ACC[Account<br/>Auth + Sessions]
        PER[Person<br/>Real Human]
    end

    subgraph contexts [Product Contexts - Same Person]
        CUST[Customer Context]
        OWNER[Provider Org Owner Context]
        PROF[Professional Context]
        MGR[Manager Context]
        REC[Reception Context]
        FIN[Finance Access Context]
        PLAT[Platform Team Context]
    end

    subgraph linked [Linked Identities]
        OTP[Mobile + OTP Primary]
        APPLE[Sign in with Apple]
        EMAIL[Verified Email]
    end

    ACC -->|1:1| PER
    ACC --> OTP
    ACC -.-> APPLE
    ACC -.-> EMAIL
    PER --> CUST
    PER --> OWNER
    PER --> PROF
    PER --> MGR
    PER --> REC
    PER --> FIN
    PER --> PLAT
```

## Related Requirements and Scenarios

- [FR-IDORG-001](functional-requirements-catalog.md#fr-idorg-001--one-account-multiple-contexts) — One account, multiple contexts
- [FR-IDORG-002](functional-requirements-catalog.md#fr-idorg-002--public-browse-without-login) — Public browse
- [FR-IDORG-003](functional-requirements-catalog.md#fr-idorg-003--authenticated-actions-require-login) — Authenticated actions
- [FR-IDORG-004](functional-requirements-catalog.md#fr-idorg-004--linked-identity-methods) — Linked identities
- [SCN-IDORG-002](scenario-and-acceptance-catalog.md#scn-idorg-002--customer-creates-booking-ready-account) — Account creation
- [SCN-IDORG-003](scenario-and-acceptance-catalog.md#scn-idorg-003--one-person-as-customer-and-provider-owner) — Dual context
