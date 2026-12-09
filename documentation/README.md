# RenalWatch Documentation

This folder is the modular onboarding guide for RenalWatch. Start with the project overview, then follow the data path that interests you.

## Reading order

1. [Project overview and architecture](01-project-overview.md) — purpose, system layers, and end-to-end flows.
2. [Smartwatch data and ADB](02-smartwatch-and-adb.md) — how the phone database is pulled and readings reach the API.
3. [Blood-pressure analysis](03-blood-pressure-analysis.md) — feature engineering, Isolation Forest, pickle artifacts, fuzzy/rule-based classification, and alerts.
4. [Backend APIs and integrations](04-backend-apis-and-integrations.md) — routes, database, notifications, and external services.
5. [Chatbot and OpenRouter](05-chatbot-and-openrouter.md) — conversation handling, model calls, fallback behavior, and the Liquid question.
6. [Dashboard](06-dashboard.md) — how the React UI gets and presents API data.
7. [Developer runbook and verification checklist](07-runbook-and-open-questions.md) — startup notes, known gaps, and what to verify before demos.

## Accuracy and status

These pages describe the checked-in source code as observed on the `main` branch, not a guarantee that every integration works in a live environment. Older architecture notes may describe intended or previous behavior. Differences and unverified assumptions are called out so new members can distinguish implemented code from demonstrated functionality.

**RenalWatch is a prototype. It is not a medical device or diagnostic tool, and its output is not medical advice.**