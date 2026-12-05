# C4 Level 2: Container, ShoeVista

The deployable and runnable parts inside ShoeVista, and how they talk. For technical readers.

```mermaid
flowchart TB
    shopper(["<b>Shopper</b><br/>[Person]<br/>Browses and shops"])
    maintainer(["<b>Maintainer</b><br/>[Person]<br/>Adds products"])
    subgraph boundary ["ShoeVista [Software System]"]
        client["<b>Client App</b><br/>[Container: React 18, Vite, Tailwind CSS]<br/>Renders pages, search, filter, cart and wishlist"]
        api["<b>API Server</b><br/>[Container: Express 4 on Node.js]<br/>Serves product JSON under /api"]
        storage[("<b>Browser Storage</b><br/>[Container: localStorage]<br/>Cart and wishlist ID lists")]
        db[("<b>MongoDB</b><br/>[Container: MongoDB with Mongoose 8]<br/>Product documents")]
    end
    images["<b>Product Image Hosts</b><br/>[External System]"]
    cdns["<b>Font and CSS CDNs</b><br/>[External System]"]

    shopper -->|"Uses<br/>[HTTPS]"| client
    maintainer -->|"Creates products using<br/>[JSON/HTTP POST /api/product]"| api
    client -->|"Requests products using<br/>[JSON over HTTP, /api]"| api
    client -->|"Saves cart and wishlist IDs using<br/>[localStorage]"| storage
    api -->|"Reads and writes product documents using<br/>[Mongoose, MONGO_URI]"| db
    shopper -->|"Loads images from<br/>[HTTPS]"| images
    client -->|"Loads fonts and CSS from<br/>[HTTPS]"| cdns

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class shopper,maintainer c4person
    class client,api,storage,db c4container
    class images,cdns c4external
    style boundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Shopper | Person | Web browser | Uses the shop |
| Maintainer | Person | HTTP client | Adds product records |
| Client App | Container | React 18, Vite, React Router 6, Tailwind CSS | Pages, shopping state in the browser, calls to the API. Source: `Testing/client`. |
| API Server | Container | Express 4 on Node.js, Mongoose 8 | Product queries, search, filter and product writes under `/api`. Source: `Testing/server`. |
| Browser Storage | Container (data store) | localStorage | Keeps the keys `cartList` and `wishList` |
| MongoDB | Container (data store) | MongoDB, connected through `MONGO_URI` | Stores products. Hosting is not in the repo. |
| Product Image Hosts | External system | Any HTTP host | Serves product images |
| Font and CSS CDNs | External system | Google Fonts, cdnjs | Serves fonts and carousel CSS |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Shopper | Client App | Uses the shop | HTTPS |
| Maintainer | API Server | Creates products | JSON over HTTP, `POST /api/product` |
| Client App | API Server | Requests products, search, filter, category and cart lists | JSON over HTTP, base URL `VITE_BASE_URL` |
| Client App | Browser Storage | Saves cart and wishlist IDs | localStorage |
| API Server | MongoDB | Reads and writes product documents | Mongoose, `MONGO_URI` |
| Shopper | Product Image Hosts | Loads images | HTTPS |
| Client App | Font and CSS CDNs | Loads fonts and CSS | HTTPS |

Component detail for the API Server and the Client App is on [Level 3](03-component.md).

**Evidence:** `Testing/client/package.json`, `Testing/server/package.json`, `Testing/server/index.js`, `Testing/client/src/context/CartContext.jsx`, `Testing/client/src/context/WishListContext.jsx`, `Testing/client/index.html`
