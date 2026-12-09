# 4. Backend APIs, Database, and External Integrations

## FastAPI application

`app/main.py` creates the FastAPI application, adds local-development CORS settings, and registers the patient, reading, alert, chatbot, and dashboard routers. It also exposes basic root and health endpoints. When running locally with the Compose port mapping, interactive API docs are commonly available at `http://localhost:8001/docs`.

## Route map

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/` | Basic API-running message |
| `GET` | `/health` | Basic health response |
| `POST` | `/patients/` | Create patient |
| `GET` | `/patients/` | List patients |
| `GET` | `/patients/{patient_id}` | Get one patient |
| `PUT` | `/patients/{patient_id}` | Update patient |
| `POST` | `/readings/` | Save a reading and evaluate it |
| `GET` | `/readings/{patient_id}` | List a patient’s readings |
| `GET` | `/readings/{patient_id}/latest` | Get newest reading |
| `GET` | `/alerts/{patient_id}` | Get a patient’s alert history |
| `GET` | `/chatbot/webhook` | Webhook readiness response |
| `POST` | `/chatbot/webhook` | Receive incoming chatbot form data |
| `GET` | `/dashboard/overview` | Dashboard overview and KPIs |
| `GET` | `/dashboard/patients/{patient_id}` | Patient dashboard details |
| `GET` | `/dashboard/alerts` | Dashboard alert list/counts |
| `GET` | `/dashboard/reminders` | Dashboard reminder list/counts |

Check the route source and Pydantic schemas for exact request/response fields. The table describes intent and route paths, not all validation behavior.

## Reading request lifecycle

```mermaid
sequenceDiagram
    participant Caller as Worker or API client
    participant Route as POST /readings/
    participant Service as Alert service
    participant DB as PostgreSQL
    participant Notify as Notification service
    Caller->>Route: JSON BP reading
    Route->>DB: Find patient and stage reading
    Route->>Service: Evaluate new reading
    Service->>DB: Load recent history
    Service->>Service: Anomaly + severity + explanation
    Service->>DB: Add alert when conditions match
    Service->>Notify: Attempt configured delivery
    Route->>DB: Commit transaction
    Route-->>Caller: Reading response
```

A successful API response means the request was accepted and processed by the application. It does not prove the wearable measurement was accurate or an external message reached its recipient.

## Persistence and migrations

The backend uses PostgreSQL, SQLAlchemy async sessions, and Alembic migrations. The architecture and model files cover patient, BP reading, alert, symptom log, and reminder records. The phone’s `fitPro` SQLite DB is a separate source database, not the application’s PostgreSQL DB. Pickle artifacts are separate again: they contain serialized ML objects.

A database migration changes table structure; it is different from saving a reading and different from training the ML model. Confirm the team’s migration procedure before changing a shared database.

## Integrations

| Integration | Purpose in repository | Configuration/verification |
|---|---|---|
| ADB | Pull phone app SQLite data | Device authorization, executable, path/schema, and worker config |
| Africa’s Talking | SMS/WhatsApp-related messaging and webhook integration | Sandbox/live account credentials and provider setup |
| Twilio | WhatsApp sending path if configured | Account credentials and sender configuration |
| SMTP/email relay | Email notifications | SMTP or relay settings and credentials |
| OpenRouter | LLM requests from chatbot code when key is configured | API key and configured model identifier |

The exact provider path depends on runtime settings. Do not assume a provider is active because its dependency or integration module exists.

## Secrets and safety

- Never commit `.env` files, API keys, passwords, tokens, or real patient records.
- Use sandbox/demo credentials and synthetic readings where possible.
- Do not paste patient data or secrets into AI prompts or public support channels.
- Verify whether committed `fitPro.db` files contain sensitive information before distributing or using them.
- Keep external integrations disabled or sandboxed until their behavior has been tested safely.