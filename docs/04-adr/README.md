# Architecture Decision Records

This folder records the significant technical decisions of ShoeVista in the
[MADR](https://adr.github.io/madr/) format: one file per decision, numbered, never deleted.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](0002-use-mern-stack.md) | Use the MERN stack | accepted | 2026-06-13 |
| [0003](0003-cart-and-wishlist-in-browser-storage.md) | Keep cart and wishlist in browser storage | accepted | 2026-06-13 |
| [0004](0004-layered-rest-api-under-api-prefix.md) | Layered REST API under the /api prefix | accepted | 2026-06-13 |
| [0005](0005-vite-react-tailwind-client.md) | Build the client with Vite, React and Tailwind CSS | accepted | 2026-06-13 |
| [0006](0006-server-side-search-and-filter-without-pagination.md) | Run search and filter on the server without pagination | accepted | 2026-06-13 |

Dates are the earliest git evidence for each decision. ADR-0002 to ADR-0006 are backfilled from the
code; points marked `(inferred)` are reconstructed. ADR-0001 replaces the 2026-12-05 record
`0001-record-architecture-decisions.md`, which used the Nygard format.

Use [template.md](template.md) for new records. Never rewrite an accepted ADR: supersede it with a new one.

## Adding a decision

1. Copy [template.md](template.md) to the next free number: `NNNN-short-title.md`.
2. Fill it in with `status: proposed`, and add it to the same commit (or pull request) as the code change.
3. Set `status: accepted` when the decision is final, and add a row to this table and to [arc42 §9](../02-arc42/09-architecture-decisions.md).
4. To change an accepted decision, write a new ADR and set the old one to `superseded by ADR-NNNN`. Do not edit the old ADR's content.
