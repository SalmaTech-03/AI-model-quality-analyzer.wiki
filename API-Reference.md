#  API Reference

AI-model-quality-analyzer exposes a RESTful API via FastAPI.

## Base URL
`http://localhost:8000/api`

## Endpoints

### 1. Ingest & Analyze
`POST /analyze`
Uploads reference and current datasets for drift analysis.

*   **Headers:** `Content-Type: multipart/form-data`
*   **Body:** `reference_file` (CSV), `current_file` (CSV)
*   **Response:** JSON containing Drift Metrics, Html Report, and Decisions.

### 2. SQL Analyst Mode
`POST /sql`
Executes raw SQL queries against the in-memory dataset.

*   **Headers:** `Content-Type: application/json`
*   **Body:**
    ```json
    {
      "query": "SELECT occupation, count(*) FROM current_table GROUP BY occupation"
    }
    ```

### 3. Fetch History
`GET /history`
Returns the audit log of previous runs for time-series visualization.

### 4. SQL Presets
`GET /sql/presets`
Returns pre-canned, optimized SQL queries for common business questions.