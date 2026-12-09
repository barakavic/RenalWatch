# 7. Developer Runbook and Open Questions

## Starting the local stack

The repository’s `docker-compose.yml` defines PostgreSQL, the FastAPI API, an email relay, ngrok, and optional workers. It references a `.env` file and `NGROK_AUTHTOKEN`. The root README refers to `.env.example`; check that file exists in the checked-out branch before telling new contributors to copy it.

The documented Compose commands are:

```bash
docker compose up -d
docker compose --profile workers up -d adb-worker scheduler
```

The first command starts the default services. The second explicitly starts worker-profile services; the ADB worker additionally requires a working Android/ADB setup. The API is mapped to host port `8001`, and the frontend API helper defaults to `http://localhost:8001`.

For the frontend, inspect `frontend/package.json`; its scripts include `dev`, `build`, `lint`, and `preview`. Confirm exact install/start instructions and API configuration with a teammate who has run the current branch from a clean checkout.

Do not infer that the whole application works just because Docker reports containers as started. Database migrations, missing environment variables, hardware access, provider credentials, and network setup can still block specific workflows.

## Meetup verification checklist

Record each item as **Pass**, **Fail**, or **Not tested**. Include who tested it and what environment was used.

- [ ] API starts and `/health` responds.
- [ ] Interactive API docs are reachable at the expected local URL.
- [ ] Frontend starts and can reach the API.
- [ ] A synthetic patient can be created or loaded.
- [ ] A synthetic/manual BP reading can be submitted and retrieved.
- [ ] Reading analysis fields are saved and visible.
- [ ] Dashboard overview and patient detail load with sample data.
- [ ] Alert record creation behaves as expected.
- [ ] Notification delivery has been tested in a sandbox.
- [ ] Chatbot webhook can be exercised safely with a test identity.
- [ ] OpenRouter model ID in the live demo is confirmed.
- [ ] Liquid usage, if any, is confirmed from deployment configuration.
- [ ] ADB works with the intended demo phone and correct database schema.
- [ ] `WEARABLE_PATIENT_ID` points to the intended demo patient.
- [ ] Team has labeled each major feature working, in progress, planned, or not tested.

## Open questions and known discrepancies

1. **Liquid model:** Checked-in configuration defaults to `meta-llama/llama-3.1-8b-instruct:free`. Confirm whether Liquid was used in a separate environment and record the exact model identifier.
2. **ADB schema:** Current integration reads `H_BLOOD` and `L_BLOOD`; older architecture documentation lists other names. Verify against the actual phone DB.
3. **Severity thresholds:** Current code uses `stage3` and systolic >=180 or diastolic >=110. Older architecture notes use different terminology/thresholds. Agree on intended behavior and seek appropriate clinical review.
4. **Dashboard contract:** Backend serializers and frontend display code may disagree on alert/reminder field names. Test populated pages.
5. **Model training provenance:** Confirm training script, data source, feature order, package versions, date, and evaluation for the committed pickle artifacts.
6. **Environment example:** The README mentions `.env.example`; verify it exists, is complete, and contains placeholders only.
7. **External providers:** Verify whether Africa’s Talking, Twilio, SMTP/email relay, and OpenRouter are configured for sandbox or live use.
8. **Database files:** Treat committed `fitPro.db` files as potentially sensitive until reviewed. Do not redistribute their contents without approval.

## Safe contribution practices

- Never commit credentials, `.env`, or real patient information.
- Use synthetic data for local work and demos.
- Load only trusted pickle artifacts.
- When changing model features, update training, artifacts, inference, and tests together.
- When changing API fields, update backend schemas/routes and frontend consumers together.
- Record manual verification steps when automated tests do not cover a workflow.
- Update this documentation when code changes; label unverified claims clearly.
- Keep clinical claims and medical thresholds under review. This prototype is not a diagnostic tool.