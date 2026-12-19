# Contributing

Thank you for contributing to `demo-fastapi`.

## Local Setup

```powershell
uv --cache-dir .venv/.uv-cache sync --locked
Copy-Item .env.example .env.local
```

This repository targets **Python 3.14.7** (pinned in `.python-version` and `pyproject.toml`). Never commit `.env.local`
or real database credentials.

## Required Checks Before Opening a Pull Request

```powershell
uv --cache-dir .venv/.uv-cache run --locked ruff check .
uv --cache-dir .venv/.uv-cache run --locked ruff format --check .
uv --cache-dir .venv/.uv-cache run --locked python -B -m compileall -q src tests
uv --cache-dir .venv/.uv-cache run --locked python -B -W error -m unittest discover -s tests -v
```

Unit tests mock database access and do not require live Prisma Postgres credentials.

## Guidelines

- Keep changes small, focused, and easy to review.
- Maintain LF line endings and follow `.editorconfig`.
- Validate Markdown (`npx markdownlint-cli2 "**/*.md"`) and YAML files when modifying docs or workflows.
- Report security issues privately via [SECURITY.md](SECURITY.md), not public issues.

By contributing, you agree that your contributions will be licensed under the
[Apache License, Version 2.0](LICENSE).
