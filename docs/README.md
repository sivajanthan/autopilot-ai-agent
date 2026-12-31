# Autopilot AI Agent — System Design & Engineering Plan Hub

Welcome to the living architecture and planning specification for **Autopilot AI Agent**, a business and personal operations autopilot built with a **Python (FastAPI + async agent runtime)** backend and a **Next.js / TypeScript** web command center.

## Reading Order

| # | Document | Scope |
| :---: | :--- | :--- |
| 01 | [Product Vision & Requirements](./01-product-vision-and-requirements.md) | Vision, user personas, operational workflows, HITL autonomy tiers, FRs, NFRs, and KPIs |
| 02 | [System Architecture](./02-system-architecture.md) | C4-style architecture, async orchestrator state machine, specialist agents, sequence flows, and monorepo layout |
| 03 | [Data Model & API Design](./03-data-and-api-design.md) | PostgreSQL + `pgvector` ER schema, REST/SSE API surface, webhook contracts, and typed connector SDK interface |
| 04 | [Security, Governance & Observability](./04-security-governance-and-observability.md) | Encrypted OAuth vault, prompt-injection isolation, policy guardrails, OpenTelemetry tracing, and LLM evals |
| 05 | [Implementation Roadmap](./05-implementation-roadmap.md) | Phased delivery plan (Phases 0–4), milestones, exit criteria, risk register, and initial engineering backlog |
| 06 | [GitHub Workflow & Branching Strategy](./06-github-workflow-and-branching-strategy.md) | `main` / `design` / `develop` operating model, Conventional Commits, PR gates, and GitHub branch protection setup |

## Architecture Decision Records (ADRs)

| ADR | Title | Status |
| :---: | :--- | :---: |
| [0001](./adr/0001-monorepo-fastapi-nextjs.md) | Monorepo with Python FastAPI Backend and Next.js TypeScript Web UI | Accepted |
| [0002](./adr/0002-stateful-async-agent-runtime-and-hitl.md) | Stateful Async Agent Runtime with Tiered Human-in-the-Loop (HITL) Interrupts | Accepted |
| [0003](./adr/0003-postgres-pgvector-and-redis-backbone.md) | PostgreSQL + `pgvector` and Redis as Unified State, Memory, and Queue Backbone | Accepted |
| [0004](./adr/0004-connector-policy-and-token-security.md) | Standardized Connector Contract, Policy Gate, and Envelope-Encrypted OAuth Vault | Accepted |

## Design Governance

- All architectural changes are proposed on `design` (or `docs/*` branches targeting `design`).
- Once reviewed and approved, `design` is merged into `main` via Pull Request so `main` always holds the canonical approved specification alongside production code.
- Implementation work executes on `feat/*` branches branched off `develop`, referencing the relevant spec section and ADR.
