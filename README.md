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

adrianbernalalejo

## Run it with Docker

First copy the settings file and put your own password in `.env`:

```bash
cp .env.example .env
```

Then start everything (API, PostgreSQL and the page):

```bash
docker compose up --build
```

The database starts empty, so load the CSV (with the password from your `.env`):

```bash
DATABASE_URL=postgresql+psycopg://ledger:<password>@localhost:5432/ledger uv run ledger import
```

The page is at http://localhost:8080 and the API at http://localhost:8000/api (docs at /docs).

`docker compose down` stops it and keeps the data. Add `-v` if you also want to delete it.