# AGENTS.md

## Cursor Cloud specific instructions

This is a static **Next.js 12** blog/portfolio (Tailwind Nextjs Starter Blog fork). There is no backend service or database despite the tech-stack list in `README.md` (that section is unused boilerplate). Content lives as MDX/JS under `data/`.

- Package manager is **yarn** (`yarn.lock` is authoritative). A stray `package-lock.json` also exists but is ignored; do not use npm. The update script runs `yarn install`.
- The `deasync` optional dependency fails to build (no `node-gyp`); this is harmless and can be ignored.
- Standard commands (see `package.json` scripts):
  - Lint: `yarn lint`
  - Build (also generates sitemap): `yarn build`
  - Dev server: `yarn dev` → serves on `http://localhost:3000`
- Prefer `yarn dev` for local development. `yarn start` runs `scripts/next-remote-watch.js` (socket-based MDX hot reload) and relies on Next.js internals (`app.server.hotReloader`) that are fragile on newer Node/Next patch versions; use it only if you specifically need live MDX content reload.
- There is no automated test suite.
- A `pre-commit` hook runs `lint-staged` (eslint + prettier) on staged files.
