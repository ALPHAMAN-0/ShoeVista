# 9. Architecture Decisions

Purpose: the index of the significant decisions and the sections they affect. Each record is in
[`docs/04-adr/`](../04-adr/README.md).

| ADR | Title | Status | Date | Affects |
|-----|-------|--------|------|---------|
| [0001](../04-adr/0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 | This whole set |
| [0002](../04-adr/0002-use-mern-stack.md) | Use the MERN stack | accepted | 2026-06-13 | [§4](04-solution-strategy.md), [§2](02-architecture-constraints.md) |
| [0003](../04-adr/0003-cart-and-wishlist-in-browser-storage.md) | Keep cart and wishlist in browser storage | accepted | 2026-06-13 | [§4](04-solution-strategy.md), [§8](08-crosscutting-concepts.md) |
| [0004](../04-adr/0004-layered-rest-api-under-api-prefix.md) | Layered REST API under the /api prefix | accepted | 2026-06-13 | [§5](05-building-block-view.md), [§6](06-runtime-view.md) |
| [0005](../04-adr/0005-vite-react-tailwind-client.md) | Build the client with Vite, React and Tailwind CSS | accepted | 2026-06-13 | [§5](05-building-block-view.md), [§7](07-deployment-view.md) |
| [0006](../04-adr/0006-server-side-search-and-filter-without-pagination.md) | Run search and filter on the server without pagination | accepted | 2026-06-13 | [§4](04-solution-strategy.md), [§10](10-quality-requirements.md), [§11](11-risks-and-technical-debt.md) |

Decisions that have no ADR yet are listed in [§4](04-solution-strategy.md) (none remain after ADR-0006).

**Evidence:** `docs/04-adr/README.md`, `Testing/server/controllers/productControllers.js`, `Testing/client/src/components/Products.jsx`
