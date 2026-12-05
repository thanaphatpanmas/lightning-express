# Lightning Express

A delivery service API for managing customer accounts, addresses, and vehicle types, and calculating delivery prices.

> **Status** · Academic project · Discontinued

## Tech Stack

Python 3.11, FastAPI, PostgreSQL, and Alembic.

## Getting Started

Copy [.env.example](.env.example) to `.env`, set the PostgreSQL credentials, and start the database from the repository root.

```bash
docker compose up -d
```

Configure the API using [server/.env.example](server/.env.example) with the matching database settings. From the repository root, install dependencies and initialize a **new local database**. The initialization command drops existing tables before recreating them.

```bash
cd server
poetry install
poetry run python -m app.database.init_db
poetry run fastapi dev
```

Open `http://127.0.0.1:8000/docs` for the development API reference. See the [server guide](server/README.md) for Poetry and Alembic details.

## Project Structure

- [server/](server/) — Delivery API, migrations, and tests.
- [docker-compose.yml](docker-compose.yml) — Local PostgreSQL service.
