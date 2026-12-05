# ADR-0004: Layered REST API under the /api prefix

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The client needs several kinds of product queries: all products, one product, a category, top rated, best sellers, search, filter and a list of IDs. The server folder layout separates files by role: `routes`, `controllers` and `models` under `Testing/server`. `Testing/server/index.js` mounts every route under one prefix, named api.

## Decision
We expose a JSON REST API under one api prefix. Express routers in `Testing/server/routes/productRoutes.js` map URLs to controller functions in `Testing/server/controllers/productControllers.js`. Controllers call Mongoose models in `Testing/server/models/productModel.js`.

## Alternatives Considered
### Alternative 1: GraphQL
- **Pros**: Clients ask for the fields they need (inferred).
- **Cons**: More setup and a second query language (inferred).
- **Why not**: The repo does not say (inferred). The app has a small, fixed set of queries.

### Alternative 2: One list endpoint with many query parameters
- **Pros**: Fewer routes.
- **Cons**: Harder to read and to cache by URL (inferred).
- **Why not**: The repo does not say (inferred). The code uses separate routes for most queries.

## Consequences
### Positive
- Easy to find code by role. The root `ARCHITECTURE.md` lists where new endpoints go.
- Each route file is short.

### Negative
- Error handling is repeated in each controller and is not uniform. Some errors return JSON `{ message }`, others return plain text `Internal Server Error`.
- No pagination. List endpoints return every matching document.

### Risks
- Route order matters. the search and filter routes must stay above the list route in `Testing/server/routes/productRoutes.js`, or they will be read as a list of IDs.
