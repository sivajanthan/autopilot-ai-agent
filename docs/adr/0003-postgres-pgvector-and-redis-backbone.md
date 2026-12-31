# ADR-0003: PostgreSQL + pgvector and Redis as Unified State, Memory, and Queue Backbone

- **Status**: Accepted
- **Date**: 2026-12-31
- **Deciders**: `@sivajanthan`

## Context

Autopilot AI Agent needs:
1. ACID relational storage for workspaces, encrypted OAuth accounts, agent runs, approvals, schedules, and immutable audit logs.
2. Semantic vector search for long-term user preferences, past context, and document/email recall.
3. Fast async job queuing, distributed locks (e.g., OAuth token refresh), rate-limit counters, and low-latency pub/sub for SSE live run streaming.

Introducing separate specialized databases (e.g., Postgres + Pinecone + RabbitMQ + Temporal) at MVP stage would add heavy operational overhead and multi-store consistency risks.

## Decision

We will standardize on **two proven infrastructure primitives**:
1. **PostgreSQL 16+ with `pgvector`**: Single durable store for relational state, JSONB checkpoints/payloads, append-only audit logs, and HNSW-indexed semantic memory (`memory_items`).
2. **Redis 7+**: Async worker job queues, per-connector rate limiters, webhook deduplication, OAuth refresh distributed locks, and Pub/Sub channels feeding FastAPI SSE streams.

## Consequences

### Positive
- Minimal operational footprint (`2` stateful services in Docker Compose and production).
- Transactional consistency between relational metadata (`workspace_id`, access controls) and vector memory queries.
- Easy migration path later: the runtime worker interface and memory repository pattern allow swapping in Temporal or a dedicated vector tier if scale ever demands it.

### Negative / Mitigations
- Redis is not the source of truth for durability. Mitigated by persisting every run, checkpoint, approval, and schedule in PostgreSQL first, treating Redis strictly as transport, locks, and ephemeral signaling.
