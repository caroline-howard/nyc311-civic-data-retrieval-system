# Civic Data Retrieval System: NYC 311 SQL and MongoDB Search Evaluation

This portfolio project builds an end-to-end civic data retrieval workflow using New York City 311 public service request data. The system ingests records from the public NYC Open Data API, reduces the working dataset for feature generation, creates LLM-assisted structured fields from complaint narratives, and compares retrieval workflows across SQLite full-text search and MongoDB keyword querying. It demonstrates practical data engineering, relational and NoSQL search design, structured and unstructured data processing, and search evaluation using realistic public-sector records.

## Why NYC 311 Data

NYC 311 data is a strong retrieval testbed because it combines structured administrative fields, free-text resident complaint descriptions, timestamps, geographies, complaint categories, and agency metadata. The records are public, large enough to require thoughtful ingestion and reduction, and noisy enough to make search quality and feature normalization meaningful engineering problems.

## Workflow

```text
NYC Open Data API
  -> API ingestion and stratified sampling (~200,000 records)
  -> Working dataset reduction (~25,000 records)
  -> LLM-assisted complaint feature generation
  -> SQLite full-text search workflow
       -> SQL MATCH queries
       -> BM25 ranking
  -> MongoDB keyword retrieval workflow
       -> comparable complaint search queries
  -> Retrieval comparison across query themes
```

## Repository Structure

```text
.
├── README.md
├── requirements.txt
├── notebooks/
│   ├── 01_api_ingestion.ipynb
│   ├── 02_llm_feature_generation.ipynb
│   ├── 03_sqlite_full_text_search.ipynb
│   └── 04_mongodb_keyword_retrieval.ipynb
├── reports/
│   └── final_report.pdf
├── data/
│   └── README.md
└── docs/
    └── project_summary.md
```

## Notebooks

- `01_api_ingestion.ipynb`: Pulls approximately 200,000 NYC 311 records from the public API, applies stratified sampling logic, and prepares the working complaint dataset.
- `02_llm_feature_generation.ipynb`: Uses LLM-assisted processing to generate normalized complaint attributes from free-text descriptions, supporting more structured retrieval experiments.
- `03_sqlite_full_text_search.ipynb`: Implements a relational retrieval path using SQLite full-text search, SQL `MATCH` queries, and BM25 ranking.
- `04_mongodb_keyword_retrieval.ipynb`: Implements a NoSQL retrieval comparison path using MongoDB keyword queries over complaint records.

## Database And Search Methods

The SQLite workflow uses full-text search to evaluate complaint retrieval with SQL `MATCH` predicates and BM25 relevance ranking. This supports top-k retrieval over unstructured complaint text while preserving relational filtering options such as borough, complaint type, and date fields.

The MongoDB workflow provides a NoSQL comparison path for keyword-based retrieval. It supports flexible document-style querying over complaint records and gives a practical contrast to the relational SQLite search workflow.

Example query themes included residential disposal complaints, rodent complaints, and noise complaints in Queens.

## Dataset Scale

- Approximately 200,000 NYC 311 records were ingested from the public API.
- The working dataset was reduced to approximately 25,000 records for LLM-assisted feature generation and query testing.
- Raw and generated datasets are intentionally not committed to this repository.

## Skills Demonstrated

- Public API ingestion
- Python data processing
- pandas-based dataset preparation
- SQLite full-text search
- SQL `MATCH` querying
- BM25 relevance ranking
- MongoDB keyword retrieval
- Structured and unstructured data workflows
- LLM-assisted feature engineering
- Retrieval evaluation and comparison

## Running The Notebooks

1. Create and activate a Python environment.
2. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Launch Jupyter:

   ```bash
   jupyter notebook
   ```

4. Run the notebooks in order from `notebooks/01_api_ingestion.ipynb` through `notebooks/04_mongodb_keyword_retrieval.ipynb`.

The raw NYC 311 data is not committed. It can be regenerated from the public NYC Open Data API using the ingestion notebook. If a MongoDB Atlas connection is used, provide the connection string locally through an environment variable rather than committing credentials.

## Reports

- [Final report](reports/final_report.pdf)
