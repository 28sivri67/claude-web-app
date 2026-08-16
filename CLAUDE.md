# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project status

Repo: https://github.com/28sivri67/claude-web-app

This is a freshly scaffolded React + Vite + TypeScript app. It currently contains only the default starter page (`src/App.tsx`) — no real features have been built yet. Update this file as the architecture develops (routing, state management, API layer, etc.).

**Node.js is not installed on the machine this scaffold was created on.** Install Node.js (LTS) and run `npm install` before anything else will work. `node_modules/` and `dist/` are gitignored and not present in a fresh checkout.

## Commands

```bash
npm install       # install dependencies (required before first run)
npm run dev        # start Vite dev server with HMR
npm run build       # type-check (tsc -b) then production build to dist/
npm run lint        # run ESLint over the project
npm run preview      # serve the production build locally
```

There is no test runner configured yet. If you add one (Vitest is the natural fit for a Vite project), document how to run the full suite and a single test here.

## Architecture

- **Entry point**: `index.html` loads `src/main.tsx`, which mounts `<App />` from `src/App.tsx` into `#root` under `React.StrictMode`.
- **Build tool**: Vite, configured in `vite.config.ts` with `@vitejs/plugin-react`.
- **TypeScript**: project-references setup — `tsconfig.json` references `tsconfig.app.json` (app source, `src/`) and `tsconfig.node.json` (Vite config itself). `tsc -b` (run as part of `npm run build`) type-checks both.
- **Linting**: flat-config ESLint (`eslint.config.js`) using `typescript-eslint`, `eslint-plugin-react-hooks`, and `eslint-plugin-react-refresh`.

There is no routing, state management, or API layer yet — add and document them here once introduced.

## Design docs (`docs/`)

Concept/spec docs for planned assets or features live under `docs/` before any implementation exists — e.g. `docs/assets/character-fish-horns.md` specs a game character sprite (generation prompt, design notes, intended destination `src/assets/characters/`) even though no art or game code has landed yet. Check `docs/` for this kind of forward-looking spec before assuming a feature is unplanned just because it's absent from `src/`.
