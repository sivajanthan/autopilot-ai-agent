# ADR-0001: Monorepo with Python FastAPI Backend and Next.js TypeScript Web UI

- **Status**: Accepted
- **Date**: 2026-12-31
- **Deciders**: `@sivajanthan`

## Context

Autopilot AI Agent requires:
1. A responsive, modern web command center (live streaming runs, rich editable Approval Inbox cards, integration OAuth settings, automation scheduler).
2. A high-throughput async backend and AI agent orchestration runtime with mature AI/LLM SDKs, data validation, background workers, and vector/ML ecosystem support.
3. Tight contract alignment between backend APIs and frontend TypeScript consumers without split-repository coordination overhead.

## Decision

We will structure the repository as a **monorepo** containing:
- `apps/api`: Python 3.12+ using **FastAPI**, Pydantic v2, async SQLAlchemy, and an async agent worker runtime.
- `apps/web`: **Next.js (App Router)** with TypeScript and Tailwind CSS.
- **OpenAPI-first contract**: FastAPI exports OpenAPI 3.1 schemas, from which `apps/web` generates strongly typed TypeScript models and API clients.

## Consequences

### Positive
- Best-in-class ecosystems on both sides: Python for async AI orchestration/evals/connectors, TypeScript/Next.js for rich interactive UI.
- Atomic cross-stack PRs on `develop` (an API schema change and its UI consumer land together and pass CI together).
- Zero manual drift between backend Pydantic schemas and frontend TypeScript types via OpenAPI codegen.

### Negative / Mitigations
- Requires dual-language CI tooling (Python `ruff`/`mypy`/`pytest` + Node `eslint`/`tsc`/`vitest`). Mitigated via path-filtered parallel GitHub Actions jobs.
- Slightly more complex local startup. Mitigated via a single `infra/docker-compose.yml` for local dependencies and services.
