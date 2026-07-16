# DE Pulse - Level 2

DE Pulse Level 2 is a data engineering pipeline that extracts job listing data from the Adzuna API, saves the raw JSON responses to disk as a backup, and loads the data into a PostgreSQL database. It builds upon Level 1 by introducing persistent relational storage using PostgreSQL, establishing a fundamental Extract and Load (EL) workflow.

## Project Structure

- `main.py`: The main entry point for the pipeline. Orchestrates the extraction, local backup, and database loading processes.
- `config.py`: Centralized configuration variables, including API credentials, search parameters, and database connection details.
- `scrapers/`: Contains the extraction logic, specifically `adzuna_scraper.py` which interacts with the Adzuna Job API.
- `db/`: Database interaction components, including data loading logic (`loader.py`) and schema definitions (`schema.sql`).
- `utils/`: Reusable utility functions, such as `io_utils.py` for saving raw JSON files to disk.
- `raw_data/`: The destination folder where raw JSON responses are saved.
- `requirements.txt`: Python dependencies required to run the pipeline.

## Prerequisites

- Python 3.8+
- PostgreSQL Server
- Adzuna API credentials (App ID and App Key)

## Setup

1. **Install Dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

2. **Database Configuration:**
   Ensure PostgreSQL is running. By default, the application connects to a local database named `de_pulse` with user `postgres` and password `password`. You can override these settings via environment variables:
   - `DB_HOST` (default: localhost)
   - `DB_PORT` (default: 5432)
   - `DB_NAME` (default: de_pulse)
   - `DB_USER` (default: postgres)
   - `DB_PASSWORD` (default: password)
   
   Initialize the required database tables by executing the `schema.sql` file in your PostgreSQL environment:
   ```bash
   psql -U postgres -d de_pulse -f db/schema.sql
   ```

3. **API Configuration:**
   Set the following environment variables with your Adzuna credentials:
   - `ADZUNA_APP_ID`
   - `ADZUNA_APP_KEY`

## Usage

Run the data engineering pipeline using the following command:

```bash
python main.py
```

### Pipeline Execution Steps:
1. **Extract:** Scrapes Data Engineer job postings from Adzuna (limited to a configurable number of pages).
2. **Backup:** Saves the raw, unprocessed JSON output to the `raw_data/` directory for auditing and backup purposes.
3. **Load:** Inserts the job records into the PostgreSQL database, logging insertions and skipping any duplicates based on unique identifiers.
