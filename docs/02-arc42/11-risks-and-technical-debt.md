# 11. Risks and Technical Debt

Purpose: the known risks and shortcuts, with the evidence for each. Each risk comes from reading the
code. Nothing was run, so impacts describe what the code should do. Mitigations are suggestions only.
No code was changed.

| ID | Risk or debt | Evidence | Impact | Suggested mitigation |
|----|--------------|----------|--------|----------------------|
| R-01 | No authentication or authorisation on product writes | `Testing/server/routes/productRoutes.js` (the `POST /api/product` route) | Anyone who can reach the API can add products | Protect write routes with a check on the caller |
| R-02 | Product creation leaves out the required `category` field | `addProduct` in `Testing/server/controllers/productControllers.js` builds the document without `category`. The schema requires it in `Testing/server/models/productModel.js`. | As the code reads, every create request fails validation and returns 500. Not run. | Read `category` from the body, validate it, and add a test |
| R-03 | User text goes into regular expressions without escaping | `searchProducts` and `filterProducts` in `Testing/server/controllers/productControllers.js` | Invalid patterns throw and return 500. Long patterns can be slow. | Escape the text before building the pattern, and limit its length |
| R-04 | Search passes a string to the `$in` operator, which expects an array | `searchProducts`, the `category` clause (`{ category: { $in: term } }`) | Behaviour unverified. The clause may fail or match nothing. Not run. | Pass an array, and test the search route |
| R-05 | Unisex filter value is overwritten | `filterProducts`: the `Unisex` branch sets `adult`, then the next `if` with `else` sets the category to `unisex` | The Unisex filter queries `unisex`, not the value the first branch sets | Use an `else if` chain and decide the stored value for unisex shoes |
| R-06 | No pagination on list endpoints | `getProducts`, `getByCategory`, `searchProducts` return all matches | Response size and load time grow with the catalogue. The client only shows part of it. See [ADR-0006](../04-adr/0006-server-side-search-and-filter-without-pagination.md). | Add `limit` and `skip` parameters |
| R-07 | Error responses use different shapes and status codes | [§8](08-crosscutting-concepts.md) error table. `getProduct` uses 400 for not found. | Client code must handle several shapes | One error helper and one error handler on the server |
| R-08 | Cross-origin access is open to all origins | `app.use(cors())` in `Testing/server/index.js` | Any website can call the API from a browser | Set an allow-list of origins from configuration |
| R-09 | Dev server listens on all interfaces, with hot reload off | `Testing/client/vite.config.js` (`host` `0.0.0.0`, `hmr` false, `watch` null) | Other machines on the network can reach the dev server. Edits need a manual reload. | Bind to localhost unless needed. Turn on HMR when needed. |
| R-10 | Error handler reads a property that may not exist | `handleFilter` in `Testing/client/src/components/FilterMenu.jsx`: `error.response.data.message` | On a network failure there is no `response`. The handler throws, so the filter menu does not close. | Use optional chaining and a fallback message |
| R-11 | No automated tests | No test files. The server test script is a stub (`Testing/server/package.json`). | Regressions are found by hand | Add tests for search, filter and product list, plus a client smoke test |
| R-12 | Toast calls run inside state updater functions | `Testing/client/src/context/CartContext.jsx` and `Testing/client/src/context/WishListContext.jsx` | Inferred: under React StrictMode, updaters can run twice, which may show duplicate toasts | Move the toast calls out of the updater functions |
| R-13 | Login and sign-up pages are placeholders | `Testing/client/src/pages/Login.jsx`, `Testing/client/src/pages/SignUp.jsx`, routes in `Testing/client/src/main.jsx` | Visitors reach empty pages | Build the pages or hide the routes |
| R-14 | The "Best Sellers" block does not use the best-sellers API | The best-sellers route in `Testing/server/routes/productRoutes.js` has no client caller. `BestSellers` in `Testing/client/src/components/GenInfo.jsx` shows four brand tiles. | The heading and the content do not match | Call the API, or rename the block |
| R-15 | Cart and wishlist exist only in the browser | [ADR-0003](../04-adr/0003-cart-and-wishlist-in-browser-storage.md) | Lists are lost when storage is cleared and do not follow the shopper. No base for checkout. | Add server-side carts once accounts exist |
| R-16 | `VITE_BASE_URL` has no default | Every API call in `Testing/client/src` uses `import.meta.env.VITE_BASE_URL` | If unset, the request URL contains the text `undefined` | Check the variable at startup and show a clear message |
| R-17 | Root notes contain an absolute local path | `CLAUDE.md` "Read first" section | The paths do not work on other machines | Use repo-relative paths |
| R-18 | Earlier commits removed injected code and task files | Commit `31f4d76` (remote-code loader in the Tailwind config) and commit `6a83cc6` (`init` files and VS Code task files). Current code shows no such pattern in a search of `Testing/`. | Dependencies from npm are not audited in the repo. A returning injection would run with the developer's rights. | Review `package-lock.json` changes, avoid auto-run task files, and scan the history before each release |
| R-19 | Tailwind config uses CommonJS syntax in an ES module package | `Testing/client/tailwind.config.js` (`module.exports` and `require`) in a package with `"type": "module"` (`Testing/client/package.json`). Inferred: Tailwind may load it through its loader; not run. | The style build may fail in some setups | Rename to `tailwind.config.cjs` or use ES module syntax |
| R-20 | The "Best sellers" sort option sorts by rating | `Testing/client/src/components/SortMenu.jsx` (`value: "rating"`) | The label does not match the sort key. The server "best sellers" route sorts by review count. | Rename the option "Top rated", or sort by review count |

Items that are not risks but are worth knowing:
- `Testing/client/src/main.jsx` passes an `<App />` child to `RouterProvider`. Inferred: this has no effect.
- `Testing/server/controllers/productControllers.js` has a commented-out `sortProducts` handler. The client does sorting itself.
- `Testing/server/controllers/productControllers.js` in `listOfProducts`: the empty-list check cannot trigger, because `split` always returns at least one item. Inferred: dead code.

Related: [§10 quality requirements](10-quality-requirements.md), [requirements traceability matrix](../05-rtm/README.md).

**Evidence:** `Testing/server/controllers/productControllers.js`, `Testing/server/routes/productRoutes.js`, `Testing/client/src/main.jsx`, `Testing/client/src/components/GenInfo.jsx`, `Testing/client/src/components/SortMenu.jsx`, `Testing/client/tailwind.config.js`, `git log` commits `31f4d76` and `6a83cc6`
