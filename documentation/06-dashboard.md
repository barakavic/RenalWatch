# 6. Dashboard and Frontend

## Stack and API client

The web interface in `frontend/` is built with React 18, Vite, React Router, Tailwind CSS, `lucide-react`, and `date-fns`.

`frontend/src/lib/api.js` reads `VITE_API_BASE_URL` (defaulting to `http://localhost:8001`) and exposes four read endpoints:

- `getDashboardOverview()` → `GET /dashboard/overview`
- `getDashboardPatient(patientId)` → `GET /dashboard/patients/{patientId}`
- `getDashboardAlerts()` → `GET /dashboard/alerts`
- `getDashboardReminders()` → `GET /dashboard/reminders`

```mermaid
flowchart LR
    User["Dashboard user"] --> OverviewPage["/ (PatientOverviewPage)"]
    User --> DetailPage["/patients/:patientId (PatientDetailPage)"]
    User --> AlertsPage["/alerts (AlertsPage)"]
    User --> RemindersPage["/reminders (RemindersPage)"]

    subgraph Frontend["React / Vite Frontend"]
        OverviewPage --> Client["frontend/src/lib/api.js"]
        DetailPage --> Client
        AlertsPage --> Client
        RemindersPage --> Client
    end

    subgraph Backend["FastAPI /dashboard Router"]
        OverviewRoute["GET /dashboard/overview"]
        DetailRoute["GET /dashboard/patients/{patient_id}"]
        AlertsRoute["GET /dashboard/alerts"]
        RemindersRoute["GET /dashboard/reminders"]
    end

    Client -->|"getDashboardOverview()"| OverviewRoute
    Client -->|"getDashboardPatient(id)"| DetailRoute
    Client -->|"getDashboardAlerts()"| AlertsRoute
    Client -->|"getDashboardReminders()"| RemindersRoute

    OverviewRoute --> DB[("PostgreSQL")]
    DetailRoute --> DB
    AlertsRoute --> DB
    RemindersRoute --> DB
```

## Pages and behavior

Routes are defined in `frontend/src/app/App.jsx`:

### `/` — Patient overview (`PatientOverviewPage.jsx`)

- Polls `GET /dashboard/overview` every 5 seconds.
- Displays four KPI cards: `Total Patients`, `Critical Risk`, `High Risk`, and `Active Today`.
- Renders a patient table sorted on the backend by descending risk rank and name, showing contact info, age, CKD stage, risk badge, latest BP, relative timestamp, and a link to the patient detail view.
- Supports client-side text search across `name`, `phone`, and `email`. (The toolbar's CKD stage, risk level, and date-range `<select>` elements are currently static UI controls without filtering logic.)

### `/patients/:patientId` — Patient detail (`PatientDetailPage.jsx`)

- Polls `GET /dashboard/patients/{patientId}` every 5 seconds.
- Renders:
  - an inline SVG `MiniTrendChart` plotting systolic and diastolic readings;
  - summary cards for latest BP, CKD stage, and risk level;
  - a reading history table (`timestamp`, `BP`, `source`, `anomaly`, `severity`);
  - a clinical insight panel showing `anomaly_status`, `anomaly_score`, and `clinical_explanation` (falling back to `summary`);
  - active alerts, the most recent symptom log (fatigue, pain, swelling, nausea, notes), and reminder status items.
- The `Call Patient` button in the header is currently a static button without an event handler.

### `/alerts` — Alerts center (`AlertsPage.jsx`)

- Fetches `GET /dashboard/alerts` on mount.
- Displays counts (`Critical`, `High`, `Unresolved`, `Today`) and a table of alerts (`patient_name`, `alert_type`, `severity`, `explanation`, `sent_via`, `triggered_at`, and a patient link).

### `/reminders` — Reminders (`RemindersPage.jsx`)

- Fetches `GET /dashboard/reminders` on mount.
- Displays counts (`Due Today`, `Sent`, `Pending`, `Active`) and a table of scheduled reminders (`patient_name`, `reminder_type`, `scheduled_at`, `status`, `message`, and a patient link).

## Backend risk-level derivation

In `app/api/routes/dashboard.py`, `_risk_label()` derives a patient's `risk_level` from the latest alert's `severity` if an alert exists, or from the latest reading's `fuzzy_severity` otherwise:

| Source severity / label | Derived `risk_level` |
|---|---|
| `critical`, `stage3` | `critical` |
| `high`, `stage2` | `high` |
| `medium`, `stage1`, `elevated` | `medium` |
| `normal`, `low`, or missing | `low` |

## Known UI/API contract mismatches

- **Field names on `PatientDetailPage.jsx`:** `GET /dashboard/patients/{patient_id}` serializes `alert_type` on alerts and `reminder_type` on reminders. `PatientDetailPage.jsx` references `alert.type` (line 271) and `reminder.type` (line 308), which causes a runtime error when rendering populated alerts or reminders on the patient detail view. (`AlertsPage.jsx` and `RemindersPage.jsx` reference `alert_type` and `reminder_type` correctly.)
- **KPI approximations in `/dashboard/alerts` and `/dashboard/reminders`:** `unresolved` and `today` on `/dashboard/alerts`, and `due_today` on `/dashboard/reminders`, currently return total row counts rather than date- or resolution-filtered counts.
