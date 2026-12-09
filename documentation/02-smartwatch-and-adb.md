# 2. Smartwatch Data and ADB

## What ADB means

ADB is the **Android Debug Bridge**, a developer tool that lets a computer communicate with an Android device. RenalWatch uses the `adb` command to copy the smartwatch companion app's database from the connected Android phone to a local file the worker can read.

ADB does not read data directly from the watch over Bluetooth. The intended chain is:

1. The watch records a measurement.
2. The watch synchronizes with its Android companion app.
3. The phone app stores the measurement in a SQLite database.
4. The RenalWatch worker pulls a copy of that database using ADB.
5. The worker reads the newest row and sends it to the RenalWatch API.

```mermaid
sequenceDiagram
    participant Watch
    participant App as Android fitPro app
    participant PhoneDB as SQLite DB on phone
    participant Worker as RenalWatch ADB worker
    participant Local as Local SQLite copy
    participant API as FastAPI
    Watch->>App: Synchronize measurement
    App->>PhoneDB: Save measurement row
    Worker->>PhoneDB: adb pull remote database file
    PhoneDB-->>Local: Copy database to worker environment
    Worker->>Local: Query newest MEASURE_BLOOD_MODEL row
    Worker->>API: POST new reading to /readings/
```

## Code path

- `app/integrations/zfit_adb.py` contains `pull_db()` and `get_latest_bp()`.
- `workers/adb_worker.py` runs the polling loop, tracks the last-seen row ID, converts the timestamp, and posts a new row to the API.
- `app/core/config.py` defines settings including remote/local database paths, polling interval, pull enablement, target patient ID, and API URL.
- `docker-compose.yml` defines an optional `adb-worker` service under the `workers` profile.

## What the current code reads

The checked-in integration queries:

```sql
SELECT _id, DATE, H_BLOOD, L_BLOOD
FROM MEASURE_BLOOD_MODEL
ORDER BY _id DESC
LIMIT 1
```

The worker interprets the returned values as row ID, timestamp in milliseconds, systolic value, and diastolic value. It converts the timestamp to UTC and sends a JSON reading with `source: "wearable"`.

**Documentation discrepancy:** `RenalWatch_Architecture.md` contains an older column description using different column names. The current source uses `H_BLOOD` and `L_BLOOD`; validate those names against the actual phone database before relying on live ingestion.

## Worker behavior

The worker loops at the configured interval (default 30 seconds in the settings). If ADB pulling is enabled, it tries to refresh the local DB. It queries the latest measurement and compares its `_id` with the last successfully posted ID. If the ID is new, the worker sends the reading to the API. It records that ID as seen only after the API returns HTTP 200 or 201.

A successful worker start does not prove ADB access works. The device must be reachable, USB debugging/developer setup must be correct, the `adb` executable must be available to the process, and the phone app path and database schema must match.

## Configuration and demo safety

Relevant settings include `ADB_PULL_ENABLED`, `ADB_POLL_INTERVAL`, `WEARABLE_PATIENT_ID`, `RENALWATCH_API_URL`, `FITPRO_REMOTE_PATH`, and `FITPRO_LOCAL_PATH` (environment-variable names should be checked against the settings loader/configuration before use).

Before running the worker:

- Confirm the connected phone is the intended test device.
- Confirm `WEARABLE_PATIENT_ID` maps to the synthetic/demo patient, not another person.
- Confirm the DB file contains no data that must not be copied or shared.
- Use synthetic or explicitly approved readings for demos.
- Do not upload a live phone database or its contents into an AI tool or public issue.

## Troubleshooting checklist

- **No local DB file:** check `FITPRO_LOCAL_PATH`, whether ADB pull is enabled, and worker logs.
- **ADB command fails:** check device authorization/connectivity and that ADB exists in the worker environment.
- **SQLite query fails:** check the DB path, table name, and actual column names.
- **Reading repeats or is missing:** inspect newest `_id`, poll interval, API URL, and API response code.
- **Reading attaches to wrong patient:** inspect `WEARABLE_PATIENT_ID` before starting the worker.
- **API connection error:** confirm API container is healthy and use the correct in-network URL for the worker.