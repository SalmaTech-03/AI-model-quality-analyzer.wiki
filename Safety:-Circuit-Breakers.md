**Title:** `Safety: Circuit Breakers`

# ⛔ Safety: Circuit Breakers & Remediation

A key differentiator of ModelGuard is its **Deterministic Decision Engine**. We do not rely on human operators to interpret charts during an incident.

## The Logic Gates

The system evaluates metrics in a specific priority order.

### 1. The Kill Switch (Target Drift)
*   **Condition:** `Target Drift > 0.1`
*   **Action:** **EMERGENCY ROLLBACK**
*   **Why:** If the distribution of labels changes significantly (e.g., fraud rate jumps from 1% to 15%), the model is conceptually invalid. No amount of retraining fits this immediately; we must roll back to a heuristic or previous stable state.

### 2. The Compliance Gate (Bias)
*   **Condition:** `Disparate Impact Ratio < 0.8`
*   **Action:** **BLOCK DEPLOYMENT**
*   **Why:** Legal risk. See [[Ethics: Fairness Auditor]].

### 3. The Quality Gate (Weighted Drift)
*   **Condition:** `Weighted Score > 65`
*   **Action:** **TRIGGER SHADOW MODE**
*   **Why:** The model is degrading. Route traffic to a "Shadow" canary model to compare performance safely.

### 4. The Cooldown State
*   **Condition:** `Last Trigger < 24 Hours`
*   **Action:** **SKIP**
*   **Why:** Prevents "Alert Fatigue" and automated retraining loops that waste compute resources.