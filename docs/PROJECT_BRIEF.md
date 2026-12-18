# Project Brief

## Product
A Telegram-based social gaming platform with a central Telegram bot, Telegram Mini App, backend API, database, modular game architecture, and administrative/analytics capabilities.

## MVP games
### Color Memory
- Five rounds, up to 10 points per round; maximum 50.
- Player memorizes a target color and recreates it using HSB controls.
- Memorization period: four seconds.
- Hue distance is circular.
- Approved distance:
  `D = sqrt(0.50*(ΔH/180)^2 + 0.25*(ΔS/100)^2 + 0.25*(ΔB/100)^2)`
- Approved score:
  `Score = 10 * max(0, 1 - (D/0.65)^1.5)`
- Server generates targets and calculates scores.
- Confirmed random initial guess behavior must be preserved.
- Exact rounding, PRNG/seed derivation, and golden test vectors must be formalized before implementation.

### Spatial Pattern Recall
- Spatial set reproduction; selection order is irrelevant.
- Six rounds:
  - Rounds 1–2: 3×3 grid, 4 target cells.
  - Rounds 3–4: 4×4 grid, 6 target cells.
  - Rounds 5–6: 5×5 grid, 8 target cells.
- Jaccard accuracy: `|T ∩ P| / |T ∪ P|`.
- Round score: `10 × accuracy`.
- Server controls content, deadlines, validation, and scoring.
- Timeout gives zero for the affected round and play proceeds.
- Preserve completed rounds and support recovery under approved session rules.
- Empty/invalid/duplicate selections, rounding, timeout grace, and recovery edge cases need explicit acceptance rules.

## Modes and rankings
- Modes: practice, daily global challenge, group challenge, channel challenge.
- Practice is excluded from official rankings.
- Daily challenge content is identical for eligible participants.
- Community challenges have independent IDs/configurations.
- Repeated community attempts are allowed; best result counts.
- Group members may initiate group challenges.
- Only channel admins may initiate channel challenges.
- Leaderboards: daily global, community challenge, and overall global player.
- Do not combine unlike game scores directly; overall aggregation requires an approved policy.

## Platform and quality requirements
- Telegram identity verification and authorization are server-side.
- Session and round lifecycle are separate; submissions are idempotent.
- Client timestamps and client-calculated scores are not authoritative.
- Persist state transactionally and support recovery.
- English and Persian are supported from the outset, including RTL.
- MVP excludes crypto, virtual currency, paid matches/tournaments, cash prizes, gambling, real-time multiplayer, complex tournaments, and additional games.

## Candidate technology direction (not yet a final decision)
TypeScript, Node.js, grammY, Fastify, React, Vite, PostgreSQL, optional Redis, Docker, GitHub monorepo/Actions. Prefer a modular monolith. Confirm through ADRs before committing.
