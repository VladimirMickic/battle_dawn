# Tick Engine + Minimal Single-Colony Loop — Design Spec

Date: 2026-07-08

## Goal

Prove out the tick engine — the core mechanic that makes this game "Battle Dawn" rather than a generic web app — with the smallest possible vertical slice: a single colony, one resource (Metal), one building (Mine), no other players, no auth.

Everything else in the game (combat, diplomacy, research, territory) depends on this pattern working: things resolve on a shared clock, not on player action. This slice must prove two things resolving on that clock simultaneously — continuous production (Metal accrues every tick) and discrete completion (a mine upgrade finishes at a specific future tick).

## Where this sits in the overall roadmap

Agreed progression: Single colony → Tick engine → Economy → Buildings → Research → Combat simulator → World map → AI players → Multiple colonies → Real multiplayer → Alliances.

This slice covers **Single colony + Tick engine + the first bite of Economy/Buildings**. The next slice extends Economy (Oil) or Buildings (more building types) — not Research, until the research-tree-vs-structure-leveling question in the [mechanics reference](../../game-design/battle-dawn-mechanics-reference.md#research--tech-tree) is resolved. No multiplayer, networking, or deployment infrastructure until much later in this sequence — building those before the core loop is proven to be fun is a known failure mode for strategy games.

## Explicitly out of scope for this slice

- Auth, user accounts, multiple colonies or players
- Oil or any resource besides Metal
- Worker growth (workers are a fixed constant input to the formula)
- Outposts, relics, crystals, taxation bonuses, Big Storage boost
- Combat, espionage, diplomacy, research, movement, world map
- Socket.io / any real-time push — HTTP polling only, deferred until a later phase actually has something worth pushing (e.g., another player's action)
- Docker / any deployment — local dev only, deferred until there's something to deploy
- Visual polish beyond functional Tailwind styling

## Tech stack

- **Language**: TypeScript, end-to-end.
- **Backend**: Fastify.
- **Database**: SQLite via Prisma ORM. Schema is written to be portable to Postgres later (swap the Prisma datasource provider + run migrations) with no schema redesign.
- **Frontend**: React + Vite + Tailwind. Chosen over a bare HTML/JS page despite being more setup than strictly needed for this slice, because the eventual game UI is inherently component-heavy (colony panels, build queues, minimaps, research trees, alliance pages, battle reports) — those components get built once and reused, rather than rewritten when we outgrow a throwaway debug page.
- **Realtime**: none yet. `GET /api/colony` polled on an interval from the React client. Revisit when a phase introduces state that changes from outside the current player's own actions.
- **Deployment**: none yet. Local dev only.

Rationale for what's *not* included yet (Socket.io, Docker) is the same principle driving the phase ordering above: don't build infrastructure before the thing it serves exists.

## Data model (Prisma schema)

```prisma
model Colony {
  id        Int      @id @default(autoincrement())
  metal     Float
  mineLevel Int      @default(1)
  workers   Int      @default(500)
  tickCount Int      @default(0)
  queue     ConstructionQueue?
}

model ConstructionQueue {
  id              Int    @id @default(autoincrement())
  colonyId        Int    @unique
  colony          Colony @relation(fields: [colonyId], references: [id])
  targetLevel     Int
  completesAtTick Int
}
```

One `Colony` row exists for this slice (no colony creation flow — seeded on first run). `ConstructionQueue` is a 1:1 optional relation; its presence means an upgrade is in progress.

## Config (code-level constants, not DB — must be easy to retune)

Per the [mechanics reference](../../game-design/battle-dawn-mechanics-reference.md#resources), the real "Facilities" base production value and exact Mine efficiency percentages were never confirmed by research — independent research could not verify them either. All numeric values below are **placeholders**, explicitly labeled as such in code comments, to be retuned after playtesting:

- `TICK_DURATION_MS` — default in the 30-60 second range.
- `MINE_EFFICIENCY` — by level: L1=6%, L2=8%, L3=17%, L4=27%, L5=33% (carried from the user's original notes; unverified by research, kept as the working placeholder table since it at least has an internally consistent shape).
- `BASE_FACILITIES_VALUE` — placeholder constant, tunable.
- `WORKER_COUNT` — fixed at 500 for this slice (not a managed/growing resource).
- `STORAGE_CAP` — 15,000 (placeholder, per the user's notes; the "doubles to 30,000 via Big Storage" mechanic is out of scope for this slice).
- `MINE_UPGRADE_COST` — per level (2→5), placeholder increasing values.
- `MINE_UPGRADE_TICKS` — per level (2→5), placeholder increasing build times.

## Production formula

```
metalPerTick = BASE_FACILITIES_VALUE * efficiency + workers * efficiency
```

(Bonuses term = 0 for this slice; outposts/relics/crystals/taxation are future scope.) Result added to `colony.metal` each tick, clamped at `STORAGE_CAP` — production simply stops contributing once the cap is hit, no overflow tracking.

## Construction / upgrade mechanics

- `POST /api/colony/upgrade` validates: colony has enough Metal for the next level's cost, current level is not already 5 (max), and no `ConstructionQueue` row already exists for this colony. On success: deducts cost, creates the `ConstructionQueue` row with `completesAtTick = tickCount + MINE_UPGRADE_TICKS[targetLevel]`.
- On each tick, the scheduler checks whether `tickCount >= completesAtTick` for any queue row; if so, applies `mineLevel = targetLevel`, deletes the queue row.
- Order within a tick: **resolve completed construction first, then compute production** using the (possibly just-updated) mine level — matches the original's stated behavior of everything resolving simultaneously at the tick boundary, with construction taking effect for that same tick's production.

## Tick scheduler

- A `setInterval` loop at `TICK_DURATION_MS`. Each firing: resolve construction completions → compute and apply production → increment `tickCount` → persist.
- Wrapped in try/catch: a failed tick logs the error and does not crash the scheduler; the next tick still fires on schedule.

## API surface

- `GET /api/colony` → `{ metal, mineLevel, efficiencyPercent, workers, tickCount, storageCap, upgrade: { targetLevel, ticksRemaining } | null }`
- `POST /api/colony/upgrade` → 200 with updated state on success; 400 with a `reason` string (`insufficient_metal` | `max_level` | `upgrade_in_progress`) on rejection.

## Frontend components (React + Vite + Tailwind)

- `ColonyPanel` — top-level container, polls `GET /api/colony` on an interval.
- `ResourceBar` — displays Metal amount vs. `storageCap`. Named/structured to extend to multiple resources when Oil is added in a later slice.
- `MineCard` — mine level, current efficiency %, upgrade cost/time for the next level, an "Upgrade" button, and a progress indicator while `upgrade` is non-null. Pattern intended to be reused for future building types.

## Error handling

- Invalid upgrade requests return HTTP 400 with a `reason` the UI surfaces directly to the player (e.g., "Not enough Metal").
- Tick loop failures are caught, logged, and non-fatal to the scheduler.

## Testing

- **Vitest** for unit tests. Production and construction-resolution logic are pure functions with no Fastify/Prisma dependency, so they're testable in isolation: given a level/workers/efficiency/tick-count input, assert correct Metal added and correct upgrade-completion behavior.
- One integration test simulates N ticks end-to-end against a temporary SQLite DB, asserting that a queued upgrade completes at the expected tick and that efficiency (and thus production) changes afterward.

## Success criteria / definition of done

- Starting a fresh colony shows Metal accruing every tick in the UI without a manual refresh (polling picks it up).
- Queuing a mine upgrade deducts the correct cost, shows a progress/ETA in the UI, and the mine level (and resulting per-tick production) visibly changes once the upgrade completes.
- Metal production stops adding once `STORAGE_CAP` is reached and resumes correctly if the cap is later raised (even though raising it is out of scope this slice, the clamp logic should not silently break future extension).
- Unit tests cover the production formula and construction-resolution logic; an integration test proves the tick scheduler drives both correctly over multiple ticks.
