# hrms-backend

[![ci](https://github.com/sreecharan-desu/hrms-backend/actions/workflows/ci.yml/badge.svg)](https://github.com/sreecharan-desu/hrms-backend/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

HR management API: auth, employees, attendance, leave, documents, recruitment, and reports.

Live docs: https://hrms-backend-silk.vercel.app/docs · Frontend contract: [docs/FRONTEND.md](docs/FRONTEND.md)

## Run locally

Needs Python 3.12+, [uv](https://docs.astral.sh/uv/), Postgres 15+, and Redis 7+ (MinIO/S3 for documents).

```bash
cp .env.example .env
uv venv && source .venv/bin/activate
uv pip install -e ".[dev]"
alembic upgrade head
python scripts/seed.py
uvicorn app.main:app --reload   # http://localhost:8000/docs
```

Or `docker compose up -d` (api, worker, redis, minio; `--profile test` adds Postgres on 5433).

## Stack

FastAPI · Python 3.12 · async SQLAlchemy 2 · Alembic · Postgres (Neon) · Redis · S3/MinIO · ARQ worker · Vercel Python function (`api/index.py`)

Clean architecture: presentation → application → domain ← infrastructure. See [docs/FRONTEND.md](docs/FRONTEND.md) for the client contract.

## Tests

```bash
pytest -q --cov=app --cov-report=term-missing
ruff check app tests && mypy app
```

CI runs the same suite with coverage printed in the job log. Local load numbers and method: [benchmarks/README.md](benchmarks/README.md).

## License

MIT — see [LICENSE](LICENSE).

Built by [SreeCharan Desu](https://www.sreecharandesu.in) · [more projects](https://www.sreecharandesu.in/work)
