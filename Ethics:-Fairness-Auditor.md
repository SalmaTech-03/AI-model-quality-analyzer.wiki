#  Ethics: Fairness & Bias Auditing

AI-model-quality-analyzer incorporates **Algorithmic Fairness** checks directly into the CI/CD pipeline. We treat bias as a bug.

## Methodology

We utilize the **Disparate Impact Ratio (DIR)** metric, commonly used in financial and hiring regulations (US EEOC).

### Formula
$$ DIR = \frac{P(\text{Positive Outcome} | \text{Protected Group})}{P(\text{Positive Outcome} | \text{Reference Group})} $$

### The 4/5ths Rule
We strictly enforce the **80% Rule**.

*   **Pass:** DIR >= 0.80
*   **Fail:** DIR < 0.80

## Implementation

The `FairnessMonitor` class automatically scans specific columns:
*   `sex`
*   `race`

**Example Log Output:**
>  FAIRNESS AUDIT FAILED
> Protected Group [Female]: Disparity 0.35 (Target > 0.8)

**Action:** The dashboard turns the "Business Score" to **BIAS DETECTED** (Red), and the deployment pipeline is halted.