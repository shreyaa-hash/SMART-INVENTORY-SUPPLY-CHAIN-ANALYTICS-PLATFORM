# Smart Inventory & Supply Chain Analytics Platform

<p align="center"><strong>🧪 Local Project — no public demo currently configured</strong> &nbsp;•&nbsp; <a href="https://github.com/shreyaa-hash/SMART-INVENTORY-SUPPLY-CHAIN-ANALYTICS-PLATFORM"><strong>💻 Source Code</strong></a></p>

A full-stack retail analytics platform combining transaction analysis, inventory modelling, demand forecasting, and operational recommendations. It uses observed sales transactions from the UCI Online Retail II dataset alongside clearly labelled synthetic operational data.

## Live Demo

A public live-demo URL is not currently configured for this repository. The included Render Blueprint can be used to create a deployment; see the deployment notes below.

> **Data note:** The source dataset does not contain real warehouse stock, suppliers, purchase costs, or delivery events. Those operational attributes are generated as synthetic demonstration data. They must not be interpreted as actual retailer records.

## Features
- Ingest, clean, and validate retail transaction data.
- Store products, orders, inventory, suppliers, warehouses, and delivery data in relational tables.
- Calculate sales, inventory, stock coverage, ABC/XYZ, and related metrics.
- Compare demand-forecasting approaches using a chronological holdout.
- Generate restock, future stock-risk, slow-moving-stock, and supplier-risk suggestions.
- Explore results through a React dashboard and FastAPI endpoints.
- Review data quality and the provenance of observed, derived, and synthetic fields.

## Tech Stack
- **Backend:** Python, FastAPI, SQLAlchemy
- **Data & ML:** Pandas, NumPy, SciPy, scikit-learn
- **Database:** SQLite for the public demo; MySQL / SQLite supported by the application
- **Frontend:** React, Vite, Recharts
- **Testing:** Pytest, HTTPX, Node test runner

## Public Demo Deployment

This repository includes a Render Blueprint at `render.yaml`. It deploys the React dashboard and FastAPI API as one web service and prepares the demo database from the public UCI dataset during the build.

[![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy?repo=https://github.com/shreyaa-hash/SMART-INVENTORY-SUPPLY-CHAIN-ANALYTICS-PLATFORM)

After deployment, the dashboard and API share the same origin. The API health endpoint is available at `/api/health`, and the interactive API documentation is at `/docs`.

The Render demo uses a SQLite database prepared during deployment. The service's filesystem is ephemeral, so changes made to the demo database at runtime are not durable across a rebuild or restart. This is a read-only analytics showcase, not a production inventory system.

## Run Locally

1. Clone the repository:
   ```bash
   git clone https://github.com/shreyaa-hash/SMART-INVENTORY-SUPPLY-CHAIN-ANALYTICS-PLATFORM.git
   cd SMART-INVENTORY-SUPPLY-CHAIN-ANALYTICS-PLATFORM
   ```
2. Create and activate a Python virtual environment.
3. Install backend dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Download and extract the source workbook, process it, and load the demo database:
   ```bash
   python scripts/download_dataset.py
   python -m src.data_processing.pipeline
   python -m src.database.load_data
   ```
5. Start the API:
   ```bash
   uvicorn backend.app.main:app --reload
   ```
6. In a second terminal, install and start the frontend:
   ```bash
   cd frontend
   npm ci
   npm run dev
   ```

For local frontend development, set `VITE_API_BASE_URL=http://localhost:8000` in `frontend/.env` if needed.

## Repository Guide
- `backend/` — FastAPI application and API endpoints.
- `frontend/` — React dashboard.
- `src/data_processing/` — source data cleaning and demo-data generation.
- `src/database/` — SQLAlchemy models, connection, and data loader.
- `src/analytics/` — business and inventory metrics.
- `src/forecasting/` — demand forecasting pipeline.
- `src/recommendations/` — inventory recommendation logic.
- `docs/` — API, data dictionary, metric assumptions, and model methodology.
- `tests/` — automated backend tests.

## Data Provenance

- **Observed:** cleaned retail transactions and recorded sales prices from UCI Online Retail II.
- **Derived:** sales aggregates, customer segments, and model outputs calculated from the transaction history.
- **Synthetic demonstration inputs:** estimated unit costs, inventory snapshots, inferred categories, warehouse assignments, suppliers, and supplier deliveries.

See [Business Metric Assumptions](docs/business_metrics.md), [Data Dictionary](docs/data_dictionary.md), and [Model Methodology](docs/model_methodology.md) for details.

---
Developed by **Shreya Gupta** · [GitHub](https://github.com/shreyaa-hash)
