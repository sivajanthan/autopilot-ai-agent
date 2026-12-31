# 03 — Data Model & API Design

## 1. Core Entity-Relationship Diagram

All operational state, vector memory, approval queues, and audit trails are stored in **PostgreSQL 16+ with `pgvector`**, strictly scoped by `workspace_id`.

```mermaid
erDiagram
    WORKSPACES ||--o{ USERS : "has members"
    WORKSPACES ||--o{ CONNECTED_ACCOUNTS : "owns"
    WORKSPACES ||--o{ AUTOMATIONS : "defines"
    WORKSPACES ||--o{ AGENT_RUNS : "executes"
    WORKSPACES ||--o{ MEMORY_ITEMS : "stores"
    WORKSPACES ||--o{ POLICY_RULES : "enforces"

    AGENT_RUNS ||--o{ RUN_STEPS : "contains"
    RUN_STEPS ||--o{ TOOL_CALLS : "invokes"
    TOOL_CALLS ||--o| APPROVAL_REQUESTS : "may require"
    AGENT_RUNS ||--o{ AUDIT_LOGS : "records"
    AUTOMATIONS ||--o{ AGENT_RUNS : "triggers"

    WORKSPACES {
        uuid id PK
        string name
        string timezone
        boolean autopilot_paused
        timestamp created_at
    }

    USERS {
        uuid id PK
        uuid workspace_id FK
        string email
        string role
        jsonb preferences
        timestamp created_at
    }

    CONNECTED_ACCOUNTS {
        uuid id PK
        uuid workspace_id FK
        uuid user_id FK
        string provider
        string external_account_id
        string[] scopes
        bytea encrypted_access_token
        bytea encrypted_refresh_token
        string key_version
        timestamp token_expires_at
        string status
    }

    AUTOMATIONS {
        uuid id PK
        uuid workspace_id FK
        string name
        string trigger_type
        string cron_expr
        string webhook_event
        text instruction_prompt
        string max_autonomy_tier
        boolean enabled
        timestamp next_run_at
    }

    AGENT_RUNS {
        uuid id PK
        uuid workspace_id FK
        uuid triggered_by_user_id FK
        uuid automation_id FK
        string status
        text input_prompt
        jsonb checkpoint_state
        jsonb final_output
        int total_tokens
        numeric estimated_cost_usd
        timestamp created_at
        timestamp completed_at
    }

    RUN_STEPS {
        uuid id PK
        uuid run_id FK
        int step_index
        string agent_name
        string step_type
        jsonb payload
        string status
        timestamp started_at
        timestamp finished_at
    }

    TOOL_CALLS {
        uuid id PK
        uuid step_id FK
        string connector
        string tool_name
        string risk_level
        string idempotency_key UK
        jsonb arguments
        jsonb result
        string status
        timestamp executed_at
    }

    APPROVAL_REQUESTS {
        uuid id PK
        uuid workspace_id FK
        uuid run_id FK
        uuid tool_call_id FK
        string status
        string title
        jsonb preview_payload
        jsonb approved_payload
        uuid decided_by_user_id FK
        text decision_note
        timestamp expires_at
        timestamp decided_at
    }

    MEMORY_ITEMS {
        uuid id PK
        uuid workspace_id FK
        string memory_type
        string source_ref
        text content
        vector embedding
        jsonb metadata
        timestamp updated_at
    }

    POLICY_RULES {
        uuid id PK
        uuid workspace_id FK
        string connector
        string tool_name
        string autonomy_tier
        jsonb conditions
        int daily_limit
        boolean enabled
    }

    AUDIT_LOGS {
        uuid id PK
        uuid workspace_id FK
        uuid run_id FK
        uuid actor_id
        string event_type
        jsonb event_data
        string trace_id
        timestamp created_at
    }
```

### Schema Engineering Standards
- **Primary Keys**: Time-sortable `UUIDv7` for B-tree locality and safe external exposure.
- **Immutability**: `audit_logs` is append-only (no `UPDATE` or `DELETE` by application role).
- **Idempotency**: `tool_calls.idempotency_key` carries a `UNIQUE` constraint to guarantee at-most-once execution of external side effects.
- **Vector Indexing**: `memory_items.embedding` uses HNSW (`pgvector`) with composite filtering on `(workspace_id, memory_type)`.
- **Migrations**: Managed exclusively via Alembic in `apps/api/app/db/migrations/`.

---

## 2. REST & SSE API Design (`/api/v1`)

The FastAPI backend serves as the **OpenAPI 3.1 single source of truth**. Frontend TypeScript types and client methods in `apps/web` are generated directly from the exported OpenAPI schema.

### 2.1 Authentication & Workspace
| Method | Endpoint | Purpose |
| :--- | :--- | :--- |
| `POST` | `/v1/auth/login` | Authenticate user and issue secure HTTP-only session / JWT |
| `POST` | `/v1/auth/logout` | Revoke session |
| `GET` | `/v1/workspaces/current` | Fetch workspace settings, timezone, and kill-switch state |
| `POST` | `/v1/workspaces/current/kill-switch` | Instantly pause or resume all background automations & write executions |

### 2.2 Integrations & OAuth2
| Method | Endpoint | Purpose |
| :--- | :--- | :--- |
| `GET` | `/v1/integrations` | List supported connectors and current connection status/scopes |
| `POST` | `/v1/integrations/{provider}/connect` | Initiate OAuth2 PKCE flow and return provider authorization URL |
| `GET` | `/v1/integrations/{provider}/callback` | Handle OAuth2 callback, encrypt tokens, store `connected_accounts` |
| `DELETE` | `/v1/integrations/{account_id}` | Revoke provider token and disconnect account |

### 2.3 Agent Runs & Real-Time Streaming
| Method | Endpoint | Purpose |
| :--- | :--- | :--- |
| `POST` | `/v1/runs` | Create and enqueue an interactive agent run |
| `GET` | `/v1/runs` | Paginated list of runs with status, cost, and trigger filters |
| `GET` | `/v1/runs/{run_id}` | Full run detail including steps, tool calls, and output |
| `GET` | `/v1/runs/{run_id}/stream` | **SSE endpoint** streaming live events (`step.started`, `token.delta`, `tool.proposed`, `approval.required`, `run.completed`) |
| `POST` | `/v1/runs/{run_id}/cancel` | Gracefully abort an in-progress or paused run |

### 2.4 Human-in-the-Loop (HITL) Approval Inbox
| Method | Endpoint | Purpose |
| :--- | :--- | :--- |
| `GET` | `/v1/approvals` | List pending/historical approval requests (`?status=pending`) |
| `GET` | `/v1/approvals/{approval_id}` | Retrieve full structured preview payload and context |
| `POST` | `/v1/approvals/{approval_id}/approve` | Approve as-is or submit validated `edited_payload`, resuming the paused run |
| `POST` | `/v1/approvals/{approval_id}/reject` | Reject action with optional feedback note; agent adapts or terminates cleanly |

### 2.5 Automations, Policies, Memory & Audit
| Method | Endpoint | Purpose |
| :--- | :--- | :--- |
| `GET/POST` | `/v1/automations` | List or create scheduled/event-driven automations |
| `PATCH/DELETE` | `/v1/automations/{id}` | Update schedule/prompt/tier, toggle enabled, or delete |
| `POST` | `/v1/automations/{id}/dry-run` | Execute automation in read/draft-only simulation mode |
| `GET/PUT` | `/v1/policies` | View or update per-connector autonomy tiers, allowlists, and rate limits |
| `GET/POST/DELETE` | `/v1/memory` | Inspect, add explicit user preferences, or forget memory items |
| `GET` | `/v1/audit-logs` | Search immutable audit logs by date, actor, connector, or trace ID |
| `POST` | `/v1/webhooks/{provider}` | Verified external webhook ingestion endpoint |

---

## 3. Standardized Connector & Tool Contract

Every integration implements a uniform Python interface so the orchestrator and Policy Engine can reason about risk, previews, and retries identically across providers.

```python
from enum import StrEnum
from pydantic import BaseModel

class RiskLevel(StrEnum):
    READ = "read"                      # Tier 0: Gmail search, Calendar free/busy
    WRITE_REVERSIBLE = "write_reversible"  # Tier 1: Save draft, add label, internal note
    WRITE_EXTERNAL = "write_external"  # Tier 2+: Send email, invite external guest, mutate CRM

class ToolPreview(BaseModel):
    title: str                         # e.g., "Send email reply to sarah@acme.com"
    summary: str                       # Human-readable one-liner
    fields: dict[str, object]          # Editable structured fields for Approval UI
    external_recipients: list[str] = []
    reversible: bool = False

class ToolMetadata(BaseModel):
    connector: str                     # e.g., "gmail"
    name: str                          # e.g., "send_reply"
    risk_level: RiskLevel
    required_scopes: list[str]
    supports_dry_run: bool = True
    input_schema: type[BaseModel]
    output_schema: type[BaseModel]
```

### Key Contract Guarantees
1. **Strict Pydantic Validation**: Every LLM-generated argument payload is validated before reaching the Policy Engine or external API.
2. **Mandatory Preview Builder**: Every `write_reversible` and `write_external` tool must implement `build_preview(args) -> ToolPreview` so the Approval Inbox renders clear, editable UI cards.
3. **Normalized Error Taxonomy**: Connectors map provider errors into standard types (`AuthExpiredError`, `RateLimitError`, `TransientUpstreamError`, `ValidationError`, `PermissionDeniedError`) so the runtime knows when to refresh tokens, backoff, or surface actionable errors to the user.
