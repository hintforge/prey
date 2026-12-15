# Prey -- Architecture

**status:** research-integrated <!-- scaffold | research-integrated | live-observed | reconciled -->
**last_reconciled:** 2026-12-15
**research_run:** P1 2026-10-19; P2 2026-10-19

Cross-zone structural primitives. The persona reads this file for all cross-zone reasoning -- lookahead warnings (Rule 2), backtrack queries (Rule 3), reachability checks (Rule 4), locks-and-keys notifications (Rule 5). Per-zone gate lists live in `nav/<zone>.md` and reference this file's graph by edge ID. Drift between this file and per-zone files is a bug; run a consistency pass after each ingestion.

## Hintforge manifest

<!-- Read by the reader at session start (see docs/corpus-format.md §3). Bump corpus-core-version only when a change to docs/corpus-format.md would break an older reader; see the Versioning subsection in that doc. game-version-* fields describe the game build the corpus was authored against (player-supplied at setup; required as of v3); they are orthogonal to corpus-core-version (which is the schema axis). -->

```
corpus-core-version: 6
game-version: "latest"
game-version-platform: "PC / Steam"
game-version-as-of: 2026-10-19
vector-extensions: puzzles, npcs, endings
```

## Vector extensions

- `puzzles/` -- discrete puzzle files with hint ladders, indexed by `puzzles/index.md`
- `npcs/` -- named individual NPCs (any `entity-status`: hostile, friendly, convertible, party, neutral), indexed by `npcs/index.md`. Generic-mob combat content continues to route via the `enemy` vector to `mechanics.md` (no folder needed for that).
- `endings/` -- multiple-endings files indexed by `endings/index.md`

## Patch and version

- The last numbered Steam patch announced is 1.10 ("Rogue Moon", 2018-09-04, mostly Mooncrash). The last base-game-relevant numbered patch is 1.06 (2018-06-11), which added Story Mode, Survival Mode and New Game Plus. A later update on 2020-07-23 removed Denuvo DRM from the Steam version; its version number was not found.
  _source: P1 research (prey_p1.result.md) 2026-10-19, refs P1[12] Steam news, P1[9] PCGamingWiki · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_
- P2 found no numbered patch string; SteamDB lists the last content build as 2020-07-23 (the Denuvo-removal update) and the speedrun community keeps a "Fixing the Downpatch" guide (title only, not read), which suggests a later build differs from an earlier one in ways runners care about.
  _source: P2 research (prey_p2.result.md) 2026-10-19, refs P2:R63 https://steamdb.info/app/480490/patchnotes/, P2:R65 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_

## Zone Graph

**Game-type label:** hub-and-spoke-with-dungeons (not open-world-explorative-only). The wiki says "Prey is not an open-world game but it features open-level gameplay similar to Arkane's Dishonored"; each sector is its own loaded level, joined by three hubs (the main lift, the G.U.T.S. zero-g tunnel, the Exterior via airlocks). Model analysis 2026-10-19 from P1[3][20].
  _source: P1 research (prey_p1.result.md) 2026-10-19, refs P1[20] https://prey.fandom.com/wiki/Prey_(2017), P1[3] https://prey.fandom.com/wiki/Talos_I · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_

**Localization-mechanism class:** hybrid (confirmed). Each sector's map is downloaded at a Security Station or concierge workstation; guides also navigate by landmarks. See `nav/localization.md` (P2).
  _source: P1 research (prey_p1.result.md) 2026-10-19, refs P1[22] https://prey.fandom.com/wiki/Gathering_Echoes, P1[35] https://powerpyx.com/prey-all-missing-persons-locations-employees · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_

**Entry node:** NMD (the game opens at APT, which hands over to NMD; see below).
**Hub nodes:** LOB (Research hub), ARB (Executive hub), LFS (Engineering hub), GUT (zero-g tunnel), LIFT (the main lift), EXT (Exterior).
**Source-language set:** English (developer Arkane Austin, USA); Russian, German, French as likely top player-region languages. The ranking is a hypothesis: no player-share data was found. All three have full audio and subtitle localizations.
  _source: P1 research (prey_p1.result.md) 2026-10-19, refs P1[20], P1[9] https://www.pcgamingwiki.com/wiki/Prey_(2017) · capture: web_fetch · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_

**Zone ids.** Canonical ids used across this corpus are the P2 set. Aliases used by P1: NEU = NMD, CRW = CRQ, LIF = LFS, CGO = CGB. APT (the opening area) is a pseudo-zone at the start of the game.

**Nodes:**

| zone-id | Canonical name | Section / sector code | Notes |
|---|---|---|---|
| APT | Morgan's apartment / TranStar test center | opening area | Opening area |
| NMD | Neuromod Division | Research, LOB02 | Simulation Labs, Volunteer Quarters, Fabrication, Halden Graves' office. No lift, G.U.T.S. or airlock access. |
| LOB | Talos I Lobby | Research hub, LOB000 | Main lift stop; Trauma Center; Morgan's office on level 3; TranStar Exhibition |
| SHB | Shuttle Bay | Research, LOB01 | Airlock; G.U.T.S. stop; a docked command shuttle |
| PSY | Psychotronics | Research, LOB03 | Airlock; G.U.T.S. stop; the original Kletka containment |
| HWL | Hardware Labs | Research, LOB04 | Airlock in the Machine Shop; Blackbox Lab; Calvino's Workshop; Ballistics Lab |
| GUT | G.U.T.S. | Transverse, zero-g | Joins CGB, SHB, PSY and ARB; contains the Magnetosphere |
| ARB | Arboretum | Executive hub, ARB000 | Main lift stop; G.U.T.S. stop; airlock; Alex Yu's Office |
| CRQ | Crew Quarters | Executive, ARB01 | Reached only via ARB |
| DST | Deep Storage | Executive, ARB02 | Reached only via ARB; voice-locked door |
| BRG | Talos I Bridge | Executive, ARB03 | Reached only via ARB |
| LFS | Life Support | Engineering hub, LIF000 | Main lift stop; escape pods |
| CGB | Cargo Bay | Engineering, LIF01 | Exterior loading doors; G.U.T.S. stop; Cargo Bay B; G.U.T.S. Loading Bay |
| PWR | Power Plant | Engineering, LIF02 | Airlock; reactor |
| EXT | Talos I Exterior | Exterior | Six solar-panel rings; five airlocks plus the Cargo Bay doors |
| LIFT | Main lift | Connector hub | One stop per section: LOB, ARB, LFS |

  _source: P1 research (prey_p1.result.md) 2026-10-19, refs P1[3] https://prey.fandom.com/wiki/Talos_I (sector codes come only from this page) · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_

**Edges:**

| From | To | Type | Direction | Condition | Point of no return | Notes |
|---|---|---|---|---|---|---|
| APT | NMD | story-gate | APT to NMD | The opening area ends at a locked door (keycard on Bellamy's desk or the air-duct panel above the tape drive) | -- | Opening only |
| NMD | LOB | story-gate | bidirectional after Break Out | Complete Break Out | -- | NMD is revisitable ("Makeup Exam" needs the Simulation Lab) |
| ARB | LOB | optional | bidirectional | The Arboretum "Lobby Access" corridor / lift link | -- | Single Samurai Gamers source |
| LFS | LOB | optional | bidirectional | Life Support stairway to the Lobby; exists from the first visit and is used after the reactor reset | -- | |
| EXT | CRQ | conditional | EXT to CRQ | Two hull breaches (Executive Suites and Habitation Pods) open to the Exterior after the Deep Storage data-vault jettison | -- | |
| LOB | LIFT | hub-spoke | bidirectional | Lift is broken at Detour; later a Recycler Charge planted in the lift must be disarmed | -- | |
| LIFT | ARB | hub-spoke | bidirectional | Same lift state | -- | |
| LIFT | LFS | hub-spoke | bidirectional | Lockdown ("station blockade issued by Alex") lifted by the reactor reset | -- | |
| LOB | HWL | hub-spoke | bidirectional | "Passage to the Hardware Labs" from the Lobby; the exact door or card is not stated | -- | key unknown |
| LOB | PSY | story-gate | bidirectional | General Access keycard (Speak With January) | -- | |
| LOB | SHB | story-gate | bidirectional | General Access keycard | -- | |
| PSY | GUT | story-gate | bidirectional | Kill the Live Exam Phantom to lift the lockdown; exit through the G.U.T.S. bulkhead. A turret in the tunnel fires if Morgan has too many Typhon powers | -- | |
| GUT | ARB | story-gate | bidirectional | Maintenance Tunnel keycard from the floating corpse in the Magnetosphere generator; the door needs Hacking II or GLOO on the spinning fan | -- | |
| GUT | CGB | hub-spoke | bidirectional | Via the G.U.T.S. Loading Bay | -- | |
| GUT | SHB | hub-spoke | bidirectional | -- | -- | |
| ARB | CRQ | story-gate | bidirectional | Crew Quarters keycard from a corpse near the Deep Storage bulkhead | -- | |
| ARB | DST | story-gate | bidirectional until lock-in | Voice lock: 100% of Danielle Sho's voice samples | -- | |
| ARB | BRG | story-gate | bidirectional | Late game; the exact gate was not recovered | -- | key unknown |
| DST | EXT | one-way | DST to EXT | This Side Up opens with Morgan floating in space after escaping Deep Storage | chapter-bound | |
| EXT | CGB | story-gate | EXT to CGB | Dock container 2312 at the exterior docking terminal, then pass through the container | -- | |
| CGB | LFS | story-gate | bidirectional | Cargo Bay B door, unlocked during Shipping and Receiving; clear the Typhon | -- | |
| LFS | PWR | hub-spoke | bidirectional | Reactor reset. The lower northern stairway is destroyed; leave via the fuse box and Grav Shaft, or climb the balconies | -- | |
| ARB / SHB / PSY / HWL / PWR | EXT | conditional | bidirectional | Airlocks are sealed after the outbreak; each must be opened manually from inside once, after which it can be re-entered from outside in any order | -- | |
| CGB | EXT | conditional | bidirectional | Cargo Bay loading doors | -- | |
| ARB | ARB (Alex's Office) | conditional | bidirectional | Gated; see the Locks and Keys table | -- | |
| (station-wide) | free roam | conditional | -- | Advancing to the finale cancels most unfinished side missions. Where free roam ends is contested; treat the earlier point as the safe deadline | permanent | [Contradicted across sources -- see notes] |

  _source: P1 research (prey_p1.result.md) 2026-10-19, refs P1[3][5][16][17][21][22][23] (Fandom and Gamepressure pages, URLs in `sections/` files) · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_

| From | To | Type | Direction | Condition | Point of no return | Notes |
|---|---|---|---|---|---|---|
| any | game end (escape pod) | one-way | -- | Alex's escape pod, used before finishing the mission | permanent | Ends the game without credits and does not count as a full run |
| ARB / BRG | endings | one-way | -- | A one-way choice between the two endings | point-of-divergence | |

  _source: P1 research (prey_p1.result.md) 2026-10-19, P1[2], P1[4], P1[16], P1[26] · capture: web_fetch · confidence: high · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story_

Edge-naming note: per-zone files write the main-lift routes as direct pairs, `(LOB, ARB)` and `(LOB, LFS)`; in this table they run through the LIFT hub (LOB-LIFT, LIFT-ARB, LIFT-LFS). Edges marked bidirectional cover both directions of a pair named in a zone file (for example `(PSY, EXT)` and `(EXT, PSY)` are the airlock row).

Notes on the contradicted free-roam edge: PowerPyx ([2]) says free roam ends at Before I Give You The Key; another PowerPyx page ([35]) says it ends after The Repo Man begins. Both are kept; logged in `limitations.md`.
  _source: P1 research (prey_p1.result.md) 2026-10-19, P1[2], P1[35] · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game · conflicts: P1[2] versus P1[35]_

**Edge types:**
- `story-gate` -- passing this edge advances the story; usually one-way at time of passing
- `one-way` -- direction is permanently fixed
- `optional` -- player's choice; access is permanent
- `hub-spoke` -- connection between hub node and a dungeon/zone; usually bidirectional
- `fast-travel` -- fast-travel network edge (none in this game)
- `conditional` -- access depends on a flag (item, story progress, NG+)

**Point-of-no-return subtypes:**
- `permanent` -- passing locks out the source zone forever
- `chapter-bound` -- access ends at chapter transition, may resume later
- `missable-trigger` -- passing locks out a missable item or quest in another zone
- `point-of-divergence` -- choice gate; alternative branch becomes unreachable

## Chapter ↔ Zone Mapping

Main missions in order (Samurai Gamers lists 17, Gamepressure 16, the wiki category 20 because it counts some sub-objectives). The `tier` column gives each row's tier.

| Mission | Canonical name / aliases | Zones | Mapping basis | tier |
|---|---|---|---|---|
| M01 | First Day on the Job | opening area | Fandom First_Day_on_the_Job page | none |
| M02 | Break Out (contains "Everything You Know is About to Change") | opening area, NMD, LOB | wiki | none |
| M03 | An Office with a View | LOB | Fandom An_Office_with_a_View page | progression |
| M04 | Through a Glass Darkly | LOB, HWL, EXT | forum corroborated by PowerPyx | progression |
| M05 | Speak With January (+ General Access Key, Get the Neuromod) | LOB | wiki | progression |
| M06 | Detour | LOB, PSY, GUT, ARB | wiki | progression |
| M07 | Deep Storage (quest) / Gathering Echoes | ARB, CRQ, LOB (optional Trauma Center voice sample), DST door | wiki | progression |
| M08 | Restore From Backup | DST | wiki, Gamepressure | progression |
| M09 | The Keys to the Kingdom (stays open across M10-M13) | DST, CGB, LFS, PWR, LOB, LIFT, ARB, SHB | wiki, Gamepressure | late-game |
| M10 | This Side Up | DST, EXT, CGB | Gamepressure, PowerPyx | progression |
| M11 | Shipping and Receiving | CGB, EXT | Gamepressure | progression |
| M12 | Reboot | LFS, PWR | wiki | late-game |
| M13 | Before I Give You The Key | ARB, EXT | Gamepressure | late-game |
| M14 | The Repo Man | SHB | wiki, PowerPyx | late-game |
| M15 | Incapacitate Dahl | NMD (Dahl's surgery and Igwe's surgery) | PowerPyx plus the NMD wiki page | story |
| M16 | A Mind Without Limits (Nullwave ending; one source typo "Without Limbs") | PSY (Coral heart chamber, level 2), BRG (Command Deck transmitter console), ARB | Fandom A_Mind_Without_Limits page; the Exterior closes when the Apex arrives | story |
| M17 | Perdition (self-destruct ending) | ARB (Alex's bunker), BRG (Captain's desk console), PWR (Reactor Console, level -5) | Fandom Perdition page | story |

  _source: P1 research (prey_p1.result.md) 2026-10-19, refs P1[4] https://samurai-gamers.com/prey/main-walkthrough-directory/, P1[6], P1[19] https://prey.fandom.com/wiki/Category:Prey_(2017)_Main_Quests · capture: web_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story_

## Optional Content

| Name | Unlock condition | Access window | Parent zone | Recommended mission | Failure mode |
|---|---|---|---|---|---|
| Stolen Neuromods (4 neuromods; Huntress Boltcaster in Kelly Randolph's back office) | Security Office below the Staff Lounge | -- | LOB | M03-M05 | always-available |
| The Corpse Vanishes (Dr. Bellamy's body) | Read Gravilovic's e-mails in NMD; Bellamy's workstation auto-scans Lift Field II | -- | LOB (Trauma Center), PSY | M06 | always-available |
| Do No Harm side quest (Mathias Kohl's safe: 3 neuromods) | Answer Kohl's behavioural test correctly | -- | LOB (Trauma Center) | M03+ | always-available |
| Talos Smuggling Ring (6 dead drops) | Lily Morris's TranScribe in the Arboretum lobby | Until free roam ends | ARB, CRQ, LOB x2, HWL, CGB | M13 | missable (if free roam closes first) |
| The Blackbox Project (Q-Beam and Q-Beam Cell plans) | Josh Dalton's keycard on his corpse in the G.U.T.S. Cargo Tunnel | -- | HWL, GUT | M06+ | always-available |
| The Cook's Request (freezer, Abigail Foy) | Kill the Cafeteria Telepath; repair the regulator (Repair I, or take one from the Arboretum greenhouse) | -- | CRQ | M07 | always-available |
| Gardening Tips (Superfruit; Dr. Howard's Growth Formula) | Julien Howard's corpse near Alex Yu's Office | -- | ARB | M07+ | always-available |
| Mixed Signals / Typhon Nightmare ("Satellite Signal: Attract Nightmare") | Nightmare spawns after 2-3 Typhon powers; kill it, wait about 5-10 minutes for January's call, repair the HWL console (Repair III, 8 spare parts), install the chip on the satellite | -- | HWL, EXT | mid-game | always-available (needs Typhon powers) |
| Rescue Dr. Igwe / Adrift | Dock container 2312 | 7 minutes ("you need about half that") | EXT, CGB | M10 | missable |
| Cargo Bay Defenses (3 turrets) | -- | Before the Cargo Bay B fight | CGB | M11 | missable |
| Assist Mikhaila Ilyushin | Office near the Power Plant elevators, past the coolant room | 2-hour in-game limit | PWR | M12 | missable |
| Whistleblower / Mikhaila's Father | Choose "Transfer Audio File", not delete | -- | CGB (container 3232), DST (Hacking IV) | M11-M13 | missable (deleting the file locks it) |
| Gustav Leitner (connectome) | Igwe rescued; Igwe calls during M13; play the "Leitner Music Sample" near the marked wall picture | Starts M13 | CRQ (Igwe's room 104) | M13 | missable (needs Igwe alive) |
| Escape Attempt (Emmanuella DeSilva, Frank Jones) | Track them at a security station so they spawn in the Shuttle Bay | Once done, both are gone for good | SHB | late | missable (affects Missing Persons) |
| Makeup Exam tests A-C | Reset the tests at the guard computer; Kinetic Blast, Mimic Matter, Remote Manipulation | -- | NMD (Simulation Lab) | post-M06 | always-available (needs Typhon powers) |
| Treasure Hunt | Treasure Map on Emma Beatty's body (Fitness Center) | -- | CRQ and others | M07 | always-available; contents not researched [unlock-chain incomplete -- container/tier unknown] |
| The Golden Gun (Artemis golden pistol) | Jada Marks' cabin 102 safe | -- | CRQ | -- | unknown [unlock-chain incomplete -- container/tier unknown] |
| New Game Plus | Finish the game | -- | -- | -- | NG+-only (added in 1.06; details unread) |

  _source: P1 research (prey_p1.result.md) 2026-10-19, refs P1[2] https://www.powerpyx.com/prey-trophy-guide-roadmap/, P1[13] https://www.dtgre.com/2017/05/prey-2017-smugglers-ring-dead-drop.html, P1[17] https://www.gamepressure.com/prey/this-side-up/z59c6c, P1[24] https://samurai-gamers.com/prey/side-missions-directory/, P1[27] https://www.gamepressure.com/prey/neuromods/z39bec · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: easter-egg · spoiler: progression_

| Name | Unlock condition | Access window | Parent zone | Recommended mission | Failure mode |
|---|---|---|---|---|---|
| Who is December? | Alex's Office safe, escape-pod balcony bridge | -- | ARB | any | always-available |

  _source: P1 research (prey_p1.result.md) 2026-10-19, P1[20], P1[23]; P2 research (prey_p2.result.md) 2026-10-19 · capture: web_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story_

## DLC list

- Prey: Mooncrash -- out of P1 scope; covered in a later phase.
- Prey: Typhon Hunter -- out of P1 scope; covered in a later phase.
- TranStar VR -- out of P1 scope; covered in a later phase.
- Cosmonaut Shotgun Pack -- out of P1 scope; covered in a later phase. A pre-order cosmetic weapon pack; on GOG it is built into the base game.
  _source: P1 research (prey_p1.result.md) 2026-10-19, refs P1[9] https://www.pcgamingwiki.com/wiki/Prey_(2017) · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_

## Support Topology

### Save stations

No fixed, location-bound save points were found in any source read. The sources describe player-initiated manual saves, a quick save and an autosave whose trigger points were not found. The per-zone nav files therefore name no save point (the generic "name the first save point" rule in `nav/index.md` does not apply to this game; say so rather than invent one). Source-advised manual saves: just before opening the Cargo Bay B door at the Loading Area (CGB). [location inventory incomplete] for other recommended save moments.
  _source: P2 research (prey_p2.result.md) 2026-10-19, P2:R60 https://twinfinite.net/guides/prey-how-to-save/, P2:R26 https://prey.fandom.com/wiki/Shipping_and_Receiving, P2:R56, P2:R61, P2:R62 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_

### Fast-travel network

None -- no fast-travel in this game. The Fandom Talos I page itself calls the three inter-deck routes (main lift, G.U.T.S., EVA) "three fast travel methods"; those are movement systems, not a node-unlock network, and are listed under Hub access.
  _source: P2 research (prey_p2.result.md) 2026-10-19, P2:R1 https://prey.fandom.com/wiki/Talos_I, P2:R39, P2:R43 · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_

### Hub access

| Hub | How the player returns | Unlock / condition | Sp | Conf. |
|---|---|---|---|---|
| LOB (Research hub) | Main lift (centre of the Lobby); also direct doors to NMD, HWL, PSY, SHB | The main lift is broken at first; the wiki says rebooting the reactor removes Alex's lockdown on the main lift and airlocks; Gamepressure says it can be repaired after reaching it from the Arboretum. General Access card needed for the PSY and SHB doors | P | H |
| ARB (Executive hub) | Main lift stop; G.U.T.S. (Cargo Tunnel end); airlock; Grav Shafts to Alex's Office and the Bridge | G.U.T.S. route open from PSY; lift after the reactor reset | P | H |
| LFS (Engineering hub) | Main lift stop ("Main Lift Access", 2F); stairway to the Lobby; door from the Cargo Bay's G.U.T.S. Loading Bay | Entered from CGB early; lift or stairs to the Lobby after the reactor reset | P | H |
| GUT | Four stops: PSY, SHB, ARB, CGB | PSY end open after the Live Exam fight; ARB end via keycard door; later reopened from CGB | P | H |
| EVA / Exterior | Five airlocks (HWL, PSY, SHB, ARB, PWR) and the Cargo Bay breach | Outbreak lockdown shuts them; Deep Storage jettison locks them again; the reactor reset lifts it | P | H |

  _source: P2 research (prey_p2.result.md) 2026-10-19, P2:R1, P2:R2, P2:R5, P2:R15, P2:R20, P2:R22, P2:R25, P2:R26, P2:R27, P2:R28, P2:R39, P2:R41, P2:R49 · capture: web_fetch · confidence: high · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_

- Shortcuts the sources name: the Lobby to Arboretum "Lobby Access" corridor; the Life Support stairway to the Lobby; the Exterior as a quick route between areas (Game Informer and Bethesda, 2017-04-19); Grav Shafts inside zones, opened by the Repair skill (HWL Atrium centre; LFS 1F to B2 to PWR; PWR to the reactor; SHB level 3; ARB to Alex's Office and the Bridge). Neuromod Division, Crew Quarters, Deep Storage and Bridge have no inter-deck method of their own and are reached only through their hub.
  _source: P2 research (prey_p2.result.md) 2026-10-19, P2:R1, P2:R19, P2:R27, P2:R30, P2:R37, P2:R38, P2:R43, P2:R46, P2:R47, P2:R49 · capture: web_fetch · confidence: high · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_

## Locks and Keys

Codes: eleven are static (0451, 0526, 1129, 0913, 7324, 9954, 8714, 0523, 2312, 3845, 5150; see `puzzles/static_keycodes.md`); everything else is randomized per playthrough per GameSpot, so a value printed by a single walkthrough may differ for a reader. "Vis" = lock visible before the key is available (y, n = not stated). "key: unknown" rows record a real gap, not a blank.

| # | Lock (zone: description) | Key / unlock condition | Key source zone | Vis | Notes | Sp | Conf. |
|---|---|---|---|---|---|---|---|
| L1 | NMD: locked door out of the decontamination / Simulation offices | Simulation Lab keycard on Dr. Bellamy's desk, or the air-duct panel above the tape drive | NMD | y | sources describe the room it opens slightly differently | P | H |
| L2 | LOB 3F: Morgan's Office door | code 0451 (static); January also supplies it; or Jason Chang's computer email | LOB | y | | P | H |
| L3 | LOB 3F: Teleconferencing Room | Teleconferencing keycard on Morgan's desk (under the PC screen) | LOB | n | | P | H |
| L4 | LOB: Trauma Center door | Trauma Center keycard (location disputed: counter behind the illuminated TranStar sign, bar by the turret, Bellamy's old office, Goodwin's office, or the counter behind the main elevator) | LOB | n | [Contradicted across sources -- see notes] | P | M |
| L5 | LOB: Trauma Center, Hendrik DeVries' office | Keycard from DeVries' corpse (Arboretum Foyer, after the Technopath); safe 7324 (static) | ARB | n | | P | H |
| L6 | LOB: Security Office door | Shoot the override button through the booth window (Huntress Boltcaster), or the Security Office keycard in IT Security (Steve Folson's office) | LOB | y | Samurai calls it the "Lobby Security Station keycard" | P | H |
| L7 | LOB 2F: IT Security door | code 0913 (static) at the mezzanine keypad; or break the glass from Maintenance Access (3F) | LOB | y | | P | H |
| L8 | LOB: Holding Room | code 1129 (static), note on Sarah Elazar's desk lamp | LOB | y | | P | H |
| L9 | LOB: Security safe | code 0526 (static) | LOB | y | | P | H |
| L10 | LOB: Staff Lounge (damaged door) | no key: break Morgan's window, drop to the 2F balcony | LOB | y | | P | M |
| L11 | LOB 1F NW doors to PSY; LOB 1F south to SHB | General Access keycard, dropped on Morgan's desk by January | LOB | n | quest "General Access Key" | P | H |
| L12 | LOB: main elevator (centre) | Reactor Reboot (lockdown removal) or repair from the Arboretum side | PWR / ARB | y | sources differ on the mechanism [Contradicted across sources -- see notes] | P | M |
| L13 | NMD: Volunteer Quarters door | random keycode (email "Volunteer Attitude", Bianca Goodwin's PC, Lobby) | LOB | n | | P | H |
| L14 | HWL: Atrium door | Employee Entrance keycard on Sean Larsen's body in the Demonstration Theater; or the crawlspace; or climb | HWL | y | | P | H |
| L15 | HWL: Ballistics Lab | Ballistics Lab keycard, Aime Schmidt's body | HWL | y | | P | H |
| L16 | HWL: Dr. Calvino's workshop | Workshop keycard on Calvino's body outside the Machine Shop airlock | EXT | y | the Crew-roster waypoint locates the body | P | M |
| L17 | HWL 2F: Director Thorstein's office | passcode from a second computer (one walkthrough prints 1951) | HWL | n | may vary per playthrough [Contradicted across sources -- see notes] | P | M |
| L18 | HWL: Thorstein's safe | code 9954 (static; periodic-table clue) | HWL | y | | P | H |
| L19 | HWL: Machine Shop supply closet | random keycode (email "If You Need Supplies"; also Calvino's "First Thing Tomorrow" recording) | HWL / EXT | n | | P | H |
| L20 | HWL: Beams and Waves Lab | repair the breach failsafe panel outside the Machine Shop airlock | EXT | y | optional lab | P | M |
| L21 | PSY: doors across the division | wear the Psychoscope | PSY (corpse in the tunnel under the clean room) | y | gear-keyed | P | H |
| L22 | PSY: Armory | code 8714 (static) OR spare the volunteer Aaron Ingram | PSY | n | sources disagree [Contradicted across sources -- see notes] | P | M |
| L23 | PSY: Director's Looking Glass / office | Director's Office keycard, Hans Kelstrup's corpse | PSY | n | | P | M |
| L24 | PSY: Morgue areas | Morgue keycard from the crash cart | PSY | n | | P | M |
| L25 | PSY: lockdown on the way to G.U.T.S. | beat the Live Exam fight (pointer: Phantom) | PSY | y | no item | P | H |
| L26 | GUT: Maintenance Tunnel door (transitional level) | Hacking II, or GLOO the spinning fan | n/a | y | ability-keyed | P | M |
| L27 | GUT: Maintenance Tunnel to the Arboretum bulkhead scanner | Maintenance Tunnel keycard from Anders Kline's corpse in the Magnetosphere | GUT | y | the corpse is timed against a plasma blast | P | H |
| L28 | GUT: Magnetosphere restroom safe | random code under the toilet paper roll | GUT | n | | P | H |
| L29 | ARB: Deep Storage bulkhead | Danielle Sho's voice samples to 100% | CRQ (mainly) | y | quest "Gathering Echoes" | P | H |
| L30 | ARB: Crew Quarters access | Crew Quarters keycard from a corpse near the Deep Storage bulkhead (Zachary West per Samurai) | ARB | n | | P | H |
| L31 | ARB: Alex's Office Grav Shaft | code Alex sends by message | ARB | y | | L | H |
| L32 | ARB: AR01 storage | code obtained by rescuing Rani Chaudhary | ARB | n | single Italian source | P | M |
| L34 | CRQ: Morgan's Suite | Suite key from Morgan's workbench (LOB office) | LOB | n | | P | H |
| L35 | CRQ: Alex Yu's Suite | key inside the safe in Alex's Office; the nightstand holds the "EP101" card | ARB | n | Prima notes a missing card labelled EP101 | L | H |
| L36 | CRQ: Jada Marks' cabin and its safe | cabin keycard and safe keycode on Marietta Kyrkos' body | ARB | n | quest pointer: The Golden Gun | P | M |
| L37 | CRQ: Calvino's cabin and safe | cabin keycard from Calvino's hidden workshop safe; safe 0523 (static) | HWL | n | | P | H |
| L38 | CRQ: Will Mitchell's cabin / Kitchen Access | keycard given by the cook | CRQ | n | | P | H |
| L39 | CRQ: Abigail Foy's cabin | keycard on the Recreation Center 2F table | CRQ | n | | P | H |
| L40 | CRQ: Fitness Center | random code (email "New Gym Code") | CRQ | n | | P | H |
| L41 | CRQ: Thorstein's, Kelstrup's, Bellamy's cabins | keycards from the phantom Thorstein (HWL), Hans Kelstrup's corpse (PSY), Sylvain Bellamy in the morgue (PSY) | HWL / PSY | n | | P | M |
| L42 | DST: Security Station door | Security Keycard (Danielle Sho's desk), or Mimic Matter, or a nerf dart on the terminal | DST | y | | P | H |
| L43 | DST: Command Center stairs | Data Vault keycode (note for "the new guy") | DST | n | | P | M |
| L44 | DST: Danielle's safe (level-4 lock) | note behind her terminals | DST | y | the same code opens the Confidential Records safe | P | H |
| L45 | CGB: cargo cages in Shipping and Receiving | hack Gus Magill's level-2 terminal (password on a note / phone) | CGB | y | | P | H |
| L46 | CGB: Cargo Bay B door | keycode from Sarah Elazar after 3 turrets are placed | CGB | y | | P | H |
| L47 | CGB: Cargo Bay A security safe (level 3) | random code from talking to Sarah Elazar | CGB | y | | P | H |
| L48 | EXT: Dr. Igwe's cargo container | code 2312 (static); the Docking Terminal also docks other containers | EXT | y | | P | H |
| L49 | LFS: Security Office | Security Office keycard in the bathroom floor grate (Leverage, Remote Manipulation or Mimesis) | LFS | y | StopGame (ru): hatch route | P | H |
| L50 | LFS: security booth safe | random note on Erica Teague's body | LFS | n | StopGame prints "5298" | P | H |
| L51 | LFS: half of Atmosphere Control | Atmosphere Control Room keycard, Jean Faure's body (maintenance lift shaft) | LFS | y | | P | H |
| L52 | LFS: Oxygen Flow Control Room | level-4 lock; Mimesis through the window or the rear hatch | LFS | y | | P | M |
| L53 | LFS: storage room (level 3) | random keycode note in the Oxygen Flow Control Room | LFS | y | StopGame's author did not find the Lobby storage-room key (a different room) | P | H |
| L54 | LFS: Water Treatment Facility | no key: hatch from the catwalk above the door | LFS | y | | P | M |
| L55 | LFS to PWR entrance | door panel corrupted by a Technopath (pointer) | LFS | y | | P | H |
| L56 | PWR: Parts Storage (level 3) | random keycode from Duncan Krassikoff's TranScribe | PWR | n | | P | H |
| L57 | PWR: next Coolant Chamber door | Coolant Chamber keycard, Talia Brooks' body | PWR | y | | P | H |
| L58 | PWR: Reactor Control Booth | Reactor Access keycard (Guy Croal / Nicholas Stillwater) or the roof hatch; GameSpot et al. list "Reactor Room" 3845 | PWR | y | unresolved difference [Contradicted across sources -- see notes] | P | M |
| L60 | SHB: Pilot Lounge | random keycode ("This isn't a Drill" TranScribe, Lobby) | LOB | n | | L | H |
| L61 | SHB: Shuttle Control Room | Shuttle Control Room Access Card, Scott Parker's body / Pilot Lounge | SHB | y | | L | H |
| L62 | SHB: jetty to Dahl's shuttle | Air Control Tower terminal | SHB | y | | L | M |
| L63 | BRG: Bridge safe | random note under the book on the Captain's Loft desk | BRG | n | | L | H |
| L64 | BRG: Briefing Room | Briefing Room keycard, Omar Bolivar's body | BRG | n | | L | M |
| L65 | EXT: all airlocks (post-Deep Storage) | Reboot lifts the lockdown | PWR | y | | P | H |
| L66 | LFS / CGB / SHB: Fuel Storage rooms | Fuel Storage Key (Brittany LaValley) | GUT | n | the zone attached to the lock differs by source [Contradicted across sources -- see notes] | P | M |
| L67 | CGB: "Cargo Loading Access 01" card (key found in Shipping and Receiving) | **lock: unknown** | CGB | n | key known, opened door not stated | P | M |
| L69 | SHB: pilot-side safe (Mia Bayer) | **key: unknown** (GIGA did not find the code) | n/a | n | | L | M |
| L70 | LOB: storage room | **key: unknown** (StopGame's author never found it) | n/a | n | | P | M |
| L71 | LOB to HWL entry; Bridge Grav Shaft first opening | **key: unknown** (the pages read give no door, card or trigger) [location inventory incomplete] | n/a | n | | P | L |

  _source: P2 research (prey_p2.result.md) 2026-10-19, P2:R19 https://prey.fandom.com/wiki/Through_a_Glass_Darkly, P2:R23, P2:R24, P2:R26, P2:R27, P2:R28, P2:R44 https://samurai-gamers.com/prey/all-keycard-locations-prey/, P2:R45, P2:R51 https://www.gamespot.com/articles/all-the-prey-passwords-and-keycodes/1100-6449840/, P2:R52 (it), P2:R53 (de), P2:R54 (ru), P2:R55 (ru), P2:R67 · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game_

| # | Lock (zone: description) | Key / unlock condition | Key source zone | Vis | Notes | Sp | Conf. |
|---|---|---|---|---|---|---|---|
| L68 | A Cargo Hold card (holder and door unconfirmed) | **lock: unknown** | LFS | n | key known, opened door not stated; the source row is unconfirmed (see `limitations.md`) | L | L |

  _source: P2 research (prey_p2.result.md) 2026-10-19, P2:R44 https://samurai-gamers.com/prey/all-keycard-locations-prey/ (single summarized table row; holder and door unconfirmed) · capture: web_fetch · confidence: low · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game_ [Single source -- verify · class:community-wiki]

| # | Lock (zone: description) | Key / unlock condition | Key source zone | Vis | Notes | Sp | Conf. |
|---|---|---|---|---|---|---|---|
| L59 | PWR: Reactor Console | both Arming Keys (Morgan's from the Deep Storage plan; Alex's from Alex) | DST / ARB | n | | L | H |
| L33 | ARB: Alex's panic room | hidden control panel on an outer wall of Alex's Office | ARB | n | | L | M |

  _source: P2 research (prey_p2.result.md) 2026-10-19, P2:R19 https://prey.fandom.com/wiki/Through_a_Glass_Darkly, P2:R23, P2:R24, P2:R26, P2:R27, P2:R28, P2:R44 https://samurai-gamers.com/prey/all-keycard-locations-prey/, P2:R45, P2:R51 https://www.gamespot.com/articles/all-the-prey-passwords-and-keycodes/1100-6449840/, P2:R52 (it), P2:R53 (de), P2:R54 (ru), P2:R55 (ru), P2:R67 · capture: web_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story_

- Dynamic-code note: Everyeye ("Codici Dinamici") lists where each random code is found but does not say whether it changes between runs; GameSpot says most keycodes are randomized. Samurai (35 keycards) and DTGRE (six keycards) describe cards, not codes.
  _source: P2 research (prey_p2.result.md) 2026-10-19, P2:R51, P2:R52, P2:R44, P2:R45 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_
