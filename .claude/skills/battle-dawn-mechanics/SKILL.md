---
name: battle-dawn-mechanics
description: Use when designing, discussing, or implementing any Battle Dawn game mechanic, economy formula, building, unit, combat, alliance, world theme, or endgame system for this project — and whenever verifying whether a claimed Battle Dawn mechanic is confirmed, unconfirmed, or a likely fabrication.
---

# Battle Dawn Mechanics

## Overview

This project is rebuilding a modern successor to the browser game Battle Dawn. Prior AI-assisted research produced both solid facts and at least one outright fabrication about the original game. This skill exists so mechanics decisions are grounded in what was actually verified, not misremembered.

## Quick Reference

| Topic | Status | Key fact |
|---|---|---|
| Metal/Oil formula | Confirmed shape, unconfirmed numbers | `Facilities + Workers + Bonuses`. Base values and our Mine efficiency % table (6/8/17/27/33%) are **unverified placeholders**, not recovered fact. |
| Endgame system | Confirmed | **Relics** (10/world, hold all for 100 ticks to win, +20/+20 metal/oil per tick each) + **Havoc** (world-ending catch-up event, ~tick 2500-3000 if nobody wins). |
| "Ancients" / "Leviathans" | **NOT CONFIRMED — likely fabricated** | No source found for these terms anywhere. Do not use them as real Battle Dawn mechanics; use Relics + Havoc instead. |
| World themes | Confirmed: 4, not 3 | Earth, Mars, Fantasy, **and Galaxies** (space theme). |
| Research/tech tree | Could not find | May not exist as a separate system — may just be structure-leveling. Don't assume a classic tech tree without further verification. |
| Decline causes | Confirmed | Flash's Dec 2020 end-of-life (game was Flash-based) + repeated pay-to-win/toxicity complaints — better evidenced than "steep learning curve" or "insular diplomacy." |

## Full Reference

Complete details, direct sourcing, and confidence markers (`[Confirmed]` / `[Reported]` / `[Inferred]` / `[Could not find]`) for every mechanic — structures, unit customization, spies/agents, nukes, teleport gates vs. Ion Cannon, alliance/minister structure, storage caps, worker growth, player feedback, and design implications for this rebuild — live in `docs/game-design/battle-dawn-mechanics-reference.md` in this repo. Read that file before making any mechanics decision not already covered in the table above.

When new mechanics get researched for future phases, add them to that reference doc (with confidence markers) and update this table if they become load-bearing facts.
