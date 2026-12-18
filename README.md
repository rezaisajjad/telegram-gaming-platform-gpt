# Telegram Game Platform — Agent Workspace

This is a model-agnostic starter workspace for coordinating autonomous AI agents building the Telegram gaming platform.

## How to use
1. Copy this directory into the root of the implementation repository.
2. Have the lead/orchestrator agent read `AGENTS.md`, `docs/PROJECT_BRIEF.md`, `docs/EXECUTION_PLAN.md`, and `tasks/TASK_REGISTRY.md`.
3. Assign one task ID to one agent at a time. Agents must update task status and provide the completion report format in `templates/AGENT_COMPLETION_REPORT.md`.
4. Require approval at the gates in `docs/QUALITY_GATES.md`.
5. Do not deploy to production without explicit owner authorization.

## Initial sequence
- T000: Repository reconnaissance and workspace adoption.
- T010: Product specification consolidation and open decisions.
- T020: Architecture and ADR package.
- T030: API, database, and GameModule contracts.
- T040: Build and CI foundation.

Do not start parallel implementation until T010–T030 have reached their approval gates.
