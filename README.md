# agents-md-templates

Starter `AGENTS.md` files for the stacks people actually build on. Copy one into the root of your repository, replace the `<placeholders>`, delete what does not apply, and your coding agent (Claude Code, Codex, Cursor, Copilot, Gemini CLI, Aider and others that read `AGENTS.md`) starts with the right commands, boundaries and conventions instead of guessing.

Modelos de `AGENTS.md` para as stacks mais comuns. Copie um para a raiz do repositório, troque os `<campos>`, apague o que não serve, e seu agente de código começa com os comandos, os limites e as convenções certos em vez de adivinhar.

## Templates

| Stack | File | Covers |
|---|---|---|
| Next.js + TypeScript | [`templates/nextjs-typescript/AGENTS.md`](templates/nextjs-typescript/AGENTS.md) | App Router, server vs client components, Vitest, Playwright |
| React + Vite + TypeScript | [`templates/react-vite/AGENTS.md`](templates/react-vite/AGENTS.md) | SPA, Testing Library, API client layer |
| Python + FastAPI | [`templates/python-fastapi/AGENTS.md`](templates/python-fastapi/AGENTS.md) | uv/pip, Ruff, mypy, pytest, Alembic |
| .NET Web API | [`templates/dotnet-webapi/AGENTS.md`](templates/dotnet-webapi/AGENTS.md) | Clean layers, EF Core migrations, xUnit |
| Any stack (minimal) | [`templates/minimal/AGENTS.md`](templates/minimal/AGENTS.md) | The 25-line version to start from |

## How to use

1. Copy the template to `AGENTS.md` at the repository root.
2. Fill in the real commands. Run each one once: an agent that trusts a wrong command wastes the whole session.
3. Keep it short. Put in only what the agent cannot infer from the code: commands, hard rules, and where things live.
4. Review it when the project changes. A stale `AGENTS.md` is worse than none.

Claude Code reads `CLAUDE.md`; to share one file, create `CLAUDE.md` with the single line `@AGENTS.md`.

## What a good AGENTS.md has

- **Commands** you can paste: install, dev, test (one file and the whole suite), lint, build.
- **Project map**: the three or four folders that matter.
- **Conventions** that differ from the framework default.
- **Boundaries**: what to always do, what to ask first, what never to touch.
- **Definition of done**: what must pass before the agent says it finished.

## Keep AGENTS.md in sync with your specification

A hand-written `AGENTS.md` drifts from the real requirements. If your product requirements and technical specifications live in [DocuGen](https://docugen.dev/?utm_source=github&utm_medium=repo&utm_campaign=agents-md), its MCP server hands your agent the whole project as one `AGENTS.md` briefing and takes spec changes back for human review: https://docugen.dev/?utm_source=github&utm_medium=repo&utm_campaign=agents-md

The templates here are independent of DocuGen; use them with or without it.

## Contributing

Pull requests that fix a command, tighten a rule or add a stack are welcome. Keep each template under about 60 lines, every command tested, and no rule that only restates the framework docs.

## License

MIT. See `LICENSE`.
