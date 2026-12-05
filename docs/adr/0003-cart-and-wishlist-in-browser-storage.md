# ADR-0003: Keep cart and wishlist in browser storage

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
Shoppers can save shoes to a wishlist and add them to a cart. The repo has no user accounts, no login, and no cart or order endpoints. The client keeps product IDs in two React Context providers, `WishListProvider` and `CartProvider`, which wrap the router in `Testing/client/src/main.jsx`. Each provider writes its list to `localStorage` under the keys `wishList` and `cartList`.

## Decision
We keep the cart and the wishlist as arrays of product IDs in React Context, saved in browser `localStorage`. The server only returns product details for a list of IDs.

## Alternatives Considered
### Alternative 1: Server-side cart tied to user accounts
- **Pros**: Survives across devices. Needed for checkout (inferred).
- **Cons**: Needs accounts, sessions and more endpoints.
- **Why not**: The repo does not say. No user model exists (inferred).

### Alternative 2: Global state library such as Redux or Zustand
- **Pros**: Tooling and debugging support.
- **Cons**: More code for two small lists.
- **Why not**: The repo does not say (inferred).

## Consequences
### Positive
- No server state to manage for the cart or wishlist.
- Works without login.

### Negative
- Lists do not follow the shopper across devices.
- Clearing browser storage clears both lists.
- Item quantities are not saved. The cart page keeps counts in component state (`Testing/client/src/pages/Cart.jsx`), so they reset on reload.

### Risks
- Stored product IDs can go stale when a product is removed from the database. `Cart.jsx` handles a "not found" message from the list endpoint, but stale IDs still take up space in the cart count.
