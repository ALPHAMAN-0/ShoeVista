# ADR-0005: Build the client with Vite, React and Tailwind CSS

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The client is a React app with a shared layout, client-side routing and about 16 components in `Testing/client/src/components`. `Testing/client/package.json` lists Vite, `@vitejs/plugin-react`, React Router v6, Tailwind CSS and PostCSS. `Testing/client/vite.config.js` sets the dev server port to 5173. Styling uses utility classes with responsive prefixes, for example in `Testing/client/src/components/ProductCard.jsx`.

## Decision
We build the client with Vite and `@vitejs/plugin-react`. We define routes with React Router v6 (`createBrowserRouter` in `Testing/client/src/main.jsx`). We style with Tailwind CSS utility classes.

## Alternatives Considered
### Alternative 1: Create React App
- **Pros**: Familiar setup.
- **Cons**: Slower dev server and more configuration (inferred).
- **Why not**: The repo does not say (inferred).

### Alternative 2: Plain CSS or CSS Modules
- **Pros**: No utility-class build step.
- **Cons**: More stylesheet files to keep in step with components (inferred).
- **Why not**: The repo does not say (inferred).

## Consequences
### Positive
- Fast local start with Vite.
- Responsive layout with the same classes across components.
- All routes sit in one file, `Testing/client/src/main.jsx`.

### Negative
- Long class lists make some components hard to read.

### Risks
- `Testing/client/vite.config.js` sets `hmr: false` and `watch: null`. Edits may need a manual page reload (inferred from the settings).
- The dev server binds to host `0.0.0.0`, so it is reachable from other machines on the network. Confirm this is intended before running it on a shared network.
