# AGENTS.md

<One sentence: what this app is and who uses it.> Single-page app with React, Vite and TypeScript (strict).

## Commands
- Install: `npm ci`
- Dev server: `npm run dev`
- Type check: `npx tsc --noEmit`
- Lint: `npm run lint`
- Tests: `npm test` (one file: `npx vitest run src/path/file.test.tsx`)
- Build: `npm run build` (output in `dist/`, never edit by hand)

## Project map
- `src/pages/` or `src/routes/`: one folder per screen.
- `src/components/`: reusable UI, one component per file.
- `src/api/`: the only place that calls the backend. Components never call `fetch` directly.
- `src/hooks/`: shared hooks. `src/types/`: shared types.

## Conventions
- Function components and hooks only. Derive state instead of copying it; effects are for synchronizing with things outside React.
- Server data goes through the API layer and a query cache (<TanStack Query | SWR>); do not store server data in global client state.
- Tests use Testing Library and query by role or label, not by CSS class or test id unless there is no accessible alternative.
- Accessibility is part of done: labels on inputs, keyboard reachable controls, visible focus.
- Only `VITE_*` variables reach the browser; never put a secret in one.

## Boundaries
- Always: run type check, lint and tests before saying a task is done; add a test for each bug fix.
- Ask first: new dependencies, routing changes, changes to the API contract or to build config.
- Never: commit `.env*` files, disable a lint rule to pass, edit `dist/` or generated API clients by hand.

## Done means
`npx tsc --noEmit`, `npm run lint`, `npm test` and `npm run build` pass, and the PR describes the change and how it was verified.
