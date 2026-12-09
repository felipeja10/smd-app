# smd-app
smd-app is a Python command-line tool for tracking account balances and spending from a CSV transaction ledger. It uses decimal arithmetic for money and provides three reports:
- ledger balance shows the total balance for each account.
- ledger spending groups expenses by category and excludes transfers.
- ledger months shows the net change for each month in chronological order, including transfers.
From the project directory, run a report with uv:
- uv run ledger balance
- uv run ledger spending
- uv run ledger months

By default, the app reads data/transactions.csv. To use a different file, pass its path after the command:
- uv run ledger months path/to/transactions.csv

The CSV must have date, account, description, category, and amount columns. Use YYYY-MM-DD for dates, positive amounts for money coming in, and negative amounts for money going out. Label transfers with the category transfer.

## Run with Docker

The API, a PostgreSQL database and the web page run together with Docker Compose.

1. Copy the example settings and choose your own database password in `.env`, using only letters and digits. `.env` is never committed.

   ```bash
   cp .env.example .env
   ```

2. Build and start the application:

   ```bash
   docker compose up --build
   ```

   - Web page: http://localhost:8080
   - API: http://localhost:8000/api (interactive docs at http://localhost:8000/docs)

3. Load the CSV file into the database from another terminal, with the password from `.env` (run it once: each import adds the transactions again):

   ```bash
   DATABASE_URL=postgresql://ledger:yourpassword@localhost:5432/ledger uv run ledger import
   ```

To stop the application and delete its containers, run `docker compose down`. The data is kept in the `pgdata` volume; `docker compose down -v` also deletes it.
