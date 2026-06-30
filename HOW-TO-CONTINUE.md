# How to Continue This Project

**Project:** Find your beauty service. Book your time.

This guide is for anyone who clones the repository and wants to **extend documentation** or **start implementation** without breaking the existing structure.

---

## If you only want to read or learn

1. Read [README.md](README.md) and [ABOUT-fa.md](ABOUT-fa.md)  
2. Open [docs/README.md](docs/README.md) and follow the **reading order** for your role  
3. Skim readiness reports:
   - `docs/17-.../information-architecture-readiness-report.md`
   - `docs/18-.../engineering-blueprint-readiness-report.md`  
4. Treat `DECIDED` as fixed unless you formally change an ADR  
5. Treat `OPEN_DECISION` / `BLOCKER` as “do not implement until resolved”

---

## If you want to extend documentation

### Rules (mandatory)

Follow [docs/00-governance/documentation-protocol.md](docs/00-governance/documentation-protocol.md):

- Use only approved status labels: `DECIDED`, `OPEN_DECISION`, `ASSUMPTION`, `FUTURE_PHASE`, `OUT_OF_SCOPE`, `RISK`, `BLOCKER`  
- No vague wording (`maybe`, `probably`, etc.)  
- Stable IDs (`FR-*`, `SCN-*`, `ADR-*`, `OQ-*`, `RISK-*`)  
- English for technical docs; Persian for product UI labels where relevant  
- Update traceability CSV when adding requirements or scenarios  

### Suggested next documentation domain

**Domain 19 — Quality, Testing, Release, Monitoring and Incident Readiness Model**

Create folder: `docs/19-quality-testing-release-monitoring-and-incident-readiness-model/`

### Do not create without explicit decision

- `docs/16-*` (analytics — deferred)  
- Source code, SQL, OpenAPI files in this repo (unless you deliberately change repo purpose)

---

## If you want to start implementation

### Recommended repository split

| Repository | Contents |
|------------|----------|
| **This repo (docs)** | Keep as specification source of truth |
| **New repo: core-backend** | NestJS API + Worker + migrations |
| **New repo: customer-ios** | SwiftUI Customer app |
| **New repo: provider-ios** | SwiftUI Provider app |
| **Existing Next.js host** | Add Platform Operations Module as API client |

This documentation repo can stay **docs-only** while code lives elsewhere — many teams prefer that.

### Implementation order (from Domain 18)

| Phase | ID | Focus |
|-------|-----|--------|
| A | PH-ENG-A | Foundation: errors, auth boundary, audit baseline, migration policy |
| B | PH-ENG-B | Identity, Provider org, roles |
| C | PH-ENG-C | Services, scheduling, discovery |
| D | PH-ENG-D | **Booking core** (atomic confirm, outbox) |
| E | PH-ENG-E | Consultation, waitlist, CX continuity |
| F | PH-ENG-F | Provider daily operations |
| G | PH-ENG-G | Trust, support, internal ops |
| H | PH-ENG-H | Client integration and contract testing |

**Do not skip to Phase D** without Phases A–C foundations.

### Blockers to close before writing production code

| ID | Topic |
|----|--------|
| OQ-ENG-001 / 002 | Authentication mechanism and token model |
| OQ-ENG-003 | Next.js Host session / entitlement bridge |
| OQ-ENG-005 | Idempotency key format and retention |
| OQ-ENG-007 / 008 | Booking DB conflict and lock strategy |
| OQ-ENG-016 | Canonical money unit (Rial/Toman) |
| OQ-ENG-018 | Migration framework |
| OQ-ENG-022 | External provider selection |
| OQ-IAUX-018–020 | Host ops module navigation (product side) |

Full lists: Domain 17 and 18 open-decision registers.

### Implementation checklist

- [ ] Create OpenAPI spec from Domain 18 operation groups (separate artifact or code repo)  
- [ ] Implement MOD-ENG-001–004 before booking  
- [ ] Enforce authorisation in backend only — never trust UI visibility  
- [ ] Booking confirm: single PG transaction + audit + outbox  
- [ ] Idempotency on all commands listed in Domain 18  
- [ ] Separate public/private media buckets from day one  
- [ ] Customer app: three tabs only — no feature creep into new primary tabs  

---

## If you want to publish on GitHub

1. **Rename local folder** (optional) to something filesystem-friendly, e.g. `find-your-beauty-service-book-your-time`  
2. Remove or do not commit `Archive.zip` (excluded via `.gitignore`)  
3. Choose license — [MIT](LICENSE) included by default  
4. Add topics: `marketplace`, `documentation`, `beauty`, `booking-system`, `product-spec`, `architecture`  
5. Pin [WHAT-WAS-BUILT.md](WHAT-WAS-BUILT.md) or this file in repository description  

### Suggested README badges

Documentation-only · Iran market · Persian-first product · No implementation code

---

## If you are a fork maintainer

- Do not silently reverse `DECIDED` ADRs — add new ADRs that supersede old ones  
- Keep `reference/legacy-product-memory/` as historical context, not a build mandate  
- Prefer adding Domain 19+ over editing Domains 07–18 without traceability updates  

---

## Questions this repo does not answer (yet)

- Final consumer brand name beyond the project tagline  
- Legal/tax/compliance conclusions  
- Exact payment gateway, SMS, or push provider  
- Visual/UI design (wireframes, design system)  
- Analytics and experimentation (Domain 16)  

See open-question registers in each domain.
