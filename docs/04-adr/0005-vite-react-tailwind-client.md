---
status: accepted
date: 2026-06-13
decision-makers: project maintainers
---

# Build the client with Vite, React and Tailwind CSS

## Context and Problem Statement

The client is a React app with a shared layout, client-side routing and about 16 components in
`Testing/client/src/components`. It needs a fast development server, a build step and a way to style
many components consistently. Which build tool, router and styling approach should it use?

## Considered Options

* Vite with `@vitejs/plugin-react`, React Router v6 and Tailwind CSS utility classes (chosen)
* Create React App
* Plain CSS or CSS Modules

## Decision Outcome

Chosen option: "Vite, React Router v6 and Tailwind CSS", because it gives a fast local start, one file
for all routes, and responsive utility classes used across components.

`Testing/client/package.json` lists Vite, `@vitejs/plugin-react`, React Router v6, Tailwind CSS and
PostCSS. `Testing/client/vite.config.js` sets the dev server port to 5173. Routes are defined with
`createBrowserRouter` in `Testing/client/src/main.jsx`.

### Consequences

* Good, because the local start with Vite is fast.
* Good, because the layout is responsive with the same classes across components.
* Good, because all routes sit in one file, `Testing/client/src/main.jsx`.
* Bad, because long class lists make some components hard to read.

### Confirmation

`Testing/client/package.json` and `Testing/client/vite.config.js` name the tools. A new CSS approach or a new build tool needs a new ADR.

## Pros and Cons of the Options

### Create React App

* Good, because the setup is familiar.
* Bad, because the dev server is slower and it needs more configuration (inferred).

### Plain CSS or CSS Modules

* Good, because there is no utility-class build step.
* Bad, because more stylesheet files must be kept in step with components (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`Testing/client/package.json`, `Testing/client/vite.config.js`, `Testing/client/src/main.jsx`,
`Testing/client/src/components/ProductCard.jsx`. The earliest git evidence is commit `6336dd2`
(2026-06-13). The original reasoning was not recorded; points marked (inferred) are reconstructed.

Risks seen in the settings: the dev server binds to `0.0.0.0` and turns hot reload off (`hmr: false`,
`watch: null`), so edits may need a manual page reload (inferred from the settings). See [R-09](../02-arc42/11-risks-and-technical-debt.md).
