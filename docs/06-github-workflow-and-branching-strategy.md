# 06 — GitHub Workflow & Branching Strategy

This document defines the professional Git and GitHub operating model for **`sivajanthan/autopilot-ai-agent`**.

---

## 1. Branch Architecture

```mermaid
flowchart LR
    subgraph Permanent["Long-Lived Branches"]
        Main["main (Production Baseline & Approved Docs)"]
        Design["design (System Architecture, Specs & ADRs)"]
        Develop["develop (Active Engineering Integration)"]
    end

    subgraph ShortLived["Short-Lived Topic Branches"]
        DocsBranch["docs/* (RFCs & Spec Updates)"]
        FeatBranch["feat/* (New Capabilities)"]
        FixBranch["fix/* (Bug Fixes)"]
        ReleaseBranch["release/vX.Y.Z"]
        HotfixBranch["hotfix/*"]
    end

    Design --> DocsBranch
    DocsBranch -->|"Squash PR"| Design
    Design -->|"Reviewed PR"| Main

    Develop --> FeatBranch
    Develop --> FixBranch
    FeatBranch -->|"Squash PR + CI"| Develop
    FixBranch -->|"Squash PR + CI"| Develop

    Develop --> ReleaseBranch
    ReleaseBranch -->|"Release PR + Tag"| Main
    ReleaseBranch -->|"Back-merge"| Develop

    Main --> HotfixBranch
    HotfixBranch -->|"Urgent PR"| Main
    HotfixBranch -->|"Back-merge"| Develop
```

### Role of Each Long-Lived Branch

| Branch | Responsibility | Who Merges / How |
| :--- | :--- | :--- |
| **`main`** | Always deployable, clean production baseline + canonical approved documentation. Tagged with Semantic Versions (`v0.1.0`, `v1.0.0`). | Updated only via Pull Requests from `design` (specs), `release/*` (code releases), or `hotfix/*`. |
| **`design`** | Dedicated system design, architecture blueprints, API/data contracts, roadmaps, and ADRs (`docs/`). Keeps planning iterations cleanly separated from active feature code until approved. | Updated directly for initial blueprints or via `docs/*` PRs; promoted to `main` via PR when a design milestone is signed off (and synced into `develop` when implementation references it). |
| **`develop`** | Primary engineering integration branch where all `feat/*`, `fix/*`, `refactor/*`, and `chore/*` branches land and pass CI together. | Squash-merged PRs from topic branches after passing lint, type-check, unit/integration tests, and review. |

---

## 2. Day-to-Day Developer Workflow

### A. Updating Architecture or Planning Specs
```bash
git checkout design
git pull origin design
git checkout -b docs/crm-hubspot-spec
# Edit docs/ or add docs/adr/0005-...md
git add docs/
git commit -m "docs(crm): specify HubSpot connector schema and webhook events"
git push -u origin docs/crm-hubspot-spec
# Open Pull Request: docs/crm-hubspot-spec -> design
```
When a design milestone is ready to become official baseline documentation:
- Open a Pull Request: **`design` -> `main`**
- Merge using a standard merge commit so the design milestone is clearly recorded in `main` history.
- Rebase or merge `main` into `develop` so engineers have the approved specs alongside code.

### B. Building a Feature or Connector
```bash
git checkout develop
git pull origin develop
git checkout -b feat/phase0-monorepo-scaffold
# Implement feature + tests
git add .
git commit -m "feat(repo): scaffold FastAPI backend, Next.js web app, and docker compose"
git push -u origin feat/phase0-monorepo-scaffold
# Open Pull Request: feat/phase0-monorepo-scaffold -> develop
```

### C. Cutting a Release
```bash
git checkout develop
git pull origin develop
git checkout -b release/v0.1.0
# Bump versions, update CHANGELOG.md, verify release checklist
git push -u origin release/v0.1.0
# Open Pull Request: release/v0.1.0 -> main
# After merge: tag main with v0.1.0 and back-merge main -> develop
```

---

## 3. Commit & Versioning Standards

- **Commit Format**: Conventional Commits (`feat`, `fix`, `docs`, `refactor`, `test`, `perf`, `ci`, `chore`).
- **Versioning**: [Semantic Versioning 2.0.0](https://semver.org/):
  - `0.x.y` during pre-1.0 phased build (`v0.1.0` Phase 0 -> `v0.4.0` Phase 3)
  - `1.0.0` at Phase 4 production launch
- **PR Size Discipline**: Target `< 400` changed lines per code PR; split large features behind feature flags or vertical slices (DB migration -> API/runtime -> UI).

---

## 4. Recommended GitHub Repository Settings Checklist

Once `main`, `design`, and `develop` are pushed to GitHub (`Settings -> Branches -> Add branch ruleset`):

1. **Protect `main`**:
   - Require a Pull Request before merging (disallow direct force pushes and branch deletion).
   - Require status checks to pass before merging (once Phase 0 CI workflows are added).
   - Require conversation resolution before merging.
2. **Protect `develop`**:
   - Require Pull Requests for feature merges (disallow force pushes and deletion).
   - Enable "Automatically delete head branches" after PR merge in `Settings -> General`.
3. **Protect `design`**:
   - Disallow force pushes and branch deletion so design history and ADRs remain immutable.
4. **Enable Security Features** (`Settings -> Code security and analysis`):
   - Enable **Dependabot alerts** and **Dependabot security updates**.
   - Enable **Secret scanning** and **Push protection** to prevent accidental API key or OAuth credential commits.
