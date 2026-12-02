# AGENTS.md

<One sentence: what this project is and who uses it.>

## Commands
- Install: `<command>`
- Run locally: `<command>`
- Test (all): `<command>`
- Test (one file): `<command> <path>`
- Lint and format: `<command>`
- Build: `<command>`

## Project map
- `<src/>`: <what lives here>
- `<tests/>`: <how tests are organized>
- `<docs/>`: <specs and decisions>

## Conventions
- <Naming, error handling and logging rules that differ from the language default.>
- Keep changes small and focused; one concern per commit.
- Do not add a dependency without saying why in the pull request.

## Boundaries
- Always: run lint and tests before saying a task is done; add or update a test for every behavior change.
- Ask first: schema or API contract changes, new dependencies, deleting files.
- Never: commit secrets or `.env` files, edit generated files by hand, push to `main`.

## Done means
- Lint, tests and build pass, and the pull request says what changed and how it was verified.
