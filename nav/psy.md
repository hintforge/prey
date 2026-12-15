# Nav -- PSY: Psychotronics

**status:** research-integrated <!-- scaffold | research-integrated | live-observed | reconciled -->
**last_reconciled:** 2026-12-15
**research_run:** P2 2026-10-19

**Type:** main-story zone (Research deck, sector LOB03; the original Kletka containment)
**Linear?:** yes (with optional rooms)
**Chapter:** M06

## Entry

enemy-tier 1, puzzle-tier 1

From `LOB` via `(LOB, PSY)` with the General Access keycard (north-west doors on Lobby level 1, then stairs down).

## Exit

enemy-tier 1, puzzle-tier 1

To `GUT` via `(PSY, GUT)` through the G.U.T.S. bulkhead after the Live Exam lockdown lifts; to `EXT` by airlock; back to `LOB`. **Point of no return:** none.

## Outgoing edges

enemy-tier 1, puzzle-tier 1

- `(PSY, GUT)` -- story-gate, after the Live Exam fight
- `(GUT, PSY)`, `(PSY, EXT)`, `(EXT, PSY)`, `(PSY, LOB)`

## Entry tips (3 max)

enemy-tier 1, puzzle-tier 1

1. Most doors here only open while you wear the Psychoscope, which you find in this zone.
2. The men's clean-room preparation has a hole in the floor; the women's back entrance is the alternative.
3. The atrium containment units and the Live Exam room are the two things standing between you and the exit.

## Sequential gates

| # | Gate | Sp | Conf. |
|---|---|---|---|
| 1 | From LOB level 1 (north-west doors) with the General Access card; stairs down; unlock the bulkhead | P | H |
| 2 | Security Station, then clean-room preparation (men's: Leverage II, or use the women's back entrance) | P | H |
| 3 | Drop through the hole in the floor; the Psychoscope is on a corpse in the tunnel beneath (the wiki says "left alcove ... foam GLOO wall"; Gamepressure names Janos Jozsef) | P | H |
| 4 | Most Psychotronics doors only open while wearing the Psychoscope | P | M |
| 5 | Atrium: scan two Typhon specimens in containment units to open the exit door toward Live Exam / Material Extraction | P | H |
| 6 | Live Exam room terminal: start the experiment (pointer: Phantom); beating it lifts the lockdown | P | H |
| 7 | Southern passage to the G.U.T.S. door (two turrets if you carry too many Typhon abilities) | P | H |
| 8 | Exit through the G.U.T.S. bulkhead into microgravity | P | M |
| 9 | Optional: Armory (static code 8714 or sparing a volunteer; sources disagree), Director's Office (safe code transmitted), Morgue, Looking Glass | P | M |
| 10 | Late: the Coral "heart" chamber is the southern part of level 2 | L | M |

  _source: P2 research (prey_p2.result.md) 2026-10-19, P2:R3 https://prey.fandom.com/wiki/Psychotronics, P2:R5, P2:R22, P2:R32, P2:R41, P2:R51, P2:R52, P2:R53 · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game_

## Optional branches / shortcuts

- Armory: see `puzzles/psychoscope_calibration_live_exam.md`.

## Common confusions

- The Atrium here is not the Hardware Labs' Atrium; "Security Station" exists in many zones.
- Armory: "8714 static" (GameSpot, Everyeye, GIGA "but you must make a choice to get it") versus "Armory Keycode: Let Aaron Ingram live" (GameSpot's second table). [Contradicted across sources -- see notes]
- The Psychotronics lockdown is lifted only by the Live Exam fight.

> **Cross-system dependency** -- see `dependencies.md` DEP-007.
> **Cross-system dependency** -- see `dependencies.md` DEP-010.
> **Cross-system dependency** -- see `dependencies.md` SEQ-004.

## Sources

- https://prey.fandom.com/wiki/Psychotronics (en) ; https://prey.fandom.com/wiki/Detour (en) ; https://www.gamepressure.com/prey/detour/ze9c11 (en) ; https://www.gamespot.com/articles/all-the-prey-passwords-and-keycodes/1100-6449840/ (en) ; https://www.everyeye.it/notizie/prey-guida-password-combinazioni-codici-dei-terminali-292949.html (it) ; https://www.giga.de/spiele/prey/tipps/prey-fundorte-aller-schluesselkarten-codes-und-passwoerter/ (de)

enemy-tier 3, puzzle-tier 3

- https://prey.fandom.com/wiki/A_Mind_Without_Limits (en)
