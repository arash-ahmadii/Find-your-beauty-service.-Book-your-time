# Platform Team and Internal Access Model

**Status:** `DECIDED`  
**Related ADRs:** [ADR-024](../00-governance/decision-register.md#adr-024--operations-console-as-api-consumer)  
**Related:** [roles-permissions-and-scope-model.md](roles-permissions-and-scope-model.md) | [access-responsibility-matrix.md](access-responsibility-matrix.md)

## Separation Principle

| Rule | Status |
|------|--------|
| Platform-side roles are separate from provider-side roles | `DECIDED` |
| Provider-side ownership does not grant platform access | `DECIDED` |
| Platform Team Member must not automatically gain unrestricted access to provider finance, customer data, or business settings | `DECIDED` |
| Platform access must be least-privilege and purpose-limited | `DECIDED` |
| High-risk internal actions require audit trails | `DECIDED` |

A Person may hold both a Platform Team role and a Provider Organisation role. Permissions are evaluated independently per context. Platform context never inherits provider permissions and vice versa.

Staff authentication model: `OPEN_DECISION` — [OQ-TECH-026](../00-governance/open-questions.md#oq-tech-026--operations-console-authentication-model).

---

## Platform-Side Roles

### Super Admin

| Attribute | Value |
|-----------|-------|
| **Purpose** | Full platform administration for senior technical and leadership staff |
| **Allowed systems** | Operations Console; all platform configuration |
| **Allowed data categories** | All platform data with audit |
| **Prohibited data categories** | None — but actions still audited and purpose-limited by policy |
| **Escalation boundaries** | Self — highest internal authority |
| **Audit requirements** | All actions audited |
| **Temporary access rules** | Break-glass only for production systems — `ASSUMPTION` |
| **Support-case access** | Unrestricted with audit |
| **Provider verification documents** | Full access |
| **Financial-operation access** | Full access |
| **Public-content moderation** | Full access |

### Operations Admin

| Attribute | Value |
|-----------|-------|
| **Purpose** | Day-to-day platform operations without full system configuration |
| **Allowed systems** | Operations Console |
| **Allowed data categories** | Provider organisations, branches, operational settings, support escalations |
| **Prohibited data categories** | Raw payment credentials; unrestricted customer PII export |
| **Escalation boundaries** | Super Admin for system configuration |
| **Audit requirements** | All write actions audited |
| **Temporary access rules** | Time-limited elevation — `ASSUMPTION` |
| **Support-case access** | Organisation-scoped via case assignment |
| **Provider verification documents** | View for operational context; not primary reviewer |
| **Financial-operation access** | View aggregate reports; not settlement execution |
| **Public-content moderation** | Limited — escalate to Moderator |

### Provider Verification Reviewer

| Attribute | Value |
|-----------|-------|
| **Purpose** | Review provider verification submissions and approve/reject/request changes |
| **Allowed systems** | Operations Console — verification workflow |
| **Allowed data categories** | Verification documents; organisation profile under review; branch location data for verification |
| **Prohibited data categories** | Unrelated customer data; unrelated provider financial data; unrelated organisation data |
| **Escalation boundaries** | Operations Admin for policy exceptions |
| **Audit requirements** | Every approval, rejection, and change request audited |
| **Temporary access rules** | Standard role assignment |
| **Support-case access** | Verification-related cases only |
| **Provider verification documents** | Full access for assigned review queue |
| **Financial-operation access** | `NONE` |
| **Public-content moderation** | `NONE` |

### Support Agent

| Attribute | Value |
|-----------|-------|
| **Purpose** | Handle customer and provider support cases |
| **Allowed systems** | Operations Console — support module |
| **Allowed data categories** | Customer account (case-scoped); booking details (case-scoped); provider profile (case-scoped); complaint records |
| **Prohibited data categories** | Unrelated organisations; bulk customer export; verification documents (unless case-specific); settlement data |
| **Escalation boundaries** | Operations Admin for account actions; Finance Operations for payment disputes |
| **Audit requirements** | Every case access and action audited |
| **Temporary access rules** | Access limited to assigned case scope |
| **Support-case access** | Assigned cases only — [FR-IDORG-026](functional-requirements-catalog.md#fr-idorg-026--platform-support-case-scoped-access) |
| **Provider verification documents** | `NONE` unless escalated verification case |
| **Financial-operation access** | `NONE` |
| **Public-content moderation** | `NONE` |

### Finance Operations

| Attribute | Value |
|-----------|-------|
| **Purpose** | Platform financial reconciliation, settlement oversight, and finance reporting |
| **Allowed systems** | Operations Console — finance module |
| **Allowed data categories** | Settlement records; platform revenue; ledger entries; provider finance summaries |
| **Prohibited data categories** | Unrelated customer PII; consultation media; verification documents |
| **Escalation boundaries** | Super Admin for manual ledger adjustments |
| **Audit requirements** | All financial actions audited |
| **Temporary access rules** | Standard assignment |
| **Support-case access** | Finance-related cases only |
| **Provider verification documents** | `NONE` |
| **Financial-operation access** | Full platform finance scope |
| **Public-content moderation** | `NONE` |

### Content and Review Moderator

| Attribute | Value |
|-----------|-------|
| **Purpose** | Moderate public reviews, portfolio content, and public-facing provider content |
| **Allowed systems** | Operations Console — moderation queue |
| **Allowed data categories** | Public reviews; public portfolio; public provider descriptions |
| **Prohibited data categories** | Private customer data; verification documents; financial data; consultation media |
| **Escalation boundaries** | Operations Admin for provider suspension recommendation |
| **Audit requirements** | Every moderation action audited |
| **Temporary access rules** | Standard assignment |
| **Support-case access** | Content-related cases |
| **Provider verification documents** | `NONE` |
| **Financial-operation access** | `NONE` |
| **Public-content moderation** | Full moderation scope |

### Read-only Analyst

| Attribute | Value |
|-----------|-------|
| **Purpose** | View aggregate platform metrics and reports without write access |
| **Allowed systems** | Operations Console — reports and dashboards |
| **Allowed data categories** | Aggregated anonymised metrics; operational reports |
| **Prohibited data categories** | Individual customer PII; individual provider financial detail; verification documents; raw booking PII |
| **Escalation boundaries** | Cannot perform write actions |
| **Audit requirements** | Report access logged |
| **Temporary access rules** | Standard assignment |
| **Support-case access** | `NONE` |
| **Provider verification documents** | `NONE` |
| **Financial-operation access** | Aggregate reports only |
| **Public-content moderation** | `NONE` |

---

## Platform Access Matrix (Summary)

| Capability | Super Admin | Ops Admin | Verification Reviewer | Support Agent | Finance Ops | Moderator | Analyst |
|------------|-------------|-----------|----------------------|---------------|-------------|-----------|---------|
| Provider approval/rejection | Yes | Yes | Yes | No | No | No | No |
| Provider suspension | Yes | Yes | Recommend | Escalate | No | Recommend | No |
| Verification documents | Yes | View | Yes (queue) | Case only | No | No | No |
| Customer account view | Yes | Case scope | No | Case scope | No | No | No |
| Booking detail view | Yes | Case scope | No | Case scope | Finance scope | No | No |
| Settlement operations | Yes | View | No | No | Yes | No | Aggregate |
| Review moderation | Yes | Escalate | No | No | No | Yes | No |
| Platform configuration | Yes | Limited | No | No | No | No | No |
| Audit log query | Yes | Yes | Own actions | Own actions | Own actions | Own actions | No |
| Data export | Yes (audited) | Limited | No | No | Finance export | No | No |

Full matrix: [access-responsibility-matrix.md](access-responsibility-matrix.md).

## Support-Case Access Boundaries

| Rule | Detail |
|------|--------|
| Support Agent sees only case-linked records | `DECIDED` |
| Case opening requires customer or provider reference | `DECIDED` |
| Browsing unrelated organisations forbidden | `DECIDED` |
| Case access logged | `DECIDED` |
| Case closure removes standing access | `ASSUMPTION` |

Prevents platform support overreach — [RISK-IDORG-005](identity-organisation-risk-register.md#risk-idorg-005--platform-support-overreach).

## Temporary Access Rules

| Scenario | Direction |
|----------|-----------|
| Elevated access for incident | Time-limited; Super Admin approval; audited |
| Break-glass database access | `OUT_OF_SCOPE` this domain — infrastructure policy |
| Covering for absent reviewer | Reassign queue, not share credentials |

## Related Requirements and Scenarios

- [FR-IDORG-026](functional-requirements-catalog.md#fr-idorg-026--platform-support-case-scoped-access)
- [FR-IDORG-027](functional-requirements-catalog.md#fr-idorg-027--verification-reviewer-scoped-access)
- [SCN-IDORG-021](scenario-and-acceptance-catalog.md#scn-idorg-021--support-agent-case-scoped-access)
- [SCN-IDORG-022](scenario-and-acceptance-catalog.md#scn-idorg-022--verification-reviewer-document-access)
