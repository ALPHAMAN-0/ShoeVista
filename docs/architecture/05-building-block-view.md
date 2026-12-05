# 5. Building Block View

## Level 1: system

```mermaid
flowchart TD
  Browser["Shopper browser"]
  Client["Client single-page app - Testing/client"]
  Api["API server - Testing/server"]
  Db["MongoDB"]

  Browser --> Client
  Client -->|"JSON over HTTP under /api"| Api
  Api -->|"Mongoose models"| Db
```

| Block | Responsibility | Source path |
|---|---|---|
| Client single-page app | Pages, shared layout, shopping state, calls to the API | `Testing/client` |
| API server | Serves product data as JSON under the api prefix, validates product writes | `Testing/server` |
| MongoDB | Stores product documents | Location set by `MONGO_URI` (not in repo) |

## Level 2: server

```mermaid
flowchart TD
  Entry["Entry and Express setup"]
  Routes["Routes"]
  Controllers["Controllers"]
  Models["Models"]
  Db["MongoDB"]

  Entry -->|"mounts router at /api"| Routes
  Routes -->|"maps each URL to a handler"| Controllers
  Controllers -->|"find create"| Models
  Models --> Db
```

| Block | Responsibility | Source path |
|---|---|---|
| Entry | Creates the Express app, adds CORS and JSON parsing, connects to MongoDB, starts listening | `Testing/server/index.js` |
| Routes | Map 9 URL patterns to handlers (one more route is commented out) | `Testing/server/routes/productRoutes.js` |
| Controllers | Read and write products, normalise search text, build filter queries | `Testing/server/controllers/productControllers.js` |
| Models | Product schema and model `Product` | `Testing/server/models/productModel.js` |

Handlers in the controllers file: `getProducts`, `getProduct`, `addProduct`, `getByCategory`, `getTopRated`, `getBestSellers`, `searchProducts`, `filterProducts`, `listOfProducts`. A `sortProducts` handler is commented out.

## Level 2: client

```mermaid
flowchart TD
  Main["Entry and router - main.jsx and App.jsx"]
  Pages["Pages"]
  Components["Components"]
  Context["Context providers - cart and wishlist"]
  Storage["Browser localStorage"]
  Api["API server"]

  Main --> Pages
  Main --> Components
  Main --> Context
  Pages --> Components
  Components --> Context
  Context --> Storage
  Pages -->|"axios GET"| Api
  Components -->|"axios GET"| Api
```

| Block | Responsibility | Source path |
|---|---|---|
| Entry and router | Creates the router, wraps providers, shared layout with header and footer | `Testing/client/src/main.jsx`, `Testing/client/src/App.jsx` |
| Pages | One file per route: Home, Men, Women, Kids, Cart, WishList, Login, SignUp | `Testing/client/src/pages` |
| Components | Header, footer, product grid and card, product details, filter, sort, search, carousel, shelves, loading and error views | `Testing/client/src/components` |
| Context | `CartProvider` and `WishListProvider` with `toggleItemCart` and `toggleItemWishList` | `Testing/client/src/context` |
| Static assets | Icons and brand images, served by the client host | `Testing/client/public`, `Testing/client/src/assets` |

Notes:
- `Login.jsx` and `SignUp.jsx` only render the page name. They are placeholders.
- `GenInfo.jsx` exports `Brands` and `BestSellers`. `BestSellers` shows four brand tiles that link to search. It does not call the best-sellers API.

Related: [§6 runtime view](06-runtime-view.md), [§8 cross-cutting concepts](08-crosscutting-concepts.md).
