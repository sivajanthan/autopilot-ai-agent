# ADR-0002: Stateful Async Agent Runtime with Tiered Human-in-the-Loop (HITL) Interrupts

- **Status**: Accepted
- **Date**: 2026-12-31
- **Deciders**: `@sivajanthan`

## Context

Operations autopilot workflows (reading emails, checking calendars, updating CRM records, sending messages) cannot run as stateless, synchronous HTTP requests:
- Multi-step tool calls can take seconds to minutes.
- High-risk external write actions must pause for minutes or hours while waiting for a human to review, edit, and approve them.
- Worker crashes, deployments, or upstream API hiccups must not lose run context or cause duplicate emails/invites.

## Decision

We will implement a **durable, checkpointed async state-machine runtime** with four explicit autonomy tiers (`Tier 0` Observe, `Tier 1` Draft, `Tier 2` Approval-Gated Action, `Tier 3` Bounded Autonomous Execution):
1. Every agent run transitions through explicit persisted states (`queued -> planning -> executing -> waiting_approval -> verifying -> completed | cancelled | failed`).
2. Before invoking any tool, a deterministic `PolicyEngine` (outside the LLM's control) evaluates risk level, workspace rules, kill-switch status, and daily caps.
3. For `Tier 2` actions, the worker checkpoints run state in PostgreSQL, creates an `approval_requests` record with a structured editable preview, notifies the UI via Redis Pub/Sub -> SSE, and frees the worker slot immediately.
4. When approved (or edited & approved), a resume job executes the tool with a persisted unique `idempotency_key`.

## Consequences

### Positive
- Zero blocked worker threads while waiting on human approvals.
- Crash-safe execution and guaranteed at-most-once external side effects.
- Clear security boundary: prompt injection cannot convince the LLM to bypass `Tier 2` approval.

### Negative / Mitigations
- More complex than a simple in-memory agent loop. Mitigated by keeping the checkpoint schema cleanly versioned and building deterministic state-transition unit tests in Phase 1 before adding real SaaS connectors.
