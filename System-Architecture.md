# 🏗️ System Architecture

ModelGuard follows an **Event-Driven, Modular Architecture** designed to decouple ingestion, analysis, and decision-making.

## High-Level Diagram

```mermaid
graph TD
    User[Client / Pipeline] -->|POST /analyze| API[FastAPI Ingestion Layer]
    API -->|Synchronous| Contract{Data Contract Gate}
    
    Contract -- Invalid Schema --> Reject[400 Bad Request]
    Contract -- Valid --> Engine[Drift Analysis Engine]
    
    subgraph Core Logic
        Engine --> Math[Statistical Calculator]
        Engine --> Ethics[Fairness Auditor]
        Engine --> Risk[Financial Risk Engine]
    end
    
    Core Logic --> Decision{Decision Matrix}
    
    Decision -->|Target Drift > 0.1| CB[Circuit Breaker: ROLLBACK]
    Decision -->|Bias Detected| Block[Deploy Blocked]
    Decision -->|Nominal| Pass[Green State]
    
    Decision --> State[SQLite State Store]
    State --> Dash[Dashboard UI]