# ShoeVista Architecture (arc42)

This folder holds the architecture of ShoeVista in the arc42 structure. ShoeVista is a MERN e-commerce app for footwear: a React client in `Testing/client` and an Express API in `Testing/server`, with MongoDB as the data store. The app has no accounts, payments or orders yet. Architecture decisions are in [../adr](../adr/README.md). Requirements are in [../requirements/traceability-matrix.md](../requirements/traceability-matrix.md).

## Sections
1. [Introduction and goals](01-introduction-and-goals.md)
2. [Architecture constraints](02-architecture-constraints.md)
3. [Context and scope](03-context-and-scope.md)
4. [Solution strategy](04-solution-strategy.md)
5. [Building block view](05-building-block-view.md)
6. [Runtime view](06-runtime-view.md)
7. [Deployment view](07-deployment-view.md)
8. [Cross-cutting concepts](08-crosscutting-concepts.md)
9. [Architecture decisions](09-architecture-decisions.md)
10. [Quality requirements](10-quality-requirements.md)
11. [Risks and technical debt](11-risks-and-technical-debt.md)
12. [Glossary](12-glossary.md)

## Existing notes
The repo root already has `ARCHITECTURE.md` and `CLAUDE.md`. They describe the same structure in short form. This set does not replace them. Keep them in step when the structure changes.
