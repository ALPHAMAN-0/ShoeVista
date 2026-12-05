# 2. arc42: ShoeVista architecture

ShoeVista is a full-stack footwear shop front end: a React single-page app (the Client App) that
reads a JSON API (the API Server, Express on Node.js), which reads a MongoDB database. The
shopping cart and wishlist live in the browser only. The app has no user accounts, no payments
and no orders. The code is in `Testing/client` and `Testing/server`; the repo root holds only
documentation and notes.

Decisions are in [04-adr](../04-adr/README.md). Requirements and their status are in the
[RTM](../05-rtm/README.md). Diagrams are in [03-c4-model](../03-c4-model/README.md).

| § | Section | Summary for this project |
|---|---------|--------------------------|
| 1 | [Introduction and goals](01-introduction-and-goals.md) | Browse, search, filter and save footwear. Quality goals inferred from code. |
| 2 | [Architecture constraints](02-architecture-constraints.md) | MERN stack, ES modules, npm, environment variable names, browser storage for cart and wishlist. |
| 3 | [Context and scope](03-context-and-scope.md) | Shopper, Client App, API Server, MongoDB, product image hosts and font CDNs. |
| 4 | [Solution strategy](04-solution-strategy.md) | Two-part system with thin client, server-side queries, browser-side cart state. |
| 5 | [Building block view](05-building-block-view.md) | Server: entry, routes, controllers, model. Client: router, pages, components, contexts. |
| 6 | [Runtime view](06-runtime-view.md) | Four flows: browse a category, filter, search, cart. |
| 7 | [Deployment view](07-deployment-view.md) | No hosting config in the repo. Run commands, three environment variables. |
| 8 | [Cross-cutting concepts](08-crosscutting-concepts.md) | No authentication, schema validation, mixed error responses, localStorage persistence. |
| 9 | [Architecture decisions](09-architecture-decisions.md) | Index of ADR-0001 to ADR-0006. |
| 10 | [Quality requirements](10-quality-requirements.md) | Quality tree and scenarios from code. No numeric targets in the repo. |
| 11 | [Risks and technical debt](11-risks-and-technical-debt.md) | Known defects (validation, regex, filter, create route), no tests, no auth on writes. |
| 12 | [Glossary](12-glossary.md) | Domain terms and acronyms used in these docs. |

## Quick tour

For a ten-minute overview read §1 (goals), §3 (context), §4 (strategy) and §5 (building blocks),
then [C4 Level 2](../03-c4-model/02-container.md).

**Evidence:** `README.md`, `Testing/client/src/main.jsx`, `Testing/server/index.js`
