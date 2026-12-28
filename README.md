# grade-work

E-commerce API built to practise Clean Architecture, CQRS and tactical DDD with FastAPI.

## Features

- Registration, JWT login and password reset by email
- Product catalogue with pagination and PostgreSQL full-text search
- Shopping cart and orders, with stock reduced at checkout
- Product import from CSV
- Sitemap generated from the current catalogue

## Stack

Python 3.13, FastAPI, SQLAlchemy 2 (async) with asyncpg, PostgreSQL 16, Alembic, Dishka for dependency injection, Docker Compose.

## Quick start

```bash
docker compose up -d --build
docker compose exec app alembic upgrade head
docker compose exec app python scripts/seed_data.py
```

- Swagger UI: http://localhost:8000/docs
- MailHog, which catches outgoing email: http://localhost:8025

Try it:

```bash
curl "http://localhost:8000/products/search?q=laptop"
```

The credentials in `docker-compose.yml` are for local development only. Set your own `JWT_SECRET_KEY` and database password anywhere else.

## Architecture

```
src/app/
├── domain/          # Entities, value objects, repository ports
├── application/     # Interactors (commands) and query services (reads)
├── infrastructure/  # SQLAlchemy, JWT, SMTP, search, CSV import
├── presentation/    # FastAPI routers and schemas
└── di.py            # Dishka providers
```

Commands go through interactors that depend on ports and commit through a Unit of Work. Reads go through query services that query the database directly and return read models.

More detail, in Russian, is in [docs/architecture.rst](docs/architecture.rst).

## Tests

```bash
poetry install
poetry run pytest tests/test_utils.py tests/test_value_objects.py
```

`tests/test_integration.py` does not pass yet: it expects an `/api` prefix and endpoints for creating products and categories, which the API does not have.
