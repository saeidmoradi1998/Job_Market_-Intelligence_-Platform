# Job Market Intelligence Platform

A portfolio-grade data platform for collecting, validating, transforming, storing, and
visualizing job-market data for analytics and data-engineering roles.

## Sprint 1 scope

Sprint 1 establishes the project foundation only:

- Python package and layered repository structure
- PostgreSQL, ETL-placeholder, and dashboard-placeholder containers
- Persistent PostgreSQL storage
- Container health checks and startup dependencies
- Environment-based database, API, and logging configuration
- Python packaging, dependency, test, lint, and type-check configuration

ETL logic, Pydantic models, SQLAlchemy models, migrations, and Streamlit pages intentionally
start in later sprints.

## Architecture

```text
Job API
   ↓
ETL container (placeholder in Sprint 1)
   ↓
PostgreSQL container + persistent volume
   ↓
Dashboard container (placeholder in Sprint 1)
```

## Repository layout

```text
src/job_market/       Installable Python package
dashboard/            Future Streamlit application
database/migrations/  Future database migrations
config/               Future non-secret application configuration
tests/                Unit and integration tests
docker/               Service Dockerfiles
docs/                 Architecture and engineering documentation
sample_data/          Synthetic or redistributable demo data
scripts/              Developer and operational helper scripts
```

## Quick start

### Prerequisites

- Docker Desktop with Docker Compose
- Git
- Python 3.12 or newer for local development

### Start the foundation

1. Copy `.env.example` to `.env`.
2. Replace the example PostgreSQL password in `.env`.
3. Build and start the services:

   ```bash
   docker compose up --build -d
   ```

4. Check service health:

   ```bash
   docker compose ps
   ```

5. Open the dashboard placeholder at <http://localhost:8501>.

### Stop services

```bash
docker compose down
```

PostgreSQL data remains in the `job_market_postgres_data` named volume. To intentionally
remove local database data, run `docker compose down --volumes`.

## Local Python setup

```bash
python -m venv .venv
python -m pip install --upgrade pip
python -m pip install -e ".[dev]"
pytest
```

## Service responsibilities

| Service | Sprint 1 behavior | Future responsibility |
|---|---|---|
| `postgres` | Running PostgreSQL database | Raw, core, history, mart, and audit storage |
| `etl` | Healthy long-running placeholder | Scheduled validation, transformation, and loading |
| `dashboard` | Static placeholder server | Streamlit analytics application |

## Configuration

Configuration is supplied through environment variables documented in `.env.example`.
Secrets must never be committed. Containers connect to PostgreSQL through the Compose service
hostname `postgres`; host applications use `localhost`.

## Current status

Sprint 1 foundation is complete. Sprint 2 should introduce database migrations, SQLAlchemy
models, and the mandatory Pydantic validation contracts before implementing transformations.
