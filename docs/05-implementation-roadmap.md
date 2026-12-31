# 05 — Implementation Roadmap & Delivery Plan

This roadmap breaks the build of **Autopilot AI Agent** into five incremental, demoable phases. Each phase produces working, tested software merged through `develop` and promoted to `main` via tagged releases.

```mermaid
flowchart LR
    P0["Phase 0: Foundation & Infra"] --> P1["Phase 1: Core Runtime & Approval UI"]
    P1 --> P2["Phase 2: Email & Calendar Autopilot"]
    P2 --> P3["Phase 3: Docs, CRM & Scheduler"]
    P3 --> P4["Phase 4: Memory, Evals & Production"]
```

---

## Phase 0 — Monorepo Foundation, Infra & CI/CD (`v0.1.0-alpha`)
**Goal**: A clean, reproducible local and CI engineering environment with zero manual setup friction.

### Deliverables
- Scaffold monorepo structure (`apps/web`, `apps/api`, `infra/docker-compose.yml`).
- Provision local PostgreSQL 16 (`pgvector`), Redis 7, and Alembic migration setup.
- Implement core FastAPI app skeleton: config management, structured logging, health checks (`/healthz`, `/readyz`), and OpenTelemetry hook.
- Implement Next.js App Router + TypeScript + Tailwind shell with generated OpenAPI client pipeline.
- Configure GitHub Actions CI workflows:
  - Python: `ruff` lint/format, `mypy` type check, `pytest`
  - TypeScript: `eslint`, `tsc --noEmit`, `vitest`, `next build`
  - Security: secret scanning & dependency audit
- Implement Auth/Workspace foundation and AES-256-GCM OAuth Token Vault module.

### Exit Criteria
- `docker compose up` starts Postgres, Redis, API, Worker, and Web locally.
- Green CI pipeline on PRs to `develop`.

---

## Phase 1 — Core Async Agent Runtime & Approval Inbox (`v0.2.0`)
**Goal**: End-to-end stateful agent execution with live streaming, deterministic Policy Engine, and Human-in-the-Loop (HITL) pause/resume using mock connectors.

### Deliverables
- Database migrations for `agent_runs`, `run_steps`, `tool_calls`, `approval_requests`, `policy_rules`, and `audit_logs`.
- Model-agnostic LLM Provider Adapter (streaming + structured tool calling + token/cost metering).
- Stateful Orchestrator & Redis Worker loop with checkpoint persistence and idempotency keys.
- Policy Engine enforcing Tier 0–3 rules and workspace **Kill Switch**.
- SSE streaming bridge (`Redis Pub/Sub -> FastAPI SSE -> Next.js UI`).
- Next.js UI pages:
  - Command Center chat with live execution timeline
  - Approval Inbox with structured preview cards, inline payload editing, Approve/Reject actions
  - Audit Log viewer

### Exit Criteria
- A multi-step mock workflow pauses cleanly at Tier 2, survives a worker restart, resumes upon user edit-and-approve in the UI, and records an immutable audit trail.

---

## Phase 2 — Email & Calendar Autopilot (`v0.3.0`)
**Goal**: Real daily operational value connecting Google Workspace (Gmail + Google Calendar).

### Deliverables
- Integration Hub UI + Google OAuth2 PKCE connect/disconnect/refresh flow.
- **Gmail Connector**: Search threads, read messages, label/archive (Tier 1/3), create draft (Tier 1), send/reply email (Tier 2).
- **Google Calendar Connector**: List events, check free/busy across timezones, create/update/cancel events (Tier 2).
- Specialist **Inbox Agent** & **Calendar Agent** prompts and tool registries.
- Core user flows:
  - Inbox triage summary & contextual reply drafting
  - Natural-language meeting scheduling ("Find 30m with Alex next week and draft an invite")
  - On-demand pre-meeting brief generation

### Exit Criteria
- Users can connect Gmail & Calendar, run real triage and scheduling commands, edit drafts in the Approval Inbox, and verify zero duplicate sends on retry.

---

## Phase 3 — Docs, CRM & Scheduled Automations (`v0.4.0`)
**Goal**: Cross-app business operations and proactive background autopilot routines.

### Deliverables
- **Docs Connector** (Google Drive and/or Notion): Search, read, summarize, and create structured brief/report pages.
- **CRM Connector** (HubSpot first, behind generic CRM interface): Lookup contacts/deals, log email/meeting activities, detect stale deals, propose field updates (Tier 2).
- **Cron Scheduler & Webhook Engine**:
  - Reliable cron dispatcher with timezone awareness and window deduplication
  - Verified webhook ingestion endpoint (e.g., new Gmail notification / CRM event)
- **Automation Studio UI**: Create, toggle, dry-run, and view history of recurring workflows (e.g., *Morning Executive Briefing*, *Friday CRM Hygiene*).

### Exit Criteria
- At least 3 production-grade recurring automations run unattended on schedule, producing briefings and queued Tier 2 drafts in the Approval Inbox.

---

## Phase 4 — Semantic Memory, Red-Teaming, Evals & Production Launch (`v1.0.0`)
**Goal**: Personalization, hardened security, measurable quality, and production deployment readiness.

### Deliverables
- `pgvector` Semantic & Preference Memory (`memory_items`): automatic extraction of communication preferences, VIP contacts, and recurring context with UI inspection/deletion ("Forget" controls).
- Prompt-injection red-team suite integrated into CI.
- Golden-dataset LLM evaluation harness tracking triage accuracy, scheduling accuracy, and policy adherence.
- OpenTelemetry dashboards (latency, error rates, queue lag, LLM spend per workspace) and alerting.
- Production deployment blueprint (container builds, secret manager integration, Postgres backups, rate-limit tuning).

### Exit Criteria
- 100% pass rate on prompt-injection security suite, `>= 90%` pass rate on golden evals, zero critical security findings, and live staging deployment validated.

---

## Risk Register & Mitigations

| Risk | Severity | Mitigation |
| :--- | :---: | :--- |
| Prompt injection via untrusted email/doc content | High | Deterministic Policy Engine + mandatory Tier 2 approval for external writes + CI red-team suite |
| Upstream API rate limits & OAuth verification delays (Google restricted Gmail scopes) | High | Start Google OAuth verification early (Phase 2); support test-user mode immediately; implement per-provider backoff & caching |
| Unpredictable LLM costs from background schedules | Medium | Two-tier model routing (lightweight models for triage/classification, reasoning models for planning), daily workspace token budgets |
| State corruption on worker crashes | Medium | PostgreSQL checkpoints at step boundaries + unique idempotency keys before external side effects |
| Scope creep across too many SaaS connectors | Medium | Ship Google Workspace + one CRM deeply first; keep connector SDK clean so Microsoft 365 / Salesforce plug in later |
