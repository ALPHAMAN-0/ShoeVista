# 12. Glossary

| Term | Meaning in this repo |
|------|----------------------|
| ADR | Architecture decision record. Short file that records one decision. See [docs/adr](../adr/README.md). |
| arc42 | Template for architecture documentation with 12 sections. This folder follows it. |
| Best sellers | In the API, the 12 products with the highest review count (`getBestSellers`). The client's best-sellers block shows brand tiles instead. |
| Cart | Array of product IDs in `localStorage` under `cartList`, with quantities kept in the cart page. |
| Category | Product field with values used in the code: `men`, `women` and `child` (`Testing/client/src/components/ProductCard.jsx`). `adult` is the value the Unisex filter branch sets (`Testing/server/controllers/productControllers.js`). Stored data is not in the repo. |
| Context provider | React component that shares state with its children, used for the cart and wishlist. |
| Controller | Server function that handles one request and calls the model. Lives in `Testing/server/controllers`. |
| Document | One MongoDB record, here one product. |
| Express | Node.js web framework used for the API. |
| Filter | Set of brand, price, category, rating and discount conditions applied on the server (`filterProducts`). |
| Mermaid | Text syntax for diagrams. Renders on GitHub. |
| Model | Mongoose object that reads and writes one MongoDB collection. Here `Product`. |
| MERN | MongoDB, Express, React and Node.js. |
| Mongoose | Object data modelling library for MongoDB, version 8 in this repo. |
| React Router | Client-side routing library, version 6 in this repo. |
| REST | Style of HTTP API where URLs name resources and HTTP methods name actions. |
| Route | Mapping of a URL pattern to a controller function (`Testing/server/routes`). |
| RTM | Requirements traceability matrix. See [requirements](../requirements/traceability-matrix.md). |
| Schema | Mongoose definition of the fields and rules of a model. |
| SPA | Single-page application. The browser loads one page and changes views in script. |
| Tailwind CSS | Utility-class CSS framework used for styling. |
| Top rated | In the API, the 12 products with the highest rating (`getTopRated`). Shown on the home page. |
| Vite | Build tool and dev server for the client. |
| Wishlist | Array of product IDs in `localStorage` under `wishList`. |
