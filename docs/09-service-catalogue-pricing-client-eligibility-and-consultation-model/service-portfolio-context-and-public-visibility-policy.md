# Service Portfolio Context and Public Visibility Policy

**Status:** `DECIDED`  
**Related:** [Domain 08 — Portfolio in Discovery](../08-map-search-and-discovery/provider-page-and-detail-discovery-model.md) | [structured-consultation-and-private-media-model.md](structured-consultation-and-private-media-model.md)

## Portfolio Relationship to Service Context

Portfolio content may be associated with:

- Provider Organisation
- Branch
- Professional
- Service Category
- Service Offering

Association is **contextual tagging**, not proof of current bookability.

## Provider Portfolio

Organisation-level showcase of work. Subject to public visibility rules when org Published.

## Branch Portfolio

Branch-specific work examples. Visible when branch publicly eligible.

## Professional Portfolio

Professional-specific work. Visible when professional publicly associated with published branch.

## Service Category Association

Images may be tagged to platform category for discovery relevance. Does not override taxonomy governance.

## Service Offering Association

Images may link to specific offerings for context. Bookability checked separately.

## Public Portfolio Visibility Rules

| Rule | Detail |
|------|--------|
| Only valid public portfolio in discovery | `DECIDED` |
| Draft/private org content not public | `DECIDED` |
| Moderation workflow | Future Trust/Ops — `FUTURE_PHASE` |
| Portfolio does not imply bookable | `DECIDED` |

## Private Consultation Media Separation

| Media class | Public portfolio |
|-------------|------------------|
| Consultation reference images | Never without separate consent |
| Customer private uploads | Never |
| Current-state consultation images | Never |
| Approved provider portfolio | Yes |

## Portfolio Does-Not-Equal-Bookability Rule

Customer viewing portfolio associated with a service must not assume service is currently bookable. UI/product must not imply availability from portfolio alone — [SCN-SVC-030](scenario-and-acceptance-catalog.md#scn-svc-030--portfolio-without-bookability-assumption).

## Customer-Facing Trust Implications

Portfolio builds trust; bookability labels come from service configuration and booking mode, not images alone.

## Moderation Boundary Reference

Public portfolio moderation: future Trust and Operations documentation — [OQ-SVC-022](service-catalogue-open-decisions.md#oq-svc-022--public-portfolio-moderation-rules).

## Provider Responsibility

Provider responsible for accurate association and not misusing private media as public content.

## Future Media Consent and Portability

`FUTURE_PHASE` — consent wording, export, deletion cascades beyond consultation OQ-SVC-017/018.

## Portfolio Context Matrix

| Context | May tag category | May tag offering | Public if org published |
|---------|------------------|------------------|-------------------------|
| Organisation | Yes | Yes | Yes |
| Branch | Yes | Yes | If branch public |
| Professional | Yes | Yes | If pro public at branch |
| Consultation | No public | No | No |

## Public Versus Private Media Table

| Media type | Discovery | Provider page public | Consultation |
|------------|-----------|---------------------|--------------|
| Approved portfolio | Yes | Yes | No |
| Consultation upload | No | No | Private |
| Customer booking photo | No | No | Private |
| Before/after public V1 | OUT_OF_SCOPE | OUT_OF_SCOPE | — |

## Portfolio Discovery Integrity Rules

1. Portfolio in search/map follows same publish rules as provider
2. Category tags use platform taxonomy only
3. Retired offering portfolio may remain with historical label — `ASSUMPTION`
4. No consultation image in portfolio feed

## Forbidden Media Associations

| Forbidden | Reason |
|-----------|--------|
| Consultation image → public portfolio | Privacy — RISK-SVC-010 |
| Portfolio implies instant book when consultation required | Misleading — RISK-SVC-018 |
| Unapproved org portfolio in discovery | Publish rules |
| Fake service association | Trust — moderation |

## Related Requirements

- [FR-SVC-026](functional-requirements-catalog.md#fr-svc-026--portfolio-consultation-separation)
- [SCN-SVC-023](scenario-and-acceptance-catalog.md#scn-svc-023--consultation-media-not-portfolio), [SCN-SVC-030](scenario-and-acceptance-catalog.md#scn-svc-030--portfolio-without-bookability-assumption)
