# Legacy Product Memory

**Status:** `DECIDED` — reference archive only

## Purpose

This directory is reserved for legacy implementation documents that may be copied here later as **evidence only**. These documents record what existed in prior implementations; they do not define the future product.

## Rules

1. **Legacy documents are not the future product specification.** Future product decisions must be made from the new product direction documented in `docs/` and validated product needs.

2. **No automatic requirement inheritance.** No WordPress implementation detail, PHP code, JavaScript snippet, shortcode, database table name, or old API endpoint should become a future requirement automatically because it appears in a legacy document.

3. **Evidence, not authority.** Legacy documents may inform questions such as "what did users expect before?" or "what data existed?" They must not override ADRs, open questions, or validated product decisions.

4. **Validation required.** Any feature, workflow, or data model found in legacy documents that is considered for the new platform must go through explicit product and architecture review before becoming a requirement.

5. **No implementation copying.** Legacy code patterns, plugin architectures, and deployment models must not be transplanted into the new platform without deliberate architectural review.

## What May Be Placed Here

- Exported specifications from prior systems
- Screenshots or flow descriptions of legacy UX (for comparison only)
- Historical data model notes (for migration planning reference only)
- User feedback or support ticket summaries from legacy operations

## What Must Not Happen

- Treating legacy documents as sprint backlog input without review
- Naming new modules, tables, or endpoints after legacy names by default
- Assuming legacy business rules remain legally or commercially valid
- Using legacy documents to bypass the open-question and ADR process

## Related Documents

- [Documentation Protocol](../../docs/00-governance/documentation-protocol.md)
- [Decision Register](../../docs/00-governance/decision-register.md)
