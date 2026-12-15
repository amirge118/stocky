# Stocky

A full-stack portfolio tracker: holdings, watchlists, price alerts, an earnings calendar and a market overview.

> **Status: offline and not maintained.** There is no hosted version. The API has **no authentication**: anyone who can
> reach it can read and change the data. Run it on localhost only, and add authentication before deploying it.
> AI stock analysis moved to [agentsForStocks](https://github.com/amirge118/agentsForStocks).

## Features

- **Portfolio:** positions, transactions, gain and loss, and a breakdown by sector.
- **Watchlists:** several ordered lists, with momentum signals.
- **Alerts:** price conditions with optional Telegram or WhatsApp notifications.
- **Market and stocks:** indices, top movers, price history and dividends from Yahoo Finance, plus an earnings calendar.

## Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js 16, React 19, TanStack Query, Recharts |
| Backend | FastAPI, SQLAlchemy 2 (async), Alembic |
| Data | PostgreSQL, Redis |
| Background jobs | Celery worker and beat |

## Run locally

See [Quick start](docs/setup/QUICK_START.md) and [Docker](docs/setup/DOCKER.md).

## License

[MIT](LICENSE)
