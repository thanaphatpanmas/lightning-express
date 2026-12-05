# Lightning Express

A delivery service API for user accounts and addresses, with vehicle types and delivery price calculation in the backend.

**Project context:** Academic project. No longer in active development.

## Tech Stack

Python, FastAPI, PostgreSQL, and Alembic.

## Getting Started

Copy [.env.example](.env.example) to `.env` and configure PostgreSQL. Start the database from the repository root:

```bash
docker compose up -d
```

Follow the [server guide](server/README.md) to configure the API, install the Python dependencies, run migrations, and start the server.

## Project Structure

- [server/](server/) — API, migrations, and tests.
- [docker-compose.yml](docker-compose.yml) — Local PostgreSQL service.
