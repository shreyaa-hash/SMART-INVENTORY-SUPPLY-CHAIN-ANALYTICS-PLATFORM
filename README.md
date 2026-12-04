# Smart Inventory & Supply Chain Analytics Platform

A locally runnable analytics platform that combines retail transaction analysis, inventory modelling, demand forecasting, and operational recommendations. The project uses observed sales transactions alongside clearly labelled synthetic operational data to demonstrate an end-to-end inventory workflow.

> **Data note:** The public transaction source does not contain real warehouse stock, suppliers, purchase costs, or delivery events. Those operational attributes are generated as synthetic demonstration data. They must not be interpreted as actual retailer records.

## Features
- Ingest and validate retail transaction data.
- Clean source records and track data provenance.
- Store products, orders, inventory, suppliers, warehouses, and delivery data in relational tables.
- Calculate sales, inventory, stock coverage, ABC/XYZ, and related metrics.
- Compare demand-forecasting approaches using a chronological holdout.
- Generate restock, future stock-risk, slow-moving-stock, and supplier-risk suggestions.
- Explore results through a React dashboard and FastAPI endpoints.
- Include tests and documentation for metrics and assumptions.

## Tech Stack
- **Backend:** Python, FastAPI, SQLAlchemy
- **Data & ML:** Pandas, NumPy, SciPy, scikit-learn
- **Database:** MySQL / SQLite for local testing
- **Frontend:** React
- **Testing:** Pytest, HTTPX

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
4. Copy `.env.example` to `.env` and configure the database settings for your environment.
5. Follow the setup instructions in the `docs/` directory for database preparation and application startup.

The repository also includes a frontend with its own package manifest; install its dependencies from the `frontend/` directory before starting the UI.

## Repository Guide
- `backend/` — API and backend services.
- `frontend/` — dashboard interface.
- `data/` — raw, processed, and synthetic datasets.
- `models/` — forecasting/model artifacts.
- `sql/` — schema and database scripts.
- `docs/` — project and metric documentation.
- `tests/` — automated tests.

## Live Demo
No public deployment URL is configured. The project is documented as a local application.

---
Developed by **Shreya Gupta** · [GitHub](https://github.com/shreyaa-hash)
