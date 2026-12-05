# 10. Quality Requirements

The repo states no numeric targets (no response times, no uptime, no load figures). The scenarios below describe what the code does. The "Target in repo" column is "none" for every row, so no scenario can be marked as passed or failed from the repo alone.

## Quality tree
- Usability
  - Find shoes: category pages, search, filter, sort
  - Responsive layout across screen sizes
- Reliability
  - Server stops when the database cannot be reached at startup
  - Cart and wishlist survive a page reload
- Data integrity
  - Product writes are checked against the schema
- Performance efficiency
  - Result grid shows at most 30 products (50 in search)
  - No server pagination
- Security
  - No authentication on writes
  - Open cross-origin access
- Maintainability
  - Code grouped by role
  - No automated tests

## Quality scenarios
| ID | Quality | Stimulus | Environment | Response observed in code | Target in repo |
|----|---------|----------|-------------|---------------------------|----------------|
| QS-01 | Performance | Shopper opens the men page | Full catalogue in MongoDB | The API returns every product in the category, then the client shows the first 30 (`Testing/client/src/pages/Men.jsx`) | none |
| QS-02 | Reliability | API starts and MongoDB is unreachable | Missing or wrong `MONGO_URI` | An error is logged and the process exits with code 1 (`Testing/server/index.js`) | none |
| QS-03 | Reliability | Shopper reloads the page after adding items | Browser with storage enabled | The cart and wishlist come back from `localStorage` (`Testing/client/src/context/CartContext.jsx`) | none |
| QS-04 | Security | Caller without credentials sends a product | Any network path to the API | The product is written if it passes the schema checks (`Testing/server/controllers/productControllers.js`) | none |
| QS-05 | Usability | Shopper filters by Unisex | Catalogue with unisex shoes (data not in repo) | The Unisex option sends a category value that the controller overwrites. See [§11](11-risks-and-technical-debt.md), R-05 | none |
| QS-06 | Maintainability | Developer runs the server tests | Clean checkout | The test script is a stub and exits with an error (`Testing/server/package.json`) | none |

Related: [§8 cross-cutting concepts](08-crosscutting-concepts.md), [§11 risks](11-risks-and-technical-debt.md), [requirements traceability matrix](../requirements/traceability-matrix.md).
