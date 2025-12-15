**Title:** `Governance: Data Contracts`


# 🛡️ Governance: Data Contracts

Data quality is the most common cause of model failure. ModelGuard enforces **Schema-on-Write** principles at the ingestion API level.

## The Contract (`schemas.py`)

We use `Pydantic` to define a strict contract. Any data batch violating this contract is rejected immediately.

### Validation Rules
| Field | Type | Constraint | Reason |
| :--- | :--- | :--- | :--- |
| `age` | int | `17 <= age <= 100` | Labor laws / Data sanity |
| `capital-gain` | int | `>= 0` | Negative gain is impossible (use capital-loss) |
| `education-num` | int | `1 <= n <= 16` | Fixed education levels |
| `class` | str | `['<=50K', '>50K']` | Binary classification constraints |

## Error Handling

If a batch contains bad data, the API returns a **400 Bad Request** with a detailed error report:

```json
{
  "status": "DATA CONTRACT VIOLATION",
  "errors": [
    "Row 42 - Field 'age': value is -5 (must be >= 17)",
    "Row 105 - Field 'class': value 'Maybe' is not allowed"
  ]
}
```

## Operational Impact: 

This prevents "Silent Failures" where a model runs successfully but outputs garbage predictions.