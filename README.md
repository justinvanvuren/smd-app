# smd-app

Personal finance ledger for the command line: balances, spending and monthly reports from a CSV file.

## Run it

    uv run ledger balance
    uv run ledger spending

## Roadmap

- Monthly report of income and spending
- A database instead of a CSV file
- A web API and a dashboard

## Author

justinvanvuren

## Run it with Docker

1. Copy the example settings and choose a password of your own:
   ```bash
   cp .env.example .env
   ```
   Then edit `.env` and change `POSTGRES_PASSWORD`.
2. Start the API, PostgreSQL and the web page:
   ```bash
   docker compose up --build
   ```
3. Load the transactions into the database (use your password from `.env`):
   ```bash
   DATABASE_URL=postgresql://ledger:<password>@localhost:5432/ledger uv run ledger import
   ```
4. Open the page at http://localhost:8080. The API is at http://localhost:8000/api and its docs at http://localhost:8000/docs.

Stop everything with `docker compose down`. The data is kept in the volume `pgdata`; `docker compose down -v` deletes it.