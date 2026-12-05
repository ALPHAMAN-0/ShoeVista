# 8. Cross-cutting Concepts

Purpose: rules and mechanisms that apply across several parts of the system.

## Authentication and authorisation

Not implemented. There are no user accounts, no sessions and no tokens in the code. The product
write route (`POST /api/product`) accepts any caller. The login and sign-up pages are placeholders
(`Testing/client/src/pages/Login.jsx`, `Testing/client/src/pages/SignUp.jsx`). See [R-01](11-risks-and-technical-debt.md).

## Validation

- **Writes:** Mongoose schema rules in `Testing/server/models/productModel.js`. `img`, `brand`, `title`, `sellPrice` and `category` are required. `rating` is 0 to 5, `discount` is 0 to 100, `reviews` is at least 0, and `sellPrice` and `reviews` must be numbers. Note that the create handler does not pass `category` ([R-02](11-risks-and-technical-debt.md)).
- **Search:** the query is trimmed. An empty query returns 400 `Empty search field`. The controller rewrites `sneakers` to `sneaker`, maps `kids`, `boys` and `girls` to `child`, `mens` to `men` and `womens` to `women`, and removes `shoe` and `shoes`. Apostrophes are removed. The search text is not escaped before it is used in a regular expression.
- **Filter:** the rating must be a number from 1 to 5. The price and discount values are parsed with regular expressions. The brand value is used as a case-insensitive regular expression without escaping.
- **Client:** the search form refuses an empty term with a browser alert (`Enter something first!`). The product page refuses a quantity above 5 or below 1 with an alert.

## Error handling

Each controller uses `try` and `catch`. Error responses are not uniform:

| Case | Response | Where |
|---|---|---|
| Product not found by ID | 400 with `{ message }` | `getProduct` |
| Empty search | 400 with `{ message }` | `searchProducts` |
| No filter matches | 404 with `{ message }` | `filterProducts` |
| No IDs match a list | 200 with `{ message }` | `listOfProducts` |
| Server error | 500 with a JSON body (`message` or `error` key) in some handlers, 500 with plain text `Internal Server Error` in others | `productControllers.js` |

On the client, failed requests show an `Error` view from `Testing/client/src/components/Loading.jsx`.
The cart and wishlist show `react-toastify` messages on each change.

## Logging

Errors are written with `console.error` in each controller and in the startup code. No logging
library is used. A debug log in `filterProducts` is commented out.

## Persistence

- Products are stored in MongoDB through the `Product` model. The schema sets `timestamps: true`, so each document gets creation and update times.
- Cart and wishlist are stored in browser `localStorage` under the keys `cartList` and `wishList` (see [ADR-0003](../04-adr/0003-cart-and-wishlist-in-browser-storage.md)).

## Configuration

Environment variables are read in one place on the server (`Testing/server/index.js`) and through
`import.meta.env` on the client. Names are listed in [§7](07-deployment-view.md).

## Cross-origin requests

The server calls `app.use(cors())` with default options, which allows any origin (`Testing/server/index.js`). See [R-08](11-risks-and-technical-debt.md).

## Routing and state

- Routes are defined once in `Testing/client/src/main.jsx` with `createBrowserRouter`. Each route renders inside the shared layout in `Testing/client/src/App.jsx`.
- Global client state is two React Context providers. See [§5](05-building-block-view.md).

## User interface and feedback

- Prices use `Intl.NumberFormat('en-IN')` with the rupee sign.
- Layout uses responsive Tailwind classes.
- Toast messages (`react-toastify`) confirm cart and wishlist changes.
- The UI text is English. No translation or locale files exist.

## Testing

No automated tests exist: the repo has no test files. The server test script is a stub
(`Testing/server/package.json`). See [R-11](11-risks-and-technical-debt.md).

**Evidence:** `Testing/server/index.js`, `Testing/server/controllers/productControllers.js`, `Testing/server/models/productModel.js`, `Testing/client/src/main.jsx`, `Testing/client/src/context/CartContext.jsx`, `Testing/client/src/components/SearchResults.jsx`, `Testing/client/src/components/ProductDetails.jsx`
