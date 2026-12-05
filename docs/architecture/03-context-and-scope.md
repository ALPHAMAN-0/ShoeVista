# 3. Context and Scope

## Business context
- A shopper uses a web browser to browse, search, filter and save footwear.
- The product catalogue is stored in MongoDB. Each product has an image URL, brand, title, prices, rating, review count, discount and category.
- The code has no payment, shipping, order or customer-account integration. Those are out of scope of the current code.

## Technical context
| Partner | Channel | Direction | Evidence |
|---|---|---|---|
| Shopper's browser | HTTP, single-page app | in and out | `Testing/client/src/main.jsx` |
| API (Express server) | HTTP JSON under `/api` through axios | client to server | `Testing/server/index.js` |
| MongoDB | Mongoose connection from `MONGO_URI` | server to database | `Testing/server/index.js` |
| Product image hosts | Image URLs stored in each product record (`img`) | browser to external host | `Testing/server/models/productModel.js` (host not defined in repo) |
| Static images | Files under the client `public` folder, for example `Testing/client/public/Navbar/cart.png` | browser to client host | `Testing/client/src/components/Header.jsx` |

## Context diagram
```mermaid
flowchart LR
  Shopper["Shopper in a web browser"]
  Client["React client - Testing/client"]
  Api["Express API - Testing/server"]
  Db["MongoDB - location set by MONGO_URI"]
  Images["Product image hosts - set per product"]

  Shopper -->|"loads pages"| Client
  Client -->|"JSON over HTTP at VITE_BASE_URL"| Api
  Api -->|"Mongoose queries"| Db
  Shopper -->|"loads product images"| Images
```

Related: [§5 building blocks](05-building-block-view.md), [§6 runtime view](06-runtime-view.md).
