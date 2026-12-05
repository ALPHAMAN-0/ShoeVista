# ShoeVista: documentation

ShoeVista is a footwear shop: a React single-page app that shoppers browse, and an Express JSON API
over MongoDB that serves the products. The application code lives in `Testing/client` and
`Testing/server`.

## The five pillars

| # | Pillar | What it answers | Start here |
|---|--------|-----------------|------------|
| 1 | Docs as Code | How these docs are written, reviewed and kept current | [01-docs-as-code](01-docs-as-code/README.md) |
| 2 | arc42 | The whole architecture, in 12 standard sections | [02-arc42](02-arc42/README.md) |
| 3 | C4 model | Architecture diagrams: context, containers, components, code | [03-c4-model](03-c4-model/README.md) |
| 4 | ADR (MADR) | Why each significant technical decision was made | [04-adr](04-adr/README.md) |
| 5 | RTM | Requirement, design, code, test, and the gaps | [05-rtm](05-rtm/README.md) |

## Where to start

| You are | Read |
|----------|------|
| New to the project | [arc42 §1 Introduction](02-arc42/01-introduction-and-goals.md), then [C4 Level 1](03-c4-model/01-system-context.md) and [Level 2](03-c4-model/02-container.md) |
| About to change the code | [Docs as Code guide](01-docs-as-code/README.md) and [ADR index](04-adr/README.md) |
| Reviewing or testing | [Traceability matrix](05-rtm/README.md) |
| Running the app | [arc42 §7 Deployment view](02-arc42/07-deployment-view.md) |

## Other documentation

The repo root holds these notes. They are not in `docs/`, so they were not changed by this set.

- [ARCHITECTURE.md](../ARCHITECTURE.md): short structure overview and component diagram.
- [CLAUDE.md](../CLAUDE.md): build, run and lint commands for the two packages.
- [README.md](../README.md): project summary.
- `Instruction.md`: a setup note with instructions for generating the root notes. It is not a requirements source.
- `Client-App.md`, `Client-Components.md`, `Client-Context.md`, `Client-Pages.md`, `Server-Controllers.md`, `Server-Entry.md`, `Server-Models.md`, `Server-Routes.md`, `MongoDB.md`: short component notes that link to the architecture overview.

## Status

| Generated | Commit | Scope |
|-----------|--------|-------|
| 2026-12-06 | `e607c5f` | Whole repository. Migrated from the 2026-12-05 layout (arc42 in `docs/architecture/`, ADRs in `docs/adr/`, RTM in `docs/requirements/`). Application code unchanged since `9dd8968`. |
