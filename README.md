# smd-app

Personal finance ledger: balances, spending and monthly reports, stored in a SQLite database, from the command line, a web API or a web dashboard.

## Run it

`uv run ledger import` (loads `data/transactions.csv`)

`uv run ledger balance`

`uv run ledger spending`

`uv run ledger months`

`uv run ledger add checking -12.50 food "Lunch"`

## Web API

`uv run fastapi dev src/ledger/api.py`, then open http://127.0.0.1:8000/docs

## Dashboard

With the API running: `python3 -m http.server 5500 --directory frontend`, then open http://localhost:5500

## Docker

Copy `.env.example` to `.env` and choose a password, then `docker compose up --build`: the dashboard at http://localhost:8080, the API at http://localhost:8000, PostgreSQL in the volume `pgdata`.

Load the CSV: `DATABASE_URL=postgresql://ledger:<password>@localhost:5432/ledger uv run ledger import`

## Tests

`uv run pytest`

`uv run ruff check`

## Roadmap

- ~~Monthly report of income and spending~~
- ~~A database instead of a CSV file~~
- ~~A web API~~
- ~~A dashboard~~

## Author
Ritesh Persaud
