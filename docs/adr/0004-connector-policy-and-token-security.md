# ADR-0004: Standardized Connector Contract, Policy Gate, and Envelope-Encrypted OAuth Vault

- **Status**: Accepted
- **Date**: 2026-12-31
- **Deciders**: `@sivajanthan`

## Context

Connecting to Gmail, Google Calendar, Drive/Notion, and CRMs involves sensitive OAuth credentials, heterogeneous APIs, strict rate limits, and high-consequence write operations. Ad-hoc per-integration tool code makes security auditing, approval preview rendering, and adding new connectors error-prone.

## Decision

1. **Standardized Connector SDK**: Every external tool must declare a typed `ToolMetadata` contract specifying `risk_level` (`read | write_reversible | write_external`), `required_scopes`, Pydantic input/output schemas, and a `build_preview(args)` method for Approval Inbox rendering.
2. **Centralized Policy Gate**: All tool executions flow through one central executor that checks the workspace kill switch, validates arguments, enforces autonomy tiers and rate caps, records idempotency keys, and writes immutable audit logs.
3. **Envelope-Encrypted OAuth Token Vault**: All access/refresh tokens are encrypted at rest with AES-256-GCM using versioned keys (`key_version`), refreshed under Redis distributed locks, and never exposed to LLM prompts, tool outputs, or logs.

## Consequences

### Positive
- Consistent Approval Inbox UI across Email, Calendar, Docs, and CRM without per-tool frontend hacks.
- Adding a new SaaS connector inherits security, auditing, rate limiting, retries, and HITL governance automatically.
- Reduced blast radius from credential leakage or compromised upstream responses.

### Negative / Mitigations
- Slightly more upfront boilerplate per new connector tool (preview builder + normalized error mapper). Mitigated by providing a base connector class and reusable contract test harness in Phase 1/2.
