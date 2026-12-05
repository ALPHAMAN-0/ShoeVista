# 2. Architecture Constraints

## Technical constraints
| Constraint | Source |
|---|---|
| MERN stack: MongoDB, Express, React, Node.js | `README.md` |
| Node.js server uses ES modules (`import`/`export`, no `require`) | `Testing/server/package.json` (`"type": "module"`) |
| Client is also an ES module package | `Testing/client/package.json` (`"type": "module"`) |
| Data store is MongoDB, accessed through Mongoose 8 | `Testing/server/package.json`, `Testing/server/index.js` |
| Database address comes from the environment variable `MONGO_URI` | `Testing/server/index.js` |
| Client talks to the API through the base URL in `VITE_BASE_URL` | `Testing/client/src/pages/Men.jsx` and other pages that call the API |
| Cart and wishlist live in browser `localStorage` | `Testing/client/src/context/CartContext.jsx` |
| Client build tool is Vite; styling uses Tailwind CSS | `Testing/client/package.json`, `Testing/client/tailwind.config.js` |
| Packages are managed with npm (lock files present) | `Testing/server/package-lock.json`, `Testing/client/package-lock.json` (inferred from lock files) |

## Organisational constraints
Not applicable: the repo does not describe teams, release calendars or budgets.

## Conventions
These conventions are observed in the code and the root notes.
- Server files are grouped by role: `routes/`, `controllers/`, `models/`. File names end with the role, for example `productRoutes.js` (`Testing/server/routes/productRoutes.js`).
- Client pages go in `src/pages/`, reusable UI in `src/components/`, global state in `src/context/` (`Testing/client/src/`).
- Client components use `const Name = () => {...}` with a default export.
- The root `ARCHITECTURE.md` and `CLAUDE.md` state where new code goes. They are the existing architecture notes for this repo.
- Repo root has no application code. The application lives under `Testing/`.

## Known constraint on the repo layout
The app code is in `Testing/`, not at the repo root. Commands in the root notes must run from `Testing/client` or `Testing/server`. Source: `CLAUDE.md`.
