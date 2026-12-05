# 2. Architecture Constraints

Purpose: the technical, organisational and convention limits the design works within.

## Technical constraints

| Constraint | Background / evidence |
|---|---|
| MERN stack: MongoDB, Express, React, Node.js | `README.md` |
| Express 4 on Node.js, React 18, React Router 6, Vite 5, Tailwind CSS 3 | Versions from `Testing/server/package.json` and `Testing/client/package.json` |
| Node.js server and client are ES module packages (`import`/`export`) | `"type": "module"` in `Testing/server/package.json` and `Testing/client/package.json` |
| Data store is MongoDB, accessed through Mongoose 8 | `Testing/server/package.json`, `Testing/server/index.js` |
| Database address comes from the environment variable `MONGO_URI` | `Testing/server/index.js` |
| Client talks to the API through the base URL in `VITE_BASE_URL` | `Testing/client/src/pages/Men.jsx` and other pages and components that call the API |
| Cart and wishlist live in browser `localStorage` | `Testing/client/src/context/CartContext.jsx`, [ADR-0003](../04-adr/0003-cart-and-wishlist-in-browser-storage.md) |
| Client build tool is Vite; styling uses Tailwind CSS | `Testing/client/package.json`, `Testing/client/tailwind.config.js` |
| Packages are managed with npm (lock files present) | `Testing/server/package-lock.json`, `Testing/client/package-lock.json` (inferred from lock files) |
| Fonts and slick carousel CSS load from external CDNs | `Testing/client/index.html` |

No Node.js version is pinned in the repo (no `engines` field and no `.nvmrc` file found).

## Organisational constraints

Not applicable: the repo does not describe teams, release calendars or budgets.

## Conventions

These conventions are observed in the code and in the root notes.

- Server files are grouped by role: `routes/`, `controllers/`, `models/`. File names end with the role, for example `productRoutes.js` (`Testing/server/routes/productRoutes.js`).
- Client pages go in `src/pages/`, reusable UI in `src/components/`, global state in `src/context/` (`Testing/client/src/`).
- Client components use `const Name = () => {...}` with a default export.
- Server files use ES module `import` and `export`, not `require` (`CLAUDE.md`).
- The root `ARCHITECTURE.md` and `CLAUDE.md` state where new code goes. They are the existing architecture notes for this repo.
- Repo root has no application code. The application lives under `Testing/`.

## Known constraint on the repo layout

The app code is in `Testing/`, not at the repo root. Commands in the root notes must run from `Testing/client` or `Testing/server`. Source: `CLAUDE.md`.

**Evidence:** `README.md`, `Testing/server/package.json`, `Testing/client/package.json`, `Testing/server/index.js`, `Testing/client/index.html`, `CLAUDE.md`
