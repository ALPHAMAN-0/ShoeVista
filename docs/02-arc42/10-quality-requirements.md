# 10. Quality Requirements

Purpose: the quality attributes the code shows, as scenarios a reader can check.

The repo states no numeric targets (no response times, no uptime, no load figures). The scenarios
below describe what the code does. The "Target in repo" column is "none" for every row, so no
scenario can be marked as passed or failed from the repo alone. The functional and non-functional
requirements that these scenarios support are in the [RTM](../05-rtm/README.md#non-functional-requirements).

## Quality tree

```mermaid
flowchart LR
  Q["Quality"] --> U["Usability"]
  Q --> R["Reliability"]
  Q --> D["Data integrity"]
  Q --> P["Performance efficiency"]
  Q --> S["Security"]
  Q --> M["Maintainability"]
  U --> QS5["QS-05 Unisex filter"]
  U --> QS1x["Find shoes: category, search, filter, sort"]
  R --> QS2["QS-02 Start without database"]
  R --> QS3["QS-03 Cart survives reload"]
  D --> QS4["QS-04 Writes checked against schema"]
  P --> QS1["QS-01 Category grid shows 30"]
  S --> QS4b["QS-04 No authentication on writes"]
  M --> QS6["QS-06 No runnable tests"]

  classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
  class Q c4container
```

The tree shows the ISO 25010 characteristics used, and the scenario IDs under each.

## Quality scenarios

| ID | Quality | Scenario (source, stimulus, response) | Measure | Related requirement |
|----|---------|---------------------------------------|---------|---------------------|
| QS-01 | Performance | Shopper opens the men page. Full catalogue in MongoDB. The API returns every product in the category, then the client shows the first 30 (`Testing/client/src/pages/Men.jsx`, `Testing/client/src/components/Products.jsx`). | Target not defined | NFR-05 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-02 | Reliability | API starts and MongoDB is unreachable (missing or wrong `MONGO_URI`). An error is logged and the process exits with code 1 (`Testing/server/index.js`). | Target not defined | NFR-07 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-03 | Reliability | Shopper reloads the page after adding items. The cart and wishlist come back from `localStorage` (`Testing/client/src/context/CartContext.jsx`). | Target not defined | NFR-06 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-04 | Data integrity and security | A caller without credentials sends `POST /api/product`. There is no authentication. The schema checks run. As the code reads, the create call does not pass `category`, so the schema check fails and the response is 500 (`Testing/server/controllers/productControllers.js`, [R-01](11-risks-and-technical-debt.md), [R-02](11-risks-and-technical-debt.md)). | Target not defined | NFR-03 ([RTM](../05-rtm/README.md#non-functional-requirements)), FR-10 ([RTM](../05-rtm/README.md#functional-requirements)) |
| QS-05 | Usability | Shopper filters by Unisex. The Unisex option sends a category value that the controller overwrites with `unisex` (`Testing/server/controllers/productControllers.js`). See [R-05](11-risks-and-technical-debt.md). | Target not defined | FR-04 ([RTM](../05-rtm/README.md#functional-requirements)) |
| QS-06 | Maintainability | Developer runs the server tests on a clean checkout. The test script is a stub and exits with an error (`Testing/server/package.json`). | Target not defined | NFR-02 ([RTM](../05-rtm/README.md#non-functional-requirements)) |

Related: [§8 cross-cutting concepts](08-crosscutting-concepts.md), [§11 risks](11-risks-and-technical-debt.md), [requirements traceability matrix](../05-rtm/README.md).

**Evidence:** `Testing/server/index.js`, `Testing/server/controllers/productControllers.js`, `Testing/client/src/pages/Men.jsx`, `Testing/client/src/context/CartContext.jsx`, `Testing/server/package.json`
