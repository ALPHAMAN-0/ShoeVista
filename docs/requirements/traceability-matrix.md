# Requirements Traceability Matrix

**Date of this matrix**: 2026-12-05
**Scope**: the ShoeVista application code under `Testing/client` and `Testing/server`.

## Where the requirements come from
- `README.md` describes the app as a full-stack e-commerce site for browsing and shopping footwear. Requirements that come only from this line are sourced to `README.md`.
- Everything else is **inferred from code**: the routes, pages, components and schema show what the app does. The repo has no issue list, no requirements document and no tests that state expected behaviour.
- The root `ARCHITECTURE.md` and `CLAUDE.md` describe structure only. They add no requirements.

## Status legend
| Status | Meaning |
|--------|---------|
| `Implemented` | The code does what the requirement says, as far as static reading shows. |
| `Partial` | Part of the requirement is in the code. A gap or bug is listed under Gaps. |
| `Not implemented` | Described (for example by a route or a page) but missing in the code. |
| `Unverified` | Cannot be decided from static reading. Needs a browser or a running server. |

## Matrix

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| FR-01 | The system shows shoes by category: men, women and kids. | `README.md`, Inferred from code | [§5](../architecture/05-building-block-view.md), [§6](../architecture/06-runtime-view.md) | `Testing/client/src/pages/Men.jsx`, `Testing/client/src/pages/Women.jsx`, `Testing/client/src/pages/Kids.jsx`, `Testing/server/controllers/productControllers.js`, `Testing/server/routes/productRoutes.js` | None (no automated test) | Implemented |
| FR-02 | The system shows one product by its ID, with its details. | Inferred from code | [§5](../architecture/05-building-block-view.md) | `Testing/client/src/components/ProductDetails.jsx`, `Testing/server/controllers/productControllers.js` | None (no automated test) | Implemented |
| FR-03 | The system lets a shopper search products by keyword, matching title and brand. | `README.md`, Inferred from code | [§6](../architecture/06-runtime-view.md), [§11](../architecture/11-risks-and-technical-debt.md) | `Testing/client/src/components/Search.jsx`, `Testing/client/src/components/SearchResults.jsx`, `Testing/server/controllers/productControllers.js` | None (no automated test) | Partial |
| FR-04 | The system filters products by brand, price range, category, rating and discount. | Inferred from code | [§6](../architecture/06-runtime-view.md), [§11](../architecture/11-risks-and-technical-debt.md) | `Testing/client/src/components/FilterMenu.jsx`, `Testing/server/controllers/productControllers.js` | None (no automated test) | Partial |
| FR-05 | The system sorts the loaded products by rating or by price, in either direction. | Inferred from code | [§5](../architecture/05-building-block-view.md) | `Testing/client/src/components/SortMenu.jsx`, `Testing/client/src/components/Products.jsx` | None (no automated test) | Implemented |
| FR-06 | The home page shows a Top Rated shelf of products. | Inferred from code | [§5](../architecture/05-building-block-view.md) | `Testing/client/src/pages/Home.jsx`, `Testing/client/src/components/ShopBy.jsx`, `Testing/server/controllers/productControllers.js` | None (no automated test) | Implemented |
| FR-07 | The shopper adds and removes items in a cart. The quantity is 1 to 5 per item, and the cart shows a 10 percent discount line and a delivery fee of 0. | `README.md`, Inferred from code | [§6](../architecture/06-runtime-view.md), [ADR-0003](../adr/0003-cart-and-wishlist-in-browser-storage.md) | `Testing/client/src/context/CartContext.jsx`, `Testing/client/src/pages/Cart.jsx`, `Testing/client/src/components/ProductDetails.jsx` | None (no automated test) | Implemented |
| FR-08 | The shopper adds and removes items in a wishlist. | Inferred from code | [ADR-0003](../adr/0003-cart-and-wishlist-in-browser-storage.md) | `Testing/client/src/context/WishListContext.jsx`, `Testing/client/src/pages/WishList.jsx`, `Testing/client/src/components/ProductCard.jsx` | None (no automated test) | Implemented |
| FR-09 | The product page shows similar products from the same category. | Inferred from code | [§5](../architecture/05-building-block-view.md) | `Testing/client/src/components/Similar.jsx`, `Testing/client/src/components/ProductDetails.jsx` | None (no automated test) | Implemented |
| FR-10 | The system accepts a new product through the API. | Inferred from code | [§4](../architecture/04-solution-strategy.md), [ADR-0004](../adr/0004-layered-rest-api-under-api-prefix.md) | `Testing/server/controllers/productControllers.js`, `Testing/server/routes/productRoutes.js` | None (no automated test) | Partial |
| FR-11 | Shoppers can sign up and log in. | Inferred from code (`/login` and `/signup` routes) | [§8](../architecture/08-crosscutting-concepts.md) | `Testing/client/src/pages/Login.jsx`, `Testing/client/src/pages/SignUp.jsx` (placeholders only) | None (no automated test) | Not implemented |
| FR-12 | The system returns the products for a list of IDs, used by the cart and the wishlist. | Inferred from code | [§6](../architecture/06-runtime-view.md) | `Testing/server/controllers/productControllers.js`, `Testing/client/src/pages/Cart.jsx`, `Testing/client/src/pages/WishList.jsx` | None (no automated test) | Implemented |
| NFR-01 | The layout works on phones and desktops. | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md) | `Testing/client/tailwind.config.js`, `Testing/client/src/components/ProductCard.jsx` | None (no automated test) | Unverified |
| NFR-02 | The server and client read their settings from environment variables, not from code. | Inferred from code | [§7](../architecture/07-deployment-view.md) | `Testing/server/index.js`, `Testing/client/src/components/ShopBy.jsx` | None (no automated test) | Implemented |
| NFR-03 | Input is checked before it is used: product fields on write, search text, filter values. | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md), [§11](../architecture/11-risks-and-technical-debt.md) | `Testing/server/models/productModel.js`, `Testing/server/controllers/productControllers.js` | None (no automated test) | Partial |
| NFR-04 | Errors from the API use one response format and status codes. | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md), [ADR-0004](../adr/0004-layered-rest-api-under-api-prefix.md) | `Testing/server/controllers/productControllers.js`, `Testing/client/src/components/Loading.jsx` | None (no automated test) | Partial |
| NFR-05 | The product grid shows at most 30 products, and search results at most 50. | Inferred from code | [§4](../architecture/04-solution-strategy.md), [§10](../architecture/10-quality-requirements.md) | `Testing/client/src/components/Products.jsx`, `Testing/client/src/components/SearchResults.jsx` | None (no automated test) | Implemented |
| NFR-06 | The cart and the wishlist survive a page reload in the same browser. | Inferred from code | [ADR-0003](../adr/0003-cart-and-wishlist-in-browser-storage.md) | `Testing/client/src/context/CartContext.jsx`, `Testing/client/src/context/WishListContext.jsx` | None (no automated test) | Implemented |

## Coverage summary
- Requirements: 18 in total, 12 functional (FR) and 6 non-functional (NFR).
- Automated tests: 0 of 18. The repo has no test files, and the server test script is a stub.
- Status: 11 `Implemented`, 5 `Partial` (FR-03, FR-04, FR-10, NFR-03, NFR-04), 1 `Not implemented` (FR-11), 1 `Unverified` (NFR-01). Total 18.

## Gaps

### Requirements without automated tests
All 18 requirements. No test file exists in the repo.

### Documented or described features missing from the code
- FR-11, sign-up and login: the routes exist, but the pages render only their names (`Testing/client/src/pages/Login.jsx`, `Testing/client/src/pages/SignUp.jsx`).
- The "Best Sellers" block on the home page shows four brand tiles. The best-sellers API route exists, but no client code calls it (`Testing/client/src/components/GenInfo.jsx`).

### Partial behaviour and known defects (see [§11](../architecture/11-risks-and-technical-debt.md))
- FR-03: the search clause `$in` receives a string (R-04). User text is used in regular expressions without escaping (R-03).
- FR-04: the Unisex value is overwritten by the filter code (R-05).
- FR-10: the create handler does not pass `category`, which the schema requires (R-02). Writes have no authentication (R-01).
- NFR-03 and NFR-04: validation and error formats are not uniform (R-07).

### Not listed as requirements
Checkout, payment, orders and shipping do not appear in the code, so no requirement is written for them. Add them only when a source states them.
