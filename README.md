# GroundWork

Enterprise AI operations copilot: permission-aware RAG with citations, tool-calling workflows, evaluation and observability.

**Status:** Milestone 0 complete (repository, toolchain, quality gates, CI). Milestone 1 (minimal LLM API) is next. There is no runnable service yet.

## Repository layout

```
groundwork/
├── backend/                 Python package (FastAPI service from M1)
│   ├── src/groundwork/      application code (src layout)
│   ├── tests/               pytest suite
│   ├── pyproject.toml       dependencies and tool configuration
│   └── uv.lock              exact versions of every package, committed
├── docs/adr/                architecture decision records
├── .github/                 CI workflow and pull request template
└── .pre-commit-config.yaml  hooks run on every commit
```

A `frontend/` folder joins `backend/` in M9.

## Development

### Prerequisites

- [uv](https://docs.astral.sh/uv/) 0.13 or newer (installs and manages Python 3.12 for you)
- Git
- Docker Desktop (needed from M3)

### Set up

```bash
git clone https://github.com/mishkatmustafid/groundwork.git
cd groundwork/backend
uv sync --locked           # creates .venv with the exact versions in uv.lock
uv run pre-commit install  # run the hooks on every commit
```

### Checks

Run these from `backend/`. CI runs the same four on every pull request, and `main` accepts changes only through a pull request with a green `backend` check.

```bash
uv run ruff check .          # lint
uv run ruff format --check . # formatting
uv run mypy                  # strict type checking
uv run pytest                # tests
```

To run every pre-commit hook against the whole repo: `uv run pre-commit run --all-files`.

### Dependencies

- Add a package with an exact pin: `uv add <package>==<version>` (or `uv add --dev ...` for tooling). Commit `pyproject.toml` and `uv.lock` together.
- `[tool.uv] exclude-newer` in `backend/pyproject.toml` stops uv resolving any release newer than that date, which enforces the rule that new dependencies must be at least 14 days old. Move the date forward on purpose, on a `chore/deps` branch.

## Conventions

- One branch per milestone or focused change (`feat/m1-llm-api`), merged into `main` by pull request.
- Commit messages follow [Conventional Commits](https://www.conventionalcommits.org/): `feat:`, `fix:`, `build:`, `ci:`, `chore:`, `docs:`.
- Secrets go in `backend/.env` (git-ignored). `backend/.env.example` lists the variable names with no values.
- Significant design choices get an ADR in `docs/adr/`, using `000-template.md`.

## Decisions

- [ADR-001: Monorepo and Python toolchain](docs/adr/001-monorepo-and-python-toolchain.md)

## Licence

MIT. See [LICENSE](LICENSE).
