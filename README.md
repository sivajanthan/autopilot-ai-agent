# Autopilot AI Agent

> **Autonomous Business & Personal Operations Autopilot** — an approval-governed AI operations system for email, calendar, documents, CRM workflows, and scheduled tasks.

## Overview

**Autopilot AI Agent** combines a stateful Python async agent runtime with a modern Next.js TypeScript command center so individuals, founders, and operations teams can delegate recurring operational work safely:

- **Email Operations**: Triage, prioritize, summarize threads, draft contextual replies, and send under configurable approval policies.
- **Calendar & Meeting Autopilot**: Coordinate schedules, resolve conflicts, generate pre-meeting briefs, and extract post-meeting action items.
- **Document & Knowledge Ops**: Synthesize docs/notes, update trackers, and prepare executive digests.
- **CRM Workflows**: Log interactions, enrich contacts, detect stale deals, and draft timely follow-ups.
- **Scheduled & Event-Driven Automations**: Run recurring workflows (e.g., daily morning ops briefings, weekly CRM hygiene) and webhook-triggered tasks with full auditability.

## Planned Architecture & Tech Stack

| Layer | Technology | Role |
| :--- | :--- | :--- |
| **Web Command Center** | Next.js (App Router) + TypeScript + Tailwind CSS | Chat/command UI, live SSE run trace, Approval Inbox, Integration Hub, Automation Scheduler |
| **API & Control Plane** | Python 3.12+ / FastAPI | REST & SSE API, Auth/RBAC, encrypted OAuth2 vault, webhook ingestion |
| **Agent Runtime** | Async Python Orchestrator + Typed Tool Connectors | Stateful plan/execute/verify loop, specialist sub-agents, policy guardrails, HITL interrupts |
| **Data & Memory** | PostgreSQL + `pgvector` | Operational state, immutable audit log, semantic/episodic user memory |
| **Async Queues & Scheduling** | Redis + Background Workers + Cron Engine | Durable task dispatch, rate limiting, locks, live pub/sub event streaming |
| **Observability** | OpenTelemetry + Structured Logs + Eval Harness | End-to-end traces, token/cost tracking, deterministic replay & safety evals |

```mermaid
flowchart LR
    User["User / Ops Team"] --> Web["Next.js Web UI"]
    Web --> API["FastAPI Control Plane"]
    API --> Runtime["Async Agent Runtime"]
    API --> DB[("PostgreSQL + pgvector")]
    API --> Redis[("Redis Queues & PubSub")]
    Runtime --> Policy["Policy & HITL Gate"]
    Policy --> Connectors["Connectors: Email, Calendar, Docs, CRM"]
    Scheduler["Cron & Webhook Engine"] --> Redis
    Redis --> Runtime
```

## Branching Model

This repository follows a structured, professional multi-branch workflow:

| Branch | Purpose | Commit / Merge Policy |
| :--- | :--- | :--- |
| `main` | Stable production-ready releases and approved baseline documentation | Protected; updated via reviewed Pull Requests only |
| `design` | Architecture blueprints, product specifications, ADRs, API/data contracts, and implementation roadmaps | Primary branch for system planning & RFCs; merged into `main` once approved |
| `develop` | Active integration branch for ongoing engineering implementation | Receives `feat/*`, `fix/*`, and `chore/*` PRs before release to `main` |
| `feat/*`, `fix/*`, `docs/*` | Short-lived topic branches created from `develop` (or `design` for architecture RFCs) | Squash-merged after CI checks & review |

## Design & Planning Documentation

Full architecture, system specifications, Architecture Decision Records (ADRs), and phased delivery plans live on the **`design`** branch under `docs/`:

- `docs/01-product-vision-and-requirements.md` — Product vision, personas, HITL autonomy tiers, functional & non-functional requirements
- `docs/02-system-architecture.md` — C4-style architecture, async runtime, sequence flows, monorepo layout
- `docs/03-data-and-api-design.md` — ER data model, REST/SSE API contracts, connector schema
- `docs/04-security-governance-and-observability.md` — OAuth vault, prompt-injection defense, policy guardrails, OTel & evals
- `docs/05-implementation-roadmap.md` — Phased delivery plan, milestones, risks, and engineering backlog
- `docs/06-github-workflow-and-branching-strategy.md` — Git/GitHub operating model, commit standards, and branch protection guide
- `docs/adr/` — Architecture Decision Records (`0001`–`0004`)

## Contributing & Governance

- Read [CONTRIBUTING.md](./CONTRIBUTING.md) for branching, Conventional Commits, and PR guidelines.
- Read [SECURITY.md](./SECURITY.md) for vulnerability reporting and credential handling standards.

## License

Licensed under the [MIT License](./LICENSE).
