**Title:** `Getting Started`

# ⚡ Getting Started Guide

## Prerequisites
*   **Python:** 3.10 or higher
*   **Docker:** 20.10+ (Optional for containerized run)
*   **Make:** (Optional for convenience commands)

## Local Development Setup

1.  **Clone the Repository**
    ```bash
    git clone https://github.com/SalmaTech-03/Ai-model-quality-analyzer.git
    cd Ai-model-quality-analyzer
    ```

2.  **Environment Setup**
    ```bash
    python -m venv venv
    source venv/bin/activate  # Windows: venv\Scripts\activate
    pip install -r requirements.txt
    ```

3.  **Data Hydration**
    Download the sample datasets (Adult Census & California Housing):
    ```bash
    python scripts/download_data.py
    ```

4.  **Launch Server**
    ```bash
    uvicorn app.main:app --reload
    ```
    Access the Dashboard at: `http://localhost:8000`

## Docker Deployment (Production)

We use a multi-stage Dockerfile to minimize image size.

```bash
# Build and Run in detached mode
docker-compose up -d --build

# View Logs
docker-compose logs -f
Running the Test Suite
We enforce strict quality control via Pytest.
code
Bash
# Runs Smoke Tests, Unit Tests, and Data Contract validation
pytest