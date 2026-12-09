# 1. Project Overview and Architecture

## Overview

RenalWatch is a prototype remote-monitoring platform for chronic kidney disease (CKD) care. It brings together:

- **Wearable and manual blood-pressure (BP) ingestion** via an Android Debug Bridge (ADB) worker and a REST API.
- **Automated reading evaluation** combining engineered time-series features, an Isolation Forest model, spike/trend rules, and threshold-based severity classification.
- **Alerting and scheduled reminders** delivered over SMS, WhatsApp, and email.
- **A symptom check-in chatbot** that records patient-reported fatigue, pain, swelling, and nausea through an LLM-backed flow or a rule-based fallback.
- **A web dashboard** for reviewing patient status, BP trends, alerts, symptom logs, and reminder schedules.

> **Prototype notice:** RenalWatch does not diagnose medical conditions. Its classifications, anomaly flags, alerts, and generated summaries are experimental software outputs and must not be used as medical advice or to guide clinical care.

## Repository map

| Path | Role |
|---|---|
| `app/` | FastAPI application, SQLAlchemy models, Pydantic schemas, routes, services, ML pipeline, NLP chatbot engine, and provider integrations |
| `frontend/` | React + Vite + Tailwind CSS web dashboard |
| `workers/` | Standalone background loops: `adb_worker.py` (wearable DB polling) and `scheduler.py` (reminder seeding and dispatch) |
| `ml/models/` | Pre-trained serialized artifacts (`isolation_forest.pkl`, `bp_scaler.pkl`, `feature_names.pkl`) |
| `ml/training/` | Reserved for model training code (currently contains no training scripts in the repository) |
| `alembic/` | Alembic database migration environment and initial schema revision |
| `scripts/` | Utility scripts (`email_relay.py` for host SMTP relaying and `fitpro_sync.py` for standalone ADB pulling) |
| `docker-compose.yml` | Local container definitions for PostgreSQL, API, email relay, ngrok, and optional workers |
| `requirements.txt` | Python package dependencies |
| `documentation/` | Modular technical docs and [RenalWatch_Architecture.md](RenalWatch_Architecture.md) |

## Architecture layers

```mermaid
flowchart TB
    subgraph Inputs["1. Data sources"]
        Watch["ZFit / fitPro smartwatch"]
        Phone["Android phone + fitPro app"]
        Manual["API clients / manual readings"]
        Patient["Patient SMS / WhatsApp messages"]
    end
    subgraph Ingestion["2. Ingestion"]
        ADB["ADB worker"]
        ReadingAPI["FastAPI POST /readings/"]
        Webhook["FastAPI POST /chatbot/webhook"]
    end
    subgraph Logic["3. Application and analysis"]
        Features["Feature engineering"]
        IF["Isolation Forest + spike rules"]
        BP["Severity classification rules"]
        Chat["Chatbot service + OpenRouter client"]
        Alert["Alert and notification services"]
        Scheduler["Reminder scheduler worker"]
    end
    subgraph Storage["4. Persistence and artifacts"]
        SQLite[("fitPro SQLite DB")]
        Postgres[("PostgreSQL")]
        Artifacts["Serialized ML artifacts (.pkl)"]
    end
    subgraph Output["5. Outputs"]
        UI["React dashboard"]
        Messages["SMS / WhatsApp / Email"]
    end
    Watch --> Phone --> SQLite --> ADB --> ReadingAPI
    Manual --> ReadingAPI
    ReadingAPI --> Features --> IF
    ReadingAPI --> BP
    IF --> Alert
    BP --> Alert
    ReadingAPI --> Postgres
    Alert --> Postgres
    Alert --> Messages
    Artifacts --> IF
    Postgres --> UI
    Postgres --> Scheduler --> Messages
    Patient --> Webhook --> Chat --> Postgres
    Chat --> Messages
```

### Layer responsibilities

1. **Data sources:** Wearable measurements sync from the watch to the Android companion app (`fitPro`), which writes them to a local SQLite database. Readings can also be posted directly to the API, while patient check-ins arrive via messaging webhooks.
2. **Ingestion:** `workers/adb_worker.py` pulls the companion SQLite database via ADB and posts new BP rows to `POST /readings/`. `POST /chatbot/webhook` accepts form-encoded webhook payloads from messaging providers.
3. **Application and analysis:** Backend services persist records, compute reading features and anomaly/severity outputs, evaluate alert rules, manage chatbot sessions, and seed/dispatch scheduled reminders.
4. **Persistence and artifacts:** PostgreSQL stores `patients`, `bp_readings`, `alerts`, `symptom_logs`, and `reminders`. The phone's `fitPro` SQLite file serves solely as an upstream wearable input source, and `ml/models/*.pkl` stores serialized scikit-learn objects.
5. **Outputs:** The React dashboard queries `/dashboard/*` endpoints, and notification services dispatch alerts, reminders, and clinician symptom summaries via configured providers.

## Blood-pressure reading flow

```mermaid
sequenceDiagram
    participant Watch as Watch / phone app
    participant Worker as ADB worker
    participant API as FastAPI POST /readings/
    participant DB as PostgreSQL
    participant Analysis as Alert and ML services
    participant Provider as Notification service
    participant UI as Dashboard
    Watch->>Worker: Measurement synced to phone SQLite DB
    Worker->>Worker: Pull DB and read latest row
    Worker->>API: POST patient_id, systolic, diastolic, timestamp, source
    API->>DB: Stage BPReading record
    API->>Analysis: Evaluate with up to 5 prior readings
    Analysis->>Analysis: Compute features, anomaly score, severity, explanations
    Analysis->>DB: Update reading and create Alert if triggered
    Analysis->>Provider: Dispatch SMS / email notifications if configured
    API-->>Worker: 201 Created (BPReadingRead)
    UI->>API: GET /dashboard/overview or /dashboard/patients/{id}
    API->>DB: Query patient, readings, alerts, reminders, symptoms
    DB-->>API: Persisted records
    API-->>UI: JSON response
```
