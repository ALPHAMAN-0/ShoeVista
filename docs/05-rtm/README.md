# Requirements Traceability Matrix

Requirements for the ShoeVista application code under `Testing/client` and `Testing/server`. They
were traced against commit `e607c5f` on 2026-12-06. The application code has not changed since commit
`9dd8968`; the later commit only added documentation.

Sources, in order of trust: `README.md` (feature list), then behaviour the code clearly implements
(inferred from code). The repo has no issue list, no requirements document and no automated tests.
The root `ARCHITECTURE.md`, `CLAUDE.md` and the note files add no requirements. `Instruction.md` is a
setup note for generating those notes, not a requirements source.

**Status legend:** `Implemented` (code exists and does what the requirement says) ·
`Partial` (some of it exists) · `Not implemented` (stated but missing in code) ·
`Unverified` (code exists, but reading it cannot tell whether it works) · `Removed`
(dropped, kept for history).

## Functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| FR-01 | The system shows shoes by category: men, women and kids. | `README.md`, Inferred from code | [§5](../02-arc42/05-building-block-view.md), [§6](../02-arc42/06-runtime-view.md#scenario-1-browse-the-mens-category) | `Testing/client/src/pages/Men.jsx`, `Testing/client/src/pages/Women.jsx`, `Testing/client/src/pages/Kids.jsx`, `Testing/server/controllers/productControllers.js`, `Testing/server/routes/productRoutes.js` | None (no automated test) | Implemented |
| FR-02 | The system shows one product by its ID, with its details. | Inferred from code | [§5](../02-arc42/05-building-block-view.md) | `Testing/client/src/components/ProductDetails.jsx`, `Testing/server/controllers/productControllers.js` | None (no automated test) | Implemented |
| FR-03 | The system lets a shopper search products by keyword, matching title and brand. | `README.md`, Inferred from code | [§6](../02-arc42/06-runtime-view.md#scenario-3-search), [§11](../02-arc42/11-risks-and-technical-debt.md), [ADR-0006](../04-adr/0006-server-side-search-and-filter-without-pagination.md) | `Testing/client/src/components/Search.jsx`, `Testing/client/src/components/SearchResults.jsx`, `Testing/server/controllers/productControllers.js` | None (no automated test) | Partial |
| FR-04 | The system filters products by brand, price range, category, rating and discount. | Inferred from code | [§6](../02-arc42/06-runtime-view.md#scenario-2-filter-products), [§11](../02-arc42/11-risks-and-technical-debt.md), [ADR-0006](../04-adr/0006-server-side-search-and-filter-without-pagination.md) | `Testing/client/src/components/FilterMenu.jsx`, `Testing/server/controllers/productControllers.js` | None (no automated test) | Partial |
| FR-05 | The system sorts the loaded products by rating or by price, in either direction. | Inferred from code | [§5](../02-arc42/05-building-block-view.md) | `Testing/client/src/components/SortMenu.jsx`, `Testing/client/src/components/Products.jsx` | None (no automated test) | Implemented |
| FR-06 | The home page shows a Top Rated shelf of products. | Inferred from code | [§5](../02-arc42/05-building-block-view.md) | `Testing/client/src/pages/Home.jsx`, `Testing/client/src/components/ShopBy.jsx`, `Testing/server/controllers/productControllers.js` | None (no automated test) | Implemented |
| FR-07 | The shopper adds and removes items in a cart. The quantity is 1 to 5 per item, and the cart shows a 10 percent discount line and a delivery fee of 0. | `README.md`, Inferred from code | [§6](../02-arc42/06-runtime-view.md#scenario-4-add-to-cart-and-view-the-cart), [ADR-0003](../04-adr/0003-cart-and-wishlist-in-browser-storage.md) | `Testing/client/src/context/CartContext.jsx`, `Testing/client/src/pages/Cart.jsx`, `Testing/client/src/components/ProductDetails.jsx` | None (no automated test) | Implemented |
| FR-08 | The shopper adds and removes items in a wishlist. | Inferred from code | [ADR-0003](../04-adr/0003-cart-and-wishlist-in-browser-storage.md) | `Testing/client/src/context/WishListContext.jsx`, `Testing/client/src/pages/WishList.jsx`, `Testing/client/src/components/ProductCard.jsx` | None (no automated test) | Implemented |
| FR-09 | The product page shows similar products from the same category. | Inferred from code | [§5](../02-arc42/05-building-block-view.md) | `Testing/client/src/components/Similar.jsx`, `Testing/client/src/components/ProductDetails.jsx` | None (no automated test) | Implemented |
| FR-10 | The system accepts a new product through the API. | Inferred from code | [§4](../02-arc42/04-solution-strategy.md), [ADR-0004](../04-adr/0004-layered-rest-api-under-api-prefix.md) | `Testing/server/controllers/productControllers.js`, `Testing/server/routes/productRoutes.js` | None (no automated test) | Partial |
| FR-11 | Shoppers can sign up and log in. | Inferred from code (`/login` and `/signup` routes) | [§8](../02-arc42/08-crosscutting-concepts.md) | `Testing/client/src/pages/Login.jsx`, `Testing/client/src/pages/SignUp.jsx` (placeholders only) | None (no automated test) | Not implemented |
| FR-12 | The system returns the products for a list of IDs, used by the cart and the wishlist. | Inferred from code | [§6](../02-arc42/06-runtime-view.md#scenario-4-add-to-cart-and-view-the-cart) | `Testing/server/controllers/productControllers.js`, `Testing/client/src/pages/Cart.jsx`, `Testing/client/src/pages/WishList.jsx` | None (no automated test) | Implemented |
| FR-13 | Shoppers can open the products of a brand from the brand tiles on the home page, which run a search by brand name. | Inferred from code | [§5](../02-arc42/05-building-block-view.md#level-2-client-client-app) | `Testing/client/src/components/GenInfo.jsx`, `Testing/client/src/components/SearchResults.jsx` | None (no automated test) | Implemented |
| FR-14 | Each cart or wishlist change shows a confirmation message. | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md#user-interface-and-feedback) | `Testing/client/src/context/CartContext.jsx`, `Testing/client/src/context/WishListContext.jsx` | None (no automated test) | Implemented |
| FR-15 | Prices are shown in rupees, formatted with the en-IN number style. | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md#user-interface-and-feedback) | `Testing/client/src/components/ProductCard.jsx`, `Testing/client/src/components/ProductDetails.jsx`, `Testing/client/src/pages/Cart.jsx` | None (no automated test) | Implemented |

## Non-functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| NFR-01 | The layout works on phones and desktops. | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md#user-interface-and-feedback) | `Testing/client/tailwind.config.js`, `Testing/client/src/components/ProductCard.jsx` | None (no automated test) | Unverified |
| NFR-02 | The server and client read their settings from environment variables, not from code. | Inferred from code | [§7](../02-arc42/07-deployment-view.md#configuration) | `Testing/server/index.js`, `Testing/client/src/components/ShopBy.jsx` | None (no automated test) | Implemented |
| NFR-03 | Input is checked before it is used: product fields on write, search text, filter values. | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md#validation), [§11](../02-arc42/11-risks-and-technical-debt.md) | `Testing/server/models/productModel.js`, `Testing/server/controllers/productControllers.js` | None (no automated test) | Partial |
| NFR-04 | Errors from the API use one response format and status codes. | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md#error-handling), [ADR-0004](../04-adr/0004-layered-rest-api-under-api-prefix.md) | `Testing/server/controllers/productControllers.js`, `Testing/client/src/components/Loading.jsx` | None (no automated test) | Partial |
| NFR-05 | The product grid shows at most 30 products, and search results at most 50. | Inferred from code | [§4](../02-arc42/04-solution-strategy.md), [§10](../02-arc42/10-quality-requirements.md), [ADR-0006](../04-adr/0006-server-side-search-and-filter-without-pagination.md) | `Testing/client/src/components/Products.jsx`, `Testing/client/src/components/SearchResults.jsx` | None (no automated test) | Implemented |
| NFR-06 | The cart and the wishlist survive a page reload in the same browser. | Inferred from code | [ADR-0003](../04-adr/0003-cart-and-wishlist-in-browser-storage.md) | `Testing/client/src/context/CartContext.jsx`, `Testing/client/src/context/WishListContext.jsx` | None (no automated test) | Implemented |
| NFR-07 | The API process exits with code 1 when it cannot connect to MongoDB at startup. | Inferred from code | [§10](../02-arc42/10-quality-requirements.md#quality-scenarios) | `Testing/server/index.js` | None (no automated test) | Implemented |

## Coverage summary

| Measure | Count |
|---------|-------|
| Requirements | 22 (15 FR, 7 NFR) |
| With an automated test | 0 |
| Implemented / Partial / Not implemented / Unverified / Removed | 15 / 5 / 1 / 1 / 0 |

Status detail: `Partial` FR-03, FR-04, FR-10, NFR-03, NFR-04. `Not implemented` FR-11. `Unverified` NFR-01.

## Gaps

- **No automated test:** all 22 requirements. No test file exists in the repo, and the server test script is a stub.
- **Stated but not implemented:** FR-11, sign-up and login. The routes exist, but the pages render only their names (`Testing/client/src/pages/Login.jsx`, `Testing/client/src/pages/SignUp.jsx`).
- **Described but not wired:** the "Best Sellers" block on the home page shows four brand tiles. The best-sellers API route exists, but no client code calls it (`Testing/client/src/components/GenInfo.jsx`). See [R-14](../02-arc42/11-risks-and-technical-debt.md).
- **Label does not match the sort key:** FR-05, the "Best sellers" sort option sorts by rating (`Testing/client/src/components/SortMenu.jsx`). See [R-20](../02-arc42/11-risks-and-technical-debt.md).
- **Partial behaviour and known defects** (see [§11](../02-arc42/11-risks-and-technical-debt.md)):
  - FR-03: the search clause `$in` receives a string (R-04). User text is used in regular expressions without escaping (R-03).
  - FR-04: the Unisex value is overwritten by the filter code (R-05).
  - FR-10: the create handler does not pass `category`, which the schema requires (R-02). Writes have no authentication (R-01).
  - NFR-03 and NFR-04: validation and error formats are not uniform (R-07).
- **Unverified:** NFR-01 (layout on phones and desktops). Only a browser can confirm it; no browser test was run.

### Not listed as requirements

Checkout, payment, orders and shipping do not appear in the code, so no requirement is written for
them. Add them only when a source states them.
