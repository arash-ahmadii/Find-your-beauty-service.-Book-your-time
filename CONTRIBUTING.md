# Contributing

Thank you for interest in **Find your beauty service. Book your time.**

This repository is primarily a **documentation blueprint**. There is no runnable application here.

## Before you change anything

1. Read [HOW-TO-CONTINUE.md](HOW-TO-CONTINUE.md)  
2. Read [docs/00-governance/documentation-protocol.md](docs/00-governance/documentation-protocol.md)  
3. Do not add source code, SQL, or OpenAPI files unless the project purpose explicitly changes  

## Documentation changes

- Use approved status labels only (`DECIDED`, `OPEN_DECISION`, etc.)  
- Assign stable IDs; do not reuse IDs for different topics  
- Update traceability CSV files when adding requirements or scenarios  
- Keep English for technical documentation  
- Supersede ADRs instead of deleting history  

## Pull requests

Describe:

- Which domain(s) you changed  
- Whether you added `FR-*`, `SCN-*`, `OQ-*`, or `RISK-*` entries  
- Whether traceability CSVs were updated  

## Implementation code

Implementation belongs in **separate repositories** (backend, iOS apps, Next.js host) unless maintainers decide otherwise. See [HOW-TO-CONTINUE.md](HOW-TO-CONTINUE.md).

## Questions

Open a GitHub Issue with:

- Your role (product / iOS / backend / ops)  
- Which domain you are reading  
- Whether you are extending docs or starting implementation  
