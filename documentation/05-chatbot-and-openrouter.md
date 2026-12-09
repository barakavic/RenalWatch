# 5. Chatbot and OpenRouter

## Incoming message path

The chatbot route is `POST /chatbot/webhook`. The handler expects form-encoded data, extracts a sender and message from common provider field names, strips a `whatsapp:` prefix if present, and calls `process_whatsapp_message()`.

The service normalizes the phone number and looks for a matching patient. If no patient is found, it sends a registration message. For a registered patient, it chooses a model-backed flow when an OpenRouter API key is configured; otherwise it runs a fixed-step check-in.

```mermaid
flowchart TD
    In["Provider webhook message"] --> Route["POST /chatbot/webhook"]
    Route --> Normalize["Normalize sender and find patient"]
    Normalize -->|No patient| Unknown["Send not-registered response"]
    Normalize -->|Patient found| Key{"OpenRouter API key present?"}
    Key -->|Yes| Model["Generate follow-up via OpenRouter"]
    Model --> Extract["Extract ratings and notes as JSON"]
    Extract -->|Request/parse issue| Heuristic["Local heuristic fallback"]
    Key -->|No| Steps["Fixed-step check-in state machine"]
    Heuristic --> Validate["Validate ratings 1–10"]
    Steps --> Validate
    Validate --> Save["Save symptom log"]
    Save -->|Complete or escalation flag| Doctor["Notify doctor through configured service"]
    Save --> Reply["Send chatbot response"]
```

## What symptoms does it collect?

The code handles fatigue, pain, leg/ankle swelling, nausea, and optional free-text notes. Ratings are validated as integers from 1 to 10 before being applied to the symptom record.

The fixed-step flow stores progress in `SymptomLog.chat_step`. The model flow uses a per-phone conversation history held in an in-process Python dictionary, then persists extracted symptom values and notes in the database.

## OpenRouter and the Liquid question

OpenRouter is an API service used by the chatbot code to send chat-completion requests to a configured model. `app/nlp/chat_engine.py` posts to the OpenRouter chat completions endpoint. The model identifier is obtained from application settings.

The checked-in default in `app/core/config.py` is `meta-llama/llama-3.1-8b-instruct:free`. I did **not** find a Liquid/LFM model identifier in the source files inspected. Therefore, the checked code supports an OpenRouter-configured model, but it does not prove that the hackathon deployment used Liquid.

If the team used Liquid through OpenRouter in a demo, verify the exact model ID in the deployment configuration or `.env` and document it as the demo setting. “Free” availability, limits, and terms can change. Keep the OpenRouter key secret. Do not send real patient data to an external model without an explicit privacy/security review.

## Model-backed versus fallback behavior

When an OpenRouter key is present, the code asks the model to converse and then makes a second model call asking it to extract structured symptom values. The code strips markdown fences, parses JSON, and validates ratings. If the API call or extraction fails, the code uses local heuristic extraction and a rule-based next question.

Without a key, `chatbot_service.py` follows the fixed question sequence. It asks for fatigue, pain, swelling, nausea, and notes, stores each answer, then notifies the doctor when complete.

This fallback provides resilience but is not equivalent to a robust language model. Keyword/rating heuristics can misunderstand natural language and should be tested.

## Reliability and privacy caveats

- The model conversation history is in memory; process restarts or multiple API processes may lose or split that context.
- The API key must be supplied securely at runtime.
- External AI output can be inaccurate or inconsistent; extracted values should be validated and not treated as clinical judgment.
- The code has emergency-signal keyword checks, but this should not be represented as a clinically validated triage system.
- Test using synthetic messages and a sandbox number, not real patient information.