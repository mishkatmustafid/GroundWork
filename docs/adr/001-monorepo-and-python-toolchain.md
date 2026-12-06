# 001. One repository, with uv, ruff, mypy and pytest as the Python toolchain

Date: 2026-12-06
Status: Accepted

## Context

GroundWork will have a Python backend (FastAPI, from M1) and a React frontend (from M9), developed by one person in 11 to 20 hours a week. The API contract between them will change often during the first ten milestones. The repository must be reproducible on Windows and in CI, and it must enforce the project rule that new dependencies are pinned to exact versions published at least 14 days ago.

Four choices had to be made before writing any application code: how to lay out repositories, how to manage Python and its packages, how to lint and format, and how to enforce the 14-day rule.

## Options considered

**Repository layout**

1. One repository, with `backend/` and later `frontend/`. One pull request can change the API and its client together, there is one CI configuration and one issue tracker, and a reviewer sees the whole system. CI has to work out which part changed, and the repository grows larger.
2. Two repositories. Each has a simpler CI and its own release cycle, but every contract change needs two coordinated pull requests, and versions can drift apart. That overhead pays off with separate teams, not with one developer.

**Python environment and packages**

1. pip with venv and `requirements.txt`. Universal, but no lockfile of transitive dependencies without pip-tools, no Python version management, and slow installs.
2. Poetry. Mature, with a lockfile, but slower, it doesn't install Python itself, and it used non-standard `pyproject.toml` sections until v2.
3. uv. One tool installs Python, creates the environment, resolves and locks dependencies (`uv.lock`) and runs commands. It is 10 to 100 times faster than pip, follows the PEP 621 standard for `pyproject.toml`, and is now widely adopted. The risks: it is younger, and it is backed by one company (Astral).

**Lint and format**

1. black, flake8 and isort. Three tools, three configurations, and plugins for anything extra.
2. ruff. One tool and one configuration block; it reimplements those three and the bandit security rules, and runs in milliseconds. Its rule codes and formatting match black closely, so the cost of moving away later is low.

**Type checking:** mypy in strict mode, because it is the reference type checker and the one most employers use. Pyright is faster, but adding a second checker isn't worth the cost yet.

**Enforcing the 14-day rule**

1. Trust and review. People forget, and reviewers miss things.
2. `exclude-newer` in `[tool.uv]`. uv refuses to resolve any release uploaded after the configured date, so the rule is enforced by the tool on every machine and in CI.

## Decision

- One repository: `backend/` now, `frontend/` from M9, and `docs/adr/` for decisions.
- The backend is a `src/`-layout package managed by uv, with `uv.lock` committed, and CI installs with `uv sync --locked`.
- ruff handles lint and format (rule sets E, F, W, I, B, UP, SIM, ASYNC, S and RUF), mypy runs in strict mode, and pytest runs the tests. The same commands run in pre-commit, in CI and on a developer's machine.
- Direct dependencies are pinned exactly in `pyproject.toml`, and `exclude-newer` is set to a date at least 14 days in the past. It is moved forward deliberately, about once a month, on a `chore/deps` branch.

## Consequences

- A fresh clone reproduces the exact environment with one command, and CI fails if `uv.lock` is out of date.
- Quality gates are identical locally and in CI, so a green local run predicts a green PR.
- The uv binary itself is not covered by `uv.lock`. `exclude-newer` also filters the build backend (`uv_build`), so `[build-system] requires` must allow a `uv_build` version older than the cutoff. We pin the uv version for the project (`required-version`) so that developers and CI build the same way.
- Security patches newer than the cutoff need a deliberate exception: `exclude-newer-package` for that one package, recorded in the PR.
- When the frontend arrives, CI needs path filters so that a frontend-only change doesn't run the backend job, and the reverse.
- We depend on Astral for uv and ruff. Both read standard `pyproject.toml` metadata, so moving back to pip or black would take hours, not days.
