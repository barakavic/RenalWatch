# RenalWatch — System Architecture Reference

> **Overview:** RenalWatch is a prototype outpatient monitoring system for chronic kidney disease (CKD) care. It ingests blood-pressure (BP) readings from a smartwatch companion database or API clients, evaluates anomalies and BP severity, dispatches patient/clinician notifications, schedules reminders, runs an SMS/WhatsApp symptom check-in chatbot, and serves a React dashboard.
>
> **Prototype notice:** RenalWatch is an experimental monitoring prototype, not a medical device or diagnostic tool.

---

## Table of Contents

1. [System Overview](#1-system-overview)
2. [Tech Stack](#2-tech-stack)
3. [Repository Structure](#3-repository-structure)
4. [Database Models](#4-database-models)
5. [API Routes](#5-api-routes)
6. [Services](#6-services)
7. [ML and NLP Engine](#7-ml-and-nlp-engine)
8. [Workers and Utility Scripts](#8-workers-and-utility-scripts)
9. [Integrations](#9-integrations)
10. [Docker Setup](#10-docker-setup)
11. [Environment Variables](#11-environment-variables)
12. [Dashboard Contracts](#12-dashboard-contracts)
13. [Chatbot Flows](#13-chatbot-flows)

---

## 1. System Overview

```text
[ZFit / fitPro Smartwatch]
      |
      | (Bluetooth sync to Android companion app)
      v
[Android fitPro App (SQLite: fitPro)]
      |
      | (ADB pull -> local fitPro.db)
      v
[ADB Worker (workers/adb_worker.py)] ───────────────────────────────────┐
      |                                                                 |
      v                                                                 |
[FastAPI Backend (app/main.py)]                                         |
      ├─── /patients    ← Patient CRUD                                  |
      ├─── /readings    ← Ingest + evaluate + store BP readings         |
      ├─── /alerts      ← Patient alert history                         |
      ├─── /chatbot     ← SMS / WhatsApp webhook receiver               |
      └─── /dashboard   ← React UI API (overview, detail, alerts, reminders)
      |                                                                 |
      ├─── [ML & NLP Engine]                                            |
      │     ├── features.py     → 8 engineered BP/trend features        |
      │     ├── anomaly.py      → Isolation Forest + spike rules        |
      │     ├── rules.py        → Rule/fuzzy severity classification    |
      │     ├── explain.py      → Explanation text assembly             |
      │     └── chat_engine.py  → OpenRouter LLM + heuristic fallback   |
      |                                                                 |
      v                                                                 |
[PostgreSQL 16 Database]                                                |
      ├─── patients                                                     |
      ├─── bp_readings                                                  |
      ├─── alerts                                                       |
      ├─── symptom_logs                                                 |
      └─── reminders                                                    |
      |                                                                 |
      v                                                                 |
[Notification Service]                                                  |
      ├─── Africa's Talking     → SMS & WhatsApp-to-SMS fallback        |
      ├─── Twilio               → WhatsApp outbound (when configured)   |
      └─── Gmail SMTP / Relay   → Doctor email alerts & reminders       |
                                                                        |
[Scheduler Worker (workers/scheduler.py)] ──────────────────────────────┘
      └─── Seeds & dispatches daily medication, BP check, and weekly appointment reminders
```

---

## 2. Tech Stack

| Layer | Technology |
|---|---|
| Backend framework | FastAPI + Uvicorn |
| Database | PostgreSQL 16 |
| ORM & migrations | SQLAlchemy (async with `asyncpg`) + Alembic |
| Containerization | Docker + Docker Compose |
| Frontend dashboard | React 18, Vite 5, React Router 6, Tailwind CSS 3 |
| ML — anomaly detection | scikit-learn (`1.6.1`, Isolation Forest) + joblib |
| ML — severity classification | Rule/fuzzy classifier (`app/ml/rules.py`; `scikit-fuzzy` in dependencies) |
| Data processing | NumPy, pandas, SciPy |
| Chatbot LLM / NLP | OpenRouter API (`httpx`), rule-based parser/formatter (`transformers`/`torch` listed in dependencies) |
| Messaging & email | Africa's Talking SDK, Twilio SDK, Python `smtplib` + HTTP email relay |
| Wearable ingestion | ADB (`adb pull`) + SQLite (`fitPro.db`) |

---

## 3. Repository Structure

```text
RenalWatch/
├── app/
│   ├── main.py                        # FastAPI app, CORS, startup hook, router registration
│   ├── core/
│   │   └── config.py                  # Pydantic BaseSettings (.env loader)
│   ├── db/
│   │   ├── base.py                    # SQLAlchemy DeclarativeBase
│   │   └── session.py                 # AsyncEngine, AsyncSessionLocal, get_db()
│   ├── models/
│   │   ├── patient.py                 # Patient ORM model
│   │   ├── bp_reading.py              # BPReading ORM model
│   │   ├── alert.py                   # Alert ORM model
│   │   ├── symptom_log.py             # SymptomLog ORM model
│   │   └── reminder.py                # Reminder ORM model
│   ├── schemas/
│   │   ├── patient.py                 # PatientCreate, PatientUpdate, PatientRead
│   │   ├── bp_reading.py              # BPReadingCreate, BPReadingRead
│   │   └── symptom_log.py             # Placeholder module (currently empty)
│   ├── api/routes/
│   │   ├── patients.py                # /patients endpoints
│   │   ├── readings.py                # /readings endpoints
│   │   ├── alerts.py                  # /alerts endpoints
│   │   ├── chatbot.py                 # /chatbot/webhook endpoints
│   │   └── dashboard.py               # /dashboard endpoints
│   ├── services/
│   │   ├── alert_service.py           # Reading evaluation, alert creation, notification dispatch
│   │   ├── notification_service.py    # Patient/doctor SMS, email, and reminder delivery
│   │   └── chatbot_service.py         # Phone normalization, OpenRouter/state-machine routing
│   ├── ml/
│   │   ├── features.py                # 8 time-series & hemodynamic BP features
│   │   ├── anomaly.py                 # Isolation Forest inference + explicit spike rules
│   │   ├── rules.py                   # BP severity classifier + membership scores
│   │   └── explain.py                 # Summary, doctor, and patient explanations
│   ├── nlp/
│   │   ├── chat_engine.py             # OpenRouter chat/extraction + heuristic fallback
│   │   ├── formatter.py               # Prompt, alert, and symptom summary templates
│   │   └── parser.py                  # Greeting, help, affirmation, and rating parser
│   └── integrations/
│       ├── africas_talking.py         # Africa's Talking SMS & WhatsApp demo fallback
│       ├── twilio_whatsapp.py         # Twilio WhatsApp client
│       ├── email.py                   # SMTP SSL/TLS sender with HTTP relay fallback
│       └── zfit_adb.py                # ADB pull and SQLite query helper
├── frontend/
│   ├── package.json                   # Vite scripts (dev, build, lint, preview)
│   └── src/
│       ├── app/App.jsx                # Client-side routes (/, /patients/:id, /alerts, /reminders)
│       ├── lib/api.js                 # Fetch wrapper targeting VITE_API_BASE_URL
│       ├── pages/                     # PatientOverviewPage, PatientDetailPage, AlertsPage, RemindersPage
│       └── components/                # Layout and reusable UI components
├── workers/
│   ├── adb_worker.py                  # Polls fitPro.db and posts new readings to /readings/
│   └── scheduler.py                   # Seeds and dispatches scheduled reminders every 60s
├── scripts/
│   ├── email_relay.py                 # Host-network HTTP-to-SMTP relay server (port 8800)
│   └── fitpro_sync.py                 # Standalone ADB pull sync loop
├── ml/
│   ├── models/                        # isolation_forest.pkl, bp_scaler.pkl, feature_names.pkl
│   └── training/                      # Reserved for training scripts (no source scripts checked in)
├── alembic/
│   ├── env.py                         # Async Alembic environment using settings.database_url
│   └── versions/0001_initial_tables.py
├── documentation/                     # Modular technical documentation
├── alembic.ini
├── docker-compose.yml
├── Dockerfile
└── requirements.txt
```

---

## 4. Database Models

Schema is defined in `app/models/` and migrated via `alembic/versions/0001_initial_tables.py`.

### `patients`
| Column | Type | Constraints / Notes |
|---|---|---|
| `id` | Integer | Primary key, indexed |
| `name` | String(255) | Not null |
| `phone` | String(32) | Not null, unique, indexed |
| `email` | String(255) | Nullable |
| `age` | Integer | Not null |
| `ckd_stage` | Integer | Not null; `CHECK (ckd_stage BETWEEN 1 AND 5)` |
| `created_at` | DateTime(tz) | Server default `now()` |

### `bp_readings`
| Column | Type | Constraints / Notes |
|---|---|---|
| `id` | Integer | Primary key, indexed |
| `patient_id` | Integer | FK → `patients.id`, indexed |
| `systolic` | Float | Not null (mmHg) |
| `diastolic` | Float | Not null (mmHg) |
| `timestamp` | DateTime(tz) | Not null, indexed |
| `source` | String(32) | Default `"wearable"` |
| `anomaly_score` | Float | Nullable; raw Isolation Forest `decision_function` score |
| `is_anomaly` | Integer | Default `0` (`0` or `1` after severity gating) |
| `fuzzy_severity` | String(32) | Nullable; `"normal"`, `"elevated"`, `"stage1"`, `"stage2"`, `"stage3"` |
| `explanation` | String(1024) | Nullable; summary text |

### `alerts`
| Column | Type | Constraints / Notes |
|---|---|---|
| `id` | Integer | Primary key, indexed |
| `patient_id` | Integer | FK → `patients.id`, indexed |
| `alert_type` | String(32) | `"stage3"`, `"spike"`, or `"stage2"` (notifier also handles `"missed_reading"`) |
| `message` | String(1024) | Formatted reading alert message |
| `severity` | String(32) | `"high"` or `"critical"` |
| `sent_via` | String(32) | `"none"`, `"sms"`, `"email"`, or `"both"` |
| `triggered_at` | DateTime(tz) | Server default `now()` |
| `explanation` | String(1024) | Doctor-facing explanation string |

### `symptom_logs`
| Column | Type | Constraints / Notes |
|---|---|---|
| `id` | Integer | Primary key, indexed |
| `patient_id` | Integer | FK → `patients.id`, indexed |
| `fatigue` | Integer | Nullable; `CHECK (fatigue IS NULL OR fatigue BETWEEN 1 AND 10)` |
| `pain_level` | Integer | Nullable; `CHECK (pain_level IS NULL OR pain_level BETWEEN 1 AND 10)` |
| `swelling` | Integer | Nullable; `CHECK (swelling IS NULL OR swelling BETWEEN 1 AND 10)` |
| `nausea` | Integer | Nullable; `CHECK (nausea IS NULL OR nausea BETWEEN 1 AND 10)` |
| `notes` | String(1024) | Nullable |
| `chat_step` | String(32) | Default `"start"`; `"start"`, `"fatigue"`, `"pain"`, `"swelling"`, `"nausea"`, `"notes"`, `"model"`, `"done"` |
| `logged_at` | DateTime(tz) | Server default `now()` |

### `reminders`
| Column | Type | Constraints / Notes |
|---|---|---|
| `id` | Integer | Primary key, indexed |
| `patient_id` | Integer | FK → `patients.id`, indexed |
| `reminder_type` | String(32) | `"medication"`, `"bp_check"`, `"appointment"` |
| `message` | String(1024) | Not null |
| `scheduled_at` | DateTime(tz) | Not null |
| `sent` | Integer | Default `0` (`0` = pending, `1` = sent) |

---

## 5. API Routes

### Health
| Method | Path | Description |
|---|---|---|
| `GET` | `/` | Returns `{"message": "RenalWatch API is running"}` |
| `GET` | `/health` | Returns `{"status": "ok"}` |

### Patients — `/patients`
| Method | Path | Description |
|---|---|---|
| `POST` | `/patients/` | Create patient (`201`; `409` on duplicate phone) |
| `GET` | `/patients/` | List patients ordered by `created_at DESC, id DESC` |
| `GET` | `/patients/{patient_id}` | Fetch one patient (`404` if missing) |
| `PUT` | `/patients/{patient_id}` | Partial update using `exclude_unset=True` |

### BP Readings — `/readings`
| Method | Path | Description |
|---|---|---|
| `POST` | `/readings/` | Save reading, evaluate via `alert_service`, commit, return `BPReadingRead` (`201`) |
| `GET` | `/readings/{patient_id}` | List readings for a patient (`timestamp DESC, id DESC`) |
| `GET` | `/readings/{patient_id}/latest` | Fetch most recent reading for a patient |

### Alerts — `/alerts`
| Method | Path | Description |
|---|---|---|
| `GET` | `/alerts/{patient_id}` | List alert records for a patient (`triggered_at DESC, id DESC`) |

### Chatbot — `/chatbot`
| Method | Path | Description |
|---|---|---|
| `GET` | `/chatbot/webhook` | Returns `{"status": "ready"}` |
| `POST` | `/chatbot/webhook` | Accepts `application/x-www-form-urlencoded` webhook payloads and calls `process_whatsapp_message()` |

### Dashboard — `/dashboard`
| Method | Path | Description |
|---|---|---|
| `GET` | `/dashboard/overview` | Returns overview KPIs and sorted patient summary rows |
| `GET` | `/dashboard/patients/{patient_id}` | Returns patient metadata, readings, alerts, reminders, and latest symptom log |
| `GET` | `/dashboard/alerts` | Returns alert KPIs and all alerts joined with patient names |
| `GET` | `/dashboard/reminders` | Returns reminder KPIs and all reminders joined with patient names |

---

## 6. Services

### `app/services/alert_service.py`

`evaluate_reading_for_alerts(reading, patient, db)`:

1. Queries up to 5 prior `BPReading` rows for `patient.id` (`timestamp DESC, id DESC`).
2. Calls `detect(systolic, diastolic, history)` (`app/ml/anomaly.py`) and `classify_bp(systolic, diastolic)` (`app/ml/rules.py`).
3. Computes the effective anomaly state:
   ```python
   effective_is_anomaly = bool(spike_detected or (if_flagged and severe_bp))
   ```
   where `severe_bp` is `rule_result["severity"] in {"stage2", "stage3"}`.
4. Generates explanations via `build_explanations()` and updates `reading.anomaly_score`, `reading.is_anomaly`, `reading.fuzzy_severity`, and `reading.explanation`.
5. Evaluates alert triggers in priority order:
   - `fuzzy_severity == "stage3"` or `systolic >= 180` or `diastolic >= 110` → `alert_type="stage3"`, `severity="critical"`
   - `is_anomaly == 1` and `fuzzy_severity in {"stage2", "stage3"}` → `alert_type="spike"`, `severity="high"`
   - `fuzzy_severity == "stage2"` or `systolic >= 160` or `diastolic >= 100` → `alert_type="stage2"`, `severity="high"`
6. Persists the `Alert` (if triggered) and sets `alert.sent_via = await send_alert_notifications(alert, patient)`.

### `app/services/notification_service.py`

- **`send_alert_notifications(alert, patient)`:** Sends patient SMS for all alerts (when `patient.phone` is set) and doctor SMS + email (`DOCTOR_PHONE`, `DOCTOR_EMAIL`) when `alert.severity in {"high", "critical"}`. Returns `"both"`, `"sms"`, `"email"`, or `"none"`.
- **`send_reminder_notification(reminder, patient)`:** Sends reminder SMS to `patient.phone`, plus email to `patient.email` when `reminder_type == "appointment"`.
- **`notify_doctor_symptoms(patient, log)`:** Sends doctor SMS and email containing the formatted symptom summary.

### `app/services/chatbot_service.py`

- Normalizes phone numbers (`0xxxxxxxxx` and `254...` → `+254...`, stripping `whatsapp:` and spaces).
- Looks up the `Patient` by normalized phone; replies with a registration notice if not found.
- Routes to `_process_model_message()` when `OPENROUTER_API_KEY` is configured (`is_model_available()`), or falls back to the PostgreSQL-backed state machine (`SymptomLog.chat_step`).

---

## 7. ML and NLP Engine

### `app/ml/features.py`

`engineer_features(systolic, diastolic, history)` computes 8 model features plus `cold_start`:

- `systolic`, `diastolic`
- `pulse_pressure`: `systolic - diastolic`
- `map`: `diastolic + (pulse_pressure / 3)`
- `rolling_mean_5`: mean of up to 5 recent historical systolic readings (defaults to `systolic` when history is empty)
- `rolling_std_5`: `np.std` of up to 5 recent historical systolic readings (`0.0` when fewer than 2 historical rows exist)
- `delta_1`: `systolic - history_sys[0]` (`0.0` if no history)
- `delta_3`: `systolic - history_sys[2]` (`0.0` if fewer than 3 prior readings)
- `cold_start`: `len(history_sys) < 5` (popped before inference)

### `app/ml/anomaly.py`

Loads `ml/models/isolation_forest.pkl`, `bp_scaler.pkl`, and `feature_names.pkl` via `joblib.load()` at import time.

- Runs `scaler.transform(X)` followed by `model.predict()` (`-1` = anomaly) and `model.decision_function()`.
- When `cold_start` is `False`, runs `spike_detector()` rules:
  - `delta_1 >= 20` (`sudden_spike`)
  - `delta_1 <= -25` (`sudden_drop`)
  - `delta_3 >= 40` (`progressive_rise`)
  - `rolling_std_5 >= 15` (`unstable_bp`)

### `app/ml/rules.py`

`classify_bp(systolic, diastolic)` computes membership scores in `[0.0, 1.0]` and selects the dominant severity:

| Severity | Condition | Membership |
|---|---|---|
| `stage3` | `systolic >= 180` or `diastolic >= 110` | `1.0` |
| `stage2` | Not `stage3`, and (`systolic >= 160` or `diastolic >= 100`) | `max(rising(sys, 160..180), rising(dia, 100..110), 0.6)` |
| `stage1` | Not higher, and (`140 <= systolic <= 159` or `90 <= diastolic <= 99`) | `max(rising(sys, 140..160), rising(dia, 90..100), 0.6)` |
| `elevated` | Not higher, and (`131 <= systolic <= 139` or `81 <= diastolic <= 89`) | `1.0` |
| `normal` | `systolic <= 130` and `diastolic <= 80` | `1.0` |

### `app/ml/explain.py` & `app/nlp/formatter.py`

Builds template-based strings (`summary`, `doctor_explanation`, `patient_explanation`, `dashboard_summary`, and `reasons`) from anomaly outputs, severity labels, and membership scores.

### `app/nlp/chat_engine.py` & `app/nlp/parser.py`

- Maintains in-memory `_SESSIONS[phone]` conversation history.
- Calls `https://openrouter.ai/api/v1/chat/completions` twice per turn (`CHAT_PROMPT` for reply generation, `EXTRACT_PROMPT` for JSON extraction), falling back to `_heuristic_extract()` and `_next_question()` on errors.
- Detects emergency keywords (`chest pain`, `shortness of breath`, `cannot breathe`, `can't breathe`, `fainting`, `passed out`) to set `escalate=True`.

---

## 8. Workers and Utility Scripts

### `workers/adb_worker.py`

- Runs an infinite polling loop every `ADB_POLL_INTERVAL` seconds (default `30`).
- Calls `pull_db()` when `ADB_PULL_ENABLED` is truthy, queries the latest row via `get_latest_bp()`, compares `_id` against in-memory `last_seen_id`, converts `timestamp_ms / 1000.0` to UTC ISO-8601, and POSTs to `RENALWATCH_API_URL` (`source: "wearable"`).

### `workers/scheduler.py`

- Runs every `60` seconds (`POLL_INTERVAL_SECONDS = 60`).
- `seed_due_reminders()` inserts daily `medication` (08:00 UTC), `bp_check` (18:00 UTC), and Monday `appointment` (09:00 UTC) rows for each patient when absent.
- `dispatch_due_reminders()` queries `Reminder.sent == 0` and `Reminder.scheduled_at <= now`, calls `send_reminder_notification()`, and sets `sent = 1`.

### `scripts/`

- `scripts/email_relay.py` — HTTP server listening on `0.0.0.0:8800` (`POST /send`, authenticated via `X-Relay-Token`) that forwards SMTP requests from the host network.
- `scripts/fitpro_sync.py` — standalone loop that pulls `FITPRO_REMOTE_PATH` via `adb pull` every `FITPRO_SYNC_INTERVAL` seconds (default `10`) into `FITPRO_LOCAL_PATH`.

---

## 9. Integrations

- **`app/integrations/zfit_adb.py`:** Executes `adb pull` and runs `SELECT _id, DATE, H_BLOOD, L_BLOOD FROM MEASURE_BLOOD_MODEL ORDER BY _id DESC LIMIT 1` against `FITPRO_LOCAL_PATH`.
- **`app/integrations/africas_talking.py`:** Initializes the Africa's Talking SDK when `AT_API_KEY` is non-placeholder. Provides `send_sms()`, `send_bulk_sms()`, and `send_whatsapp_message()` (which routes replies over SMS with `[WhatsApp Demo]` when `WHATSAPP_DEMO_FALLBACK_TO_SMS=true`).
- **`app/integrations/twilio_whatsapp.py`:** Sends WhatsApp messages via `twilio.rest.Client` when `WHATSAPP_PROVIDER=twilio` and Twilio credentials are set.
- **`app/integrations/email.py`:** Sends email via `smtplib.SMTP_SSL` (or `STARTTLS` if `smtp_use_ssl=False`); falls back to `EMAIL_RELAY_URL` on `Network is unreachable`, `timed out`, or `Temporary failure` errors.

---

## 10. Docker Setup

`docker-compose.yml` defines six services:

| Service | Image / Build | Port Mapping | Profile | Notes |
|---|---|---|---|---|
| `email-relay` | `Dockerfile` | `8800` (`network_mode: host`) | default | Runs `scripts/email_relay.py` to relay SMTP from host network when container bridge blocks outbound SMTP |
| `ngrok` | `ngrok/ngrok:latest` | `4040:4040` | default | Exposes `api:8000` publicly via `NGROK_AUTHTOKEN` for external webhook callbacks |
| `db` | `postgres:16` | `5436:5432` | default | User `renal`, DB `renalwatch`, `pg_data` volume |
| `api` | `Dockerfile` | `8001:8000` | default | Runs `uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload` |
| `adb-worker` | `Dockerfile` | — | `workers` | Runs `python workers/adb_worker.py` |
| `scheduler` | `Dockerfile` | — | `workers` | Runs `python workers/scheduler.py` |

`Dockerfile` uses `python:3.12-slim` and installs `adb`, `curl`, `build-essential`, and `requirements.txt`.

### Startup commands

```bash
# Start core services (db, email-relay, api, ngrok)
docker compose up -d

# Start background workers
docker compose --profile workers up -d adb-worker scheduler

# Apply database migrations
docker compose exec api alembic upgrade head
```

Interactive API docs are available at `http://localhost:8001/docs`.

---

## 11. Environment Variables

Defined in `app/core/config.py`, `docker-compose.yml`, and worker/script modules:

- **Database & API:** `DATABASE_URL`, `APP_NAME`, `DEBUG`
- **Africa's Talking:** `AT_API_KEY`, `AT_USERNAME`, `AT_SENDER_ID`, `WHATSAPP_DEMO_FALLBACK_TO_SMS`
- **WhatsApp / Twilio:** `WHATSAPP_PROVIDER` (`africastalking` or `twilio`), `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, `TWILIO_WHATSAPP_FROM`
- **Email & Relay:** `SMTP_EMAIL`, `SMTP_PASSWORD`, `SMTP_SERVER`, `SMTP_PORT`, `SMTP_USE_SSL`, `SMTP_TIMEOUT`, `EMAIL_RELAY_URL`, `EMAIL_RELAY_TOKEN`
- **OpenRouter / Chatbot:** `OPENROUTER_API_KEY`, `OPENROUTER_MODEL` (default `meta-llama/llama-3.1-8b-instruct:free`), `OPENROUTER_BASE_URL`, `CHATBOT_MODEL_ENABLED`, `CHATBOT_MODEL_NAME`, `CHATBOT_MODEL_MAX_TOKENS`
- **Clinician contacts:** `DOCTOR_PHONE`, `DOCTOR_EMAIL`
- **ADB / Wearable:** `WEARABLE_PATIENT_ID`, `RENALWATCH_API_URL`, `ADB_POLL_INTERVAL`, `ADB_PULL_ENABLED`, `FITPRO_SYNC_INTERVAL`, `FITPRO_REMOTE_PATH`, `FITPRO_LOCAL_PATH`
- **Tunneling:** `NGROK_AUTHTOKEN`
- **Frontend:** `VITE_API_BASE_URL` (defaults to `http://localhost:8001` in `frontend/src/lib/api.js`)

---

## 12. Dashboard Contracts

The React frontend consumes four JSON endpoints from `app/api/routes/dashboard.py`:

- **`GET /dashboard/overview`:** Returns `kpis` (`total_patients`, `critical_risk`, `high_risk`, `active_today`) and `patients` array (`id`, `name`, `email`, `phone`, `age`, `ckd_stage`, `risk_level`, `latest_bp`, `latest_reading_at`, `active_today`, `anomaly_status`, `anomaly_score`, `summary`).
- **`GET /dashboard/patients/{patient_id}`:** Returns `patient` (including `clinical_explanation` and `summary`), `readings`, `alerts` (each with `alert_type`), `reminders` (each with `reminder_type`), and `symptom_log` (latest `SymptomLog` or `null`).
- **`GET /dashboard/alerts`:** Returns `kpis` (`critical`, `high`, `unresolved`, `today`) and `alerts` joined with `patient_name`.
- **`GET /dashboard/reminders`:** Returns `kpis` (`due_today`, `sent`, `pending`, `active`) and `reminders` joined with `patient_name`.

---

## 13. Chatbot Flows

### Webhook intake (`POST /chatbot/webhook`)

Accepts form fields (`From`/`from`/`WaId`/`phoneNumber`/`phone`/`sender` and `Body`/`text`/`body`/`message`) and dispatches replies via Twilio or Africa's Talking (`WHATSAPP_PROVIDER`).

### Mode 1: OpenRouter LLM (`OPENROUTER_API_KEY` set)

1. Appends patient message to `_SESSIONS[phone]`.
2. Generates a conversational single-question reply (`CHAT_PROMPT`).
3. Extracts structured JSON (`fatigue`, `pain_level`, `swelling`, `nausea`, `notes`, `complete`) via `EXTRACT_PROMPT` (with `_heuristic_extract` fallback on failure).
4. Persists ratings to the active `SymptomLog` (`chat_step="model"` until `complete=True`, then `"done"`).
5. Notifies the doctor when `done` or `_has_emergency_signal()` is `True`.

### Mode 2: Fixed-step state machine (`OPENROUTER_API_KEY` unset)

Uses `SymptomLog.chat_step` in PostgreSQL:

```text
start  → prompt for fatigue (1–10)  → step = "fatigue"
fatigue → save fatigue              → step = "pain"
pain    → save pain_level           → step = "swelling"
swelling → save swelling            → step = "nausea"
nausea  → save nausea               → step = "notes"
notes   → save notes (or None)      → step = "done" + notify_doctor_symptoms()
```
