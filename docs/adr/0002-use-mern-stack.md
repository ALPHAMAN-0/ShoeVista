# ADR-0002: Use the MERN stack

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the README names the stack, but no dated file records when it was chosen.

## Context
The README says ShoeVista is "built on the MERN stack": MongoDB, Express, React and Node.js. The client is a single-page React app. The server is a JSON API. Product records are stored as Mongoose documents (`Testing/server/models/productModel.js`). Both packages use ES modules (`"type": "module"` in `Testing/server/package.json` and `Testing/client/package.json`).

## Decision
We use MongoDB with Mongoose on the server, Express for the HTTP API, and React for the client. Both sides are written in JavaScript using ES modules.

## Alternatives Considered
### Alternative 1: Relational database with an ORM
- **Pros**: Strong schema and joins (inferred).
- **Cons**: More setup for a flat product list (inferred).
- **Why not**: The repo does not say. The current data model is one collection of products (inferred).

### Alternative 2: Server-rendered framework
- **Pros**: Server rendering can help search engines and first paint (inferred).
- **Cons**: More moving parts for a client-heavy app (inferred).
- **Why not**: The repo does not say (inferred).

## Consequences
### Positive
- One language across the client and the server.
- Document model fits product records that have optional fields such as `mrp` and `discount`.

### Negative
- Mongoose schemas are the only data validation layer. There are no migrations in the repo.

### Risks
- Query operators built from user input can change query meaning. See [§11](../architecture/11-risks-and-technical-debt.md).
