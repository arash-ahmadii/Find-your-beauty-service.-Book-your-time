# Documentation Protocol

**Status:** `DECIDED`  
**Last updated:** Foundation phase

## Purpose

This protocol governs how technical foundation documentation is written, maintained, and changed for **beauty-marketplace-platform**. All contributors must follow these rules to prevent silent architecture drift, undocumented decisions, and inconsistent status reporting.

Documentation in this repository serves:

- Engineers implementing backend, worker, and infrastructure components
- Mobile engineers consuming the Core Backend API from separate repositories
- Operations and internal staff using the Operations Console
- Product and leadership reviewing open decisions and risks

Documentation must be written in **English**. Product-facing copy for end users (Persian) is out of scope for this repository.

## Approved Status Labels

Use **only** these labels. Do not use vague qualifiers (`maybe`, `likely`, `probably`, `could be`, `seems`, `unclear` without classification).

| Label | Meaning |
|-------|---------|
| `DECIDED` | Explicitly approved; guides implementation unless formally changed |
| `OPEN_DECISION` | Requires owner input before implementation can proceed safely |
| `ASSUMPTION` | Working hypothesis; must be validated before treated as decided |
| `FUTURE_PHASE` | Intentionally deferred; must not be built in current phase |
| `OUT_OF_SCOPE` | Explicitly excluded from current product scope |
| `RISK` | Known hazard requiring monitoring or mitigation |
| `BLOCKER` | Prevents safe progress on a dependent area until resolved |

Every decision, constraint, risk, and open question in foundation documents must carry one of these labels.

## Stable ID Conventions

| Prefix | Use | Example |
|--------|-----|---------|
| `ADR-NNN` | Architecture / platform decision record | `ADR-001` |
| `OQ-TECH-NNN` | Technical open question | `OQ-TECH-001` |
| `RISK-TECH-NNN` | Technical risk | `RISK-TECH-001` |
| `BOUNDARY-NNN` | Integration or system boundary | `BOUNDARY-001` |
| `NFR-NNN` | Non-functional requirement | `NFR-001` |

- IDs are **stable** and must not be reused for different topics.
- New records receive the next sequential number in their category.
- Superseded ADRs remain in the register with status note; do not delete history.

## Decision Record Format (ADR)

Each entry in [decision-register.md](decision-register.md) must include:

| Field | Required |
|-------|----------|
| ADR ID | Yes |
| Title | Yes |
| Status | Yes (`DECIDED`, superseded, or deprecated) |
| Context | Why the decision was needed |
| Decision | What was decided |
| Consequences | Positive and negative outcomes |
| Alternatives rejected or deferred | Yes |
| Affected systems | Yes |
| Implementation implications | Yes |
| Risks | Yes, with `RISK-TECH-NNN` references where applicable |
| Related open questions | Yes, with `OQ-TECH-NNN` references where applicable |

## Open Question Format

Each entry in [open-questions.md](open-questions.md) must include:

| Field | Required |
|-------|----------|
| ID | `OQ-TECH-NNN` |
| Question | Clear, answerable question |
| Why it matters | Impact on architecture, legal, or delivery |
| Affected systems | List of systems or modules |
| Blocking level | `BLOCKER`, high, medium, or low |
| Decision owner | Role or named owner when known |
| Status | `OPEN_DECISION` |
| Information needed to decide | Specific inputs required |

## Risk Record Format

Each entry in [technical-risk-register.md](../06-technical-risks-and-readiness/technical-risk-register.md) must include:

| Field | Required |
|-------|----------|
| Risk ID | `RISK-TECH-NNN` |
| Title | Yes |
| Description | Yes |
| Severity | critical / high / medium / low |
| Likelihood | high / medium / low |
| Affected systems | Yes |
| Prevention direction | Yes |
| Detection direction | Yes |
| Owner | Role when known |
| Status | `RISK`, mitigated, accepted, or closed |
| Related ADRs | Yes |
| Related open questions | Yes |

## Evidence and Source Reference Rules

1. **Primary source of truth** for architecture is this repository's `docs/` tree and ADR register.
2. **Legacy documents** in `reference/legacy-product-memory/` are evidence only; see that directory's README.
3. **External legal or finance guidance** must be referenced by document title and date when cited; do not paraphrase as compliance claims.
4. **Cross-links** are required: ADRs link to open questions and risks; risks link back to ADRs.
5. **No orphan decisions**: a `DECIDED` item in a module document must appear in or reference the decision register.

## Rules for Changing a `DECIDED` Item

1. **No silent changes.** A `DECIDED` item must not be altered in a downstream document without updating the decision register.
2. **Explicit supersession.** Change the original ADR status to `superseded by ADR-NNN` and create a new ADR explaining why.
3. **Impact review.** List affected modules, clients, open questions, and risks in the superseding ADR.
4. **No retroactive DECIDED.** Do not mark something `DECIDED` in a feature document if it remains in the open-question register without resolution.
5. **Product override.** A later explicit product decision from leadership overrides documentation; document the override as a new ADR.

## Anti-Drift Rule

**No architecture or product decision may be silently changed in a later document.**

If a later document contradicts an earlier `DECIDED` statement:

- Stop and resolve via ADR update or new ADR
- Do not implement based on the contradictory document
- Flag the conflict in the readiness report if discovered during review

## Document Naming Rules

| Rule | Example |
|------|---------|
| Lowercase kebab-case filenames | `backend-architecture-baseline.md` |
| Numeric prefix for ordered sections | `00-governance`, `01-technical-foundation` |
| Descriptive, stable names | `security-and-privacy-baseline.md` |
| No date stamps in filenames | Use git history for temporal tracking |
| Single topic per file | Do not combine ADR register with module specs |

## Document Structure Expectations

Each foundation document should include where applicable:

- Status label for the document scope
- Cross-links to related ADRs, open questions, and risks
- Explicit `OPEN_DECISION` markers for unresolved areas
- No package versions, install commands, or shell scripts in foundation phase

## Related Documents

- [Decision Register](decision-register.md)
- [Open Questions](open-questions.md)
- [Technical Risk Register](../06-technical-risks-and-readiness/technical-risk-register.md)
