# 5. Building Block View

Purpose: the parts of the system and what each one is responsible for. Detail per container is in
[C4 Level 2](../03-c4-model/02-container.md) and [C4 Level 3](../03-c4-model/03-component.md).

## Level 1: whitebox of the whole system

The system has a Client App, an API Server and a MongoDB database. See [C4 Level 2](../03-c4-model/02-container.md).

| Building block | Responsibility | Source path |
|---|---|---|
| Client App | Pages, shared layout, shopping state in the browser, calls to the API | `Testing/client` |
| API Server | Serves product data as JSON under the `/api` prefix, validates product writes | `Testing/server` |
| MongoDB | Stores product documents. Location set by `MONGO_URI`, not in the repo. | Not in repo |
| Browser storage | Holds the cart and wishlist ID lists | `Testing/client/src/context` |

## Level 2: server (API Server)

| Building block | Responsibility | Source path |
|---|---|---|
| Entry | Creates the Express app, adds CORS and JSON parsing, mounts the router at `/api`, connects to MongoDB, starts listening | `Testing/server/index.js` |
| Routes | Map 9 URL patterns to handlers (one more route is commented out) | `Testing/server/routes/productRoutes.js` |
| Controllers | Read and write products, normalise search text, build filter queries | `Testing/server/controllers/productControllers.js` |
| Model | Product schema and model `Product` | `Testing/server/models/productModel.js` |

Handlers in the controllers file: `getProducts`, `getProduct`, `addProduct`, `getByCategory`,
`getTopRated`, `getBestSellers`, `searchProducts`, `filterProducts`, `listOfProducts`. A
`sortProducts` handler is commented out. See [C4 Level 3 server](../03-c4-model/03-component.md#api-server-components).

## Level 2: client (Client App)

| Building block | Responsibility | Source path |
|---|---|---|
| Entry and router | Creates the router with `createBrowserRouter`, wraps the cart and wishlist providers, shared layout with header and footer | `Testing/client/src/main.jsx`, `Testing/client/src/App.jsx` |
| Pages | One file per route: Home, Men, Women, Kids, Cart, WishList, Login, SignUp | `Testing/client/src/pages` |
| Components | Header, footer, product grid and card, product details, filter, sort, search, search results, carousel, shelves, brand tiles, loading and error views, about | `Testing/client/src/components` |
| Context | `CartProvider` and `WishListProvider` with `toggleItemCart` and `toggleItemWishList` | `Testing/client/src/context` |
| Static assets | Icons and brand images, served by the client host | `Testing/client/public`, `Testing/client/src/assets` |

Notes:
- `Login.jsx` and `SignUp.jsx` only render the page name. They are placeholders.
- `GenInfo.jsx` exports `Brands` and `BestSellers`. `BestSellers` shows four brand tiles that link to search. It does not call the best-sellers API.
- Routes: `/`, `/login`, `/signup`, `/cart`, `/wishlist`, `/shoes/men`, `/shoes/women`, `/shoes/kids`, `/about`, `/product-details/:id`, `/search/:search` (`Testing/client/src/main.jsx`).

See [C4 Level 3 client](../03-c4-model/03-component.md#client-app-components).

Related: [§6 runtime view](06-runtime-view.md), [§8 cross-cutting concepts](08-crosscutting-concepts.md).

**Evidence:** `Testing/server/index.js`, `Testing/server/routes/productRoutes.js`, `Testing/server/controllers/productControllers.js`, `Testing/client/src/main.jsx`, `Testing/client/src/App.jsx`, `Testing/client/src/components/GenInfo.jsx`
