# C4 Level 3: Component, ShoeVista containers

The main parts inside the two containers that have structure: the API Server and the Client App.
The Browser Storage and MongoDB containers are small and have no component diagram.

## API Server components

```mermaid
flowchart TB
    client["<b>Client App</b><br/>[Container: React]"]
    subgraph apiBoundary ["API Server [Container: Express]"]
        entry["<b>Entry</b><br/>[Component: Express app]<br/>CORS, JSON, mounts /api, connects to the database"]
        routes["<b>Product Routes</b><br/>[Component: Express Router]<br/>Maps 9 URL patterns to handlers"]
        controllers["<b>Product Controllers</b><br/>[Component: JavaScript module]<br/>Reads, writes, searches and filters products"]
        model["<b>Product Model</b><br/>[Component: Mongoose model]<br/>Product schema and validation"]
    end
    db[("<b>MongoDB</b><br/>[Container: MongoDB]")]

    entry -->|"Mounts router at /api"| routes
    client -->|"GET and POST product requests<br/>[JSON/HTTP]"| routes
    routes -->|"Delegates each URL to<br/>[function call]"| controllers
    controllers -->|"Finds, creates products through<br/>[Mongoose]"| model
    model -->|"Reads and writes documents<br/>[MongoDB protocol]"| db

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    class client,db c4container
    class entry,routes,controllers,model c4component
    style apiBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

### Elements

| Element | Type | Technology | Responsibility | Source path |
|---------|------|------------|----------------|-------------|
| Entry | Component | Express app | Creates the app, adds CORS and JSON parsing, mounts `/api`, connects to MongoDB, starts listening | `Testing/server/index.js` |
| Product Routes | Component | Express Router | Maps URLs to controller functions. The search and filter routes sit above the list-of-IDs route. | `Testing/server/routes/productRoutes.js` |
| Product Controllers | Component | JavaScript module | Nine handlers: list, one product, create, category, top rated, best sellers, search, filter, list of IDs | `Testing/server/controllers/productControllers.js` |
| Product Model | Component | Mongoose model `Product` | Schema with required fields, ranges and timestamps | `Testing/server/models/productModel.js` |

### Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Entry | Product Routes | Mounts the router at `/api` | Express `app.use` |
| Client App | Product Routes | Calls product endpoints | JSON over HTTP |
| Product Routes | Product Controllers | Maps each URL to a handler | Function call |
| Product Controllers | Product Model | Finds, creates products | Mongoose |
| Product Model | MongoDB | Reads and writes documents | MongoDB protocol |

## Client App components

```mermaid
flowchart TB
    subgraph clientBoundary ["Client App [Container: React]"]
        entryC["<b>Entry and Router</b><br/>[Component: React Router]<br/>Routes, layout with header and footer, providers"]
        pages["<b>Pages</b><br/>[Component: React]<br/>Home, Men, Women, Kids, Cart, WishList, Login, SignUp"]
        components["<b>Components</b><br/>[Component: React]<br/>Product grid, card, details, filter, sort, search, shelves"]
        cartCtx["<b>Cart Context</b><br/>[Component: React Context]<br/>Cart ID list and toggle"]
        wishCtx["<b>Wishlist Context</b><br/>[Component: React Context]<br/>Wishlist ID list and toggle"]
    end
    api["<b>API Server</b><br/>[Container: Express]"]
    storage[("<b>Browser Storage</b><br/>[Container: localStorage]")]

    entryC -->|"Renders routes through"| pages
    entryC -->|"Renders header and footer from"| components
    entryC -->|"Wraps the app with"| cartCtx
    entryC -->|"Wraps the app with"| wishCtx
    pages -->|"Renders"| components
    pages -->|"Reads and updates cart using"| cartCtx
    components -->|"Adds and removes items using"| cartCtx
    components -->|"Adds and removes items using"| wishCtx
    cartCtx -->|"Saves cartList using<br/>[localStorage]"| storage
    wishCtx -->|"Saves wishList using<br/>[localStorage]"| storage
    pages -->|"Requests products using<br/>[axios over HTTP]"| api
    components -->|"Requests products using<br/>[axios over HTTP]"| api

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    class api,storage c4container
    class entryC,pages,components,cartCtx,wishCtx c4component
    style clientBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

### Elements

| Element | Type | Technology | Responsibility | Source path |
|---------|------|------------|----------------|-------------|
| Entry and Router | Component | React Router 6 | Creates the router, wraps the providers, shared layout | `Testing/client/src/main.jsx`, `Testing/client/src/App.jsx` |
| Pages | Component | React | One file per route | `Testing/client/src/pages` |
| Components | Component | React | Product UI, filter, sort, search, shelves, brand tiles, loading and error views | `Testing/client/src/components` |
| Cart Context | Component | React Context | Holds `cartList`, toggles items, shows a toast | `Testing/client/src/context/CartContext.jsx` |
| Wishlist Context | Component | React Context | Holds `wishList`, toggles items, shows a toast | `Testing/client/src/context/WishListContext.jsx` |

### Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Entry and Router | Pages | Renders the route's page | React Router |
| Entry and Router | Cart Context, Wishlist Context | Provides state to the whole app | React Context |
| Pages and Components | Cart Context | Reads and changes the cart | React hooks |
| Pages and Components | Wishlist Context | Reads and changes the wishlist | React hooks |
| Cart Context, Wishlist Context | Browser Storage | Saves each list on change | localStorage |
| Pages and Components | API Server | Fetches product data | axios over HTTP |

**Evidence:** `Testing/server/index.js`, `Testing/server/routes/productRoutes.js`, `Testing/server/controllers/productControllers.js`, `Testing/server/models/productModel.js`, `Testing/client/src/main.jsx`, `Testing/client/src/App.jsx`, `Testing/client/src/context/CartContext.jsx`, `Testing/client/src/context/WishListContext.jsx`
