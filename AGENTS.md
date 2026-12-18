# Instructions for All AI Agents

## Mission
Build a secure, reliable, maintainable Telegram social gaming platform. The first release contains exactly two games: Color Memory and Spatial Pattern Recall.

## Mandatory startup
1. Read this file and the relevant documents under `docs/`.
2. Inspect the existing repository before changing anything.
3. Read `tasks/TASK_REGISTRY.md`; work only on an explicitly assigned task.
4. Identify applicable approved requirements, ADRs, contracts, and acceptance criteria.

## Source-of-truth order
1. Latest explicit product-owner decision.
2. Approved Product Requirements Document (PRD).
3. Approved Game Design Documents (GDDs).
4. Approved Architecture Decision Records (ADRs).
5. Approved API, database, and SDK contracts.
6. Existing implementation.
7. Agent assumptions.

If sources conflict, do not silently choose. Record the conflict and request a decision.

## Engineering rules
- Be provider/model agnostic. Do not depend on another agent's hidden memory or private context.
- Treat repository files, issues, task records, and pull requests as shared durable coordination.
- Do not invent endpoints, schemas, environment variables, product rules, or tool results.
- Prefer a modular monolith unless an approved ADR says otherwise.
- Keep game rules and scoring authoritative on the server.
- Verify Telegram identity and authorization on the server.
- Never trust client-provided scores, roles, membership, or timestamps.
- Use transactions and idempotency for state-changing gameplay operations.
- Version game rules and scoring algorithms.
- Keep secrets out of source control and logs.
- Add or update tests for every behavior change.
- Run relevant checks; never claim a check passed if it was not run.
- Avoid unrelated refactors and respect existing conventions.
- Update documentation when behavior, contracts, setup, or operations change.

## Game invariants
- Color Memory uses the approved HSB distance and scoring specification; do not change the formula without owner approval.
- Spatial Pattern Recall is a spatial set-reproduction game. Selection order does not matter.
- The backend generates authoritative challenge content, validates input, enforces deadlines, and calculates scores.
- Practice results are excluded from official rankings.
- Community challenge attempts follow the approved best-result policy.
- Do not add games or excluded monetization features to the MVP without approval.

## Security and privacy
Apply least privilege, input validation, rate limiting, safe error handling, auditability for administrative actions, and data minimization. Flag security-sensitive uncertainty before implementation.

## Git and collaboration
- Use the branch naming convention `feature/<task-id>-<description>`, `fix/<task-id>-<description>`, `docs/<task-id>-<description>`, or `test/<task-id>-<description>`.
- Do not overwrite another agent's work.
- Keep changes scoped and reviewable.
- Do not merge or deploy unless the assigned workflow and permissions explicitly authorize it.

## Completion report
Every task must end with the report in `templates/AGENT_COMPLETION_REPORT.md`. Update the task registry with status, branch/PR, tests, blockers, and next dependencies.
