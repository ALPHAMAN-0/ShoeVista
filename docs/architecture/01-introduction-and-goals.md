# 1. Introduction and Goals

## Purpose
ShoeVista is a full-stack e-commerce web app for browsing and buying footwear online. The README describes it as built on the MERN stack (MongoDB, Express, React, Node.js). Source: `README.md`.

## Key features (observed in code)
- Browse shoes by category: men, women and kids pages.
- Product detail page with quantity, cart and wishlist actions, and similar products.
- Keyword search with a results page.
- Filter by brand, price, category, rating and discount.
- Sort the loaded products by best sellers (rating), or by price in either direction.
- Home page with a Top Rated shelf and a brand tile row.
- Cart page with quantity (1 to 5 per item), a 10 percent discount line and a delivery fee of 0.
- Wishlist page.
- About page.

Not present in the code: checkout, payment, orders, user accounts and login. The `/login` and `/signup` routes exist, but their pages are placeholders (`Testing/client/src/pages/Login.jsx`, `Testing/client/src/pages/SignUp.jsx`).

## Quality goals
Goals are inferred from the code. The repo does not state priorities.

| Priority | Goal | Why (evidence) |
|---|---|---|
| 1 | Shoppers find shoes quickly | Category pages, search, filter and sort exist (`Testing/client/src/components/FilterMenu.jsx`, `Testing/client/src/components/SortMenu.jsx`). |
| 2 | Layout works on phones and desktops | Responsive utility classes across components (`Testing/client/src/components/ProductCard.jsx`). |
| 3 | Cart and wishlist survive a page reload | Both lists are saved to `localStorage` (`Testing/client/src/context/CartContext.jsx`, `Testing/client/src/context/WishListContext.jsx`). |
| 4 | Product data stays valid when written | Mongoose schema rules on required fields and ranges (`Testing/server/models/productModel.js`). |
| 5 | Easy local setup | Two `npm run start` commands and three environment variable names (see [§7](07-deployment-view.md)). |

## Stakeholders
| Role | Concern | Source |
|---|---|---|
| Shoppers (visitors to the site) | Find and compare shoes, keep a cart and wishlist | Inferred from code |
| Repository maintainers | Clear structure, safe changes, working local setup | `Deciders` field in ADRs (inferred) |
| Whoever adds products | Creating product records through `POST /api/product` | Inferred from code |

Related: [§2 constraints](02-architecture-constraints.md), [§10 quality requirements](10-quality-requirements.md).
