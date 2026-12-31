# Contributing to Autopilot AI Agent

Thank you for contributing to **Autopilot AI Agent**. This document defines our engineering workflow, branching conventions, commit standards, and review criteria so the repository remains clean, auditable, and production-grade from day one.

## Branch Strategy

We maintain three long-lived branches and short-lived topic branches:

- **`main`**: Production-ready baseline. Never push unreviewed work directly here once branch protection is active.
- **`design`**: Living architecture, system specifications, product plans, and ADRs (`docs/`). Changes to system design happen here (or via `docs/*` branches into `design`) and are promoted to `main` via Pull Request.
- **`develop`**: Default integration branch for implementation work. All feature and bugfix PRs target `develop` first.

### Topic Branch Naming

Create branches using lowercase kebab-case with a clear prefix:

| Prefix | Base Branch | Example |
| :--- | :--- | :--- |
| `feat/` | `develop` | `feat/gmail-connector` |
| `fix/` | `develop` | `fix/oauth-token-refresh-race` |
| `docs/` | `design` or `develop` | `docs/crm-connector-rfc` |
| `refactor/` | `develop` | `refactor/policy-engine-rules` |
| `test/` | `develop` | `test/approval-inbox-e2e` |
| `chore/` | `develop` | `chore/setup-ci-linting` |
| `release/` | `develop` | `release/v0.1.0` |
| `hotfix/` | `main` | `hotfix/revoke-expired-sessions` |

## Commit Message Standard

We follow **Conventional Commits v1.0.0**:

```text
<type>(<scope>): <concise imperative summary>

[optional body explaining why the change was made]

[optional footer: BREAKING CHANGE / Closes #123]
```

Allowed types:
- `feat`: New user-facing feature or connector capability
- `fix`: Bug fix
- `docs`: Architecture, design docs, ADRs, README, or guides
- `refactor`: Code restructuring without behavior change
- `test`: Adding or improving automated tests or LLM evals
- `perf`: Performance improvement
- `ci`: CI/CD workflow changes
- `chore`: Build, tooling, dependencies, or repo maintenance

Examples:
- `docs(architecture): add system architecture and sequence diagrams`
- `feat(runtime): implement HITL approval pause and resume state machine`
- `fix(auth): prevent concurrent OAuth token refresh collisions`

## Architecture Decision Records (ADRs)

Any significant technical decision (storage choice, LLM orchestration pattern, connector contract, security boundary, infrastructure dependency) must include an ADR in `docs/adr/NNNN-short-title.md` on the `design` branch before implementation begins.

## Pull Request Checklist

Before opening a Pull Request:
1. Keep PRs focused and logically scoped to a single feature, fix, or design document set.
2. Link the relevant issue, RFC, or ADR in the PR description.
3. Ensure linting, type checking, unit/integration tests, and security checks pass.
4. Verify no secrets, API keys, OAuth tokens, or PII exist in commits, logs, or test fixtures.
5. Complete the PR template checklist completely.

## Merge Policy

- **Topic -> `develop` / `design`**: Squash and merge (keeps commit history linear and readable).
- **`design` -> `main` & `develop` -> `main`**: Standard merge commit or release PR so milestone lineage is preserved.
