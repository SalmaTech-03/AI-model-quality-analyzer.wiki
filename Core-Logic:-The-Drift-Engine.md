
**Title:** `Core Logic: The Drift Engine`

```markdown
# 🧠 The Drift Engine

The `DriftAnalyzer` class (`app/core/drift_engine.py`) is the mathematical brain of the platform. It goes beyond simple mean comparisons to detect statistically significant shifts.

## Statistical Methods Used

### 1. Kolmogorov-Smirnov (KS) Test
*   **Used For:** Numerical Features (Age, Capital Gain).
*   **Purpose:** Determines if the two distributions differ significantly.
*   **Threshold:** We flag drift if the **P-Value < 0.05** (95% confidence interval).

### 2. Jensen-Shannon Divergence
*   **Used For:** Categorical Features.
*   **Purpose:** Measures the similarity between two probability distributions.
*   **Impact:** Used to calculate the weighted "Drift Share" score.

## The Weighted Scoring Algorithm

Not all features are equal. A drift in `ID` is noise; a drift in `Age` is critical.

```python
weighted_score = sum(feature_drift * feature_weight) / sum(weights)