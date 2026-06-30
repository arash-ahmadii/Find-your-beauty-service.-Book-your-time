# Client Eligibility and Age-Sensitive Service Policy

**Status:** `DECIDED`  
**Related:** [Domain 07 — Appointment Recipient](../07-identity-organisation-and-provider-model/customer-and-appointment-recipient-model.md) | [Domain 08 — Filters](../08-map-search-and-discovery/filters-availability-and-price-discovery-model.md)

## Client Eligibility Purpose

**Client eligibility** defines which client groups a service offering may serve: women, men, children, and mixed configurations. It is **separate from Service Category**.

A haircut category service may be offered to women at one branch and men at another.

## Eligibility Values

| Value | Meaning |
|-------|---------|
| Women | Services for female clients |
| Men | Services for male clients |
| Children | Services for minors via guardian booking |
| Mixed | Explicitly serves multiple groups per policy |

## Separation from Service Taxonomy

| Concept | Not equivalent to |
|---------|-------------------|
| Service Category "hair" | Women-only |
| Service Template | Provider type |
| Client eligibility | Location or role |

Provider must not be excluded from search solely because category is broad ([confirmed decision #5 in user brief]).

## Applicability Levels

Eligibility may be set at:

- Service Template default (platform)
- Provider Service Offering
- Branch configuration
- Professional Capability — `ASSUMPTION` narrowest wins for bookability

## Customer-Facing Eligibility Disclosure

| Rule | Detail |
|------|--------|
| Eligibility visible before booking | `DECIDED` |
| Shown on provider page and booking entry | `DECIDED` |
| Discovery filters use eligibility — Domain 08 | `DECIDED` |

## Child Appointment Recipient Relationship

| Rule | Detail |
|------|--------|
| Child does not have Account V1 | Domain 07 |
| Guardian books with appointment recipient | Domain 07 |
| Children eligibility requires guardian flow | `DECIDED` |
| Minimum child data | Domain 07 |

## Guardian and Booking-Creator Relationship

Booking creator (guardian Account) may differ from appointment recipient (child). Eligibility checked against **recipient** for child services.

## Minimum Data Principle

Eligibility enforcement must not require unnecessary sensitive data. No health diagnosis collection for eligibility.

## Age-Sensitive Service Boundary

| Rule | Detail |
|------|--------|
| Some services may have minimum age — ASSUMPTION | Enforced at booking |
| Exact age bands | `OPEN_DECISION` — [OQ-SVC-005](service-catalogue-open-decisions.md#oq-svc-005--age-band-policy) |
| Age verification method | `OPEN_DECISION` — [OQ-SVC-006](service-catalogue-open-decisions.md#oq-svc-006--child-service-eligibility-rules) |

## Prohibited Data Collection

| Data | Status |
|------|--------|
| Medical history for eligibility | `OUT_OF_SCOPE` |
| Body measurements unless service-required | Minimise — `ASSUMPTION` |
| Sensitive health diagnosis | `OUT_OF_SCOPE` |

## Mismatch Prevention Before Booking

| Check | When |
|-------|------|
| Customer self-booking vs women-only service | Booking entry |
| Child recipient vs adults-only service | Block |
| Men-only vs female recipient | Block |

Recovery: clear message; suggest eligible services — not discriminatory language.

## Anti-Discrimination and Lawful Policy Boundary

Platform eligibility models lawful service targeting (e.g., gender-specific salon services). **Legal review required** for policy compliance in Iran — `OPEN_DECISION` legal review. Platform must not encode unlawful discrimination; product rules subject to legal review.

## Eligibility Decision Table

| Customer context | Service eligibility | Result |
|------------------|---------------------|--------|
| Adult woman self | Women | Allow |
| Adult man self | Women | Block |
| Child recipient + guardian | Children | Allow if service child-eligible |
| Child recipient | Men-only adult | Block |
| Mixed service | Any allowed group | Allow per mixed rules |

## Service / Provider / Client Eligibility Matrix

| Layer | Can restrict to women | Can restrict to men | Can allow children |
|-------|----------------------|---------------------|-------------------|
| Template default | Yes | Yes | Yes |
| Offering | Yes | Yes | Yes |
| Branch | Yes | Yes | Yes |
| Professional capability | Yes | Yes | Yes |

Most restrictive applicable layer wins for bookability — `ASSUMPTION`.

## Child-Service Acceptance Constraints

- Guardian Account required
- Recipient record required
- Service marked children-eligible
- No independent child Account V1
- Guardian confirms eligibility — `ASSUMPTION`

## Mismatch Recovery Rules

| Mismatch | Recovery |
|----------|----------|
| Wrong eligibility at booking | Block; show eligibility label |
| Filter mismatch in discovery | Refine filters |
| Child without children-eligible service | Suggest child-eligible alternatives |

## Open Legal and Policy Questions

- [OQ-SVC-005](service-catalogue-open-decisions.md#oq-svc-005--age-band-policy)
- [OQ-SVC-006](service-catalogue-open-decisions.md#oq-svc-006--child-service-eligibility-rules)
- [OQ-SVC-007](service-catalogue-open-decisions.md#oq-svc-007--minimum-customer-account-age) — links Domain 07

## Related Requirements

- [FR-SVC-007](functional-requirements-catalog.md#fr-svc-007--client-eligibility-disclosure)
- [SCN-SVC-026](scenario-and-acceptance-catalog.md#scn-svc-026--child-service-via-guardian), [SCN-SVC-027](scenario-and-acceptance-catalog.md#scn-svc-027--eligibility-mismatch-blocked)
