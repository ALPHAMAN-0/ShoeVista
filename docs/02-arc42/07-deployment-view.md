# 7. Deployment View

Purpose: where and how the parts run, based on what the repo shows.

## Infrastructure

- Two npm packages: the client in `Testing/client` and the server in `Testing/server`. Each has its own `package.json` and lock file.
- No Dockerfile, docker-compose file, CI workflow (`.github/workflows`), `vercel.json` or other hosting file was found in the repo.
- The server's `start` script runs `nodemon index.js`, a development tool. No production start script exists (`Testing/server/package.json`).
- The repo does not say where the app is hosted. The shape of the deployment is in the [C4 deployment diagram](../03-c4-model/05-deployment.md).

## Environments

| Environment | How it is reached |
|---|---|
| Local development | Client dev server on port 5173, bound to all interfaces (`0.0.0.0`). API on `PORT`, default 5000. |
| Production | Not defined in the repo. |

## Build and run commands

Run each command from the named folder. Source: `Testing/client/package.json`, `Testing/server/package.json`, `CLAUDE.md`. These are not run by the documentation work.

| Part | Command | What it does |
|---|---|---|
| Client, development | `npm run start` in `Testing/client` | Starts the Vite dev server on port 5173 (`Testing/client/vite.config.js`) |
| Client, build | `npm run build` in `Testing/client` | Runs `vite build` and writes a static build (the default output folder `dist`, inferred from `Testing/client/.gitignore`) |
| Client, preview | `npm run preview` in `Testing/client` | Serves the built client locally |
| Client, lint | `npm run lint` in `Testing/client` | Runs ESLint on js and jsx files with zero warnings allowed |
| Server, start | `npm run start` in `Testing/server` | Runs `nodemon index.js` on the API |
| Server, test | `npm run test` in `Testing/server` | Stub. Prints an error and exits 1 |

## Configuration

Only names are listed here. Values are not stored in the repo.

| Environment variable | Purpose | Required |
|---|---|---|
| `MONGO_URI` | MongoDB connection string, read by `Testing/server/index.js` | Yes. Missing or wrong value logs an error and exits with code 1. |
| `PORT` | Port of the API server. Default 5000. | No |
| `VITE_BASE_URL` | Base URL of the API, without `/api`. Read by the client pages and components that call the API, for example `Testing/client/src/pages/Men.jsx`. | Yes, in practice. If unset, requests contain the text `undefined`. |

The server loads environment variables with `dotenv.config()` in `Testing/server/index.js`. The
`.gitignore` files under `Testing/` list `.env`, so a local `.env` file stays out of git. The repo
has no `.env.example` file.

## Notes for hosting

- The client uses `createBrowserRouter` (`Testing/client/src/main.jsx`). A static host must serve `index.html` for deep links such as the product details route. This is inferred from the router, since no hosting config exists.
- The API uses `cors()` with default options, so it accepts requests from any origin (`Testing/server/index.js`).

Related: [§8 cross-cutting concepts](08-crosscutting-concepts.md), [§11 risks](11-risks-and-technical-debt.md).

**Evidence:** `Testing/client/package.json`, `Testing/server/package.json`, `Testing/server/index.js`, `Testing/client/vite.config.js`, `Testing/client/.gitignore`, `Testing/server/.gitignore`, `CLAUDE.md`
