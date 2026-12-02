# AGENTS.md

<One sentence: what this service does.> Python 3.12, FastAPI, SQLAlchemy 2, Alembic.

## Commands
- Install: `uv sync` (or `pip install -r requirements.txt` if the repo has no `uv.lock`)
- Run locally: `uv run fastapi dev app/main.py`
- Lint and format: `uv run ruff check . && uv run ruff format .`
- Types: `uv run mypy app`
- Tests: `uv run pytest` (one test: `uv run pytest tests/test_x.py::test_name -x`)
- New migration: `uv run alembic revision --autogenerate -m "<message>"`; apply: `uv run alembic upgrade head`

## Project map
- `app/api/`: routers; thin, no business logic.
- `app/services/`: business logic, no HTTP types.
- `app/models/`: SQLAlchemy models. `app/schemas/`: Pydantic request and response models.
- `app/core/`: settings, security, dependencies. `migrations/`: Alembic.
- `tests/`: mirrors `app/`; fixtures in `conftest.py`.

## Conventions
- Type hints everywhere; public functions have them without exception.
- Request and response bodies are Pydantic models; never return ORM objects directly.
- Settings come from one `pydantic-settings` class; do not read `os.environ` elsewhere.
- Handlers are `async` only if everything they call is async; do not call blocking code inside `async def`.
- Database access goes through a session dependency; commit in the service, not in the router.

## Boundaries
- Always: run Ruff, mypy and pytest before saying a task is done; every schema change ships with a migration and a test.
- Ask first: new dependencies, changes to auth, changes that drop or rewrite existing columns.
- Never: commit secrets or `.env` files, edit an applied migration (create a new one), swallow exceptions with a bare `except`.

## Done means
Ruff, mypy and pytest pass, migrations apply on an empty database, and the PR says what changed and how it was verified.
