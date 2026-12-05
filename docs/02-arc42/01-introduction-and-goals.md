# 1. Introduction and Goals

Purpose: ShoeVista is a footwear e-commerce front end. Shoppers browse, search, filter and save
shoes. The app is built on the MERN stack (MongoDB, Express, React, Node.js), as the README says.

## Requirements overview

- Browse shoes by category: men, women and kids pages.
- Product detail page with quantity (1 to 5), cart and wishlist actions, and similar products.
- Keyword search with a results page.
- Filter by brand, price, category, rating and discount.
- Sort the loaded products by rating ("Best sellers" label) or by price in either direction.
- Home page with a Top Rated shelf and a brand tile row that opens search by brand.
- Cart page with a 10 percent discount line and a delivery fee of 0.
- Wishlist page and an About page.

Full list with status: [RTM](../05-rtm/README.md).

Not in the code: checkout, payment, orders, shipping and user accounts. The `/login` and `/signup`
routes exist, but their pages only render their names (`Testing/client/src/pages/Login.jsx`,
`Testing/client/src/pages/SignUp.jsx`). See FR-11 in the [RTM](../05-rtm/README.md).

## Quality goals

The repo does not rank its goals. The priorities below are inferred from the code.

| Priority | Quality goal (ISO 25010) | Motivation | Requirement |
|---|---|---|---|
| 1 | Functional suitability: shoppers find shoes quickly | Category pages, search, filter and sort exist (`Testing/client/src/components/FilterMenu.jsx`, `Testing/client/src/components/SortMenu.jsx`). (inferred) | FR-01, FR-03, FR-04 ([RTM](../05-rtm/README.md#functional-requirements)) |
| 2 | Usability: layout works on phones and desktops | Responsive utility classes across components (`Testing/client/src/components/ProductCard.jsx`). (inferred) | NFR-01 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| 3 | Reliability: cart and wishlist survive a page reload | Both lists are saved to `localStorage` (`Testing/client/src/context/CartContext.jsx`, `Testing/client/src/context/WishListContext.jsx`). | NFR-06 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| 4 | Data integrity: product data stays valid when written | Mongoose schema rules on required fields and ranges (`Testing/server/models/productModel.js`). | NFR-03 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| 5 | Maintainability: easy local setup | Two `npm run start` commands and three environment variable names (see [§7](07-deployment-view.md)). (inferred) | NFR-02 ([RTM](../05-rtm/README.md#non-functional-requirements)) |

## Stakeholders

| Role | Concern | Source |
|---|---|---|
| Shopper | Find and compare shoes, keep a cart and wishlist | Inferred from code |
| Maintainer | Clear structure, safe changes, a working local setup | `Deciders` field in the ADRs (inferred) |
| Catalogue maintainer | Creating product records through `POST /api/product` | Inferred from code |

Related: [§2 constraints](02-architecture-constraints.md), [§10 quality requirements](10-quality-requirements.md).

**Evidence:** `README.md`, `Testing/client/src/main.jsx`, `Testing/server/routes/productRoutes.js`, `Testing/client/src/pages/Login.jsx`
