#  Welcome to AI-model-quality-analyzer

**AI-model-quality-analyzer** is a production-style ML observability and reliability system designed to detect data drift, enforce data contracts, and trigger deterministic remediation actions.

It moves beyond passive monitoring by implementing explicit circuit-breaker logic for failure modes such as target drift and fairness violations.

This Wiki serves as the single source of truth for the system’s architecture, operational workflows, and governance decisions.

##  Documentation Structure

###  Architecture & Design
*   **[[System Architecture]]** - High-level design, components, and data flow.
*   **[[Core Logic: The Drift Engine]]** - The math behind the metrics (KS-Tests, P-Values).
*   **[[Safety: Circuit Breakers]]** - How our "Kill Switch" and remediation logic works.

###  Governance & Compliance
*   **[[Governance: Data Contracts]]** - Schema validation and ingestion gates.
*   **[[Ethics: Fairness Auditor]]** - Bias detection and the 4/5ths rule.

###  Developer Guide
*   **[[Getting Started]]** - Local setup, Docker deployment, and testing.
*   **[[API Reference]]** - Endpoints, SQL Analyst Mode, and payload examples.

###  Operations
*   **[[Operational Runbook]]** - Incident response SOPs (P0/P1 alerts).
*   **[[Financial Risk Calculation]]** - How we quantify the cost of model failure.

###  Future
*   **[[Roadmap & RFCs]]** - Upcoming features and strategic direction.