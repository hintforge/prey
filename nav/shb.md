# Nav -- SHB: Shuttle Bay

enemy-tier 2, puzzle-tier 2

**status:** research-integrated <!-- scaffold | research-integrated | live-observed | reconciled -->
**last_reconciled:** 2026-12-15
**research_run:** P2 2026-10-19

**Type:** main-story zone (Research deck, sector LOB01; hangar levels 1-3)
**Linear?:** yes
**Chapter:** M14 The Repo Man (Dahl's arrival); Escape Attempt

## Entry

From `LOB` via `(LOB, SHB)` with the General Access keycard (Lobby level 1 south, next to the Security precinct).

## Exit

To `LOB`, `GUT`, `EXT`. **Point of no return:** none.

## Outgoing edges

- `(LOB, SHB)`, `(SHB, LOB)`, `(SHB, GUT)`, `(GUT, SHB)`, `(SHB, EXT)`, `(EXT, SHB)`

## Entry tips (3 max)

1. Early on the Bay lacks oxygen until Dahl arrives.
  _source: P2 research (prey_p2.result.md) 2026-10-19, P2:R13, P2:R30 · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game_
2. The Air Control Tower terminal (level 3) unlocks the jetty to Dahl's shuttle.
  _source: P2 research (prey_p2.result.md) 2026-10-19, P2:R13, P2:R30 · capture: web_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story_
3. Dahl's computer file names where his tech officer hides.
  _source: P2 research (prey_p2.result.md) 2026-10-19, P2:R13, P2:R30 · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game_

## Sequential gates

| # | Gate | Sp | Conf. |
|---|---|---|---|
| 1 | Reach SHB from LOB level 1 (south, next to the Security precinct) with the General Access card | P | H |
| 2 | Early on the Shuttle Bay lacks oxygen until Dahl arrives | L | M |
| 3 | Military Operators swarm the Bay after Dahl's arrival (pointer: Military Operator) | L | H |
| 4 | Dahl's shuttle is on level 2 of the hangar behind a retracted bridge | L | M |
| 5 | Shuttle Control Room Access Card: on Scott Parker's body (Mechanic Storage) or in the Pilot Lounge | L | H |
| 6 | Pilot Lounge door code is random (from the "This isn't a Drill" TranScribe, Lobby) | L | H |
| 7 | Mechanic Facilities, Tooling Room, Utilities, Grav Shaft Controls; use the western staircase to level 2 | L | M |
| 8 | Grav Shaft to level 3; the Air Control Tower terminal unlocks the jetty to Dahl's shuttle | L | M |
| 9 | Dahl's computer file names where his tech officer (Kaspar, pointer) hides: outside, Hardware Labs, Psychotronics or Neuromod Division, chosen at random | L | M |

  _source: P2 research (prey_p2.result.md) 2026-10-19, P2:R13 https://prey.fandom.com/wiki/Shuttle_Bay, P2:R30, P2:R31, P2:R44, P2:R51, P2:R52, P2:R53, P2:R55 · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game_

| # | Gate | Sp | Conf. |
|---|---|---|---|
| 10 | Final: board Dahl's shuttle (requires the Incapacitate Dahl route) or Alex's escape pod | L | H |

  _source: P1 research (prey_p1.result.md) 2026-10-19, P1[2], P1[16]; P2 research (prey_p2.result.md) 2026-10-19, P2:R13, P2:R30 · capture: web_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story_

## Optional branches / shortcuts

- Two crew members spawn here if tracked at a security station (`items/collectibles.md`).

## Common confusions

- Samurai Gamers files a "Fuel Storage Key" under Shuttle Bay while the wiki puts Fuel Storage under G.U.T.S. / Cargo Bay. [Contradicted across sources -- see notes]
- The Shuttle Bay (sector LOB01) is not the Cargo Bay or the G.U.T.S. Loading Bay.

> **Cross-system dependency** -- see `dependencies.md` DEP-015.
> **Cross-system dependency** -- see `dependencies.md` SEQ-005.

## Sources

- https://prey.fandom.com/wiki/Shuttle_Bay (en) ; https://prey.fandom.com/wiki/The_Repo_Man (en) ; https://samurai-gamers.com/prey/all-keycard-locations-prey/ (en) ; https://stopgame.ru/show/90693/prey_2017_ekipazh_v_holle_talos_1_paroli_i_propuska_klyuch_karty (ru; translated from: Russian)

enemy-tier 3, puzzle-tier 3

- https://prey.fandom.com/wiki/Perdition (en)
