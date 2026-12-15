# Sections -- M12: the reactor reset (LFS, PWR) and The Keys to the Kingdom continued

**status:** research-integrated <!-- scaffold | research-integrated | live-observed | reconciled -->
**last_reconciled:** 2026-12-15
**research_run:** P1 2026-10-19; P2 2026-10-19

Morgan resets the reactor to lift Alex's lockdown, then climbs back out. Gate lists: `nav/lfs.md`, `nav/pwr.md`. Gas-room puzzle: `puzzles/power_plant_gas_room.md`.
  _source: aggregated from the claims on this page · capture: derived · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game_

- Entering Life Support auto-starts "Reboot", which takes priority. Resetting the reactor removes the station blockade Alex issued (the lockdown on the main lift and airlocks).
  _source: P1 research (prey_p1.result.md) 2026-10-19, P1[23]; P2 research P2:R27 Fandom Reboot, P2:R28 · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game_ [Single source -- verify · class:community-wiki]
- Leaving the reactor room: the lower northern stairway is destroyed. Either (a) repair the fuse box in the northwest corner to restore the Grav Shaft, or (b) climb the balconies above the reactor, cross a footbridge west, and jump up fans and ledges with the Artax Propulsion System to the intact upper northern stairway. Enemies include two Technopaths; 4 turrets are in storage if it was unlocked earlier.
  _source: P1 research (prey_p1.result.md) 2026-10-19, P1[23], P1[16] · capture: web_fetch · confidence: high · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game_
- Mikhaila Ilyushin: office near the Power Plant elevators, past the coolant room (Coolant Monitoring Station, B2). "Assist Mikhaila Ilyushin" has a 2-hour in-game limit and gives "A Friend in Need". Latest safe beat: within two in-game hours of the Power Plant visit.
  _source: P1 research (prey_p1.result.md) 2026-10-19, P1[2], P1[26]; P2 research P2:R27, P2:R46 · capture: web_fetch · confidence: high · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game · missable: yes · achievement: a_friend_in_need · achievement-hidden: yes · trigger_type: discovery · entity: mikhaila_ilyushin · entity-status: friendly_
  > see npcs/mikhaila_ilyushin.md for full summary
- Return route: level -1, then the Life Support passageway, then the Talos I Lobby beside the level-1 Security Station. In the main lift, disarm the active Recycler Charge, then ride to the Arboretum. Alex sends the Grav Shaft code for his office. A Life Support stairway to the Lobby exists from the first visit.
  _source: P1 research (prey_p1.result.md) 2026-10-19, P1[23], P1[16]; P2 research P2:R27, P2:R28, P2:R49 · capture: web_fetch · confidence: high · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game_
- Known bug: the Phantom Kirk Remmer sometimes fails to spawn in the Life Support Escape Pods. Fix: move `lifesupport.level` out of a manual save folder so the level resets, kill and loot him, then restore the file.
  _source: P1 research (prey_p1.result.md) 2026-10-19, P1[9] PCGamingWiki; P2 research P2:R62 · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game_ [Single source -- verify · class:community-wiki]

> **Cross-system dependency** -- see `dependencies.md` DEP-002.
> **Cross-system dependency** -- see `dependencies.md` DEP-006.
> **Cross-system dependency** -- see `dependencies.md` PON-006.

## Sources

- P1[9] https://www.pcgamingwiki.com/wiki/Prey_(2017) ; P1[2] https://www.powerpyx.com/prey-trophy-guide-roadmap/ ; P1[16] https://www.gamepressure.com/prey/the-keys-to-the-kingdom/z49c6b ; P1[23] https://prey.fandom.com/wiki/The_Keys_to_the_Kingdom ; P1[26] https://vgtimes.ru/games/prey/achievements-and-trophies/gog/
- P2:R27 https://prey.fandom.com/wiki/Reboot ; P2:R28 https://prey.fandom.com/wiki/The_Keys_to_the_Kingdom ; P2:R46 https://samurai-gamers.com/prey/power-plant-prey/ ; P2:R49 https://samurai-gamers.com/prey/life-support-all-weapons-items-enemies-and-secrets-prey/ ; P2:R62 https://www.pcgamingwiki.com/wiki/Prey_(2017)
