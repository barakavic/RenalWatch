# 1. RenalWatch: Project Overview and Architecture

## What is RenalWatch?

RenalWatch is a prototype for monitoring blood-pressure readings and supporting follow-up for people with chronic kidney disease (CKD). The repository combines a web dashboard, a Python API, a database, a smartwatch-data ingestion path, blood-pressure analysis, alerts, and a symptom-check-in chatbot.

The project idea, in brief: collect readings and symptom reports, organize them, highlight patterns that may need attention, and make the information easier for a care team to review.

**RenalWatch does not diagnose.** Its classifications, alerts, and generated text are experimental outputs and must not be used as medical advice or to make clinical decisions.

## Repository map

| Path | Role |
|---|---|
| `app/` | FastAPI backend, database models, API routes, services, integrations, ML and chatbot code |
| `frontend/` | React/Vite web interface |
| `workers/` | Background processes, including the ADB smartwatch-data worker and scheduler |
| `ml/models/` | Serialized ML artifacts used by anomaly detection |
| `ml/training/` | Model-training area; verify the exact current script and data before retraining |
| `alembic/` | Database migration files |
| `docker-compose.yml` | Local service definitions |
| `requirements.txt` | Python dependencies |
| `RenalWatch_Architecture.md` | Broader architecture/build notes; some sections may describe intended or older behavior |

## Architecture layers

```mermaid
flowchart TB
    subgraph Inputs["1. Data sources"]
        Watch["ZFit / fitPro watch"]
        Phone["Android phone and fitPro app"]
        Manual["Manual/API-submitted readings"]
        Patient["Patient symptom messages"]
    end
    subgraph Ingestion["2. Ingestion"]
        ADB["ADB worker"]
        ReadingAPI["FastAPI readings API"]
        Webhook["FastAPI chatbot webhook"]
    end
    subgraph Logic["3. Application and analysis"]
        Features["Feature engineering"]
        IF["Isolation Forest + spike rules"]
        BP["Rule/fuzzy BP classification"]
        Chat["Chatbot + OpenRouter client"]
        Alert["Alert and notification services"]
    end
    subgraph Storage["4. Persistence and artifacts"]
        SQLite[("fitPro SQLite database")]
        Postgres[("PostgreSQL")]
        Artifacts["Pickle model artifacts"]
    end
    subgraph Output["5. Outputs"]
        UI["React dashboard"]
        Messages["SMS / WhatsApp / email"]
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
    Patient --> Webhook --> Chat --> Postgres
    Chat --> Messages
```

### Layer responsibilities

1. **Data sources:** The wearable path begins when the watch synchronizes with its Android phone app. The API can also receive readings from another source. Incoming symptom messages are a separate stream.
2. **Ingestion:** The ADB worker reads the phone app's local SQLite database. FastAPI routes accept readings and webhook messages.
3. **Application and analysis:** Backend services validate and persist input, calculate reading analysis, determine whether alerts should be created, and handle chatbot turns.
4. **Persistence:** PostgreSQL stores application records. The phone's SQLite DB is a separate input source. Pickle files hold serialized Python ML objects, not patient records.
5. **Outputs:** The dashboard reads API data; notification services may send messages through configured providers.

## Blood-pressure reading flow

```mermaid
sequenceDiagram
    participant Watch as Watch / phone app
    participant Worker as ADB worker
    participant API as FastAPI /readings/
    participant DB as PostgreSQL
    participant Analysis as Analysis and alert service
    participant Provider as Notification provider
    participant UI as Dashboard
    Watch->>Worker: Measurement is synced to phone app
    Worker->>Worker: Pull/read latest SQLite row
    Worker->>API: POST patient, BP, timestamp, source
    API->>DB: Save reading
    API->>Analysis: Evaluate using recent history
    Analysis->>Analysis: Features, anomaly, severity, explanation
    Analysis->>DB: Save results and optional alert
    Analysis->>Provider: Attempt notification if triggered
    UI->>API: Request dashboard data
    API->>DB: Read patients and related records
    DB-->>API: Stored data
    API-->>UI: JSON response
```

## Implemented code versus working feature

Use these labels in team discussions:

- **Implemented in code:** relevant route, service, worker, or UI component exists.
- **Demo-tested:** a team member has run it successfully in the intended environment.
- **In progress:** code exists but integration or testing is incomplete.
- **Planned:** described as a goal but not verified in the code or demo.
- **Not tested:** no one has validated it in the current setup.

The existence of a component does not prove that the complete device-to-dashboard or message-delivery path works. Confirm the live demo flow with the team.