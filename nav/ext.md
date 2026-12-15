# Nav -- EXT: Talos I Exterior

enemy-tier 2, puzzle-tier 2

**status:** research-integrated <!-- scaffold | research-integrated | live-observed | reconciled -->
**last_reconciled:** 2026-12-15
**research_run:** P2 2026-10-19

**Type:** hub (outside the station; six rings of solar panels)
**Linear?:** no
**Chapter:** M04, M10-M11, M13 and optional trips; closes late in the main story

## Entry

Reached by an airlock (HWL Machine Shop, PSY, SHB, ARB, PWR) or the Cargo Bay's doors and containers.

## Exit

enemy-tier 2, puzzle-tier 2

Back through any airlock or breach. **Point of no return:** permanent late in the main story (the Exterior becomes inaccessible; quests needing it fail).

Treat the start of Alex's coral-scan mission as your deadline for Exterior errands and collectibles.
  _source: model analysis 2026-12-15, derived from `dependencies.md` PON-003 (safe-deadline convention) and this file's gate list · capture: derived · confidence: low · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game_

## Outgoing edges

- `(EXT, HWL)`, `(EXT, PSY)`, `(EXT, CGB)`, `(EXT, PWR)`, `(EXT, SHB)`, `(EXT, ARB)`, `(EXT, CRQ)` [two hull breaches]

## Entry tips (3 max)

1. Use the nearest airlock or breach sign to place yourself; the station's repeated rectangular tower faces look alike.
2. After the Typhon outbreak the airlocks are locked from outside until opened from the inside once.
3. Radiation builds up beyond the orbiting solar rings and kills the player.

## Sequential gates

| # | Gate | Sp | Conf. |
|---|---|---|---|
| 1 | Reached by an airlock (HWL Machine Shop, PSY, SHB, ARB, PWR) or the Cargo Bay's doors / containers | P | H |
| 2 | After the Typhon outbreak the airlocks are locked from outside until manually opened from the inside | P | M |
| 3 | After the Deep Storage jettison, all airlocks shut down; the Cargo Bay breach is the way back | P | M |
| 4 | Reboot removes the lockdown on the main lift and airlocks | P | M |
| 5 | Radiation builds up beyond the orbiting solar rings and kills the player | P | M |
| 6 | Exterior sites: Cargo Bay / Crew Quarters (two) / Hardware Labs / Power Plant hull breaches, Derelict Shuttle, Orbiting Data Vault A, a Billboard Display Terminal, a satellite for Nightmare transmissions | P | M |
| 7 | The Exterior becomes permanently inaccessible late in the main story; quests needing it fail | L | H |
| 8 | Dr. Igwe's container (code 2312, static) | P | M |

  _source: P2 research (prey_p2.result.md) 2026-10-19, P2:R15 https://prey.fandom.com/wiki/Talos_I_Exterior, P2:R1, P2:R25, P2:R27, P2:R28, P2:R51 · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game_

## Optional branches / shortcuts

- The Exterior can be used to move quickly between areas (Game Informer 2017-04-19: it "can eventually be used to quickly navigate between different areas"; Bethesda tour: players "can fly outside").
- It is the only area from which you can move objects that cannot be contained in your inventory to another area.

## Common confusions

- Zero-g also occurs in G.U.T.S., Deep Storage's Central Repository, and the Psychotronics Kletka.

> **Cross-system dependency** -- see `dependencies.md` DEP-002.
> **Cross-system dependency** -- see `dependencies.md` DEP-008.
> **Cross-system dependency** -- see `dependencies.md` PON-001.
> **Cross-system dependency** -- see `dependencies.md` PON-002.

## Sources

- https://prey.fandom.com/wiki/Talos_I_Exterior (en) ; https://prey.fandom.com/wiki/Talos_I (en) ; https://prey.fandom.com/wiki/This_Side_Up (en) ; https://prey.fandom.com/wiki/Reboot (en) ; https://www.gameinformer.com/games/prey/b/pc/archive/2017/04/19/taking-a-tour-of-the-talos-i-space-station.aspx (en) ; https://bethesda.net/en-NZ/news/prey-guided-tour-of-talos-i (en)
