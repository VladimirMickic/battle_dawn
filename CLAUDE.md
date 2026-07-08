# Battle Dawn Successor

Modern successor to Battle Dawn (2006 tick-based browser MMO strategy game). Currently in design/early-implementation phase.

## Key docs

- `docs/superpowers/specs/2026-07-08-tick-engine-design.md` — spec for the current slice (tick engine + single colony, one resource)
- `docs/game-design/battle-dawn-mechanics-reference.md` — full researched mechanics reference, with confidence markers per fact
- `.claude/skills/battle-dawn-mechanics/SKILL.md` — quick-reference skill; consult before any game-mechanics decision

## Tech stack

TypeScript end-to-end. Backend: Fastify. DB: SQLite via Prisma (schema written to be portable to Postgres later without redesign). Frontend: React + Vite + Tailwind. No realtime push (Socket.io) or Docker/deployment until a later roadmap phase actually needs them — don't add either speculatively.

## Roadmap / build order

Single colony → Tick engine → Economy → Buildings → Research → Combat simulator → World map → AI players → Multiple colonies → Real multiplayer → Alliances.

Don't build multiplayer or networking infrastructure before the core single-player loop is proven to be fun — this is a deliberate sequencing decision, not an oversight. Each phase gets its own design spec under `docs/superpowers/specs/` (via the brainstorming skill) before an implementation plan is written.

## Working conventions

- Numeric game-balance values (production formulas, costs, build times) are frequently **unverified** from the original game — the original wiki/site was unreachable during research and many exact numbers were never published anywhere findable. Treat undocumented numbers as tunable placeholders, not historical fact. Check the mechanics reference doc's confidence markers (`[Confirmed]` / `[Reported]` / `[Inferred]` / `[Could not find]`) before asserting a number is authentic.
- Consult `battle-dawn-mechanics` skill before introducing or changing any game mechanic, to avoid reintroducing corrected fabrications (e.g. do not use "Ancients"/"Leviathans" — see skill).
