# Roadmap & Request for Comments (RFCs)

This page tracks the strategic direction of AI-model-quality-analyzer.

## Q3 2025 Goals
*   [ ] **Prometheus Integration:** Expose drift metrics via `/metrics` endpoint for Grafana dashboards.
*   [ ] **Slack/PagerDuty Webhooks:** Real-time alerting integration.

## RFC-001: LLM Hallucination Detection
**Status:** *Draft*
**Proposal:** Add a new engine `LLMEngine` to support NLP datasets.
**Metrics:**
*   Embeddings Drift (Cosine Similarity)
*   Toxicity Detection (HuggingFace Integration)
*   PII Leakage Scanning

## RFC-002: Distributed State (Postgres)
**Status:** *Proposed*
**Proposal:** Migrate from SQLite to PostgreSQL to support multi-replica Kubernetes deployments.