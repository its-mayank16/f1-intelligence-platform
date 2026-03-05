# F1 Intelligence Platform 🏎️

An end-to-end data engineering platform built on 70+ years 
of F1 data. Combines modern data engineering tools with 
agentic AI to analyse race strategy, compare drivers across 
eras, and predict race outcomes.

## Tech Stack

| Tool | Purpose |
|------|---------|
| Python | Data ingestion scripts, API calls |
| PySpark | Large-scale data processing and transformation |
| Databricks | Platform for running PySpark jobs |
| Delta Lake | Medallion storage layer (Bronze→Silver→Gold) |
| BigQuery | Cloud data warehouse for analytics |
| dbt | Analytics transformations on BigQuery |
| Airflow | Pipeline orchestration and scheduling |
| Streamlit | Interactive analytics dashboard |
| Vertex AI | Agentic AI analyst chatbot |
| GitHub Actions | CI/CD, automated testing and deployment |

## Architecture
```
Data Sources  →  Ingestion  →  PySpark (Databricks)
     ↓                ↓              ↓
Ergast API       GCS Storage    Delta Lake
Kaggle F1                      Bronze→Silver→Gold
Weather API                         ↓
                              BigQuery
                                   ↓
                                  dbt
                                   ↓
                Airflow orchestrates steps above
                                   ↓
                    Streamlit Dashboard + Vertex AI
```

## Project Structure
```
ingestion/       # Python scripts to fetch F1 data
transforms/      # PySpark jobs, Medallion layers
warehouse/       # BigQuery schemas, table definitions
dbt/             # dbt models, tests, documentation
orchestration/   # Airflow DAGs
dashboard/       # Streamlit app
ai/              # Vertex AI agentic analyst
tests/           # Automated tests across all components
```

## Setup

1. Clone the repository
```bash
   git clone https://github.com/its-mayank16/f1-intelligence-platform.git
   cd f1-intelligence-platform
```

2. Create and activate virtual environment
```bash
   py -3.11 -m venv venv
   venv\Scripts\Activate.ps1
```

3. Install dependencies
```bash
   pip install -r requirements.txt
```

## Status
🚧 Under active development
```

---