# 6. Dashboard and Data Presentation

## Frontend/backend connection

The dashboard is a React/Vite frontend in `frontend/`. `frontend/src/lib/api.js` defines the API base URL as `VITE_API_BASE_URL`, defaulting to `http://localhost:8001`, and calls dashboard endpoints on the FastAPI backend.

```mermaid
flowchart LR
    User["Care-team dashboard user"] --> React["React/Vite frontend"]
    React --> Client["frontend/src/lib/api.js"]
    Client -->|GET /dashboard/overview| Overview["FastAPI overview route"]
    Client -->|GET /dashboard/patients/{id}| Detail["FastAPI patient detail route"]
    Client -->|GET /dashboard/alerts| Alerts["FastAPI alerts route"]
    Client -->|GET /dashboard/reminders| Reminders["FastAPI reminders route"]
    Overview --> DB[("PostgreSQL")]
    Detail --> DB
    Alerts --> DB
    Reminders --> DB
    DB --> Overview
    DB --> Detail
    DB --> Alerts
    DB --> Reminders
    Overview --> React
    Detail --> React
    Alerts --> React
    Reminders --> React
```

## Patient overview

`frontend/src/pages/PatientOverviewPage.jsx` requests `/dashboard/overview` and refreshes it every five seconds. The page displays KPI cards and a patient table with items such as patient name, age, CKD stage, risk label, latest BP, last-reading time, and contact details. It also supports searching patient rows and links to a patient detail page.

The backend overview route derives a risk label from the latest alert when available; otherwise it uses the latest reading’s fuzzy severity. This label is a software summary and not a validated clinical risk assessment.

## Patient detail

`frontend/src/pages/PatientDetailPage.jsx` requests `/dashboard/patients/{patient_id}` and refreshes every five seconds. The page is designed to show:

- blood-pressure trend chart;
- latest reading, CKD stage, and risk label;
- reading history with source, anomaly status, and severity;
- summary/clinical explanation;
- alerts;
- latest symptom log;
- reminders.

The chart is a visual representation of returned reading records. It does not check the measurement device or validate the medical meaning of a trend.

## Alerts and reminders views

The backend also exposes dashboard endpoints for alert and reminder lists. Frontend pages exist for alerts and reminders. Confirm their live behavior against the actual API response before relying on them in a presentation.

## Contract mismatches to test

The backend dashboard serializer uses names such as `alert_type` and `reminder_type`. The patient detail frontend contains references to `alert.type` and `reminder.type` in some display code. Verify that the frontend and backend field names agree in the running version; a mismatch can result in missing labels even when records exist.

Test empty and partial states as well as a populated demo:

- no patients;
- patient with no readings;
- reading without alert;
- alerts/reminders present;
- missing symptom log;
- API unavailable or wrong base URL.

## Dashboard does not equal clinical validation

The dashboard presents backend data and calculations. It does not improve the measurement quality, validate the model, or make an alert clinically correct. Treat colors, labels, and “risk” summaries as prototype UI until the underlying thresholds and presentation have been reviewed.