# Prey -- Mechanics Reference

**status:** research-integrated <!-- scaffold | research-integrated | live-observed | reconciled -->
**last_reconciled:** 2026-12-15
**research_run:** P1 2026-10-19; P2 2026-10-19

Core game-system rules, modes, enemy behavior and cross-zone tracking. Generic-mob combat content (the `enemy` vector) lives here. Named-NPC content lives in `npcs/`. Design note (zipper pass, accepted as design): the "Run-restriction and empathy achievements" section restates achievement rules as game-system rules; `achievements.md` stays the home for each achievement entry, and the two are one source, not two.

## Neuromods and the skill tree

Abilities, costs and exceptions: `items/abilities.md`. Placements: `items/neuromods.md`. Fabrication cost and the "manufacturing DRM expired" failsafe: `items/materials.md`.

## Recycling and fabrication

Materials, machines and plans: `items/materials.md`, `items/fabrication_plans.md`.

## Weapon and suit upgrades

Kits and chipsets: `items/upgrades.md`. Without Gunsmith or Lab Tech a kit upgrades a weapon only to modification level 1 (`items/weapons.md`).

## Hacking, repair and station access

- Each sector's map is downloaded at a Security Station terminal (or a concierge workstation) in that zone; whether a whole-station overview ever exists was not verified. The terminal's "Crew" tab turns any named person, even a corpse, into a map objective. Sources: the Hardware Labs, Arboretum, Crew Quarters, Lobby, Trauma Center, Cargo Bay, Life Support, Power Plant and Deep Storage walkthroughs.
  _source: P2 research (prey_p2.result.md) 2026-10-19, P2:R19, P2:R23, P2:R24, P2:R26, P2:R27, P2:R40, P2:R46, P2:R56 · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_
- Grav Shafts are opened by the Repair skill ("new vertical routes between station levels"). Named instances: HWL Atrium centre; LFS 1F to B2 to PWR; PWR to the reactor; SHB level 3; ARB to Alex's Office and to the Bridge. Hacking costs 1/4/6/8 neuromods for levels I-IV; Gamepressure says to ignore the airlock on the G.U.T.S. Research Level "since you cannot hack it".
  _source: P2 research (prey_p2.result.md) 2026-10-19, P2:R19, P2:R27, P2:R30, P2:R43, P2:R46, P2:R49, P2:R41 · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_

## Combat verbs and enemy behavior

- Turrets attack the player once Morgan has Typhon powers. The threshold is disputed: the wiki says turrets turn hostile above two Typhon powers ("more than two Typhon Neuromods ... regardless of how many Neuromods they actually cost"); a Steam poster says one tier-one power set them off, another poster in the same thread says two are safe; an unread Prima snippet says "two or more". Hacked turrets ignore Morgan regardless. Keeping to two or fewer Typhon powers is the cautious reading.
  _source: P1 research (prey_p1.result.md) 2026-10-19, P1[11] Fandom Neuromod, P1[31] Steam thread 2017-06-17 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression · conflicts: P1[11] versus P1[31] versus an unread Prima snippet_
- The Nightmare (a hunter enemy) is drawn by installing roughly three Typhon abilities, or by spending many neuromods on Typhon powers in a short time (another source says 2-3 powers).
  _source: P1 research (prey_p1.result.md) 2026-10-19, P1[31], P1[11], P1[2] · capture: web_fetch · confidence: high · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_
- Two telepaths in the Crew Quarters control most survivors there. Freeing mind-controlled humans with Mindjack gives "Deprogramming". Mind-controlled humans dying because their heads explode (a Telepath effect) does not break "Do No Harm".
  _source: P1 research (prey_p1.result.md) 2026-10-19, P1[2], P1[3] · capture: web_fetch · confidence: high · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_
- After the Dahl failure, Dahl's Military Operators appear across the station. EMP Charge and the Disruptor are recommended. GLOOing Operator dispensing stations stops new Operators; Military Operator numbers reportedly cap at about 6-7 if left alive at low health.
  _source: P1 research (prey_p1.result.md) 2026-10-19, P1[23], P1[32] · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game_
- Enemy roster named in the wiki: Mimic, Greater Mimic, Phantom (Thermal, Voltaic, Etheric), Poltergeist, Weaver, Cystoid, Technopath, Telepath, Nightmare, Corrupted Operator, Military Operator, mind-controlled humans. A detailed enemy pattern guide was not researched.
  _source: P1 research (prey_p1.result.md) 2026-10-19, P1[11] · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_

## Run-restriction and empathy achievements

- "I and Thou": finish with an empathy score of +4 or more and no "psychopath" flag. +1 each: save Dahl (Incapacitate Dahl), rescue Igwe, save Alex, complete Dahl's Ultimatum, Assist Mikhaila Ilyushin, Mikhaila's Father, Escape Attempt, Gustav Leitner, Help Luther Glass and Danielle Sho, and Mindjack-free 10 mind-controlled humans. Penalties: killing Sarah Elazar, Igwe or Mikhaila sets the psychopath flag (-100); killing Aaron Ingram -1, Alex -2; letting Ingram (PSY), Igwe, Mikhaila (PWR) or Elazar (CGB) die -1 each. Tallied in the epilogue; the ending choice does not matter.
  _source: P1 research (prey_p1.result.md) 2026-10-19, P1[2] · capture: web_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story · missable: yes · achievement: i_and_thou · achievement-hidden: yes · trigger_type: branch_
- "I and It": kill every human yourself, including mind-controlled ones; your stats must confirm each kill. PowerPyx's plan runs it as run 2. Igwe duplication bug in patches 1.00-1.01 (see `sections/m08_m11_deep_storage_cargo.md`).
  _source: P1 research (prey_p1.result.md) 2026-10-19, P1[2], P1[26] · capture: web_fetch · confidence: high · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story · missable: yes · achievement: i_and_it · achievement-hidden: no · trigger_type: branch_
- "No Needles": finish the full game with no neuromod installed: no Human abilities and no Typhon powers. An early exit that skips the credits does not count.
  _source: P1 research (prey_p1.result.md) 2026-10-19, P1[2], P1[26] · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none · achievement: no_needles · achievement-hidden: no · trigger_type: mastery_
- "Do No Harm": finish without killing any human. Mind-controlled humans whose heads explode on their own do not count. A human kill ends the attempt unless you reload a save.
  _source: P1 research (prey_p1.result.md) 2026-10-19, P1[1], P1[2] · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none · achievement: do_no_harm · achievement-hidden: no · trigger_type: branch_
- "Split Affinity": two full runs, one Typhon-powers-only and one Human-abilities-only. Reloading the same ending does not count, and an early exit that skips the credits does not count as a full run. The Steam description was not seen. Difficulty does not affect achievements.
  _source: P1 research (prey_p1.result.md) 2026-10-19, P1[2] · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none · achievement: split_affinity · achievement-hidden: no · trigger_type: branch_

## Difficulty, Survival mode and New Game Plus

- Story Mode, Survival Mode and New Game Plus were added in patch 1.06 (2018-06-11, free update). Survival adds weapon jamming; weapon degradation and suit damage options change what Repair I does. Oxygen and bleeding hazards appear only in an unread search snippet. NG+ carry-over rules and Survival details were not researched. Difficulty does not affect achievements.
  _source: P1 research (prey_p1.result.md) 2026-10-19, P1[12] Steam news, P1[20], P1[11], P1[2] · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_

## Save behavior and patch awareness

- No fixed, location-bound save points were found in any source. The sources describe player-initiated manual saves (three save slots on console per Twinfinite; PC slot count not verified), a quick save, and an autosave whose trigger points were not found. Source-advised manual save moments: just before opening the Cargo Bay B door at the Loading Area; before any timed rescue; and "keep saves outside of major areas so that you can reload". Pre-release posters said streams showed saving anywhere. Steam Cloud syncs saves and key bindings.
  _source: P2 research (prey_p2.result.md) 2026-10-19, P2:R60 https://twinfinite.net/guides/prey-how-to-save/, P2:R26, P2:R56, P2:R62, P2:R61 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_
- Launch PC builds had save-corruption and crash-between-areas reports that a 2017-05-12 patch addressed. PCGamingWiki's save-repair recipe names `lifesupport.level` as Life Support's on-disk file.
  _source: P2 research (prey_p2.result.md) 2026-10-19, P2:R36 https://en.wikipedia.org/wiki/Prey_(2017_video_game), P2:R62 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_

> **Cross-system dependency** -- see `dependencies.md` DEP-007.
> **Cross-system dependency** -- see `dependencies.md` DEP-008.
> **Cross-system dependency** -- see `dependencies.md` PON-004.

## Sources

- P1[1] https://steamcommunity.com/stats/480490/achievements ; P1[2] https://www.powerpyx.com/prey-trophy-guide-roadmap/ ; P1[3] https://prey.fandom.com/wiki/Talos_I ; P1[11] https://prey.fandom.com/wiki/Neuromod ; P1[12] https://steamstore-a.akamaihd.net/news/externalpost/steam_community_announcements/2431262152948250184 ; P1[20] https://prey.fandom.com/wiki/Prey_(2017) ; P1[23] https://prey.fandom.com/wiki/The_Keys_to_the_Kingdom ; P1[26] https://vgtimes.ru/games/prey/achievements-and-trophies/gog/ ; P1[31] https://steamcommunity.com/app/480490/discussions/0/2333276539602346364 ; P1[32] https://www.reddit.com/r/prey/comments/1jmf4rj/using_the_attract_nightmare_audio_log_when/
- P2:R19 https://prey.fandom.com/wiki/Through_a_Glass_Darkly ; P2:R23 https://prey.fandom.com/wiki/Gathering_Echoes ; P2:R24 https://prey.fandom.com/wiki/Restore_From_Backup ; P2:R26 https://prey.fandom.com/wiki/Shipping_and_Receiving ; P2:R27 https://prey.fandom.com/wiki/Reboot ; P2:R30 https://prey.fandom.com/wiki/The_Repo_Man ; P2:R40 https://primagames.com/eguides/prey-eguide/walkthrough-story-objectives/detour ; P2:R41 https://www.gamepressure.com/prey/detour/ze9c11 ; P2:R43 https://www.gamepressure.com/prey/exploration/z29bdc ; P2:R46 https://samurai-gamers.com/prey/power-plant-prey/ ; P2:R49 https://samurai-gamers.com/prey/life-support-all-weapons-items-enemies-and-secrets-prey/ ; P2:R56 https://www.trueachievements.com/a233750/missing-persons-achievement ; P2:R61 https://steamcommunity.com/app/480490/discussions/0/135513549090812371 ; P2:R62 https://www.pcgamingwiki.com/wiki/Prey_(2017)
