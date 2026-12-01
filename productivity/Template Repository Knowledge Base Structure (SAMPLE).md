# Template Repository Knowledge Base Structure \(SAMPLE\)

Written by [Jamie Smyth](https://www.linkedin.com/in/jamie-l-smyth/)

This structure is required to make every repository consistently operable by automated agents and humans at scale. As we move toward an AI-first SDLC, repositories must be self-describing, predictable, and safe to modify without relying on tribal knowledge or manual guidance.

The `.ai/` layer serves as a standardized contract that defines how the codebase works, how it should be changed, and what constraints must be respected. It ensures that any agent or developer can reliably understand the repository’s purpose, execute builds and tests, follow correct workflows, and avoid high-risk areas. Without this, automation becomes brittle, inconsistent, and unsafe across teams.

Mandating this structure enables:

- Reliable and repeatable agent-driven development
- Consistent PR quality across all repositories
- Faster onboarding for both engineers and automated systems
- Clear enforcement of architectural boundaries and safety constraints
- Scalable multi-repo and multi-team workflows

In short, this is not just documentation. It is operational infrastructure for how code is safely and autonomously developed across the organization.

All repost **must** implement a version of this structure.

## Recommended structure

```
.ai/
  symphony.yaml
  context.md
  constraints.md
  workflows.md
  commands.sh
  architecture.md
  domain.md
  integrations.md
  runbooks.md
  testing.md
  pr_guidelines.md
  repo_map.md
```

**Minimal structure**

```
.ai/
  symphony.yaml
  context.md
  constraints.md
  workflows.md
  commands.sh
  architecture.md
```

---

## 1) `.ai/symphony.yaml`

```
repo:
  name: example-service
  team: platform
  type: fullstack-service

stack:
  backend: go
  frontend: react
  database: postgres
  infrastructure: aws

default_branch: main

entrypoints:
  install_backend: go mod download
  install_frontend: cd web && npm ci
  build_backend: go build ./...
  build_frontend: cd web && npm run build
  test_backend: go test ./...
  test_frontend: cd web && npm test -- --runInBand
  lint_backend: golangci-lint run
  lint_frontend: cd web && npm run lint
  db_migrate_check: make migrate-status
  local_start: make dev

paths:
  backend:
    - cmd/**
    - internal/**
    - pkg/**
  frontend:
    - web/src/**
    - web/public/**
  database:
    - db/migrations/**
    - db/schema/**
  infrastructure:
    - infra/**
    - terraform/**

ownership:
  codeowners_required: true
  reviewers:
    - backend-leads
    - frontend-leads
    - platform-leads

policies:
  require_tests: true
  require_lint: true
  require_small_diff: true
  max_diff_lines: 600
  require_migration_review: true
  require_security_review_for_auth_changes: true

constraints:
  restricted_paths:
    - infra/prod/**
    - terraform/prod/**
    - .github/workflows/**
  protected_concerns:
    - auth
    - billing
    - audit_logging
    - data_retention

multi_repo:
  upstream_dependencies:
    - shared-protos
    - design-system
  downstream_dependencies:
    - customer-portal
    - reporting-service

pr:
  branch_naming: "agent/{jira_key}-{short_description}"
  title_format: "[{jira_key}] {summary}"
  include_risk_summary: true
  include_test_summary: true
  include_rollout_notes: true
```

---

## 2) `.ai/context.md`

```
# Repository Context

## Purpose
This repository contains the core application for managing customer-facing workflows.
It includes:
- Go backend APIs
- React frontend
- PostgreSQL persistence
- AWS deployment assets

## Responsibilities
- Expose REST APIs for application workflows
- Render the internal/admin UI
- Persist transactional and audit data in PostgreSQL
- Publish domain events to downstream systems where applicable

## Non-Responsibilities
- Identity provider implementation
- Centralized billing logic
- Shared design system ownership
- Cross-service reporting pipelines

## Key User Journeys
1. User signs in and views dashboard
2. User creates or updates a record
3. Backend validates and persists changes
4. UI reflects updated state
5. Audit logs are recorded

## Core Invariants
- All writes must be auditable
- APIs must remain backward compatible unless ticket explicitly allows breaking change
- Database migrations must be forward-safe and reversible where possible
- UI must handle loading, empty, and error states
- Sensitive data must never be logged

## Architecture Summary
- `cmd/` contains service entrypoints
- `internal/` contains domain and application logic
- `pkg/` contains reusable library code used within org standards
- `web/` contains React app
- `db/migrations/` contains schema changes
- `infra/` or `terraform/` contains AWS infrastructure definitions

## Important Decisions
- Use Go for backend business logic and API handling
- Use PostgreSQL as source of truth
- Use React with component-driven UI patterns
- Use AWS managed services where possible
```

---

## 3) `.ai/constraints.md`

```
# Constraints

## Do Not
- Do not change production infrastructure definitions unless the ticket explicitly requires it
- Do not introduce breaking API changes without approval
- Do not modify auth, permissions, or session handling unless clearly in scope
- Do not change database schema without migration files and compatibility review
- Do not log secrets, tokens, PII, or raw credentials
- Do not add new third-party dependencies without strong justification

## Prefer
- Small, targeted diffs
- Backward-compatible API changes
- Additive schema changes before destructive ones
- Regression tests for bug fixes
- Reuse existing UI patterns and shared components

## Escalate / Require Human Review
- Cross-repo contract changes
- Auth or security-sensitive changes
- Data migrations affecting large tables
- AWS IAM, networking, or production infra changes
- Changes to CI/CD pipelines
```

---

## 4) `.ai/workflows.md`

```
# Standard Workflows

## Bug Fix Workflow
1. Read ticket and confirm impacted area
2. Identify failing behavior
3. Add or update a regression test first where feasible
4. Apply minimal fix
5. Run backend/frontend tests and linters
6. Summarize root cause in PR

## Feature Workflow
1. Confirm domain behavior in `domain.md`
2. Update backend contract or handler if needed
3. Update persistence logic if required
4. Update React UI
5. Add tests at appropriate layers
6. Document any rollout or migration impact

## Database Change Workflow
1. Confirm schema change is necessary
2. Prefer additive changes
3. Create migration
4. Validate indexes, nullability, and compatibility
5. Verify application code works in mixed-version deployment state
6. Add rollback notes to PR

## API Change Workflow
1. Preserve backward compatibility unless explicitly approved
2. Update request/response models
3. Update validation and tests
4. Update consumers if repo owns them
5. Document contract change in PR

## UI Change Workflow
1. Reuse existing components and patterns
2. Ensure accessibility basics
3. Handle loading, empty, and error states
4. Avoid unnecessary global state changes
5. Add component or integration tests where useful

## AWS / Infra Workflow
1. Only proceed if explicitly requested
2. Keep infra changes isolated
3. Call out blast radius in PR
4. Require human review before merge
```

---

## 5) `.ai/commands.sh`

```
#!/usr/bin/env bash
set -euo pipefail

case "${1:-}" in
  install)
    go mod download
    (cd web && npm ci)
    ;;
  build)
    go build ./...
    (cd web && npm run build)
    ;;
  test)
    go test ./...
    (cd web && npm test -- --runInBand)
    ;;
  lint)
    golangci-lint run
    (cd web && npm run lint)
    ;;
  dev)
    make dev
    ;;
  migrate-check)
    make migrate-status
    ;;
  *)
    echo "Usage: $0 {install|build|test|lint|dev|migrate-check}"
    exit 1
    ;;
esac
```

---

## 6) `.ai/architecture.md`

```
# Architecture

## Backend
- Go service exposes HTTP APIs
- Business logic lives in `internal/`
- Handlers should remain thin
- Domain and data access logic should be separated

## Database
- PostgreSQL is the source of truth
- Use explicit migrations
- Favor transactional integrity
- Indexes must be added intentionally with query patterns in mind

## Frontend
- React app in `web/`
- Prefer feature-oriented organization
- Shared UI components live in common component directories
- API access should be centralized through service clients/hooks

## AWS
Typical services may include:
- ECS or EKS for compute
- RDS PostgreSQL
- S3 for asset storage
- CloudWatch for logs/metrics
- IAM for service access
- SQS/SNS/EventBridge for async workflows

## Cross-Cutting Concerns
- Authentication and authorization
- Audit logging
- Observability
- Error handling
- Retry/idempotency for async flows
```

---

## 7) `.ai/domain.md`

```
# Domain Knowledge

## Main Entities
- User
- Account
- Record
- AuditEvent
- Session

## Common Business Rules
- Every persisted mutation must record actor and timestamp
- Soft delete is preferred where recovery or audit is important
- Validation must happen before persistence
- UI-visible status values must come from stable backend enums/contracts

## Common Failure Modes
- Stale frontend assumptions after API response changes
- Missing DB indexes causing degraded performance
- Partial writes without transaction boundaries
- Incorrect timezone handling in both Go and React

## Data Handling Rules
- Never expose internal-only fields in API responses
- Sanitize user-provided content
- Use parameterized queries or ORM-safe constructs only
```

---

## 8) `.ai/integrations.md`

```
# Integrations

## Internal Integrations
- Shared auth provider
- Shared design system
- Internal event bus
- Shared observability tooling

## External Integrations
- AWS RDS for Postgres
- AWS S3 for storage
- Email or notification providers if applicable
- Third-party APIs as defined by team

## Rules for Integration Changes
- Preserve compatibility with existing contracts
- Add timeouts and retries where appropriate
- Never hardcode credentials
- Document any new env vars or secrets in PR
```

---

## 9) `.ai/runbooks.md`

```
# Runbooks

## Local Development
1. Install Go, Node.js, Docker, and psql client
2. Start local dependencies
3. Run migrations
4. Start backend and frontend via `make dev` or commands in `commands.sh`

## Common Issues

### Backend fails to start
- Check env vars
- Check DB connectivity
- Check migration status

### Frontend build fails
- Reinstall dependencies
- Verify Node version
- Check API contract drift

### Migration conflict
- Inspect migration ordering
- Confirm schema state
- Avoid editing an already-applied migration

## Rollback Guidance
- Revert application code first if safe
- For DB changes, follow migration rollback process
- Escalate for destructive schema issues
```

---

## 10) `.ai/testing.md`

```
# Testing Guidance

## Backend
- Prefer table-driven tests in Go
- Add unit tests for business logic
- Add integration tests for DB-heavy logic where needed
- Use deterministic fixtures

## Frontend
- Test behavior, not implementation details
- Cover core user flows
- Cover loading, error, and empty states

## Database
- Test migration correctness
- Validate backward/forward compatibility for deployed code paths

## Minimum Expectations
- Bug fix: regression test preferred
- Feature: happy path + key failure path
- Schema change: migration validation required
```

---

## 11) `.ai/pr_guidelines.md`

```
# PR Guidelines

## PR Must Include
- Jira ticket link
- Summary of what changed
- Why the change is needed
- Risk assessment
- Test evidence
- Rollout / migration notes if applicable

## PR Should Avoid
- Bundling unrelated refactors
- Large opportunistic rewrites
- Hidden behavioral changes without notes

## Review Flags
Call these out explicitly:
- auth changes
- migration changes
- AWS infra changes
- contract changes
- cross-repo dependencies
```

---

## 12) `.ai/repo_map.md`

```
# Repo Map

## Backend
- `cmd/` service entrypoints
- `internal/api/` HTTP handlers
- `internal/domain/` business logic
- `internal/store/` persistence
- `pkg/` shared internal libraries

## Frontend
- `web/src/pages/` route-level views
- `web/src/components/` reusable UI
- `web/src/hooks/` data and state hooks
- `web/src/services/` API clients
- `web/src/types/` shared frontend types

## Database
- `db/migrations/` schema changes
- `db/schema/` snapshots or helpers

## Infrastructure
- `infra/` or `terraform/` AWS resources and deployment config
```

---

## Best practices for pipelines

Add a CI check that fails if:

- `.ai/symphony.yaml` is missing 
-  required docs are missing 
-  command entrypoints do not work 
-  restricted paths changed without explicit override
