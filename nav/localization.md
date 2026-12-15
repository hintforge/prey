# Localization toolkit -- Prey

**status:** research-integrated <!-- scaffold | research-integrated | live-observed | reconciled -->
**last_reconciled:** 2026-12-15
**research_run:** P2 2026-10-19

The persona reads this file when CHECKPOINT.md's `player_position.confidence < high`. It tells the persona how to ask the player where they are, and how to map their answer to a `current_zone` in `architecture.md`. Class: hybrid.

## Why hybrid

- An in-game map exists and is meant to be used, but maps arrive per zone (downloaded at a Security Station or concierge workstation), and many room names repeat across zones, so a map label alone can be ambiguous. Signage and landmarks do real work: r/prey's beginner guide says "The majority of the game can be navigated purely through the in-game signs", and objective markers can be switched off. Crew-roster waypoints from any Security Station "Crew" tab turn any person, even a corpse, into a map objective. Whether a whole-station overview ever exists was not verified.
  _source: P2 research (prey_p2.result.md) 2026-10-19, P2:R18, P2:R19, P2:R23, P2:R24, P2:R26, P2:R27, P2:R43, P2:R56, P2:R66 https://www.reddit.com/r/prey/comments/roh8xf/a_spoilerfree_beginners_guide_to_prey_2017/, P2:R70 · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_

## Landmark → zone resolution

| Landmark / feature | Resolves to zone-id | Notes |
|---|---|---|
| Lived-in city apartment with a locked hallway; helicopter on a roof; test center with a Science Operator | APT | -- |
| Simulation Lab; decontamination room; foyer with a glass display case holding a neuromod; Skill Recorder; Volunteer Quarters | NMD | "Simulation Debriefing Room" and "atrium" names recur elsewhere |
| Central main elevator (broken early); TranStar Exhibition; illuminated "TranStar" reception counter on level 1; Executive Offices with Morgan's Office up on level 3; Trauma Center; Staff Lounge; IT Security; Sales Division | LOB | A "grandiose" multi-floor lobby; the Crew Quarters main hall is also luxurious (winged-lion statue) |
| Foyer with a locked cage and a crouch-in security booth; Demonstration Theater; Atrium with a Grav Shaft in the centre; Calvino's workshop; Machine Shop with a conveyor belt and storage cage; a whiteboard reading "Glooey McGlooface" in Thorstein's office | HWL | An Atrium also exists in PSY |
| Cyrillic writing and Soviet iconography on the inner cylinder (the Kletka); doors that open only with a worn device; Atrium with containment units; Live Exam room; Morgue; Behavioral Biometrics with an imprisoned Greater Mimic and a three-button display | PSY | The Atrium in HWL; Security Stations exist in many zones |
| Zero-gravity tubes with an industrial look; fans and spinning machinery; Cargo Tunnel; Magnetosphere Control Room with a generator chamber; Fuel Storage; Maintenance Tunnel; "Transitional Level" | GUT | Zero-g also occurs in Deep Storage's Central Repository, the Exterior, the Kletka and the Power Plant's breached engineering offices |
| Sky Lounge; Pilot Lounge; Flight Control; Mechanic Facilities; Air Control Tower; a three-level hangar; Escape Pod Bay; a command shuttle at the jetty | SHB | Three different Escape Pod Bays exist (Life Support, Shuttle Bay, Bridge) |
| A massive glass dome with a view of Earth and the moon; Alex Yu's house on a mountain-like rock structure with his escape pod on top; Greenhouse; Experimental Plants; Looking Glass station; elevator bank in the Arboretum Foyer; Deep Storage lift | ARB | The Lobby also has a main lift |
| Winged-lion statue in the main hall; Yellow Tulip bar with a view into space; pool; theater showing "Transgressions"; cafeteria sculpture; wood and leather luxury; Crew Cabins A/B, Habitation Pods, Executive Suites | CRQ | The Lobby is also luxurious |
| Large circular floor window into storage areas below; Central Repository (microgravity chamber full of hard drives); Danielle Sho's Command Center with a bridge across; Data Vaults A and B (jettisonable); Corporate IT entry; coral growth and Cystoid nests | DST | "Command Center" here is not the Bridge's Command Deck |
| Numbered cargo containers and cages; catwalk to Shipping and Receiving; Cargo Shipment Control Center; Fuel Storage Bay with fires; cargo lifts 4-6; Cargo Bay A and B; G.U.T.S. Loading Bay | CGB | A G.U.T.S. Loading Bay also exists in the Arboretum |
| Water Treatment Facility doubling as an eel farm; Air Filtration with large fans and flames; Security Office up stairs; Escape Pod Bay with fake pods; Grav Shaft hall; Service Requests / Supply Depot office | LFS | Levels 1F, 2F, B1, B2 |
| Reactor core and Reactor Control Booth; Coolant Chamber with Parts Storage and the ruins of an underground Operator fight ring; flooded, electrified Monitoring; Engineering Offices | PWR | Levels 1F and B1-B5 |
| Command Deck with the main console; Captain's Loft (3rd floor); Briefing Room; Escape Pod Bay | BRG | Finale rooms are late-game |
| Six rings of solar panels around the station; giant orbiting billboards; hull breaches; a radiation boundary; a derelict shuttle | EXT | The station's repeated rectangular tower faces look alike; use the nearest airlock or breach sign |

  _source: P2 research (prey_p2.result.md) 2026-10-19, P2:R1, P2:R3, P2:R5, P2:R6, P2:R7, P2:R8, P2:R9, P2:R10, P2:R11, P2:R12, P2:R13, P2:R14, P2:R15, P2:R16, P2:R17, P2:R19, P2:R22, P2:R24, P2:R26, P2:R27, P2:R30, P2:R37, P2:R39, P2:R40, P2:R45, P2:R46, P2:R47, P2:R48, P2:R49 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_

## Ask-the-player prompts

When `confidence < high` and the player asks a nav-class question, ask one of these before answering. Pick the prompt that fits what the player has volunteered. These are question designs, not claims; the facts they depend on are tagged in the zone files.

1. "What is the last distinctive room you remember (for example the Yellow Tulip bar, the glass-dome park, the reactor core, the eel tanks, the Soviet-looking inner cylinder)?"
2. "Are you in gravity or floating? In a tube, in a big hall, or outside the station?"
3. "What area name or floor does the map header show (for example Lobby 2, Life Support B2, Hangar level 3)?"
4. "Did you download the map from a Security Station terminal in this zone yet?"
5. "Which keycard or code did you last use, and what door did it open?"
6. "Have you rebooted the reactor yet (do the main lift and airlocks work)?" (progression)
7. "Did you jettison out of Deep Storage and come back in through the Cargo Bay?" (progression)
8. "Can you set a Crew-roster waypoint to a named person and say which zone it points to?"
9. "What was your last manual save or quick save, and in what room?" (saving is player-initiated)
10. "Is the Exterior still open?" (late-game)
  _source: aggregated from the claims on this page · capture: derived · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game_
- Fallback: "Roughly which area or chapter are you in? If you're not sure, what was the last cutscene or named room?"

Match the player's response against the table above to resolve `current_zone`. If multiple landmarks could match, ask one disambiguating follow-up -- don't guess.

## Map-element prompts (hybrid)

- "Which Lobby level does your map show (1, 2, 3)?" and "Do you see Executive Offices, Trauma Center, Security, Staff Lounge, IT Security or Sales Division?" (LOB)
- "Do you see Fabrication, Research and Design, Skill Recorder, Simulation Lab, Volunteer Testing or Volunteer Quarters?" (NMD)
- "Foyer, Atrium (Lvl 2), Ballistics Lab, Beams and Waves Lab, Demonstration Stage, Director Thorstein's Office, Dr. Calvino's Workshop or Machine Shop?" (HWL)
- "Atrium, Behavioral Biometrics, Director's Office, Lab A/B, Live Exam, Looking Glass, Material Extraction, Morgue or Armory?" (PSY)
- "Cargo Tunnel, Fuel Storage, Magnetosphere, Maintenance Tunnel or Cargo Processing?" (GUT)
- "Hangar level 1/2/3, Sky Lounge, Pilot Lounge or Mechanic Facilities?" (SHB)
- "G.U.T.S. Loading Bay, Green House, Lobby Access, Arboretum Foyer, Alex's Office, Experimental Plants or Storage AR01/AR02?" (ARB)
- "Concierge, Recreation Center, Fitness Center, Cafeteria, Theater, Yellow Tulip, Crew Cabins A/B, Habitation Pods or Executive Suites?" (CRQ)
- "Corporate Information Technology, Central Data Repository, Command Center, Confidential Records or Data Vaults?" (DST)
- "Cargo Bay A, Cargo Bay B, Cargo Staging Area, Cargo Power Control, Fuel Storage Bay, G.U.T.S. Loading Bay or Shipping and Receiving?" (CGB)
- "1F, 2F, B1 or B2 -- Atmosphere Control, Air Filtration Control, Oxygen Flow Control, Security Office, Water Treatment, Escape Pods or Waste Processing?" (LFS)
- "Foyer, Monitoring, Coolant Chamber, Parts Storage, Coolant Monitoring Station, Reactor Control, Reactor Main or Secure Storage?" (PWR)
- "Command Deck, Briefing Room, Captain's Loft or Escape Pod Bay?" (BRG)
- "Which hull breach or airlock is nearest (Cargo Bay, Hardware Labs, Crew Quarters x2, Power Plant, Shuttle Bay, Arboretum, Psychotronics)?" (EXT)

## Sources

- https://prey.fandom.com/wiki/Talos_I and the per-zone Fandom pages; https://www.reddit.com/r/prey/comments/roh8xf/a_spoilerfree_beginners_guide_to_prey_2017/ (en, 2021-12-25); https://bethesda.net/en-NZ/news/prey-guided-tour-of-talos-i (en, 2017-04-19); https://primagames.com/eguides/prey-eguide/introduction/talos-i-tour (en); https://www.gamepressure.com/prey/exploration/z29bdc (en)
