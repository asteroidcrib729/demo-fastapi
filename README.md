# demo-fastapi

[![CI](https://github.com/asteroidcrib729/demo-fastapi/actions/workflows/ci.yml/badge.svg)](https://github.com/asteroidcrib729/demo-fastapi/actions/workflows/ci.yml)
[![Security](https://github.com/asteroidcrib729/demo-fastapi/actions/workflows/security.yml/badge.svg)](https://github.com/asteroidcrib729/demo-fastapi/actions/workflows/security.yml)
[![CodeQL](https://github.com/asteroidcrib729/demo-fastapi/actions/workflows/codeql.yml/badge.svg)](https://github.com/asteroidcrib729/demo-fastapi/actions/workflows/codeql.yml)

Read-only FastAPI service that reads demonstration records from Prisma Postgres via Psycopg 3, managed with `uv` on
Python 3.14.7.

> **Deployment status:** The free Render web service is currently suspended (`503`), so the live URL is omitted. Run the
> API locally below. When resumed on Render (free tier), cold starts may delay the first request.

## Endpoints

| Method & Path | Description |
| :--- | :--- |
| `GET /health` | Process health check (`{"status": "ok"}`); does not query the database. |
| `GET /records` | Returns up to 100 records ordered by `id` (`limit`: `1–100`, `offset`: `>= 0`). |
| `GET /` | Hidden alias for `GET /records`. |
| `GET /docs` | Interactive OpenAPI / Swagger UI documentation. |

Database failures return HTTP `503` with `{"detail": "Records are temporarily unavailable."}` without exposing internal
diagnostics. Invalid pagination returns HTTP `422`.

![Swagger UI documentation showing demo-fastapi endpoints](docs/swagger-ui.png)

## Local Quickstart

```powershell
uv --cache-dir .venv/.uv-cache sync --locked
Copy-Item .env.example .env.local
```

Fill `.env.local` with your Prisma Postgres credentials (`sslmode=require`):

- `DATABASE_URL`: pooled PostgreSQL URL (runtime).
- `DIRECT_URL`: direct PostgreSQL URL (manual database setup only).

Initialize the table and sample rows (idempotent, never run on startup):

```powershell
uv --cache-dir .venv/.uv-cache run --locked python -B -m demo_fastapi.setup_database
```

Start the API:

```powershell
uv --cache-dir .venv/.uv-cache run --locked python -B -m uvicorn demo_fastapi.main:app --reload
```

Open `http://127.0.0.1:8000/docs` or query `http://127.0.0.1:8000/records?limit=2&offset=0`.

## Project Layout

```text
src/demo_fastapi/
  main.py             # FastAPI app, Record model, /health and /records routes
  setup_database.py   # Explicit database initialization script
  schema.sql          # public.records schema and 3 sample rows
tests/test_api.py     # unittest suite with mocked psycopg connections
render.yaml           # Reference Render service configuration (Singapore, free)
```

## Checks & Build

```powershell
uv --cache-dir .venv/.uv-cache run --locked python -B -W error -m unittest discover -s tests -v
uv --cache-dir .venv/.uv-cache run --locked ruff check .
uv --cache-dir .venv/.uv-cache run --locked ruff format --check .
uv --cache-dir .venv/.uv-cache build --out-dir .venv/dist
```

## Contributing & Security

See [CONTRIBUTING.md](CONTRIBUTING.md), [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md), and [SECURITY.md](SECURITY.md).

## License

Licensed under the [Apache License, Version 2.0](LICENSE). Copyright 2026 Faraz Hussain
([asteroidcrib729](https://github.com/asteroidcrib729)). See [NOTICE](NOTICE).
