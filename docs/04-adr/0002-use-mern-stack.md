---
status: accepted
date: 2026-06-13
decision-makers: project maintainers
---

# Use the MERN stack

## Context and Problem Statement

The README says ShoeVista is "built on the MERN stack": MongoDB, Express, React and Node.js. The
client is a single-page React app. The server is a JSON API. Product records are stored as Mongoose
documents (`Testing/server/models/productModel.js`). Both packages use ES modules (`"type": "module"`
in `Testing/server/package.json` and `Testing/client/package.json`). Which stack should the app use?

## Considered Options

* MongoDB with Mongoose on the server, Express for the API and React for the client (chosen)
* Relational database with an ORM
* Server-rendered framework

## Decision Outcome

Chosen option: "MongoDB with Mongoose, Express and React, all in JavaScript with ES modules", because
it is the stack the README names, it uses one language on both sides, and product records with
optional fields fit a document store.

### Consequences

* Good, because one language runs on the client and the server.
* Good, because the document model fits product records that have optional fields such as `mrp` and `discount`.
* Bad, because Mongoose schemas are the only data validation layer. There are no migrations in the repo.

### Confirmation

`Testing/server/package.json` lists `mongoose` and `express`, `Testing/client/package.json` lists
`react`, and `Testing/server/models/productModel.js` defines the schema. A change to another data
store would need a new ADR.

## Pros and Cons of the Options

### Relational database with an ORM

* Good, because strong schemas and joins (inferred).
* Bad, because more setup for a flat product list (inferred).

### Server-rendered framework

* Good, because server rendering can help search engines and first paint (inferred).
* Bad, because more moving parts for a client-heavy app (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`README.md`, `Testing/server/package.json`, `Testing/client/package.json`,
`Testing/server/models/productModel.js`. The earliest git evidence is commit `6336dd2` (2026-06-13),
which added both package manifests and the product model. The original reasoning was not recorded;
points marked (inferred) are reconstructed. Query risk: see [§11](../02-arc42/11-risks-and-technical-debt.md) (R-03, R-04).
