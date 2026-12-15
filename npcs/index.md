# Prey -- NPCs

**status:** research-integrated <!-- scaffold | research-integrated | live-observed | reconciled -->
**last_reconciled:** 2026-12-15
**class:** npcs

## Why this file exists

This file is the corpus's roster for the named entities in this class -- the player-facing index of "who / what is in this class, and where do I read about each one." For `npcs/`, the class covers any named individual NPC regardless of `entity-status` (hostile, friendly, convertible, party, neutral); hostility is a state, not a class identity.

The reader consults this file when the player asks roster-shaped questions; per-entity detail lives in `npcs/<entity-id>.md`. Eight individuals were promoted this pass (a player is likely to ask "tell me about <name>" for each, and research gave each more than one line). Other named people (Calvino, Bellamy, Josh Dalton, Aaron Ingram, and the roughly 267 crew members) stay as claims in their zone files and `items/collectibles.md`; the crew are a collectible, not individual entities.

## Roster

One row per entity. Columns: `entity-id`, `display name`, `entity-status`, `status` (scaffold | research-integrated), `first-encounter zone`, `missable` (yes | no | scenario-locked), `tier` (the spoiler tier of the row).

| entity-id | display name | entity-status | status | first-encounter zone | missable | tier |
|---|---|---|---|---|---|---|
| [`january`](january.md) | January | friendly | research-integrated | LOB | yes (see [`january.md`](january.md)) | progression |
| [`alex_yu`](alex_yu.md) | Alex Yu | neutral | research-integrated | APT | yes (see [`alex_yu.md`](alex_yu.md)) | progression |
| [`dahl`](dahl.md) | Dahl | hostile | research-integrated | SHB | yes (see [`dahl.md`](dahl.md)) | late-game |
| [`igwe`](igwe.md) | Dr. Dayo Igwe | friendly | research-integrated | EXT | yes (timed rescue; see [`igwe.md`](igwe.md)) | progression |
| [`mikhaila_ilyushin`](mikhaila_ilyushin.md) | Mikhaila Ilyushin | friendly | research-integrated | PWR | yes (2-hour limit) | late-game |
| [`danielle_sho`](danielle_sho.md) | Danielle Sho | friendly | research-integrated | CRQ | no | progression |
| [`sarah_elazar`](sarah_elazar.md) | Sarah Elazar | friendly | research-integrated | CGB | yes (security deaths; save first) | progression |
| [`will_mitchell`](will_mitchell.md) | The cook (Will Mitchell) | friendly | research-integrated | CRQ | yes (see [`will_mitchell.md`](will_mitchell.md)) | progression |

  _source: aggregated from the per-entity files named in the first column · capture: derived · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game_

## Pointer rules

- Per-entity detail lives in `npcs/<entity-id>.md`. The reader opens those files for entity-shaped questions; this file is the index, not the answer surface.
- Claims about an entity continue to route to their primary-vector destination. The entity overlay aggregates the claim into the per-entity file in parallel.
- Hidden entities (`entity-hidden: yes`) keep their full content in the per-entity file; read-time tier gating handles concealment.

## Sources

- Per-entity source citations live in the per-entity files' linked claims, not here.
