# RenalWatch Documentation

This directory provides technical documentation for the RenalWatch repository, covering system architecture, data ingestion, blood-pressure analysis, backend APIs, chatbot workflows, the web dashboard, and local development setup.

## Contents

1. [Project overview and architecture](01-project-overview.md) — system scope, repository layout, architectural layers, and core data flow.
2. [Smartwatch data and ADB](02-smartwatch-and-adb.md) — Android companion database extraction via ADB and worker ingestion.
3. [Blood-pressure analysis](03-blood-pressure-analysis.md) — feature engineering, Isolation Forest inference, spike rules, severity classification, and alerting.
4. [Backend APIs and integrations](04-backend-apis-and-integrations.md) — FastAPI endpoints, PostgreSQL schema, scheduler, and external messaging providers.
5. [Chatbot and OpenRouter](05-chatbot-and-openrouter.md) — webhook handling, LLM-backed symptom extraction, fallback state machine, and escalation checks.
6. [Dashboard](06-dashboard.md) — React/Vite frontend views, API consumption, and known UI/API contract gaps.
7. [Developer runbook and known gaps](07-runbook-and-open-questions.md) — local startup, configuration reference, smoke-test checklist, and current technical limitations.
8. [System architecture reference](RenalWatch_Architecture.md) — consolidated technical reference covering models, routes, services, ML/NLP, workers, Docker setup, and contracts.

## Scope

Files `01`–`07` are topic-focused guides with diagrams and operational notes, while [RenalWatch_Architecture.md](RenalWatch_Architecture.md) provides a consolidated single-file reference for schemas, routes, services, and contracts. These documents reflect the source code on the `main` branch.

> **Prototype notice:** RenalWatch is an experimental monitoring prototype. It is not a medical device or diagnostic tool, and its outputs must not be used for clinical decision-making.
