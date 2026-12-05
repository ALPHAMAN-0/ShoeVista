# 4. Solution Strategy

The app is a two-part system: a React single-page client and a JSON API in front of MongoDB. The client holds the shopping state (cart and wishlist) in the browser. The server answers product queries.

| Area | Choice | Why | Record |
|---|---|---|---|
| Language and stack | MERN, JavaScript with ES modules | Stated in README. One language on both sides. | [ADR-0002](../adr/0002-use-mern-stack.md) |
| Data store | MongoDB with Mongoose schemas | Product records with optional fields. Stated stack. | [ADR-0002](../adr/0002-use-mern-stack.md) |
| API style | REST under the api prefix, Express routers, controllers, models | Clear mapping from URL to code by role. | [ADR-0004](../adr/0004-layered-rest-api-under-api-prefix.md) |
| Shopping state | React Context, saved to `localStorage` | No accounts exist, so the server holds no cart. | [ADR-0003](../adr/0003-cart-and-wishlist-in-browser-storage.md) |
| Client build and styling | Vite, React Router v6, Tailwind CSS | Fast dev start, route config in one file, utility styling. | [ADR-0005](../adr/0005-vite-react-tailwind-client.md) |
| Search and filter | Server-side queries with regular expressions and comparison operators | Keeps the client thin. Limits are described in [§11](11-risks-and-technical-debt.md). | Not recorded as an ADR (inferred from code) |
| Result size | Client shows up to 30 products in a grid and 50 in search | Keeps pages small. There is no server pagination. | Not recorded as an ADR (inferred from code) |

Decisions not yet recorded: search and filter logic, and the decision to skip server pagination. A new ADR is needed before either changes.

Related: [§9 decision index](09-architecture-decisions.md).
