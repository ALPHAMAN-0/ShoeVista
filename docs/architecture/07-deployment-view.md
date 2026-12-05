# 7. Deployment View

## What the repo defines
- Two npm packages: the client in `Testing/client` and the server in `Testing/server`. Each has its own `package.json` and lock file.
- No Dockerfile, docker-compose file, CI workflow, `vercel.json` or other hosting file was found in the repo.
- No production start script for the server. `npm run start` runs `nodemon index.js` (`Testing/server/package.json`).
- The repo does not say where the app is hosted.

## Build and run commands
Run each command from the named folder. Source: `Testing/client/package.json`, `Testing/server/package.json`, `CLAUDE.md`.

| Part | Command | What it does |
|---|---|---|
| Client, development | `npm run start` in `Testing/client` | Starts the Vite dev server on port 5173 (`Testing/client/vite.config.js`) |
| Client, build | `npm run build` in `Testing/client` | Runs `vite build` and writes a static build (Vite default output folder, inferred) |
| Client, preview | `npm run preview` in `Testing/client` | Serves the built client locally |
| Client, lint | `npm run lint` in `Testing/client` | Runs ESLint on js and jsx files |
| Server, start | `npm run start` in `Testing/server` | Runs `nodemon index.js` on the API |
| Server, test | `npm run test` in `Testing/server` | Stub. Prints an error and exits 1 |

## Environment variables
Only names are listed here. Values are not stored in the repo.

| Name | Read by | Required | Default in code | Notes |
|---|---|---|---|---|
| `MONGO_URI` | `Testing/server/index.js` | yes | none | Missing or wrong value makes the server log an error and exit with code 1. |
| `PORT` | `Testing/server/index.js` | no | 5000 | Port of the API server. |
| `VITE_BASE_URL` | Client pages and components that call the API, for example `Testing/client/src/pages/Men.jsx` | yes, in practice | none | Base URL of the API, without `/api`. If unset, requests use the text `undefined` in the URL. |

The server loads environment variables with `dotenv.config()` in `Testing/server/index.js`. The `.gitignore` files under `Testing/` list `.env`, so a local `.env` file stays out of git. The repo has no `.env.example` file.

## Deployment diagram
```mermaid
flowchart LR
  Dev["Developer machine"]
  ClientHost["Client host - static files"]
  ApiHost["API host - Node process on PORT"]
  Db["MongoDB at MONGO_URI"]
  Browser["Shopper browser"]

  Dev -->|"npm run build"| ClientHost
  Dev -->|"npm run start"| ApiHost
  Browser -->|"loads app"| ClientHost
  Browser -->|"API calls at VITE_BASE_URL"| ApiHost
  ApiHost -->|"Mongoose"| Db
```

The diagram shows the parts the code needs. The hosts are not defined in the repo.

## Notes for hosting
- The client uses `createBrowserRouter` (`Testing/client/src/main.jsx`). A static host must serve `index.html` for deep links such as the product details route. This is inferred from the router, since no hosting config exists.
- The API uses `cors()` with default options, so it accepts requests from any origin (`Testing/server/index.js`).

Related: [§8 cross-cutting concepts](08-crosscutting-concepts.md), [§11 risks](11-risks-and-technical-debt.md).
