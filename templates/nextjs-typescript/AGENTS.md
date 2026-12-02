# AGENTS.md

<One sentence: what this app is and who uses it.> Next.js (App Router) with TypeScript in strict mode.

## Commands
- Install: `pnpm install` (use the lockfile's package manager; do not mix)
- Dev server: `pnpm dev`
- Type check: `pnpm tsc --noEmit`
- Lint: `pnpm lint`
- Unit tests: `pnpm vitest run` (one file: `pnpm vitest run path/to/file.test.ts`)
- End-to-end: `pnpm playwright test` (needs `pnpm build && pnpm start` or the configured `webServer`)
- Build: `pnpm build`

## Project map
- `app/`: routes, layouts, route handlers (`route.ts`). Server components by default.
- `components/`: shared UI. Client components only when they need state, effects or browser APIs, marked with `"use client"` at the top.
- `lib/`: data access, validation schemas, helpers. No React imports here.
- `tests/` and `*.test.ts(x)`: Vitest next to the code; Playwright in `e2e/`.

## Conventions
- Fetch data in server components or route handlers, not in `useEffect`.
- Validate every external input (forms, route handlers, webhooks) with a schema (Zod) at the boundary.
- No `any`; narrow with types or schemas. No non-null assertions to silence the compiler.
- Environment variables: read through one typed module (`lib/env.ts`); only `NEXT_PUBLIC_*` may reach the client.
- Styling follows the existing approach (<Tailwind | CSS Modules>); do not introduce another.

## Boundaries
- Always: run type check, lint and unit tests before saying a task is done; add a test for each new route handler and each bug fix.
- Ask first: new dependencies, changes to `next.config.*`, middleware, auth flow or database schema.
- Never: commit `.env*` files or secrets, expose server-only code to client components, edit `.next/` or generated types by hand.

## Done means
`pnpm tsc --noEmit`, `pnpm lint`, `pnpm vitest run` and `pnpm build` pass, and the PR describes the change and how it was verified.
