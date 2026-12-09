# 2. Smartwatch Data and ADB

## Overview

RenalWatch ingests smartwatch blood-pressure measurements through the **Android Debug Bridge (ADB)** rather than reading directly over Bluetooth. The companion Android app (`fitPro`) syncs measurements from the watch into an on-device SQLite database, which RenalWatch copies locally and polls for new rows:

1. The watch records a blood-pressure measurement and syncs it to the Android `fitPro` app.
2. The app stores the entry in its SQLite database on the phone.
3. `adb pull` copies that SQLite file to the worker host or container.
4. The worker queries the newest row and submits it to `POST /readings/`.

```mermaid
sequenceDiagram
    participant Watch
    participant App as Android fitPro app
    participant PhoneDB as Phone SQLite DB
    participant Worker as ADB worker
    participant Local as Local SQLite copy
    participant API as FastAPI /readings/
    Watch->>App: Synchronize measurement
    App->>PhoneDB: Insert measurement row
    Worker->>PhoneDB: adb pull remote path
    PhoneDB-->>Local: Copy database locally
    Worker->>Local: Query latest MEASURE_BLOOD_MODEL row
    Worker->>API: POST reading payload (source: "wearable")
```

## Implementation files

- `app/integrations/zfit_adb.py` — provides `pull_db()` (runs `adb pull` with a 10-second timeout) and `get_latest_bp()` (queries the local SQLite file).
- `workers/adb_worker.py` — runs the polling loop, tracks `last_seen_id`, converts millisecond timestamps to UTC ISO-8601 strings, and posts new rows to the API.
- `scripts/fitpro_sync.py` — standalone sync script that pulls the remote SQLite file to a temporary path and atomically replaces the local file on a fixed interval.
- `app/core/config.py` — defines default settings for ADB paths, polling intervals, API URL, and target patient ID.
- `docker-compose.yml` — defines the `adb-worker` service under the `workers` Compose profile.

## Database query and payload mapping

`get_latest_bp()` executes the following SQLite query against `FITPRO_LOCAL_PATH`:

```sql
SELECT _id, DATE, H_BLOOD, L_BLOOD
FROM MEASURE_BLOOD_MODEL
ORDER BY _id DESC
LIMIT 1
```

The worker unpacks the row as `(_id, timestamp_ms, systolic, diastolic)`, converts `timestamp_ms / 1000.0` to a timezone-aware UTC `datetime`, and sends:

```json
{
  "patient_id": 1,
  "systolic": 140,
  "diastolic": 90,
  "timestamp": "2026-03-28T12:00:00+00:00",
  "source": "wearable"
}
```

## Worker polling behavior

- On each iteration (default `ADB_POLL_INTERVAL=30` seconds), if `ADB_PULL_ENABLED` is truthy (`1`, `true`, `yes`, `on`), the worker calls `pull_db()`.
- It reads the latest row via `get_latest_bp()` and compares `_id` against `last_seen_id`.
- When `_id != last_seen_id`, it sends `POST` to `RENALWATCH_API_URL` with a 10-second HTTP timeout.
- `last_seen_id` is updated only when the API returns HTTP `200` or `201`.
- Because `last_seen_id` is held in memory, restarting the worker causes the most recent `_id` to be re-submitted once if the local database is still present.

## Configuration reference

Settings are loaded from environment variables / `.env` via `app/core/config.py` and `os.getenv` in `workers/adb_worker.py`:

| Variable | Default | Description |
|---|---|---|
| `ADB_PULL_ENABLED` | `True` | Enables `adb pull` before reading the local SQLite file |
| `ADB_POLL_INTERVAL` | `30` | Polling interval in seconds for `workers/adb_worker.py` |
| `WEARABLE_PATIENT_ID` | `1` | Target `patient_id` attached to ingested wearable readings |
| `RENALWATCH_API_URL` | `http://api:8000/readings/` | Readings endpoint URL used by the worker |
| `FITPRO_REMOTE_PATH` | `/sdcard/Android/data/com.legend.simsonlab.app.android/db/fitPro` | Source SQLite database path on the Android device |
| `FITPRO_LOCAL_PATH` | `fitPro.db` | Destination SQLite path on the local filesystem |
| `FITPRO_SYNC_INTERVAL` | `10` | Polling interval in seconds for `scripts/fitpro_sync.py` |

## Troubleshooting

- **Local database not found:** Confirm `FITPRO_LOCAL_PATH` exists or that `ADB_PULL_ENABLED=true` and `adb pull` succeeds.
- **ADB pull fails:** Verify USB debugging is enabled, the device is authorized (`adb devices`), and `adb` is reachable from the worker environment (inside the `adb-worker` container, USB/ADB device access requires appropriate host device mapping or an ADB server connection).
- **SQLite query error:** Confirm the pulled file is a valid SQLite database containing `MEASURE_BLOOD_MODEL` with columns `_id`, `DATE`, `H_BLOOD`, and `L_BLOOD`.
- **API connection error:** Ensure the `api` service is running and `RENALWATCH_API_URL` matches the network context (`http://api:8000/readings/` inside Docker Compose, `http://localhost:8001/readings/` from the host).
- **Wrong target patient:** Verify `WEARABLE_PATIENT_ID` matches an existing row in the `patients` table before starting the worker.
