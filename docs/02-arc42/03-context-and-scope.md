# 3. Context and Scope

Purpose: who uses ShoeVista and which outside systems it talks to.

## Business context

| Actor / partner | What it sends to the system | What it gets back |
|---|---|---|
| Shopper | Browsing, search, filter, cart and wishlist actions in a web browser | Product pages, search results, cart and wishlist views |
| Maintainer | Product records through `POST /api/product` (no authentication, see [§8](08-crosscutting-concepts.md)) | Saved product document, or an error |
| Product image hosts | Nothing from the app: the browser loads each image URL stored in a product record | Image files |

The product catalogue is stored in MongoDB. Each product has an image URL, brand, title, prices,
rating, review count, discount and category.

The code has no payment, shipping, order or customer-account integration. Those are out of scope.

## Technical context

| Interface | Protocol / format | Channel |
|---|---|---|
| Shopper's browser to Client App | HTTP, single-page app | HTTPS in production (hosting not in repo) |
| Client App to API Server | JSON over HTTP under `/api`, through axios. Base URL from `VITE_BASE_URL`. | HTTP |
| API Server to MongoDB | Mongoose connection from `MONGO_URI` | MongoDB wire protocol |
| Client App to font and CSS CDNs | HTTPS | Google Fonts, cdnjs (`Testing/client/index.html`) |
| Browser to product image hosts | HTTP image URLs stored per product (`img`) | Host not defined in repo (`Testing/server/models/productModel.js`) |
| Browser to static images | Files under the client `public` folder, for example `Testing/client/public/Navbar/cart.png` | Client host |

## Diagram

[C4 Level 1: System Context](../03-c4-model/01-system-context.md) shows the same picture.

## Scope

- **Inside the system:** the Client App, the API Server, the product data model, and the cart and wishlist state in browser storage.
- **Outside the system:** MongoDB hosting (set by `MONGO_URI`), product image hosts, font and CSS CDNs, and any future payment or shipping service.

Related: [§5 building blocks](05-building-block-view.md), [§6 runtime view](06-runtime-view.md).

**Evidence:** `Testing/server/index.js`, `Testing/client/src/main.jsx`, `Testing/server/models/productModel.js`, `Testing/client/index.html`, `Testing/client/src/components/Header.jsx`
