# 02 — System Architecture

## 1. High-Level System Architecture

Autopilot AI Agent is architected as a **modular monolith + async worker topology** designed for rapid iteration early on and clean horizontal scaling as connector volume grows.

```mermaid
flowchart TB
    subgraph Client["Client Layer"]
        Web["Next.js / TypeScript Command Center"]
    end

    subgraph ControlPlane["API & Control Plane (Python FastAPI)"]
        Gateway["REST & SSE API Gateway"]
        Auth["Auth, RBAC & Session Service"]
        Vault["OAuth2 Manager & Token Vault"]
        Webhooks["Webhook Ingestion & Verifier"]
    end

    subgraph ExecutionPlane["Async Agent Execution Plane (Python Workers)"]
        Scheduler["Cron & Trigger Scheduler"]
        Orchestrator["Stateful Agent Orchestrator"]
        Policy["Policy & HITL Gatekeeper"]
        Memory["Memory & Context Retriever"]
        subgraph Agents["Specialist Sub-Agents"]
            EmailAg["Inbox Agent"]
            CalAg["Calendar Agent"]
            DocAg["Docs Agent"]
            CrmAg["CRM Agent"]
        end
        Connectors["Typed Connector Registry"]
    end

    subgraph DataPlane["Data & Messaging Backbone"]
        PG[("PostgreSQL + pgvector")]
        Redis[("Redis: Queues, Locks, Pub/Sub")]
        OTel["OpenTelemetry & Metrics"]
    end

    subgraph External["External Services"]
        LLMs["LLM Providers (OpenAI / Anthropic / Gemini)"]
        SaaS["Gmail, Calendar, Drive/Notion, CRM"]
    end

    Web -->|"HTTPS REST + SSE"| Gateway
    Gateway --> Auth
    Gateway --> Vault
    Gateway --> PG
    Gateway --> Redis

    SaaS -->|"Webhooks"| Webhooks
    Webhooks --> Redis
    Scheduler -->|"Enqueue Due Jobs"| Redis

    Redis --> Orchestrator
    Orchestrator --> Memory
    Memory --> PG
    Orchestrator --> Agents
    Agents --> LLMs
    Agents --> Policy
    Policy -->|"Tier 2 Interrupt"| PG
    Policy -->|"Notify UI"| Redis
    Policy -->|"Authorized Tool Call"| Connectors
    Connectors --> Vault
    Connectors --> SaaS

    ControlPlane -.-> OTel
    ExecutionPlane -.-> OTel
```

---

## 2. Component Breakdown

### 2.1 Web Command Center (`apps/web` — Next.js App Router + TypeScript)
- **Command Workspace**: Real-time chat and task launcher connected to FastAPI via Server-Sent Events (SSE) for live step visualization (plan, tool reads, drafts, citations).
- **Approval Inbox**: Action-focused review surface showing pending Tier 2 tool invocations with structured diff/preview cards (email recipient/subject/body, calendar event invitees/time, CRM field changes), inline edit-before-approve, and bulk reject/approve.
- **Automation Studio**: Visual CRUD for recurring schedules (cron + timezone), event triggers, policy tier selection, and dry-run previews.
- **Integration Hub**: OAuth2 connection manager showing connected accounts, granted scopes, sync health, and one-click revocation.
- **Audit & Activity Explorer**: Filterable timeline of every run, cost/token usage, and tool execution outcome.

### 2.2 API & Control Plane (`apps/api` — Python FastAPI)
- **Async REST + SSE Gateway**: Pydantic v2 request/response validation, OpenAPI schema generation (exported to TypeScript types for `apps/web`), and Redis Pub/Sub -> SSE streaming bridge.
- **Auth & Multi-Tenant Workspace Layer**: JWT/session auth, workspace membership checks, and strict `workspace_id` scoping enforced at the repository layer.
- **OAuth2 Token Vault**: Manages authorization code exchange, encrypted storage (AES-256-GCM), automatic pre-expiry token refresh guarded by Redis distributed locks (preventing concurrent refresh race conditions), and revocation.
- **Webhook Ingress**: Verifies provider signatures (Google Pub/Sub push tokens, HubSpot signatures, etc.), deduplicates event IDs in Redis, and enqueues triggers asynchronously so webhooks always return `200 OK` fast.

### 2.3 Async Agent Runtime & Orchestrator (`apps/api/runtime`)
The agent runtime is a **durable state machine** backed by PostgreSQL checkpoints so any run can pause indefinitely waiting for human approval or survive a worker restart without losing state.

```mermaid
stateDiagram-v2
    [*] --> Queued
    Queued --> Planning: Worker picks up run
    Planning --> Executing: Plan & specialist route ready
    Executing --> PolicyCheck: Tool call proposed
    PolicyCheck --> Executing: Read-only or Tier 3 allowed
    PolicyCheck --> WaitingApproval: Tier 2 requires HITL
    PolicyCheck --> Failed: Policy denied
    WaitingApproval --> Executing: User approved / edited
    WaitingApproval --> Cancelled: User rejected or expired
    Executing --> Verifying: All plan steps finished
    Verifying --> Planning: Missing info / retry needed
    Verifying --> Completed: Goal verified
    Executing --> Failed: Unrecoverable tool/LLM error
    Completed --> [*]
    Cancelled --> [*]
    Failed --> [*]
```

#### Orchestrator Design
1. **Planner & Router**: Decomposes a user prompt or scheduled trigger into a structured task graph and selects the relevant specialist sub-agent(s) and permitted tools.
2. **Specialist Sub-Agents** (prompt + focused tool subset, preventing tool overload):
   - **Inbox Agent**: Thread reading, triage classification, reply drafting, follow-up tracking.
   - **Calendar Agent**: Free/busy lookup, conflict detection, scheduling proposals, meeting prep.
   - **Docs Agent**: Document retrieval, synthesis, structured report generation.
   - **CRM Agent**: Contact/deal lookup, activity logging, pipeline hygiene checks.
3. **LLM Provider Abstraction**: Model-agnostic interface supporting structured outputs/tool calling, automatic fallback/retry on rate limits, and routing (fast/cheap model for classification & summarization; frontier reasoning model for multi-step planning and high-stakes drafting).
4. **Policy & HITL Gatekeeper** *(Deterministic code — never bypassed by LLM)*:
   - Evaluates every proposed tool call against its declared risk class (`read`, `write_reversible`, `write_external`), workspace policy rules, allowlists, and rate limits.
   - If Tier 2 approval is required, serializes the run checkpoint, inserts an `approval_request` row, emits an SSE/push notification, and yields the worker immediately.
5. **Idempotent Tool Executor**:
   - Computes an idempotency key (`run_id + step_id + action_hash`) before calling any external write API.
   - Applies per-provider rate limiters, circuit breakers, timeouts, and structured error mapping.

---

## 3. Core Sequence Flows

### 3.1 Approval-Gated Email & Calendar Action Flow

```mermaid
sequenceDiagram
    actor User
    participant Web as Next.js UI
    participant API as FastAPI Gateway
    participant Worker as Agent Orchestrator
    participant Policy as Policy & HITL Gate
    participant SaaS as Gmail & Calendar APIs

    User->>Web: "Reply to Sarah proposing a 30m call tomorrow afternoon"
    Web->>API: POST /v1/runs (opens SSE stream)
    API->>Worker: Enqueue run job (Redis)
    Worker->>SaaS: Read Sarah email thread + check Calendar free/busy
    SaaS-->>Worker: Thread context + 2pm/4pm open slots
    Worker->>Policy: Propose tool: gmail.send_reply(to=sarah, slots=[2pm,4pm])
    Policy-->>Worker: Tier 2 Required -> Checkpoint & Pause
    Worker->>API: Publish approval_required event (Redis Pub/Sub)
    API-->>Web: SSE event: Approval Card (preview + edit)
    User->>Web: Reviews draft, tweaks wording, clicks "Approve"
    Web->>API: POST /v1/approvals/{id}/approve (edited payload)
    API->>Worker: Enqueue resume job (idempotency_key)
    Worker->>SaaS: Execute gmail.send_reply
    SaaS-->>Worker: 200 OK (message_id)
    Worker->>API: Mark run Completed + write AuditLog
    API-->>Web: SSE event: Sent confirmation + message link
```

### 3.2 Scheduled Morning Operations Briefing Flow

```mermaid
sequenceDiagram
    participant Cron as Cron Scheduler
    participant Redis as Redis Queue
    participant Worker as Agent Orchestrator
    participant SaaS as Gmail / Calendar / CRM
    participant DB as PostgreSQL
    participant User as User Inbox / UI

    Cron->>DB: Query due automations (next_run_at <= now)
    Cron->>Redis: Enqueue automation run (deduped by schedule window)
    Redis->>Worker: Claim job
    par Parallel Read-Only Gathering (Tier 0)
        Worker->>SaaS: Fetch unread VIP/urgent emails
        Worker->>SaaS: Fetch today calendar events
        Worker->>SaaS: Fetch stale CRM deals & open tasks
    end
    Worker->>Worker: Synthesize Morning Brief + propose follow-up drafts
    Worker->>DB: Persist briefing artifact, audit log & Tier 2 follow-up drafts
    Worker->>User: Deliver brief in UI (and optional self-email per Tier 3 rule)
```

---

## 4. Proposed Monorepo Directory Layout

When implementation begins on `develop`, the repository will follow a clean monorepo layout:

```text
autopilot-ai-agent/
├── apps/
│   ├── web/                          # Next.js (App Router) + TypeScript + Tailwind
│   │   ├── src/
│   │   │   ├── app/                  # Routes: /, /inbox, /automations, /integrations, /audit
│   │   │   ├── components/           # ApprovalCard, RunTimeline, ChatStream, PolicyEditor
│   │   │   ├── lib/                  # Generated API client, SSE hook, auth helpers
│   │   │   └── types/                # OpenAPI-generated TypeScript types
│   │   └── package.json
│   └── api/                          # Python 3.12+ FastAPI + Async Agent Runtime
│       ├── app/
│       │   ├── api/v1/               # REST & SSE routers (runs, approvals, automations, auth)
│       │   ├── core/                 # Config, security, encryption, logging, OTel
│       │   ├── db/                   # SQLAlchemy async models, Alembic migrations, repos
│       │   ├── runtime/              # Orchestrator, state machine, LLM adapter, policy engine
│       │   ├── agents/               # Specialist sub-agents (inbox, calendar, docs, crm)
│       │   ├── connectors/           # Typed connectors (gmail, gcal, gdrive, notion, hubspot)
│       │   ├── memory/               # pgvector semantic memory & user preference store
│       │   └── workers/              # Async worker entrypoint & cron scheduler
│       ├── tests/                    # Unit, integration, contract, and eval tests
│       └── pyproject.toml
├── infra/
│   ├── docker-compose.yml            # Local Postgres (pgvector), Redis, OTel collector
│   └── docker/                       # Dockerfiles for api, worker, and web
├── docs/                             # Architecture, specs, roadmaps, and ADRs
├── .github/                          # Workflows (CI/CD), templates, CODEOWNERS
└── README.md
```

---

## 5. Scalability & Evolution Path

- **MVP (Single VPS / Managed Containers)**: `web` container + `api` container + `worker` container + Managed PostgreSQL (`pgvector`) + Managed Redis.
- **Growth Phase**: Scale `worker` replicas horizontally on Redis queue depth; isolate high-volume webhook ingestion; add dedicated dead-letter queues per connector.
- **Enterprise Phase**: Migrate durable state execution to Temporal if multi-day branching workflows demand it (cleanly behind the existing `Orchestrator` execution interface), add KMS-backed per-tenant encryption keys, and enable SSO/SAML.
