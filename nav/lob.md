# Nav -- LOB: Talos I Lobby

**status:** research-integrated <!-- scaffold | research-integrated | live-observed | reconciled -->
**last_reconciled:** 2026-12-15
**research_run:** P2 2026-10-19

**Type:** hub (Research deck, sector LOB000)
**Linear?:** no (hub)
**Chapter:** M02-M06 and every later return (see `architecture.md`)

## Entry

enemy-tier 1, puzzle-tier 1

From `NMD` via `(NMD, LOB)` on level 2; later from `ARB`, `LFS`, `HWL`, `PSY`, `SHB`. The Lobby has no airlock.

## Exit

enemy-tier 1, puzzle-tier 1

Outgoing hub edges below. **Point of no return:** none.

## Outgoing edges

enemy-tier 2, puzzle-tier 2

- `(LOB, NMD)`, `(LOB, HWL)` and `(HWL, LOB)`, `(LOB, PSY)` [General Access card], `(LOB, SHB)` [General Access card], `(LOB, ARB)` [main lift, after the reactor reset], `(LOB, LFS)` [main lift or stairs, after the reactor reset], `(ARB, LOB)` [Arboretum "Lobby Access" corridor]

## Entry tips (3 max)

enemy-tier 1, puzzle-tier 1

1. You arrive on level 2; the central main elevator is broken early. Head down to level 1, through the south, then use the south-west stairs up to level 3 for Morgan's Office.
2. January gives you the General Access keycard; it opens Psychotronics and the Shuttle Bay.
3. Download the Lobby map from the Security Station terminal.

## Sequential gates

| # | Gate | Sp | Conf. |
|---|---|---|---|
| 1 | Arrive on level 2 from NMD; the main elevator in the centre is "broken" | P | H |
| 2 | Go down to level 1, south through the central part, stairs in the south-west corner up to level 3 | P | H |
| 3 | Level 3: Executive Offices (a friendly turret on the way); Morgan's Office door code 0451 (or January gives it; or Jason Chang's computer email) | P | H |
| 4 | Office computer, third bookmark (Utilities): play the video; Alex then disables the Looking Glass servers | P | H |
| 5 | Leave for the Hardware Labs (Through a Glass Darkly); no door or card is named in the pages read [location inventory incomplete] | P | L |
| 6 | Return to the office, finish the video; speak with January: the General Access keycard and a neuromod appear on Morgan's desk | P | H |
| 7 | General Access keycard opens the doors in the north-west part of level 1 (stairs down to Psychotronics) | P | H |
| 8 | Same card opens the Shuttle Bay path, level 1 south, next to the Security precinct | P | H |
| 9 | Main lift terminal: the lift is broken (starts Detour); it is repaired or reactivated later (Gamepressure: "repair it after reaching it from the Arboretum"; wiki: rebooting the reactor removes the lockdown on the main lift and airlocks) | P | M |
| 10 | Optional: Security Office door (shoot the override button through the window with the Huntress Boltcaster, or take the Security Office keycard from IT Security), IT Security (0913), Holding Room (1129), Staff Lounge (alternate entry through Morgan's window to the second-floor balcony) | P | H |
| 11 | Trauma Center: keycard on the reception counter behind the illuminated "TranStar" sign (level 1), or Bianca Goodwin's office (level 3); sources disagree | P | M |
| 12 | After the reactor reset: reach the Lobby from Life Support by the stairway or main lift | P | H |

  _source: P2 research (prey_p2.result.md) 2026-10-19, P2:R18, P2:R19, P2:R20, P2:R21, P2:R22, P2:R27, P2:R28, P2:R30, P2:R40, P2:R41, P2:R44, P2:R45, P2:R51, P2:R52, P2:R53, P2:R55 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_

## Optional branches / shortcuts

- Staff Lounge: alternate entry through Morgan's window to the second-floor balcony.
- Lobby Security Station sits next to the Shuttle Bay path.

## Common confusions

- Trauma Center keycard: Samurai Gamers says "the lobby bar near the turret; or Sylvain Bellamy's old office (Lobby 3F)", DTGRE says "behind the illuminated TranStar counter", StopGame (Russian) says "on the counter behind the main elevator" plus a second on the third-floor staircase to Morgan's Office; Prima's note names Bianca Goodwin's office. [Contradicted across sources -- see notes] (`limitations.md`).
- "Talos I Lobby" versus the "Neuromod Division Lobby/Foyer" versus the "Psychotronics Lobby": three different places; the Crew Quarters main hall is also luxurious.
- Whether the main lift works is gated by the reactor reset (wiki) or repairable from the Arboretum side (Gamepressure).

> **Cross-system dependency** -- see `dependencies.md` DEP-002.
> **Cross-system dependency** -- see `dependencies.md` DEP-012.

## Sources

- https://prey.fandom.com/wiki/Talos_I_Lobby (en) ; https://prey.fandom.com/wiki/An_Office_with_a_View (en) ; https://prey.fandom.com/wiki/Through_a_Glass_Darkly (en) ; https://prey.fandom.com/wiki/Speak_With_January (en) ; https://prey.fandom.com/wiki/General_Access_Key (en) ; https://prey.fandom.com/wiki/Detour (en) ; https://primagames.com/eguides/prey-eguide/walkthrough-story-objectives/detour (en) ; https://www.gamepressure.com/prey/detour/ze9c11 (en) ; https://samurai-gamers.com/prey/all-keycard-locations-prey/ (en) ; https://stopgame.ru/show/90693/prey_2017_ekipazh_v_holle_talos_1_paroli_i_propuska_klyuch_karty (ru, 2017-05-22; translated from: Russian) ; https://www.gamespot.com/articles/all-the-prey-passwords-and-keycodes/1100-6449840/ (en)
