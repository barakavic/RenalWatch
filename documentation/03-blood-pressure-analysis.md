# 3. Blood-Pressure Analysis

## Pipeline overview

When `POST /readings/` receives a blood-pressure measurement, `app/api/routes/readings.py` stages the record in the database session and calls `evaluate_reading_for_alerts()` in `app/services/alert_service.py`. The service loads up to five prior readings for the patient (ordered by `timestamp DESC, id DESC`) and runs two evaluation branches:

1. **Anomaly detection (`app/ml/anomaly.py`):** computes engineered features, runs a pre-trained Isolation Forest model, and evaluates explicit spike/trend rules.
2. **Severity classification (`app/ml/rules.py`):** computes a rule/fuzzy severity label and per-category membership scores.

`alert_service.py` combines both outputs to set the effective anomaly state, generate template-based explanations, update the `BPReading` record, create an `Alert` row when severity or spike conditions are met, and dispatch notifications.

```mermaid
flowchart LR
    R["New BP reading"] --> H["Load up to 5 prior readings"]
    H --> F["Engineer 8 features"]
    F --> IF["Isolation Forest (.pkl)"]
    F --> Spike["Explicit spike rules"]
    R --> BP["Rule/fuzzy severity classifier"]
    IF --> Combine["Alert service combines outputs"]
    Spike --> Combine
    BP --> Combine
    Combine --> Explain["Build explanations"]
    Explain --> Save["Update BPReading fields"]
    Combine -->|stage2, stage3, or severe spike| Alert["Create Alert and notify"]
```

## Feature engineering

`engineer_features()` in `app/ml/features.py` builds the feature dictionary from the incoming reading and recent systolic history:

| Feature | Definition |
|---|---|
| `systolic` | Current systolic value |
| `diastolic` | Current diastolic value |
| `pulse_pressure` | `systolic - diastolic` |
| `map` | Mean arterial pressure estimate: `diastolic + (pulse_pressure / 3)` |
| `rolling_mean_5` | Mean of up to 5 recent historical systolic readings (defaults to current `systolic` if history is empty) |
| `rolling_std_5` | Population standard deviation (`np.std`) of up to 5 recent systolic readings (`0.0` when fewer than 2 historical readings exist) |
| `delta_1` | `systolic - history_sys[0]` (`0.0` if no history) |
| `delta_3` | `systolic - history_sys[2]` (`0.0` if fewer than 3 prior readings) |

When `len(history) < 5`, `engineer_features()` sets `cold_start = True`. This flag is removed before constructing the model input vector; during cold start, spike-rule checks are skipped because deltas and rolling statistics have limited historical context.

At inference time, `run_isolation_forest()` constructs the feature vector in the exact column order stored in `ml/models/feature_names.pkl`, transforms it with `bp_scaler.pkl`, and runs `isolation_forest.pkl`.

## Isolation Forest and serialized artifacts

`app/ml/anomaly.py` loads three `joblib`-serialized `.pkl` artifacts from `ml/models/` at import time:

| Artifact | Purpose |
|---|---|
| `ml/models/isolation_forest.pkl` | Trained scikit-learn Isolation Forest model |
| `ml/models/bp_scaler.pkl` | Feature scaler applied before model inference |
| `ml/models/feature_names.pkl` | Ordered list of feature names expected by the scaler and model |

- `model.predict(X_scaled)[0] == -1` indicates an Isolation Forest anomaly (`1` indicates normal).
- `model.decision_function(X_scaled)[0]` returns the anomaly score (more negative values indicate stronger anomaly signals).

### Technical notes

- **Dependencies and artifacts:** `requirements.txt` pins `scikit-learn==1.6.1`. Because `ml/training/` currently contains no training scripts in the repository, modifying feature definitions or upgrading scikit-learn requires regenerating compatible `.pkl` artifacts.
- **Deserialization safety:** `joblib.load()` uses Python's pickle protocol, which can execute arbitrary code on load. Only load `.pkl` artifacts from trusted sources.

## Explicit spike and trend rules

When `cold_start` is `False`, `spike_detector()` in `app/ml/anomaly.py` checks four threshold rules:

| Condition | Flag | Meaning |
|---|---|---|
| `delta_1 >= 20` | `sudden_spike` | Single-reading systolic rise of at least 20 mmHg |
| `delta_1 <= -25` | `sudden_drop` | Single-reading systolic drop of at least 25 mmHg |
| `delta_3 >= 40` | `progressive_rise` | Systolic rise of at least 40 mmHg over 3 prior readings |
| `rolling_std_5 >= 15` | `unstable_bp` | Rolling 5-reading systolic standard deviation of at least 15 mmHg |

### Effective anomaly filtering

In `app/services/alert_service.py`, `detect()`'s raw Isolation Forest flag is gated by severity before persisting `BPReading.is_anomaly`:

```python
effective_is_anomaly = bool(spike_detected or (if_flagged and severe_bp))
```

where `severe_bp` is `True` when `classify_bp()` returns `stage2` or `stage3`. Milder readings (`normal`, `elevated`, `stage1`) are only marked anomalous when an explicit spike/trend rule triggers.

## Severity classification rules

`classify_bp()` in `app/ml/rules.py` assigns a severity label and membership scores in `[0.0, 1.0]` across five categories:

| Severity | Systolic / diastolic condition | Membership calculation |
|---|---|---|
| `stage3` | `systolic >= 180` or `diastolic >= 110` | `1.0` |
| `stage2` | Not `stage3`, and (`systolic >= 160` or `diastolic >= 100`) | `max(rising(sys, 160..180), rising(dia, 100..110), 0.6)` |
| `stage1` | Not higher, and (`140 <= systolic <= 159` or `90 <= diastolic <= 99`) | `max(rising(sys, 140..160), rising(dia, 90..100), 0.6)` |
| `elevated` | Not higher, and (`131 <= systolic <= 139` or `81 <= diastolic <= 89`) | `1.0` |
| `normal` | `systolic <= 130` and `diastolic <= 80` | `1.0` |

## Alert creation and explanations

`evaluate_reading_for_alerts()` creates an `Alert` record when any of the following conditions match (checked in priority order):

| Condition | `alert_type` | `severity` |
|---|---|---|
| `fuzzy_severity == "stage3"` or `systolic >= 180` or `diastolic >= 110` | `stage3` | `critical` |
| `is_anomaly == 1` and `fuzzy_severity in {"stage2", "stage3"}` | `spike` | `high` |
| `fuzzy_severity == "stage2"` or `systolic >= 160` or `diastolic >= 100` | `stage2` | `high` |

`build_explanations()` in `app/ml/explain.py` and the formatters in `app/nlp/formatter.py` assemble template-based text from the anomaly reasons, severity label, and membership scores:

- `summary` is stored on `BPReading.explanation`.
- `doctor_explanation` is stored on `Alert.explanation` and included in email alerts.
- `patient_explanation` and `dashboard_summary` are returned in the explanation dictionary.
