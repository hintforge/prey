# Nav -- HWL: Hardware Labs

**status:** research-integrated <!-- scaffold | research-integrated | live-observed | reconciled -->
**last_reconciled:** 2026-12-15
**research_run:** P2 2026-10-19

**Type:** main-story zone (Research deck, sector LOB04)
**Linear?:** yes (with optional rooms)
**Chapter:** M04; revisited for Blackbox, Nightmare satellite and dead drops

## Entry

enemy-tier 1, puzzle-tier 1

From `LOB` via `(LOB, HWL)`. The exact door or card is not stated in the pages read.

## Exit

enemy-tier 1, puzzle-tier 1

To `LOB` via `(HWL, LOB)`; to `EXT` via the Machine Shop airlock `(HWL, EXT)`. **Point of no return:** none.

## Outgoing edges

enemy-tier 1, puzzle-tier 1

- `(HWL, LOB)` -- hub-spoke
- `(HWL, EXT)` -- conditional, the Machine Shop airlock console (first microgravity)
- `(EXT, HWL)` -- airlock or the hull breach

## Entry tips (3 max)

enemy-tier 1, puzzle-tier 1

1. The foyer's locked cage and the crouch-in security booth hold the Hardware Labs map; download it first.
2. The Atrium door is locked; the Employee Entrance card is in the Demonstration Theater (or climb to the second floor).
3. The Calvino's Workshop and Machine Shop are the two goals; the airlock is in the Machine Shop.

## Sequential gates

| # | Gate | Sp | Conf. |
|---|---|---|---|
| 1 | Foyer: Corrupted Operators (pointer), locked cage, crouch into the security booth | P | M |
| 2 | Security booth computer: unlock the cage (a turret), download the area map, Crew roster tracker | P | M |
| 3 | Atrium door locked: Employee Entrance keycard on Sean Larsen's body in the Demonstration Theater; or the theater crawlspace; or climb to the second floor | P | M |
| 4 | Dr. Calvino's workshop (back of the Atrium) is locked; the Crew roster waypoint shows where his body is | P | M |
| 5 | Optional side rooms: Ballistics Lab (keycard on Aime Schmidt's body), Director Thorstein's office (second-floor passcode) | P | H |
| 6 | Machine Shop: the main door has arcing electricity (stop at the junction) or take the air duct (Leverage I) | P | M |
| 7 | Storage cage / roof / Artax Propulsion System fabrication plan, then install it on the suit | P | M |
| 8 | Machine Shop airlock console to EXT (first microgravity) | P | M |
| 9 | Outside: Dr. Calvino's body gives the Workshop keycard; an optional breach failsafe panel unlocks the Beams and Waves Lab | P | M |
| 10 | Back in the workshop: Looking Glass diagnostics, reactivate the first server on the list (the one in your office) | P | M |
| 11 | Return to the Lobby office to finish the video | P | M |

  _source: P2 research (prey_p2.result.md) 2026-10-19, P2:R4 https://prey.fandom.com/wiki/Hardware_Labs, P2:R15, P2:R19, P2:R44 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_

## Optional branches / shortcuts

- Ballistics Lab (Recycler Charges; see `puzzles/achievement_setups.md`), Director Thorstein's office and safe (9954 static), Beams and Waves Lab (breach failsafe panel outside the Machine Shop airlock), Blackbox Lab (`items/weapons.md`).
- The Beams and Waves breached labs can be entered from outside before the breach is repaired.

## Common confusions

- The Atrium is the Hardware Labs' Atrium, not Psychotronics'.
- Thorstein's office code: one walkthrough prints "1951", while GameSpot lists the safe (9954) as static and the office passcode as found-in-game, so it may vary per playthrough. [Contradicted across sources -- see notes]

> **Cross-system dependency** -- see `dependencies.md` DEP-008.
> **Cross-system dependency** -- see `dependencies.md` DEP-011.

## Sources

- https://prey.fandom.com/wiki/Hardware_Labs (en) ; https://prey.fandom.com/wiki/Through_a_Glass_Darkly (en) ; https://prey.fandom.com/wiki/Talos_I_Exterior (en) ; https://samurai-gamers.com/prey/all-keycard-locations-prey/ (en)
