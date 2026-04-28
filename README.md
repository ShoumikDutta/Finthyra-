# Finthyra

Finthyra is a financial data intelligence project that collects market and macroeconomic data, stores it in Supabase/PostgreSQL, validates data quality, and presents insights through a Streamlit dashboard.

The project focuses on building a reliable data pipeline for financial analysis, including data ingestion, validation, risk metrics, anomaly detection, and dashboard-based reporting.

---

# Project Members

- Shoumik Dutta
- Md Sayed Hossen
- Faisal Ahmed 

---

# Key Features

- Market data ingestion for selected stocks and ETFs
- Macroeconomic and volatility data collection
- Supabase/PostgreSQL database integration
- Data validation for missing values, duplicates, and inconsistencies
- Risk and performance metrics such as drawdown, volatility, Sharpe ratio, and Value at Risk (VaR)
- Streamlit dashboard for portfolio and market insights
- Automated daily pipeline using GitHub Actions
- Unit testing with pytest

---

# Tech Stack

- Python
- Streamlit
- Supabase / PostgreSQL
- Pandas
- yFinance
- scikit-learn
- XGBoost
- Prophet
- GitHub Actions
- pytest

---

# Project Structure

```text
finthyra/
├── src/
│   ├── ingestion/       # Data collection and validation
│   ├── processing/      # Feature engineering and risk calculations
│   ├── models/          # ML-based anomaly detection and forecasting
│   ├── ai_analyst/      # AI-generated financial commentary
│   └── dashboard/       # Streamlit dashboard
│
├── pipeline/            # Daily pipeline orchestration
├── scripts/             # Utility and backfill scripts
├── tests/               # Unit tests
├── db/migrations/       # Database schema and migrations
├── .github/workflows/   # GitHub Actions automation
└── requirements.txt
```
Why We Built This

We built Finthyra to strengthen our skills in data engineering, backend data handling, financial analytics, and dashboard development.

The project helped us practice working with real-world data pipelines, database-backed applications, data quality checks, and automated reporting workflows.

It combines technical implementation with business logic and data reliability, making it highly relevant for enterprise systems and analytics-focused roles.

Setup
Clone the Repository
git clone <repo-url>
cd finthyra
Create a Virtual Environment
python -m venv venv
Activate the Environment
Windows
venv\Scripts\activate
macOS / Linux
source venv/bin/activate
Install Dependencies
pip install -r requirements.txt
Create Environment File
cp .env.example .env

Add your Supabase credentials and API keys inside the .env file.

Run the Dashboard
streamlit run src/dashboard/app.py
Run the Pipeline Manually
python pipeline/daily_pipeline.py
Run Tests
pytest
Learning Outcomes

Through this project, we worked on:

Building structured data pipelines
Connecting Python applications with Supabase/PostgreSQL
Designing validation checks for financial data
Creating dashboard views using Streamlit
Automating workflows using GitHub Actions
Applying machine learning methods for anomaly detection and forecasting
Understanding how data quality impacts business decisions
Relevance

This project demonstrates strong skills in:

Backend data handling
Database logic and validation
CRUD workflows
Business process thinking
Data quality management
Automation and reporting
Enterprise system mindset

These are highly transferable skills for roles involving SAP, ERP systems, supply chain analytics, and business process optimization.
