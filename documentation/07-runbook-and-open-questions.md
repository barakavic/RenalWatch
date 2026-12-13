# 7. Developer Runbook and Known Gaps

## Environment setup

Copy [.env.example](../.env.example) to `.env` in the repository root before starting Docker Compose:

```bash
cp .env.example .env
```

The placeholder defaults in `.env.example` are sufficient for local API and dashboard testing (integrations with placeholder or empty credentials skip outbound network calls). Populate real credentials only for the external services you plan to exercise.

### Key environment variables

| Variable | Default in `config.py` / Compose | Purpose |
|---|---|---|
| `DATABASE_URL` | `postgresql+asyncpg://renal:renal123@db:5432/renalwatch` | Async SQLAlchemy connection string |
| `AT_API_KEY` | Placeholder | Africa's Talking API key (placeholders skip SMS calls) |
| `AT_USERNAME` | `sandbox` | Africa's Talking account username |
| `AT_SENDER_ID` | `None` | Optional SMS sender ID |
| `WHATSAPP_PROVIDER` | `africastalking` | `africastalking` or `twilio` |
| `WHATSAPP_DEMO_FALLBACK_TO_SMS` | `True` | Routes Africa's Talking chatbot replies over SMS |
| `TWILIO_ACCOUNT_SID` / `TWILIO_AUTH_TOKEN` / `TWILIO_WHATSAPP_FROM` | `""` / `""` / `whatsapp:+14155238886` | Twilio WhatsApp credentials |
| `SMTP_EMAIL` / `SMTP_PASSWORD` | Placeholders | Gmail SMTP credentials (placeholders skip email calls) |
| `EMAIL_RELAY_URL` / `EMAIL_RELAY_TOKEN` | `http://host.docker.internal:8800/send` / `renalwatch-demo-relay` | Host email relay fallback settings |
| `OPENROUTER_API_KEY` | `""` | Enables OpenRouter LLM mode in the chatbot when set |
| `OPENROUTER_MODEL` | `meta-llama/llama-3.1-8b-instruct:free` | OpenRouter model identifier |
| `DOCTOR_PHONE` / `DOCTOR_EMAIL` | `+254700000000` / `doctor@hospital.com` | Destination contacts for doctor alerts and symptom summaries |
| `WEARABLE_PATIENT_ID` | `1` | Target patient ID for `workers/adb_worker.py` |
| `RENALWATCH_API_URL` | `http://api:8000/readings/` | Readings endpoint URL used by `workers/adb_worker.py` |
| `NGROK_AUTHTOKEN` | Required by `ngrok` service | Auth token for the `ngrok` container in `docker-compose.yml` |

## Starting the local stack

### Backend services (Docker Compose)

Start the core services (`db`, `email-relay`, `api`, `ngrok`):

```bash
docker compose up -d
```

Optionally start the background worker services (`adb-worker` and `scheduler`):

```bash
docker compose --profile workers up -d adb-worker scheduler
```

Default host ports and service roles in `docker-compose.yml`:

- **FastAPI API & Swagger UI (`api`):** `http://localhost:8001` (`http://localhost:8001/docs`)
- **PostgreSQL (`db`):** `localhost:5436` (user `renal`, database `renalwatch`)
- **Email relay (`email-relay`):** `localhost:8800` (runs with `network_mode: host` so the API container can relay SMTP traffic via `host.docker.internal` if container bridge networking blocks outbound SMTP)
- **ngrok tunnel (`ngrok`):** `http://localhost:4040` inspector (exposes `api:8000` over HTTPS so external SMS/WhatsApp providers can reach `POST /chatbot/webhook`)

### Database migrations

Apply the Alembic schema before creating patients or readings on a fresh database:

```bash
docker compose exec api alembic upgrade head
```

### Frontend (Vite dev server)

From `frontend/` (`frontend/package.json` defines `dev`, `build`, `lint`, and `preview`):

```bash
cd frontend
npm install
npm run dev
```

Set `VITE_API_BASE_URL` if the API is not running at `http://localhost:8001`.

## Quickstart API examples

A fresh PostgreSQL database starts empty (there is no seed script). After running `alembic upgrade head`, create a patient, submit a BP reading, and exercise the chatbot webhook:

```bash
# 1. Create a patient
curl -X POST http://localhost:8001/patients/ \
  -H "Content-Type: application/json" \
  -d '{"name":"Jane Doe","phone":"+254700000001","email":"jane@example.com","age":54,"ckd_stage":3}'

# 2. Submit a BP reading (triggers analysis and, for stage2/stage3/spikes, alert creation)
curl -X POST http://localhost:8001/readings/ \
  -H "Content-Type: application/json" \
  -d '{"patient_id":1,"systolic":165,"diastolic":102,"timestamp":"2026-03-28T12:00:00Z","source":"manual"}'

# 3. Exercise the form-encoded chatbot webhook
curl -X POST http://localhost:8001/chatbot/webhook \
  -d "From=+254700000001" \
  -d "Body=hello"
```

## Smoke-test checklist

- [ ] `GET http://localhost:8001/health` returns `{"status": "ok"}`.
- [ ] Swagger UI loads at `http://localhost:8001/docs`.
- [ ] `alembic upgrade head` completes without errors.
- [ ] `POST /patients/` creates a test patient and `GET /patients/` returns it.
- [ ] `POST /readings/` persists a reading with populated `anomaly_score`, `is_anomaly`, `fuzzy_severity`, and `explanation`.
- [ ] Submitting a Stage 2 or Stage 3 reading creates an `Alert` record retrievable via `GET /alerts/{patient_id}`.
- [ ] Frontend renders `/`, `/alerts`, `/reminders`, and `/patients/{id}` against live API responses.
- [ ] `POST /chatbot/webhook` accepts form-encoded test payloads and updates `symptom_logs`.
- [ ] Notification integrations (Africa's Talking, Twilio, SMTP/relay) and `adb-worker` succeed when configured for the target environment.

## Known gaps and technical discrepancies

1. **Patient detail field mismatch:** `PatientDetailPage.jsx` accesses `alert.type` and `reminder.type`, whereas `GET /dashboard/patients/{patient_id}` returns `alert_type` and `reminder_type`.
2. **Static UI controls on overview and detail pages:** Filter `<select>` dropdowns on `PatientOverviewPage.jsx` and the `Call Patient` button on `PatientDetailPage.jsx` do not have handlers wired.
3. **Missing training scripts:** `ml/training/` contains no training source files in the repository, so `.pkl` artifacts in `ml/models/` cannot be regenerated directly from checked-in code.
4. **In-memory worker and session state:** `workers/adb_worker.py` stores `last_seen_id` in memory, and `app/nlp/chat_engine.py` stores LLM conversation history (`_SESSIONS`) in memory; neither survives process restarts or scales across multiple API workers.
5. **Unus# 7. Developer Runbook and Known Gaps

## Environment setup

Copy [.env.example](../.env.example) to `.env` in the repository root before starting Docker Compose:

```bash
cp .env.example .env
```

The placeholder defaults in `.env.example` are sufficient for local API and dashboard testing (integrations with placeholder or empty credentials skip outbound network calls). Populate real credentials only for the external services you plan to exercise.

### Key environment variables

| Variable | Default in `config.py` / Compose | Purpose |
|---|---|---|
| `DATABASE_URL` | `postgresql+asyncpg://renal:renal123@db:5432/renalwatch` | Async SQLAlchemy connection string |
| `AT_API_KEY` | Placeholder | Africa's Talking API key (placeholders skip SMS calls) |
| `AT_USERNAME` | `sandbox` | Africa's Talking account username |
| `AT_SENDER_ID` | `None` | Optional SMS sender ID |
| `WHATSAPP_PROVIDER` | `africastalking` | `africastalking` or `twilio` |
| `WHATSAPP_DEMO_FALLBACK_TO_SMS` | `True` | Routes Africa's Talking chatbot replies over SMS |
| `TWILIO_ACCOUNT_SID` / `TWILIO_AUTH_TOKEN` / `TWILIO_WHATSAPP_FROM` | `""` / `""` / `whatsapp:+14155238886` | Twilio WhatsApp credentials |
| `SMTP_EMAIL` / `SMTP_PASSWORD` | Placeholders | Gmail SMTP credentials (placeholders skip email calls) |
| `EMAIL_RELAY_URL` / `EMAIL_RELAY_TOKEN` | `http://host.docker.internal:8800/send` / `renalwatch-demo-relay` | Host email relay fallback settings |
| `OPENROUTER_API_KEY` | `""` | Enables OpenRouter LLM mode in the chatbot when set |
| `OPENROUTER_MODEL` | `meta-llama/llama-3.1-8b-instruct:free` | OpenRouter model identifier |
| `DOCTOR_PHONE` / `DOCTOR_EMAIL` | `+254700000000` / `doctor@hospital.com` | Destination contacts for doctor alerts and symptom summaries |
| `WEARABLE_PATIENT_ID` | `1` | Target patient ID for `workers/adb_worker.py` |
| `RENALWATCH_API_URL` | `http://api:8000/readings/` | Readings endpoint URL used by `workers/adb_worker.py` |
| `NGROK_AUTHTOKEN` | Required by `ngrok` service | Auth token for the `ngrok` container in `docker-compose.yml` |

## Starting the local stack

### Backend services (Docker Compose)

Start the core services (`db`, `email-relay`, `api`, `ngrok`):

```bash
docker compose up -d
```

Optionally start the background worker services (`adb-worker` and `scheduler`):

```bash
docker compose --profile workers up -d adb-worker scheduler
```

Default host ports and service roles in `docker-compose.yml`:

- **FastAPI API & Swagger UI (`api`):** `http://localhost:8001` (`http://localhost:8001/docs`)
- **PostgreSQL (`db`):** `localhost:5436` (user `renal`, database `renalwatch`)
- **Email relay (`email-relay`):** `localhost:8800` (runs with `network_mode: host` so the API container can relay SMTP traffic via `host.docker.internal` if container bridge networking blocks outbound SMTP)
- **ngrok tunnel (`ngrok`):** `http://localhost:4040` inspector (exposes `api:8000` over HTTPS so external SMS/WhatsApp providers can reach `POST /chatbot/webhook`)

### Database migrations

Apply the Alembic schema before creating patients or readings on a fresh database:

```bash
docker compose exec api alembic upgrade head
```

### Frontend (Vite dev server)

From `frontend/` (`frontend/package.json` defines `dev`, `build`, `lint`, and `preview`):

```bash
cd frontend
npm install
npm run dev
```

Set `VITE_API_BASE_URL` if the API is not running at `http://localhost:8001`.

## Quickstart API examples

A fresh PostgreSQL database starts empty (there is no seed script). After running `alembic upgrade head`, create a patient, submit a BP reading, and exercise the chatbot webhook:

```bash
# 1. Create a patient
curl -X POST http://localhost:8001/patients/ \
  -H "Content-Type: application/json" \
  -d '{"name":"Jane Doe","phone":"+254700000001","email":"jane@example.com","age":54,"ckd_stage":3}'

# 2. Submit a BP reading (triggers analysis and, for stage2/stage3/spikes, alert creation)
curl -X POST http://localhost:8001/readings/ \
  -H "Content-Type: application/json" \
  -d '{"patient_id":1,"systolic":165,"diastolic":102,"timestamp":"2026-03-28T12:00:00Z","source":"manual"}'

# 3. Exercise the form-encoded chatbot webhook
curl -X POST http://localhost:8001/chatbot/webhook \
  -d "From=+254700000001" \
  -d "Body=hello"
```

## Smoke-test checklist

- [ ] `GET http://localhost:8001/health` returns `{"status": "ok"}`.
- [ ] Swagger UI loads at `http://localhost:8001/docs`.
- [ ] `alembic upgrade head` completes without errors.
- [ ] `POST /patients/` creates a test patient and `GET /patients/` returns it.
- [ ] `POST /readings/` persists a reading with populated `anomaly_score`, `is_anomaly`, `fuzzy_severity`, and `explanation`.
- [ ] Submitting a Stage 2 or Stage 3 reading creates an `Alert` record retrievable via `GET /alerts/{patient_id}`.
- [ ] Frontend renders `/`, `/alerts`, `/reminders`, and `/patients/{id}` against live API responses.
- [ ] `POST /chatbot/webhook` accepts form-encoded test payloads and updates `symptom_logs`.
- [ ] Notification integrations (Africa's Talking, Twilio, SMTP/relay) and `adb-worker` succeed when configured for the target environment.

## Known gaps and technical discrepancies

1. **Patient detail field mismatch:** `PatientDetailPage.jsx` accesses `alert.type` and `reminder.type`, whereas `GET /dashboard/patients/{patient_id}` returns `alert_type` and `reminder_type`.
2. **Static UI controls on overview and detail pages:** Filter `<select>` dropdowns on `PatientOverviewPage.jsx` and the `Call Patient` button on `PatientDetailPage.jsx` do not have handlers wired.
3. **Missing training scripts:** `ml/training/` contains no training source files in the repository, so `.pkl` artifacts in `ml/models/` cannot be regenerated directly from checked-in code.
4. **In-memory worker and session state:** `workers/adb_worker.py` stores `last_seen_id` in memory, and `app/nlp/chat_engine.py` stores LLM conversation history (`_SESSIONS`) in memory; neither survives process restarts or scales across multiple API workers.
5. **Unused chatbot config fields:** `app/core/config.py` includes `openrouter_base_url`, `chatbot_model_enabled`, `chatbot_model_name`, and `chatbot_model_max_tokens`, which are not referenced by `app/nlp/chat_engine.py`.
6. **No authentication layer:** Neither the FastAPI routes nor the React dashboard implements authentication or access control.
7. **No automated tests or seed scripts:** No test suite or database seeding script is currently checked into the repository, and `frontend/src/data/mockData.js` is unused.
8. **Root `fitPro.db` / `fitPro_live.db` artifacts:** Sample SQLite files exist in the repository root; verify their contents before sharing or deploying outside local devel`opment.

6. **No authentication layer:** Neither the FastAPI routes nor the React dashboard implements authentication or access control.
7. **No automated tests or seed scripts:** No test suite or database seeding script is currently checked into the repository, and `frontend/src/data/mockData.js` is unused.
8. **Root `fitPro.db` / `fitPro_live.db` artifacts:** Sample SQLite files exist in the repository root; verify their contents before sharing or deploying outside local development.
