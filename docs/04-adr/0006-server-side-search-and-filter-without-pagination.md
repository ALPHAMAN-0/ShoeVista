---
status: accepted
date: 2026-06-13
decision-makers: project maintainers
---

# Run search and filter on the server without pagination

## Context and Problem Statement

Shoppers search, filter and browse categories over the product catalogue. The client needs a grid of
products, but the API can return many more. Should the server run search and filter queries and return
every match, or should it page the results? Arc42 §4 listed this decision as not yet recorded.

## Considered Options

* Server runs search and filter as database queries and returns every match; the client shows the first 30 or 50 (chosen)
* Server-side pagination with `limit` and `skip` parameters (not in the code)
* Client-side filtering of the full catalogue (not in the code)

## Decision Outcome

Chosen option: "server-side queries, every match returned, client slices the grid", because the app
is small, the client stays thin, and the code has no pagination yet.

`searchProducts` and `filterProducts` in `Testing/server/controllers/productControllers.js` build
MongoDB queries from request parameters. The category and search endpoints
return all matches. The top-rated and best-sellers endpoints return 12 products. `Testing/client/src/components/Products.jsx`
shows the first 30 products, and `Testing/client/src/components/SearchResults.jsx` shows the first 50.

### Consequences

* Good, because the client stays thin and needs no paging state.
* Good, because one endpoint answers a search or filter request in one call.
* Bad, because response size and load time grow with the catalogue ([R-06](../02-arc42/11-risks-and-technical-debt.md)).
* Bad, because user text goes into regular expressions without escaping ([R-03](../02-arc42/11-risks-and-technical-debt.md)).

### Confirmation

The functions `searchProducts` and `filterProducts` and the `slice(0, 30)` and `slice(0, 50)` calls
in the client show the behaviour. Adding server pagination, or moving filtering to the client, needs
a new ADR that supersedes this one.

## Pros and Cons of the Options

### Server-side pagination with `limit` and `skip`

* Good, because response size stays bounded as the catalogue grows (inferred).
* Bad, because the client needs paging state and the API needs stable sort orders (inferred).

### Client-side filtering of the full catalogue

* Good, because the server answers with one list per category (inferred).
* Bad, because the client downloads the whole catalogue for every search (inferred).

## More Information

Backfilled on 2026-12-06 from the code. Evidence: `Testing/server/controllers/productControllers.js`
(`searchProducts`, `filterProducts`, `getByCategory`), `Testing/server/routes/productRoutes.js`,
`Testing/client/src/components/Products.jsx`, `Testing/client/src/components/SearchResults.jsx`.
The earliest git evidence is commit `6336dd2` (2026-06-13), which added the controllers. The original
reasoning was not recorded; points marked (inferred) are reconstructed. The decision was listed as
unrecorded in [arc42 §4](../02-arc42/04-solution-strategy.md) before this record.
