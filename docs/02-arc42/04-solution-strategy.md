# 4. Solution Strategy

Purpose: the main choices that shape the system and how they meet the goals in §1.

The app is a two-part system: a React single-page client and a JSON API in front of MongoDB. The
client holds the shopping state (cart and wishlist) in the browser. The server answers product
queries and does search and filter work.

| Goal or problem | Approach | Decision |
|---|---|---|
| One language across the stack | MERN, JavaScript with ES modules on both sides | [ADR-0002](../04-adr/0002-use-mern-stack.md) |
| Product records with optional fields | MongoDB with Mongoose schemas | [ADR-0002](../04-adr/0002-use-mern-stack.md) |
| Clear mapping from URL to code | REST under the `/api` prefix, Express routers, controllers, models | [ADR-0004](../04-adr/0004-layered-rest-api-under-api-prefix.md) |
| No accounts, so no server-side cart | React Context saved to `localStorage` | [ADR-0003](../04-adr/0003-cart-and-wishlist-in-browser-storage.md) |
| Fast dev start, one route file, utility styling | Vite, React Router v6, Tailwind CSS | [ADR-0005](../04-adr/0005-vite-react-tailwind-client.md) |
| Keep the client thin | Server-side queries with regular expressions and comparison operators | [ADR-0006](../04-adr/0006-server-side-search-and-filter-without-pagination.md) |
| Keep pages small | Client shows up to 30 products in a grid and 50 in search. No server pagination. | [ADR-0006](../04-adr/0006-server-side-search-and-filter-without-pagination.md) |
| Quality goal 1 (find shoes quickly) | Category, search, filter and sort features in the client | [§5](05-building-block-view.md), [§6](06-runtime-view.md) |
| Quality goal 3 (cart survives reload) | Write each list to `localStorage` on change | [ADR-0003](../04-adr/0003-cart-and-wishlist-in-browser-storage.md) |
| Deployment | Two npm packages run separately. No hosting configuration in the repo. | [§7](07-deployment-view.md) |

Decisions not recorded before this run: search and filter logic and the no-pagination choice. They are now in [ADR-0006](../04-adr/0006-server-side-search-and-filter-without-pagination.md). Limits are in [§11](11-risks-and-technical-debt.md).

Related: [§9 decision index](09-architecture-decisions.md).

**Evidence:** `Testing/server/controllers/productControllers.js`, `Testing/client/src/components/Products.jsx`, `Testing/client/src/components/SearchResults.jsx`, `Testing/client/src/context/CartContext.jsx`
