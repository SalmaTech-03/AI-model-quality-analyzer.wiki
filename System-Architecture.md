The error is happening because **Mermaid does not allow spaces** in the ID name of a subgraph (e.g., `Core Logic`) when you try to draw an arrow from it.

To fix this, we need to:
1.  Give the subgraph a simple ID (`CoreLogic`).
2.  Add a label for the display text `["Core Logic"]`.
3.  Connect the specific nodes *inside* the logic block to the Decision Matrix (this renders much cleaner on GitHub).

**Copy and paste this corrected code block** into your Wiki page:

```markdown
# 🏗️ System Architecture

ModelGuard follows an **Event-Driven, Modular Architecture** designed to decouple ingestion, analysis, and decision-making.

## High-Level Diagram

```mermaid
graph TD
    User[Client / Pipeline] -->|POST /analyze| API[FastAPI Ingestion Layer]
    API -->|Synchronous| Contract{Data Contract Gate}
    
    Contract -- Invalid Schema --> Reject[400 Bad Request]
    Contract -- Valid --> Engine[Drift Analysis Engine]
    
    subgraph CoreLogic ["Core Logic"]
        Engine --> Math[Statistical Calculator]
        Engine --> Ethics[Fairness Auditor]
        Engine --> Risk[Financial Risk Engine]
    end
    
    %% Connections from Logic to Decision
    Risk --> Decision{Decision Matrix}
    Ethics --> Decision
    Math --> Decision
    
    Decision -->|Target Drift > 0.1| CB[Circuit Breaker: ROLLBACK]
    Decision -->|Bias Detected| Block[Deploy Blocked]
    Decision -->|Nominal| Pass[Green State]
    
    Decision --> State[SQLite State Store]
    State --> Dash[Dashboard UI]
```

## Component Breakdown

1.  **Ingestion Layer (FastAPI):** Handles high-throughput CSV uploads and enforces schema validation via Pydantic.
2.  **Analysis Engine:** The computational core. Uses `Evidently` for raw metrics and `SciPy` for statistical significance (P-Values).
3.  **State Store (SQLite):** A lightweight, file-based database used to persist audit logs, track model versions, and manage retraining cooldowns.
4.  **No-Build Frontend:** A Vanilla JS dashboard using Glassmorphism. chosen to eliminate build-step complexity (Webpack/Node) for easier on-prem deployment.
```