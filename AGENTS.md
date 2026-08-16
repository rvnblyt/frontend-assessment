# AGENTS.md

## Cursor Cloud specific instructions

This is a single-service frontend: a Vite + React 19 + Tailwind CSS v4 static landing page. There is no backend, database, or auth.

- Standard scripts live in `package.json` (`dev`, `build`, `lint`, `preview`). Dependencies are managed with npm (`package-lock.json`).
- The Vite dev server runs at `http://localhost:5173` but the app is served under the `base` path `/frontend-assessment` (set in `vite.config.js`). Open `http://localhost:5173/frontend-assessment/` — the bare `http://localhost:5173/` root returns a 404-style blank page.
- `npm run build` outputs to `dist/`. `npm run preview` serves the production build (also under the `/frontend-assessment` base path).
- The `deploy`/`predeploy` scripts publish to GitHub Pages via `gh-pages`; do not run them during local development.
