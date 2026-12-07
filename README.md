# CS2 Skin Tracker (FloatGrid)

A full-stack web application for tracking Counter-Strike 2 skin prices, analyzing Steam inventory value, and simulating trade-up contracts. Developed as an engineering thesis project at Lodz University of Technology.

## Features

- Market dashboard with searchable skin listings, filters, price history and market statistics.
- Steam OpenID authentication and inventory synchronization, including portfolio value snapshots.
- Trade-up calculator with estimated item wear, outcome probabilities and potential profitability.
- Automated price ingestion from the Skinport API every 15 minutes using Celery Beat and Celery workers.

## Tech stack

- **Backend:** Python 3.13, FastAPI, async SQLAlchemy, PostgreSQL, Alembic, Poetry
- **Background processing:** Celery, Celery Beat, Redis (message broker)
- **Frontend:** React, TypeScript, Vite, Tailwind CSS, Recharts
- **Infrastructure:** Docker Compose (PostgreSQL, Redis and pgAdmin)
- **External integrations:** Steam API, Skinport API, CSGO-API

## Architecture

```mermaid
flowchart LR
    UI[React frontend] --> API[FastAPI]
    API --> DB[(PostgreSQL)]
    API --> Steam[Steam API / OpenID]
    Beat[Celery Beat] --> Redis[(Redis broker)]
    Redis --> Worker[Celery worker]
    Worker --> Skinport[Skinport API]
    Worker --> DB
```

## Getting started

**Prerequisites:** Python 3.13, Poetry, Node.js 22.12+ with npm, Docker with Compose, and a Steam Web API key for Steam login and inventory features.

### 1. Configure the backend

From the repository root, enter `be/` and create a `.env` file with the following local development settings. Replace the placeholders with your own values. Keep `.env` out of version control.

```dotenv
POSTGRES_USER=cs2
POSTGRES_PASSWORD=local_dev_password
POSTGRES_SERVER=localhost
POSTGRES_PORT=5432
POSTGRES_DB=cs2skintracker
REDIS_HOST=localhost
REDIS_PORT=6379
PGADMIN_DEFAULT_EMAIL=admin@example.com
PGADMIN_DEFAULT_PASSWORD=local_admin_password
PGADMIN_PORT=5050
STEAM_API_KEY=your_steam_api_key
JWT_SECRET_KEY=replace_with_a_random_secret
JWT_ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=60
FRONTEND_PORT=5173
BACKEND_PORT=8000
```

### 2. Start infrastructure and initialize the database

Run from `be/`:

```bash
docker compose up -d
poetry install --no-root
poetry run alembic upgrade head
poetry run python -m app.scripts.scripts
poetry run python test_prices.py
```

Wait until PostgreSQL is ready before running migrations. The seed script loads game metadata from the bundled VDF files and CSGO-API. The last command imports the initial market prices from Skinport.

### 3. Start the API and background tasks

Run each command in a separate terminal, from `be/`:

```bash
poetry run uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

```bash
poetry run celery -A app.celery_worker:celery_app worker --loglevel=info --pool=solo
```

```bash
poetry run celery -A app.celery_worker:celery_app beat --loglevel=info
```

### 4. Start the frontend

From the repository root, in another terminal:

```bash
cd fe
npm ci
npm run dev
```

Open [http://localhost:5173](http://localhost:5173). Interactive API documentation is available at [http://localhost:8000/docs](http://localhost:8000/docs).

Historical price changes become available as price snapshots accumulate. Steam inventory synchronization requires a public inventory; external APIs must be reachable for data collection. This setup is intended for local development.

## License

MIT — see [LICENSE](LICENSE).
