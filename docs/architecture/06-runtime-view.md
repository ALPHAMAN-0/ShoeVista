# 6. Runtime View

Four scenarios show the main runtime paths. Each diagram is taken from the code paths named under it.

## Scenario 1: browse the men's category
Source: `Testing/client/src/pages/Men.jsx`, `Testing/server/routes/productRoutes.js`, `Testing/server/controllers/productControllers.js`.

```mermaid
sequenceDiagram
  participant Shopper
  participant MenPage as Men page
  participant Api as API server
  participant Db as MongoDB

  Shopper->>MenPage: opens the men shoes route
  MenPage->>Api: GET /api/category/men
  Api->>Db: find products with category men
  Db-->>Api: matching products
  Api-->>MenPage: JSON array
  MenPage->>MenPage: sort by review count, highest first
  MenPage-->>Shopper: product grid, first 30 shown
```

## Scenario 2: filter products
Source: `Testing/client/src/components/FilterMenu.jsx`, `Testing/server/controllers/productControllers.js` (`filterProducts`).

```mermaid
sequenceDiagram
  participant Shopper
  participant Filter as Filter menu
  participant Api as API server
  participant Db as MongoDB

  Shopper->>Filter: picks brand, price, category, rating and discount, then Apply
  Filter->>Api: GET /api/products/filterBy with query string
  Api->>Api: build filter object from the parameters
  Api->>Db: find products with the filter
  Db-->>Api: matching products
  alt no matches
    Api-->>Filter: 404 with message
    Filter-->>Shopper: empty product list
  else matches found
    Api-->>Filter: JSON array
    Filter-->>Shopper: filtered product grid
  end
```

## Scenario 3: search
Source: `Testing/client/src/components/Search.jsx`, `Testing/client/src/components/SearchResults.jsx`, `Testing/server/controllers/productControllers.js` (`searchProducts`).

```mermaid
sequenceDiagram
  participant Shopper
  participant Search as Search form
  participant Results as Search results page
  participant Api as API server
  participant Db as MongoDB

  Shopper->>Search: types a term and submits
  Search->>Results: navigates to the search route with the term
  Results->>Api: GET /api/products/search with q parameter
  Api->>Api: trim, normalise words such as kids and shoes, build regex query
  Api->>Db: find products matching title or brand
  Db-->>Api: matching products
  Api-->>Results: JSON array
  Results->>Results: keep women only for women searches, else first 50
  Results-->>Shopper: product grid
```

## Scenario 4: add to cart and view the cart
Source: `Testing/client/src/context/CartContext.jsx`, `Testing/client/src/pages/Cart.jsx`, `Testing/server/controllers/productControllers.js` (`listOfProducts`).

```mermaid
sequenceDiagram
  participant Shopper
  participant Detail as Product page
  participant CartCtx as Cart context
  participant Storage as localStorage
  participant CartPage as Cart page
  participant Api as API server
  participant Db as MongoDB

  Shopper->>Detail: adds the shoe to the cart
  Detail->>CartCtx: toggleItemCart with product ID
  CartCtx->>Storage: save the cartList key
  Shopper->>CartPage: opens the cart
  CartPage->>Api: GET list endpoint with comma separated IDs
  Api->>Db: find products whose ID is in the list
  Db-->>Api: matching products
  Api-->>CartPage: JSON array, or a message when none found
  CartPage-->>Shopper: items, quantity controls and totals
```

Totals are calculated in the browser: subtotal, then a 10 percent discount, then a delivery fee of 0 (`Testing/client/src/pages/Cart.jsx`). No server call is made for totals.
