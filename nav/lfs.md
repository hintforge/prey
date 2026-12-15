# Nav -- LFS: Life Support

**status:** research-integrated <!-- scaffold | research-integrated | live-observed | reconciled -->
**last_reconciled:** 2026-12-15
**research_run:** P2 2026-10-19

**Type:** hub (Engineering deck, sector LIF000). Alias in P1: LIF. Levels: 1F, 2F, B1, B2. No airlock.
**Linear?:** no (hub)
**Chapter:** M11-M12; later return trips

## Entry

enemy-tier 2, puzzle-tier 2

From `CGB` via `(CGB, LFS)`; later from the main lift or the stairway to the Lobby.

## Exit

enemy-tier 2, puzzle-tier 2

To `PWR` via `(LFS, PWR)` (Grav Shaft); to `LOB` via the stairway or main lift after the reactor reset. **Point of no return:** none.

## Outgoing edges

enemy-tier 2, puzzle-tier 2

- `(CGB, LFS)`, `(LFS, CGB)`, `(LFS, PWR)`, `(PWR, LFS)`, `(LFS, LOB)` [stairs / main lift]

## Entry tips (3 max)

enemy-tier 2, puzzle-tier 2

1. The Security Office keycard is in a bathroom floor grate (Leverage, Remote Manipulation or Mimesis can reach it).
2. Entering Life Support auto-starts the reactor-reset mission, which takes priority.
3. The Escape Pod Bay here has fake pods; do not confuse it with the Shuttle Bay or Bridge pod bays.

## Sequential gates

| # | Gate | Sp | Conf. |
|---|---|---|---|
| 1 | Enter from the Cargo Bay's G.U.T.S. Loading Bay door; first hall (stairs up toward the Lobby, Atmosphere Control ahead, reactor path) | P | H |
| 2 | Security Office: stairs up; the Security Office keycard is in a bathroom floor grate (Leverage, Remote Manipulation or Mimesis) | P | H |
| 3 | Atmosphere Control: half the control room needs the Atmosphere Control Room keycard from Jean Faure's body (maintenance lift shaft) | P | H |
| 4 | Oxygen Flow Control Room: level-4 lock; use the window (Mimesis) or the hatch; a storage-room keycode note is inside | P | M |
| 5 | Grav Shaft down to the Power Plant; storage room door (level 3) off the Grav Shaft hall | P | M |
| 6 | Escape Pod Bay (fake pods) | P | M |
| 7 | Water Treatment Facility: catwalk hatch above the door | P | M |
| 8 | Power Plant entrance: door panel corrupted by a Technopath (pointer) | P | H |
| 9 | After the reactor reset: stairway or Main Lift Access (2F) leads to the Lobby / main lift | P | H |

  _source: P2 research (prey_p2.result.md) 2026-10-19, P2:R10 https://prey.fandom.com/wiki/Life_Support, P2:R26, P2:R27, P2:R28, P2:R44, P2:R49, P2:R54 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_

## Optional branches / shortcuts

- Water Treatment Facility (doubles as an eel farm); Service Requests / Supply Depot office. A Gravity Shaft in 1F "drops to B2, on the way to the Power Plant".
- Security booth safe: random note on Erica Teague's body (StopGame prints "5298" for the booth safe; it may differ per playthrough).

## Common confusions

- Life Support the zone (sector LIF000) versus the wiki's use of "Life Support" for the whole Engineering segment. Three different "Escape Pod Bay" rooms (Life Support, Shuttle Bay, Bridge).
- Soft-lock: a Kirk Remmer spawn bug is documented with a manual save fix (`sections/m12_reboot.md`).

> **Cross-system dependency** -- see `dependencies.md` DEP-002.

## Sources

- https://prey.fandom.com/wiki/Life_Support (en) ; https://prey.fandom.com/wiki/Reboot (en) ; https://prey.fandom.com/wiki/The_Keys_to_the_Kingdom (en) ; https://samurai-gamers.com/prey/life-support-all-weapons-items-enemies-and-secrets-prey/ (en) ; https://samurai-gamers.com/prey/all-keycard-locations-prey/ (en) ; https://stopgame.ru/show/90756/prey_ekipazh_v_zhizneobespechenii_paroli_i_propuska_klyuch_karty (ru, 2017-05-24; translated from: Russian)
