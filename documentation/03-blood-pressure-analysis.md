# 3. Blood-Pressure Analysis: Isolation Forest, Pickle Artifacts, and Fuzzy Rules

## Analysis at a glance

When `POST /readings/` receives a reading, `app/api/routes/readings.py` saves it in the database session and calls `evaluate_reading_for_alerts()` in `app/services/alert_service.py`. The service loads up to five recent readings for that patient and invokes two separate analysis paths:

- **Anomaly detection:** engineered features go into a trained Isolation Forest and explicit spike/trend rules.
- **BP severity classification:** `classify_bp()` applies threshold/rule logic and returns a label plus membership scores.

The alert service combines these outputs, builds explanatory text, updates reading fields, and may create an alert and attempt notification delivery.

```mermaid
flowchart LR
    R["New BP reading"] --> H["Load up to 5 previous readings"]
    H --> F["Engineer features"]
    F --> IF["Isolation Forest"]
    F --> Spike["Explicit spike rules"]
    R --> BP["BP severity rules"]
    IF --> Combine["Alert service combines results"]
    Spike --> Combine
    BP --> Combine
    Combine --> Explain["Build explanation text"]
    Explain --> Save["Store analysis on reading"]
    Combine -->|threshold met| Alert["Create alert"]
    Alert --> Notify["Attempt configured notification"]
```

## Isolation Forest explained simply

Isolation Forest is an **unsupervised anomaly-detection algorithm**. It learns patterns from example data without requiring every example to be labelled as “normal” or “abnormal.” The intuition is that unusual points can often be separated from other points using fewer random splits.

In this code:

- The model receives a feature vector after scaling.
- `model.predict(...) == -1` means the model flags the row as an anomaly; `1` means normal.
- `model.decision_function(...)` supplies a score. The source comments say more negative means more anomalous.
- A model flag is not a diagnosis and is not, on its own, proof that a reading is dangerous.

The service adds explicit trend/spike checks because an unusual value detector and a changing trend are different things. The alert service also applies a further condition before setting the effective anomaly state: explicit spike flags count; an Isolation Forest-only flag is retained as effective when BP severity is `stage2` or `stage3`.

## Features sent to the model

`app/ml/features.py` calculates these values using the current reading and recent history:

| Feature | Meaning in code |
|---|---|
| `systolic` | Current systolic reading |
| `diastolic` | Current diastolic reading |
| `pulse_pressure` | Systolic minus diastolic |
| `map` | Diastolic plus one third of pulse pressure |
| `rolling_mean_5` | Mean of available recent systolic values, up to five |
| `rolling_std_5` | Standard deviation of those recent systolic values |
| `delta_1` | Current systolic minus newest historical systolic, when available |
| `delta_3` | Current systolic minus the value three positions back, when available |

If fewer than five history rows exist, the feature function marks a cold start. The detector skips its spike-rule checks in cold start and adds a note that historical context is limited. The `cold_start` marker is not itself included in the feature vector supplied to the model.

Feature names and order matter. The runtime loads `feature_names.pkl` and builds the input vector in that exact order. Changing feature logic/order without retraining and regenerating compatible artifacts can make predictions invalid or break inference.

## What is a `.pkl` file?

`.pkl` is a common extension for a Python **pickle** file. Pickle serializes Python objects into a binary file so Python can load them again later. It is not a source-code file, a readable report, or the live database.

The current anomaly module loads these files at import time:

| Artifact | Current role |
|---|---|
| `ml/models/isolation_forest.pkl` | Trained Isolation Forest object |
| `ml/models/bp_scaler.pkl` | Feature scaler applied before prediction |
| `ml/models/feature_names.pkl` | Feature names and expected input order |

**Security warning:** pickle loading can execute code. Load only artifacts from a trusted source; do not treat an unknown pickle as a harmless data file.

**Reproducibility:** To explain or reproduce these artifacts, document the training script, dataset provenance, feature schema/order, library versions, training date, and evaluation results. The presence of model files alone does not demonstrate accuracy. Confirm the exact checked-in training script and data before attempting to regenerate them.

## Explicit spike/trend checks

The current `app/ml/anomaly.py` has hand-written rules in addition to the model:

- `delta_1 >= 20` → sudden systolic rise flag.
- `delta_1 <= -25` → sudden systolic drop flag.
- `delta_3 >= 40` → progressive rise flag.
- `rolling_std_5 >= 15` → unstable pattern flag.

These are code thresholds, not medical recommendations. The source skips these checks during cold start because there may not be enough history to calculate reliable changes.

## Fuzzy logic / rule-based classification

“Fuzzy logic” is a family of techniques for representing gradual membership in categories instead of treating every boundary as perfectly sharp. RenalWatch’s `app/ml/rules.py` returns a severity label and a `membership` map. The implementation is a compact rule/threshold classifier with interpolated membership scores in some ranges; it is separate from the trained Isolation Forest and does not load a model file.

The current labels in code are `normal`, `elevated`, `stage1`, `stage2`, and `stage3`. Current code sets `stage3` when systolic is at least 180 **or** diastolic is at least 110. It uses additional systolic/diastolic thresholds for other labels.

**Existing-document mismatch:** the older architecture file uses different terminology and thresholds (including “crisis”). The source code is the reference for current implementation, but the team should agree on intended rules and obtain appropriate clinical review before using or describing these thresholds as clinically valid.

## Explanations, alerts, and limitations

`app/ml/explain.py` creates summary, doctor-facing, and patient-facing text from anomaly and rule outputs. These are templates and rule-based explanations; they do not prove clinical validity or explain a model in the formal ML explainability sense.

Before real-world use, qualified reviewers should assess the training data, thresholds, missing-history behavior, false positives/negatives, presentation wording, privacy safeguards, and how users could misinterpret the output. RenalWatch is a prototype, not a diagnostic or treatment system.