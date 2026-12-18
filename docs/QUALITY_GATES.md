# Quality Gates

## G0 — Specification approval
- All MVP requirements have IDs and acceptance criteria.
- Game formulas, progression, timeout, retry, and recovery behavior are explicit.
- Daily reset, community challenge lifecycle, tie-breaks, overall ranking, admin roles, and retention decisions are resolved or explicitly deferred with impact accepted.
- Product owner approval recorded.

## G1 — Architecture approval
- ADRs accepted.
- GameModule contract and versioning accepted.
- API and database contracts reviewed.
- Threat boundaries and authorization model documented.

## G2 — Integration readiness
- Build, lint, typecheck, migrations, and baseline tests work from a clean checkout.
- Service contracts and mocks are available.
- CI is required on pull requests.

## G3 — Release candidate
- Unit, integration, E2E, concurrency, and security tests pass.
- No open P0/P1 defects.
- Scoring golden vectors pass.
- Localization and RTL journeys pass.
- Monitoring, backups, restore, and rollback are verified.

## G4 — Production authorization
- Staging sign-off complete.
- Operational owner and incident process identified.
- Production secrets and access reviewed.
- Explicit owner authorization recorded. No agent may infer approval.
