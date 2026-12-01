# RetailPulse

RetailPulse is a full-stack retail analytics project built on the public Olist e-commerce dataset. It flags unusual monthly revenue changes, lets you investigate which product categories contributed to a month-over-month shift, and suggests follow-up actions.

## Dashboard

![RetailPulse analytics dashboard](docs/images/dashboard.png)

## Current capabilities

- Load and clean Olist order, product, customer, payment, review, and delivery data with a Python ETL pipeline.
- Track monthly revenue, order volume, product category performance, repeat customers, and delivery performance.
- Detect unusual revenue changes and click a flagged month to compare category revenue against the previous month.
- Forecast monthly revenue with Holt's trend method and backtest moving-average, linear-trend, and Holt models.
- Generate rule-based recommendations from revenue, forecasting, delivery, and customer metrics.

Category comparisons show which categories contributed to a revenue change. They describe observed changes in the data and do not establish causality.

## Architecture

```text
Olist CSVs → Python ETL → PostgreSQL tables and SQL views
                        → FastAPI analytics endpoints → Next.js dashboard
```

The pipeline uses pandas and SQLAlchemy. The dashboard uses Next.js, TypeScript, Recharts, and Tailwind CSS.

## Run locally

You'll need Git, Python 3.12 or newer, Node.js 22 or newer with npm, and a running PostgreSQL instance with the `psql` client. These examples use a macOS or Linux shell.

### 1. Install the backend dependencies

```bash
git clone https://github.com/Dhairyaa442/RetailPulse.git
cd RetailPulse
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
cp .env.example .env
```

Edit `.env` and set `DATABASE_URL` to your local PostgreSQL connection string. Use the `postgresql+psycopg2://` prefix for SQLAlchemy. Create an empty database named `retailpulse` owned by the PostgreSQL role in your connection string.

### 2. Load the Olist data

Download the [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce). Extract the CSVs directly into `data/raw/`, keeping the original filenames. The raw files are excluded from Git.

In the commands below, replace `YOUR_POSTGRES_USER` with your PostgreSQL role. Use the same host, port, and database as in `.env`.

```bash
psql -h localhost -U YOUR_POSTGRES_USER -d retailpulse -v ON_ERROR_STOP=1 -f sql/001_create_schema.sql
python pipelines/load_data.py
psql -h localhost -U YOUR_POSTGRES_USER -d retailpulse -v ON_ERROR_STOP=1 -f sql/003_analytics_views.sql
```

### 3. Start the API and dashboard

From the repository root with the virtual environment active:

```bash
python -m uvicorn app.main:app --reload
```

In a second terminal, from the repository root:

```bash
cd dashboard
npm ci
npm run dev
```

Open the [dashboard](http://localhost:3000) and the [interactive API docs](http://127.0.0.1:8000/docs). The dashboard expects the API at `http://127.0.0.1:8000`.

## API

| GET endpoint | Returns |
| --- | --- |
| `/health` | API health status |
| `/api/analytics/revenue` | Monthly revenue, orders, and growth |
| `/api/analytics/categories` | Category-level sales and revenue |
| `/api/analytics/customers` | Customer counts and repeat-customer rate |
| `/api/analytics/delivery` | Delivery performance and review metrics |
| `/api/analytics/anomalies` | Flagged revenue months |
| `/api/analytics/root-cause?month=YYYY-MM` | Category contribution analysis for a selected month |
| `/api/analytics/forecast?periods=3` | Monthly revenue forecast |
| `/api/analytics/forecast/backtest` | Moving-average backtest |
| `/api/analytics/forecast/backtest/linear` | Linear-trend backtest |
| `/api/analytics/forecast/backtest/holt` | Holt trend backtest |
| `/api/analytics/recommendations` | Rule-based recommendations |

## Project structure

| Path | Contents |
| --- | --- |
| `app/` | FastAPI routes and analytics services |
| `dashboard/` | Next.js dashboard |
| `pipelines/` | Data loading and profiling scripts |
| `sql/` | Database schema, exploratory queries, and analytics views |
| `docs/images/` | Dashboard screenshot |
