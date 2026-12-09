# 4. Backend APIs, Persistence, and Integrations

## FastAPI application

`app/main.py` initializes the FastAPI application, enables CORS middleware for `localhost` and `127.0.0.1` development origins, starts a background thread on startup to log chatbot model availability (`warm_chat_model()`), and registers five routers alongside root/health endpoints. Under the default `docker-compose.yml` port mapping, interactive Swagger UI is served at `http://localhost:8001/docs`.

## Route map

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/` | Service status message |
| `GET` | `/health` | Health check (`{"status": "ok"}`) |
| `POST` | `/patients/` | Create a patient record (`409` on duplicate phone) |
| `GET` | `/patients/` | List patients ordered by creation time descending |
| `GET` | `/patients/{patient_id}` | Fetch a single patient |
| `PUT` | `/patients/{patient_id}` | Partially update patient fields |
| `POST` | `/readings/` | Store a BP reading, run evaluation, and trigger alerts/notifications |
| `GET` | `/readings/{patient_id}` | List readings for a patient |
| `GET` | `/readings/{patient_id}/latest` | Fetch the most recent reading for a patient |
| `GET` | `/alerts/{patient_id}` | List alert history for a patient |
| `GET` | `/chatbot/webhook` | Webhook readiness check (`{"status": "ready"}`) |
| `POST` | `/chatbot/webhook` | Process incoming form-encoded SMS/WhatsApp chatbot messages |
| `GET` | `/dashboard/overview` | Patient summary table and overview KPIs |
| `GET` | `/dashboard/patients/{patient_id}` | Patient detail payload (readings, alerts, reminders, latest symptom log) |
| `GET` | `/dashboard/alerts` | Global alerts list and severity counts |
| `GET` | `/dashboard/reminders` | Global reminders list and delivery status counts |

Request and response schemas are defined in `app/schemas/patient.py`, `app/schemas/bp_reading.py`, and `app/schemas/symptom_log.py`.

## Reading request lifecycle

```mermaid
sequenceDiagram
    participant Caller as Worker or API client
    participant Route as POST /readings/
    participant Service as alert_service
    participant DB as PostgreSQL
    participant Notify as notification_service
    Caller->>Route: JSON BPReadingCreate
    Route->>DB: Verify patient exists and stage reading
    Route->>Service: evaluate_reading_for_alerts()
    Service->>DB: Query up to 5 prior readings
    Service->>Service: Run anomaly detection, severity rules, explanations
    Service->>DB: Add Alert if conditions match
    Service->>Notify: Send patient SMS and doctor SMS/email
    Route->>DB: Commit transaction
    Route-->>Caller: 201 Created (BPReadingRead)
```

## Persistence and migrations

The backend uses PostgreSQL 16 with async SQLAlchemy (`postgresql+asyncpg`) and Alembic (`alembic/versions/0001_initial_tables.py`). The relational schema consists of five tables:

- `patients` (`id`, `name`, `phone` unique, `email`, `age`, `ckd_stage` 1–5, `created_at`)
- `bp_readings` (`id`, `patient_id`, `systolic`, `diastolic`, `timestamp`, `source`, `anomaly_score`, `is_anomaly`, `fuzzy_severity`, `explanation`)
- `alerts` (`id`, `patient_id`, `alert_type`, `message`, `severity`, `sent_via`, `triggered_at`, `explanation`)
- `symptom_logs` (`id`, `patient_id`, `fatigue`, `pain_level`, `swelling`, `nausea` 1–10, `notes`, `chat_step`, `logged_at`)
- `reminders` (`id`, `patient_id`, `reminder_type`, `message`, `scheduled_at`, `sent`)

The `fitPro` SQLite database is an external input source for wearable ingestion, and `ml/models/*.pkl` holds serialized scikit-learn artifacts; neither is managed by Alembic.

## Reminder scheduler

`workers/scheduler.py` runs an async loop every 60 seconds (`POLL_INTERVAL_SECONDS`) that performs two steps:

1. **Seeding (`seed_due_reminders`):** ensures each patient has daily reminders scheduled in UTC for `medication` (08:00 UTC), `bp_check` (18:00 UTC), and Monday `appointment` check-ins (09:00 UTC) when not already present.
2. **Dispatching (`dispatch_due_reminders`):** queries unsent reminders (`sent == 0`) with `scheduled_at <= now`, delivers notifications via `send_reminder_notification()`, and marks `sent = 1`.

## External integrations

| Integration | Module | Behavior |
|---|---|---|
| **ADB** | `app/integrations/zfit_adb.py` | Pulls the `fitPro` SQLite DB from a connected Android device and queries `MEASURE_BLOOD_MODEL`. |
| **Africa's Talking** | `app/integrations/africas_talking.py` | Sends outbound SMS (`send_sms`, `send_bulk_sms`). When `WHATSAPP_PROVIDER=africastalking` and `WHATSAPP_DEMO_FALLBACK_TO_SMS=true`, `send_whatsapp_message()` routes replies over SMS with a `[WhatsApp Demo]` prefix; otherwise it logs a mock message. |
| **Twilio** | `app/integrations/twilio_whatsapp.py` | Sends WhatsApp messages via the Twilio REST API when `WHATSAPP_PROVIDER=twilio` and Twilio credentials are configured. |
| **Email / SMTP relay** | `app/integrations/email.py`, `scripts/email_relay.py` | Sends emails directly via SMTP (SSL on port 465 by default). On network/timeout errors (`Network is unreachable`, `timed out`, `Temporary failure`), falls back to posting JSON to `EMAIL_RELAY_URL` (`http://host.docker.internal:8800/send` with `X-Relay-Token`), allowing the host-network `email-relay` service to bypass container bridge SMTP connectivity issues. |
| **OpenRouter** | `app/nlp/chat_engine.py` | Calls the OpenRouter chat-completions endpoint for conversational check-ins and structured symptom JSON extraction when `OPENROUTER_API_KEY` is set. |

### Alert notification routing

In `app/services/notification_service.py`:

- **Patient SMS** is attempted for all alerts when `patient.phone` is present.
- **Doctor SMS and email** (`DOCTOR_PHONE`, `DOCTOR_EMAIL`) are attempted when `alert.severity` is `"high"` or `"critical"`.
- Placeholder credential values (`your_africas_talking_live_api_key`, `your@gmail.com`, `your_gmail_app_password`) cause the corresponding sender to skip network calls and log a skip message.
- Keep `.env` files, API keys, SMTP passwords, and real patient identifiers out of version control, and use sandbox credentials for non-production testing.
