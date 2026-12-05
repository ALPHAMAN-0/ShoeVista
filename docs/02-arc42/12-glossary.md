# 12. Glossary

Purpose: the domain terms and acronyms used in these docs, sorted alphabetically.

| Term | Definition |
|------|-----------|
| ADR | Architecture decision record. A short file that records one decision. See [docs/04-adr](../04-adr/README.md). |
| arc42 | Template for architecture documentation with 12 sections. This folder follows it. |
| Best sellers | In the API, the 12 products with the highest review count (`getBestSellers`). The client's "Best sellers" sort option sorts by rating instead. The home page's best-sellers block shows brand tiles. |
| C4 | Diagram approach with four zoom levels: context, container, component and code. See [03-c4-model](../03-c4-model/README.md). |
| Cart | Array of product IDs in `localStorage` under `cartList`. Quantities are kept in the cart page's component state. |
| Category | Product field. Values used in the code: `men`, `women` and `child` (`Testing/client/src/components/ProductCard.jsx`). `adult` is the value the Unisex filter branch sets (`Testing/server/controllers/productControllers.js`). Stored data is not in the repo. |
| Context provider | React component that shares state with its children, used for the cart and wishlist. |
| Controller | Server function that handles one request and calls the model. Lives in `Testing/server/controllers`. |
| Document | One MongoDB record, here one product. |
| Express | Node.js web framework used for the API. |
| Filter | Set of brand, price, category, rating and discount conditions applied on the server (`filterProducts`). |
| MADR | Markdown Architectural Decision Records, the ADR format used here. |
| Maintainer | Role: the person who changes the code and adds products. |
| Mermaid | Text syntax for diagrams. Renders on GitHub. |
| Model | Mongoose object that reads and writes one MongoDB collection. Here `Product`. |
| MERN | MongoDB, Express, React and Node.js. |
| Mongoose | Object data modelling library for MongoDB, version 8 in this repo. |
| React Router | Client-side routing library, version 6 in this repo. |
| REST | Style of HTTP API where URLs name resources and HTTP methods name actions. |
| Route | Mapping of a URL pattern to a controller function (`Testing/server/routes`). |
| RTM | Requirements traceability matrix. See [05-rtm](../05-rtm/README.md). |
| Schema | Mongoose definition of the fields and rules of a model. |
| Shopper | Role: a visitor who browses, searches, filters and saves shoes. |
| SPA | Single-page application. The browser loads one page and changes views in script. |
| Tailwind CSS | Utility-class CSS framework used for styling. |
| Top rated | In the API, the 12 products with the highest rating (`getTopRated`). Shown on the home page. |
| Unisex | Filter value in the client. The server maps it to `unisex` (see [R-05](11-risks-and-technical-debt.md)). |
| Vite | Build tool and dev server for the client. |
| Wishlist | Array of product IDs in `localStorage` under `wishList`. |

**Evidence:** `Testing/server/controllers/productControllers.js`, `Testing/client/src/context/CartContext.jsx`, `Testing/client/src/context/WishListContext.jsx`, `Testing/client/src/components/ProductCard.jsx`
