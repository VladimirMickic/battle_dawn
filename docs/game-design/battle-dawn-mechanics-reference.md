# Battle Dawn — Game Design Reference

Living reference of what the original Battle Dawn actually did, and how confident we are in each claim. Purpose: stop us from re-deriving or misremembering mechanics each session, and stop us from presenting placeholder numbers as recovered historical fact. Update this doc as new phases need new mechanics researched.

Confidence markers used throughout:
- **[Confirmed]** — directly corroborated by a primary source (wiki snippet, official page) or cross-verified by 2+ independent sources.
- **[Reported]** — from a single secondary source (review, forum, community thread); plausible but not independently verified.
- **[Inferred]** — reasoned from adjacent confirmed facts, not directly sourced.
- **[Could not find]** — actively searched for, not found. Treat as unknown, not as "probably doesn't exist."

Research conducted 2026-07-08. Primary game wiki (wiki.battledawn.com) and main domains were unreachable during research (Cloudflare 522 errors); most findings come from Google-indexed snippets of those same pages plus third-party reviews/forums. Re-verify directly against the wiki if it becomes reachable again.

## Corrections to prior assumptions

These came from an earlier AI conversation and turned out to be wrong or unconfirmed — noted here so we don't reintroduce them:

- **"Ancients" and "Leviathans" as named world assets — no evidence found.** Likely a misremembering/hallucination. See "Endgame: Relics & Havoc" below for the real mechanic.
- **Three world themes — actually four.** Earth, Mars, Fantasy, and **Galaxies** (space theme) all confirmed as real, separately marketed titles.
- **"Insular veteran diplomacy" and "steep learning curve" as decline drivers — no direct community evidence found.** Real, sourced decline drivers were Flash's Dec 2020 end-of-life (the game was Flash-based) and repeated pay-to-win/toxicity complaints in player reviews.

## Resources

- Two primary tick-produced resources confirmed: **Metal** and **Oil**. Also **Food** and **Energy** exist as resources (produced by Farm / Energy Reactor). [Confirmed]
- Production formula has two components: **Facilities** (base output from the resource structure's level, independent of workers) and **Workers** (worker count × structure efficiency %). [Confirmed — structure]
  - Exact numeric "Facilities" base values per level: **[Could not find]**, for any resource. Never presented on the wiki that could be found.
  - Efficiency percentages by Mine level (6% / 8% / 17% / 27% / 33% for L1-L5) and the "500 workers × 33% = 165 metal/tick" example: **[Could not find independent confirmation]** — these came from the user's own notes/prior research, not something this research pass could re-derive. Treat as unverified until a direct wiki read confirms them.
- **Bonus sources** are broader than just resource outposts: **crystals**, **relics**, resource outposts, and taxation from conquered colonies all contribute. [Confirmed]
  - Each crystal: **+0.25 metal/oil per tick to every alliance member**, plus 1 worker per 25 crystals held (alliance-wide). [Confirmed]
  - Each relic: **+20 metal and +20 oil/tick to all alliance members**. [Confirmed]
  - "+5 metal/tick per metal-mine resource outpost" (from prior notes): [Could not find]
- **Storage cap**: one source states Oil caps at 15,000, production halting at cap. Metal's cap and the "doubles to 30,000 via Big Storage boost" claim: [Reported / Could not find] — plausible (a "Big Storage" concept exists elsewhere) but unconfirmed specifics.
- **Worker growth**: a real, separate system — colonies grow workers on a cycle (~every 24 ticks per one snippet), boosted by Farm level, +1 worker per conquest, +1 per 2 resource outposts held, +1 per 25 alliance crystals. Exact base growth rate (cited as "40" in one pass) is soft/unverified. [Reported]

## Structures

[Confirmed — wiki Structure List/Structures pages, via indexed snippets]

- Two categories: **production structures** (Mine, Oil Well, Farm, Energy Reactor — produce resources) and **strategic/military structures** (unit production, Radar Tower, Missile Silo/turrets, Ion Cannon at max Radar Tower).
- Structures **cannot be destroyed or captured** by enemies.
- Buildings occupy **rows** — one structure per row, eventually one active building per row.
- Cost scales sharply with level (example: Energy Reactor L1 = 500/500 resources, L5 = 5000/2500).
- **Build time scales with world tick speed** (a 2-tick world builds in half the time of a 1-tick world); **resource cost does not change** with tick speed. Non-obvious, worth preserving in any world-speed-config design.

**Outposts** (separate from in-colony structures) [Reported, cross-corroborated]: Settlements (population cap), Radar Posts (reveals squad movement), Teleport Gates (instant travel between owned gates), Training Bases (train units away from home colony), Missile Silos (an outpost upgraded after 24 consecutive ticks of ownership), plus capturable Metal Mine/Oil Well resource outposts that boost alliance-wide output.

## Research / Tech Tree

**[Could not find]** — no dedicated research/tech-tree page located. It's possible structure-leveling *is* the "research" system rather than a separate Civ-style tree. **Do not assume a classic tech tree exists** until directly confirmed — this needs a follow-up direct wiki read before we design a "Research" phase.

## Military Units & Combat

- **Unit customization system** [Confirmed, cross-corroborated]: units built from **chassis** (base HP/damage/cost) + **weapon type** (targeting priority/effectiveness vs. chassis types) + **attribute**. 4 chassis types, 3 of 4 with 3×3 weapon/attribute combos → **28 total configurations**.
- Theme-flavored unit categories: Earth = Infantry/Vehicles/Tanks; Mars = Infantry/Vehicles/Mechs (narratively replacing tanks); Fantasy = Infantry/Cavalry/Heavy (rock-paper-scissors triangle); Galaxies = Fighters/Frigates/Cruisers.
- A separate/possibly older description names three weapon variants — concussive, beam, explosive — each countering a specific chassis type. [Reported, single source]
- **Combat resolves on tick boundaries** [Confirmed direction]; default tick length historically 30 minutes but server-configurable (quarter/half/one hour cited). [Reported for exact default]
- **Terrain bonuses in combat**: [Could not find] — do not invent numbers here.

### Nukes / Missiles [Confirmed]
- A missile kills 10% of units at the target instantly, reduces every other unit's HP to 1.
- If it hits a colony: also kills 10% of that colony's workers.
- If it hits a target with a spy agent present: all agents there die.
- Missile Silo requires 24 consecutive ticks of outpost control before it can be built.

### Teleport Gates vs. Ion Cannon — do not conflate these
- **Teleport Gate** (outpost/structure): instant squad travel between two owned gates. This is the offense/mobility tool for coordinated tick-timed attacks. [Confirmed]
- **Ion Cannon**: separate defensive weapon, unlocked at max Radar Tower level. Shoots down incoming nukes/dragons/squads before landing, costs resources per shot (250 of some resource, per one snippet), imposes a 1-tick delay on hit squads. [Confirmed]

### Spies / Agents [Confirmed]
- One-time-cost unit (cited: 1 of one resource + 25 of another), 24 ticks to train, travels alone (not in squads), can move into "locked down" locations.
- Plants undercover agents at target colonies for later covert ops (exact op list: [Could not find]).
- Agents die en masse if their host colony is nuked.

## Alliances & Diplomacy

[Confirmed]
- Alliances cap around 24 players (may vary by world size setting — [Reported] for the exact cap).
- Leaders appoint **Ministers** with delegated powers (e.g., Minister of War, Minister of Foreign Affairs). MoFA marks other alliances hostile/friendly/neutral and negotiates treaties.
- Shared alliance benefits: shared defenses, joint attacks, resource trading between members, **squad visibility sharing**, collective nuke-launch warnings.
- This is a genuine rank/minister hierarchy with real mechanical teeth, not just chat.

## World Themes

Four confirmed, separately marketed themes:
1. **Earth** — modern warfare, oldest theme, larger map, recommended starting world for new players. Units: Infantry/Vehicles/Tanks.
2. **Mars** — futuristic/terraformed, smaller map, faster/more intense, recommended for experienced players. Units: Infantry/Vehicles/Mechs.
3. **Fantasy** — castle-based colony representation. Units: Infantry/Cavalry/Heavy. **Dragons** confirmed as a top-tier unit, unlocked at max-level (L5) Unit Production — "a weapon capable of massive devastation."
4. **Galaxies** — space setting, asteroid-field map, space-station colonies. Units: Fighters/Frigates/Cruisers.

## Endgame: Relics & Havoc

The real universal late-game mechanic (replaces the "Ancients/Leviathans" misconception):
- **10 Relics per world.** Holding all 10 for 100 consecutive ticks wins the round.
- Each relic held: +20 metal/oil per tick to all alliance members, +1000 score.
- **Havoc**: a world-ending chaos event, triggered either by one alliance holding all 10 relics for 100 ticks, or automatically around tick 2500-3000 (tick-speed dependent) if no one has won yet. The admin floods every player with resources/population so everyone can field ~100+ squads — a free-for-all endgame brawl. Winners get "blue token" rewards.
- A wiki page titled "Relics, Crystals, Wreckages and Garrisons" exists; "Garrisons" and "Wreckages" are the most promising lead if we ever want to find what the prior AI conversation may have been reaching for with "Ancients/Leviathans" — content unverified, flagged for a follow-up direct read. [Could not find further detail]

## Player Feedback

**What players loved** [mixed Confirmed/Reported, sourced to Kongregate comments and an RPGnet review]:
- Strong nostalgia and community attachment.
- Alliance cooperation — rated highly for enabling resource/defense sharing and large-scale diplomacy.
- Accessible core loop: simple to learn, strategically deep.
- Supportive staff/community for newcomers, per one review.

**What players hated** [mixed Confirmed/Reported]:
- **Pay-to-win**, described directly as "a pay-to-win idle game"; paying players cited as progressing 2-3x faster.
- **Unbalanced snowballing**: single players/alliances effectively conquering entire worlds, locking out casual/free players.
- **Griefing/bullying** of new players.
- **Toxic community** — one review describes broadcast insults and harassment as commonplace.
- **Multiaccounting and inadequate moderation.**
- **Generic/repetitive visuals** — units of a given type look identical regardless of customization.
- The 2022 sequel *Battle Dawn 2: Terra Reborn* sits at 46-51% positive on Steam (~50 reviews) — the underlying design still doesn't land cleanly with a modern audience even remade.

## Why It Declined

- **Flash deprecation is the single most concrete, dateable cause found.** The game was built entirely in Flash [Confirmed]; Adobe ended Flash Player support Dec 31, 2020. Kongregate (a major distribution channel) closed chatrooms/forums to read-only in July 2020 and later stopped accepting new games. This is a hard technical cliff independent of any design issue.
- Active population per world reportedly dropped from ~2,400 to ~400 players. [Reported, single source, approximate]
- Time commitment: minimum ~10 min/day to stay competitive, checks every 1-6 hours during active play. [Confirmed]
- Pay-to-win economics repeatedly named as a driver of attrition — more evidenced in actual player discourse than "learning curve" or "insular diplomacy."
- Original developer **Tacticsoft sold Battle Dawn (and Earth Arena) to Gato Games in 2019** to refocus on Super Mechs — the original studio treated it as a non-core asset by 2019.
- Community threads as recent as July 2025 / March 2026 report severe lag, broken registration, and Google Play removal, alongside general publisher-neglect complaints across the Tacticsoft/Gato Games portfolio.

## Current Status (as of 2026-07-08)

The original game's core web infrastructure (battledawn.com, wiki.battledawn.com, battlegalaxy.com) was unreachable during this research (Cloudflare 522 errors, consistent across many retries over 20+ minutes) — directly observed, not secondhand. This could in principle be a transient outage rather than a permanent shutdown; there's no official shutdown announcement found. Best characterization: **"probably dying or dead, not definitively confirmed dead."** A 2022 Steam sequel (*Battle Dawn 2: Terra Reborn*) is the actively marketed current product, with mixed reception. A separate spin-off, *Battle Dawn Galaxies*, also exists as its own branded title.

## Design implications for our rebuild

- Building **web-native (not Flash)** directly addresses the single most concrete, documented cause of the original's decline — this isn't speculative modernization, it's fixing a confirmed failure point.
- **Explicitly designing against pay-to-win and toxicity** addresses the two most consistently voiced player complaints found in actual reviews/comments — more actionable than the vaguer "steep learning curve" / "insular diplomacy" framing from the original brainstorm, which lacked direct evidence.
- **Relics + Havoc**, not invented "Ancients/Leviathans," should be the model for our own endgame-objective design once we reach that phase — a finite, capturable, alliance-benefiting resource (Relics) plus a time-boxed catch-up/chaos event (Havoc) that keeps late-game worlds from going stale even after one side is dominant. This is a genuinely reusable design pattern worth adapting.
- The **Facilities + Workers + Bonuses** production shape and the **structure-leveling-as-tech-tree** possibility are both worth keeping as working hypotheses for later phases (Economy, Research), pending a direct wiki read if the site becomes reachable again.
