# C4 Deployment: local setup, production unknown

This page is supplementary. The repo has no Dockerfile, compose file, CI deploy job or hosting file.
So the diagram shows how the parts run on a developer machine. Production hosting is unknown.

```mermaid
flowchart TB
    subgraph dev ["Developer machine [Deployment node: Node.js and npm]"]
        clientDev["<b>Client App</b><br/>[Container: Vite dev server]<br/>Port 5173, all interfaces"]
        apiDev["<b>API Server</b><br/>[Container: nodemon and Express]<br/>Port from PORT, default 5000"]
    end
    subgraph local ["Local MongoDB [Deployment node: database, location set by MONGO_URI]"]
        dbI[("<b>MongoDB</b><br/>[Container: MongoDB]")]
    end
    browser["<b>Shopper browser</b><br/>[Deployment node: web browser]"]

    browser -->|"Loads the app from<br/>[HTTP]"| clientDev
    browser -->|"Calls the API at VITE_BASE_URL<br/>[HTTP JSON]"| apiDev
    apiDev -->|"Connects with MONGO_URI<br/>[MongoDB protocol]"| dbI

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    class clientDev,apiDev,dbI c4container
    style dev fill:none,stroke:#444444
    style local fill:none,stroke:#444444
```

Legend: the Client App and API Server are the containers from [Level 2](02-container.md). The
browser is outside the system. The database location is set by `MONGO_URI`; the repo does not say
where it is hosted.

## Build output

`npm run build` in `Testing/client` runs `vite build`. The output is static files for any static
host. The repo names no host, so the static host is not shown.

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Developer machine | Deployment node | Node.js, npm | Runs both packages with the npm start scripts |
| Client App (dev) | Container | Vite dev server | Serves the React app on port 5173 |
| API Server | Container | nodemon, Express | Serves the API on `PORT` (default 5000) |
| MongoDB | Container | MongoDB | Stores products |
| Shopper browser | Deployment node | Web browser | Runs the bundle and calls the API |

**Evidence:** `Testing/client/package.json`, `Testing/server/package.json`, `Testing/client/vite.config.js`, `Testing/server/index.js`, `CLAUDE.md`
