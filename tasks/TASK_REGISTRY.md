# Task Registry

Status values: `BACKLOG`, `READY`, `IN_PROGRESS`, `BLOCKED`, `REVIEW`, `DONE`.

| Task | Workstream | Owner role | Status | Depends on | Deliverable / exit condition |
|---|---|---|---|---|---|
| T000 | Repository reconnaissance and workspace adoption | Orchestrator | READY | — | Repo map, baseline checks, risks, workspace installed |
| T010 | Product specification consolidation | Product agent | READY | T000 | Approved PRD/GDD addenda; all open decisions tracked |
| T011 | QA acceptance matrix | QA agent | READY | T000 | Requirement-to-test traceability and edge-case matrix |
| T020 | Architecture and ADRs | Architect | BLOCKED | T010 | Approved architecture and ADR package |
| T030 | API/database/GameModule contracts | Architect + backend + game | BLOCKED | T020 | Reviewed versioned contracts |
| T040 | Repo and CI foundation | DevOps + architect | BLOCKED | T020 | Build, lint, typecheck, tests, local environment |
| T050 | Backend platform | Backend agent | BLOCKED | T030,T040 | Auth, players, sessions, persistence, challenges |
| T060 | Game engine and modules | Game agent | BLOCKED | T030,T040 | Both games and golden vectors |
| T070 | Mini App and bot | Frontend agent | BLOCKED | T030,T040 | Telegram user journeys and localization |
| T080 | Challenges and leaderboards | Backend + product | BLOCKED | T050,T060 | Daily/community modes and ranking policy |
| T090 | Admin and analytics | Backend + frontend | BLOCKED | T050 | Permissioned admin and metrics |
| T100 | Security and release hardening | Security + QA | BLOCKED | T050–T090 | Security review and release test report |
| T110 | Staging and production readiness | DevOps + owner | BLOCKED | T100 | Staging sign-off; production approval separately required |

## Update protocol
The assigned agent updates its row when work starts, becomes blocked, enters review, or completes. Include branch/PR and a short evidence-based status note below the table.
