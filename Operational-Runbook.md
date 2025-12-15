#  Operational Runbook

This guide outlines the Standard Operating Procedures (SOP) for on-call engineers responding to AI-model-quality-analyzer alerts.

## Severity Levels

| Severity | Alert Type | SLA |
| :--- | :--- | :--- |
| **P0 (Critical)** | Target Drift / Rollback | 15 Minutes |
| **P1 (High)** | Fairness Violation | 4 Hours |
| **P2 (Medium)** | Data Contract Failure | 24 Hours |

## Incident Response Guides

###  P0: Emergency Rollback Triggered
**Symptoms:** Dashboard shows Neon Red "EMERGENCY ROLLBACK".
**Investigation:**
1.  Check `Target Drift` score. Is it > 0.1?
2.  Run SQL: `SELECT class, count(*) FROM current_table GROUP BY class` to verify label shift.
3.  **Action:** Verify Load Balancer has reverted to `v-last-stable`. Do NOT re-deploy current model.

###  P1: Bias Detected
**Symptoms:** Dashboard shows "BIAS DETECTED".
**Investigation:**
1.  Check logs for the specific group (e.g., `Race: Black` vs `White`).
2.  **Action:** Contact Data Science. This requires re-sampling training data (e.g., SMOTE) or re-weighting the loss function.

###  P2: Data Contract Violation
**Symptoms:** API returns 400 Errors. Dashboard stuck in loading.
**Investigation:**
1.  Check API logs for specific row errors.
2.  **Action:** Reject the data batch. Contact Data Engineering to fix the upstream ETL pipeline.