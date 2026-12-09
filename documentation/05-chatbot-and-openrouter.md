# 5. Chatbot and OpenRouter

## Incoming message path

The chatbot webhook is exposed at `POST /chatbot/webhook` (`app/api/routes/chatbot.py`), with `GET /chatbot/webhook` returning `{"status": "ready"}`. The `POST` handler parses `application/x-www-form-urlencoded` payloads and checks common provider field names:

- **Sender:** `From`, `from`, `WaId`, `phoneNumber`, `phone`, or `sender`
- **Message body:** `Body`, `text`, `body`, or `message`

After stripping any `whatsapp:` prefix, `process_whatsapp_message()` in `app/services/chatbot_service.py` normalizes the phone number (`0xxxxxxxxx` and `254...` are normalized to `+254...`) and matches it against registered patients in PostgreSQL. Unregistered numbers receive a rejection reply.

For registered patients, routing depends on `is_model_available()`:

- If `OPENROUTER_API_KEY` is configured, messages are routed to `_process_model_message()`.
- Otherwise, messages are handled by the fixed-step state machine in `process_whatsapp_message()`.

```mermaid
flowchart TD
    In["Provider webhook POST"] --> Route["POST /chatbot/webhook"]
    Route --> Normalize["Normalize phone and look up patient"]
    Normalize -->|Not found| Unknown["Reply: number not registered"]
    Normalize -->|Found| Key{"OPENROUTER_API_KEY set?"}
    Key -->|Yes| Model["Call OpenRouter for conversational reply"]
    Model --> Extract["Call OpenRouter for JSON symptom extraction"]
    Extract -->|API or JSON error| Heuristic["Local heuristic fallback"]
    Key -->|No| Steps["Fixed-step check-in state machine"]
    Heuristic --> Validate["Coerce ratings 1-10"]
    Steps --> Validate
    Validate --> Save["Update SymptomLog in PostgreSQL"]
    Save -->|Complete or emergency signal| Doctor["Notify doctor via SMS / email"]
    Save --> Reply["Send reply via configured WhatsApp provider"]
```

## Collected symptom fields

The chatbot populates a `SymptomLog` record (`app/models/symptom_log.py`):

- `fatigue` (integer 1–10)
- `pain_level` (integer 1–10)
- `swelling` (integer 1–10, leg/ankle swelling)
- `nausea` (integer 1–10)
- `notes` (free-text summary or patient note)
- `chat_step` (tracks state-machine progress or `"model"` / `"done"`)

All numeric ratings are coerced and bounded to `1..10` before saving.

## OpenRouter configuration and flow

`app/nlp/chat_engine.py` uses `httpx.post` to call `https://openrouter.ai/api/v1/chat/completions` with the configured `settings.openrouter_model` (default: `meta-llama/llama-3.1-8b-instruct:free`), `max_tokens=200`, and `temperature=0.5`.

> **Configuration note:** `app/core/config.py` defines `openrouter_base_url` (`https://openrouter.ai/api/v1`) as well as `chatbot_model_enabled`, `chatbot_model_name`, and `chatbot_model_max_tokens`, while `app/nlp/chat_engine.py` currently posts directly to `https://openrouter.ai/api/v1/chat/completions` using `openrouter_api_key` and `openrouter_model`.

For each patient message in model mode:

1. Conversation turns are stored per phone number in the in-memory `_SESSIONS` dictionary.
2. `_call_openrouter()` generates an empathetic single-question reply using `CHAT_PROMPT`.
3. `extract_values()` makes a second OpenRouter call using `EXTRACT_PROMPT` to extract `fatigue`, `pain_level`, `swelling`, `nausea`, `notes`, and `complete` as JSON, stripping markdown code fences if present.
4. `_has_emergency_signal()` checks the user's message for urgent keywords (`chest pain`, `shortness of breath`, `cannot breathe`, `can't breathe`, `fainting`, `passed out`) and sets `escalate = True`.
5. When `done` or `escalate` is `True`, `notify_doctor_symptoms()` sends an SMS/email summary to the configured doctor contacts. When `done` is `True`, `reset_chat_session()` clears the in-memory session.

## Fallback behavior

Two fallback layers exist:

1. **OpenRouter error fallback (`_fallback_followup`):** If the chat or JSON-extraction call fails or returns invalid JSON, `chat_engine.py` falls back to `_heuristic_extract()` (keyword matching + regex extraction of integers `1..10`) and `_next_question()` (asks for the next missing symptom rating or prompts on emergency keywords).
2. **No-API-key state machine (`chatbot_service.py`):** When `OPENROUTER_API_KEY` is empty, `process_whatsapp_message()` uses `SymptomLog.chat_step` in PostgreSQL to step sequentially through `start` → `fatigue` → `pain` → `swelling` → `nausea` → `notes` → `done`, using `app/nlp/parser.py` for greetings, help keywords, and integer extraction.

## Operational limitations

- **In-memory model sessions:** `_SESSIONS` is stored in Python process memory. Restarting the API container or running multiple worker processes will lose or partition active LLM conversation history.
- **Heuristic extraction:** The keyword-based fallback (`_heuristic_extract`) relies on explicit symptom keywords appearing in the same line as a `1–10` number and is less flexible than LLM extraction for conversational phrasing.
- **Emergency keyword checks:** `_has_emergency_signal()` performs simple substring matching on a fixed list of phrases and is not a clinical triage engine.
