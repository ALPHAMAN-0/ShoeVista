---
status: accepted
date: 2026-06-13
decision-makers: project maintainers
---

# Layered REST API under the /api prefix

## Context and Problem Statement

The client needs several kinds of product queries: all products, one product, a category, top rated,
best sellers, search, filter and a list of IDs. How should the API be organised so each query is
easy to find in the code?

## Considered Options

* JSON REST API under one `/api` prefix, with routers, controllers and models in separate folders (chosen)
* GraphQL
* One list endpoint with many query parameters

## Decision Outcome

Chosen option: "REST under `/api`, layered by role", because each route is a short mapping from a URL
to a controller, and each folder holds one kind of file.

Express routers in `Testing/server/routes/productRoutes.js` map URLs to controller functions in
`Testing/server/controllers/productControllers.js`. Controllers call Mongoose models in
`Testing/server/models/productModel.js`. `Testing/server/index.js` mounts every route under the `/api` prefix.

### Consequences

* Good, because code is easy to find by role. The root `ARCHITECTURE.md` lists where new endpoints go.
* Good, because each route file is short.
* Bad, because error handling is repeated in each controller and is not uniform. Some errors return JSON `{ message }`, others return plain text `Internal Server Error`.
* Bad, because there is no pagination. List endpoints return every matching document (see [ADR-0006](0006-server-side-search-and-filter-without-pagination.md)).

### Confirmation

`app.use("/api", router)` in `Testing/server/index.js` and the router file list in
`Testing/server/routes/productRoutes.js`. Route order is a risk: the search and filter routes must
stay above the list-of-IDs route (`/products/:list`), or they would be read as a list of IDs.

## Pros and Cons of the Options

### GraphQL

* Good, because clients ask for the fields they need (inferred).
* Bad, because it adds setup and a second query language (inferred). The app has a small, fixed set of queries.

### One list endpoint with many query parameters

* Good, because it has fewer routes.
* Bad, because it is harder to read and to cache by URL (inferred). The code uses separate routes for most queries.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`Testing/server/index.js`, `Testing/server/routes/productRoutes.js`,
`Testing/server/controllers/productControllers.js`, `Testing/server/models/productModel.js`. The
earliest git evidence is commit `6336dd2` (2026-06-13). The original reasoning was not recorded;
points marked (inferred) are reconstructed.
