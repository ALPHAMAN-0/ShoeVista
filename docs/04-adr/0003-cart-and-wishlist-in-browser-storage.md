---
status: accepted
date: 2026-06-13
decision-makers: project maintainers
---

# Keep cart and wishlist in browser storage

## Context and Problem Statement

Shoppers can save shoes to a wishlist and add them to a cart. The repo has no user accounts, no
login, and no cart or order endpoints. Where should the cart and wishlist state live?

## Considered Options

* Two React Context providers holding product ID arrays, saved in browser `localStorage` (chosen)
* Server-side cart tied to user accounts
* Global state library such as Redux or Zustand

## Decision Outcome

Chosen option: "React Context with `localStorage`", because no accounts exist, so the server has no
cart to hold, and two small lists do not need a state library.

The client keeps product IDs in `WishListProvider` and `CartProvider`, which wrap the router in
`Testing/client/src/main.jsx`. Each provider writes its list to `localStorage` under the keys
`wishList` and `cartList`. The server only returns product details for a list of IDs.

### Consequences

* Good, because there is no server state to manage for the cart or wishlist.
* Good, because it works without login.
* Bad, because the lists do not follow the shopper across devices.
* Bad, because clearing browser storage clears both lists.
* Bad, because item quantities are not saved. The cart page keeps counts in component state (`Testing/client/src/pages/Cart.jsx`), so they reset on reload.

### Confirmation

`CartContext.jsx` and `WishListContext.jsx` write to `localStorage`, and `Testing/server/controllers/productControllers.js` (`listOfProducts`) answers the ID-list request. Adding a server-side cart would need a new ADR.

## Pros and Cons of the Options

### Server-side cart tied to user accounts

* Good, because the cart survives across devices, and checkout needs it (inferred).
* Bad, because it needs accounts, sessions and more endpoints. No user model exists in the repo.

### Global state library such as Redux or Zustand

* Good, because it gives tooling and debugging support.
* Bad, because it adds code for two small lists (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`Testing/client/src/context/CartContext.jsx`, `Testing/client/src/context/WishListContext.jsx`,
`Testing/client/src/main.jsx`, `Testing/client/src/pages/Cart.jsx`,
`Testing/server/controllers/productControllers.js`. The earliest git evidence is commit `6336dd2`
(2026-06-13). The original reasoning was not recorded; points marked (inferred) are reconstructed.

Stale IDs: when a product is removed from the database, its ID stays in the browser list. The cart page handles a "not found" message from the list endpoint, but the stale ID still counts in the cart.
