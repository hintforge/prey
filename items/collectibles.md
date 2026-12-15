# Prey -- Collectibles (crew, dead drops, Starbender books, self-messages, TranScribes, e-mails, keycards)

**status:** research-integrated <!-- scaffold | research-integrated | live-observed | reconciled -->
**last_reconciled:** 2026-12-15
**research_run:** P1 2026-10-19; P2 2026-10-19

Totals, located counts and gaps. Where a location inventory is incomplete it says so; unread sources supply no confirmed locations. Achievement entries: `achievements.md`. Design note (zipper pass, accepted as design): the Collection achievements are restated here as totals and location inventories; `achievements.md` stays the home for trigger conditions, and the two are one source, not two. Companion tools (MapGenie, TrueAchievements, Prima): `limitations.md`.

## Crew members ("Missing Persons")

- Expected total 267 (268 per TrueAchievements); 265 needed for the achievement, so about 10 can be skipped. GameSkinny says 268 and "nearly 300"; MapGenie shows 270 markers. The in-game Security Station "Crew" tab marks a named person on the map and the Trauma Center PC shows ticks for crew found; recycled bodies show as a crossed-out name and cannot be found. [location inventory incomplete] (individual in-room positions were not read).
  _source: P1 research (prey_p1.result.md) 2026-10-19, P1[35]; P2 research P2:R56, P2:R59, P2:R68 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression · missable: yes · achievement: missing_persons · achievement-hidden: no · trigger_type: collection · conflicts: 267 / 268 / 270 / nearly 300_
- Per-zone counts, reconciled. P1 (PowerPyx) gives NMD 20, LOB 26, HWL 16, EXT 15, PSY 28, GUT 9, ARB 21, CRQ 49, DST 6, CGB 15, LFS 22, PWR 11, SHB 18, BRG 11 (sum 267). P2 (TrueAchievements) gives NMD 17, LOB 26, HWL 16, EXT 11, PSY 18, CRQ 48, DST 6, CGB 15, LFS 22, PWR 11, SHB 18, BRG 11 (G.U.T.S. and Arboretum carry no number there) and GameSkinny's tally gives GUT 9 and ARB 21. The two sets differ only by the 18 volunteers (NMD 3, CRQ 1, EXT 4, PSY 10): P1 counts crew plus volunteers, TrueAchievements counts crew only. Model analysis 2026-10-19 (arithmetic check: P1 sum 267 minus 18 volunteers = 249 = 219 (the TrueAchievements zone numbers) + 9 (GUT) + 21 (ARB)).
  _source: P1 research (prey_p1.result.md) 2026-10-19, P1[35] https://powerpyx.com/prey-all-missing-persons-locations-employees; P2 research P2:R56 https://www.trueachievements.com/a233750/missing-persons-achievement, P2:R59 https://www.gameskinny.com/tips/prey-guide-list-of-missing-persons-volunteers/ · capture: browser_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression · conflicts: fandom zone pages differ by about one in several zones_
- Missables: Emmanuella DeSilva and Frank Jones (the Escape Attempt quest: track them at a security station so they spawn in the Shuttle Bay; once done, both are gone for good); Nicole Hague (track at the Foyer security station); and one story-tier name. Some appear only through quests (Showing Initiative, Locate Crew Member, Nicole Hague, Will Mitchell's bracelet). Some need Hacking 3/4 and Leverage 2/3. Window: before free roam closes (contested; see `nav/architecture.md`).
  _source: P1 research (prey_p1.result.md) 2026-10-19, P1[35]; P2 research P2:R56, P2:R59 · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game · missable: yes_
- Volunteers: 18 in total (GameSkinny; Prima's eGuide has a heading "Volunteers (18 Total)", content not read). By zone: NMD 3, CRQ 1, EXT 4, PSY 10. GameSkinny's own text says volunteers can "only be found in the Volunteer Quarters of the Neuromod Division", which contradicts its table.
  _source: P2 research (prey_p2.result.md) 2026-10-19, P2:R59, P2:R39 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression · conflicts: GameSkinny text versus GameSkinny table_

## Black Market dead drops (6)

- Six smuggler dead drops, opened by hitting the alarm bell 3 times with the wrench; some need GLOO to reach. Quest starts from Lily Morris's TranScribe in the Arboretum lobby. Missable if free roam closes first. Locations: Lobby, one on the wall next to the toilet entrance and one immediately inside the TranStar Exhibition; HWL, Machine Shop atrium level 2 right of the statue; ARB, directly over Lily Morris's corpse; CRQ, inside the Fitness area through the wall (fitness code from the Concierge terminal, or drop through a floor hole from the Yellow Tulip); CGB, Sam Hertz's office on the second level of the cargo area. MapGenie's "Black Market" category also counts 6.
  _source: P1 research (prey_p1.result.md) 2026-10-19, P1[13] DTGre, P1[2]; P2 research P2:R68 · capture: web_fetch · confidence: high · enemy-tier: 1 · puzzle-tier: 1 · category: easter-egg · spoiler: progression · missable: yes · achievement: black_market · achievement-hidden: yes · trigger_type: collection_

## Starbender books (6)

- Six books ("Prism Master"). Books 1-5 each have three spawn points, all active at once, so each needs to be found only once; progress shows under Data > Notes. Book 6 has a single spawn point. MapGenie's "Starbender Cycle" category counts 16 markers, which matches 5 books x 3 spawn points + 1 (model analysis 2026-10-19). SuperCheats puts books 1-4 and 6 in the Crew Quarters and book 5 in the Cargo Bay; PCGames.de (German) contradicts itself on book 6 (summary: Cargo Bay; body text: Alex Yu's home in the Crew Quarters). The "Alex Yu's suite in the Crew Quarters" for book 6 is the Executive Suite (Alex's Suite), not Alex's Office in the Arboretum. Missable until free roam ends. [location inventory incomplete] (exact spawn points per book).
  _source: P1 research (prey_p1.result.md) 2026-10-19, P1[15] SuperCheats, P1[2], P1[14] PCGames.de [translated from: German]; P2 research P2:R68, P2:R44 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: easter-egg · spoiler: progression · missable: yes · achievement: prism_master · achievement-hidden: yes · trigger_type: collection · conflicts: book 5 and book 6 locations_

## Dear Future Self (11 self-messages)

- All 11: 3 story videos ("An Office with a View", "Through a Glass Darkly", and a third that comes later); 6 audio files on the PC in Morgan Yu's Suite (Crew Quarters top floor; keycard from the Lobby office); "I Keep Having This Dream" (Alex's Office safe: hack it or use the "Who is December?" code); "If Things go Sideways" (Alex's bunker, Keys to the Kingdom).
  _source: P1 research (prey_p1.result.md) 2026-10-19, P1[2] · capture: web_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story · achievement: dear_future_self · achievement-hidden: yes · trigger_type: collection_

## TranScribes (audio logs, "Psychometry")

- About 65 are needed ("varies"; "well over 65" exist). TrueAchievements lists by zone (read until its truncation inside Cargo Bay): NMD 4, LOB 6, HWL 2, EXT 7, PSY 7, GUT 2, ARB 8, CRQ 19 = 55 names; MapGenie counts 77 audio-recording markers. You must listen to each at least a few seconds in DATA > AUDIO LOGS; some spawn only after events (Container Docking for Dummies after the jettison; Dr. Igwe's Last Words only if Igwe dies). "Satellite Signal: Attract Nightmare" cannot be marked played until used (forum). [location inventory incomplete] (the Cargo Bay-to-Bridge part of the list was not read).
  _source: P1 research (prey_p1.result.md) 2026-10-19, P1[2], P1[32]; P2 research P2:R57 https://www.trueachievements.com/a233752/psychometry-achievement, P2:R68 · capture: browser_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression · missable: yes · achievement: psychometry · achievement-hidden: no · trigger_type: collection · conflicts: about 65 needed versus 77 markers_

## E-mails ("Press Sneak")

- About 150-190 are needed ("varies"); PowerPyx says "a total of 195 Email locations" (patch 1.00-1.01); a 2026-03 commenter says 185 unique (duplicates, plus three on Mathias Kohl's workstation and three on Rich Ivers' disabled workstation); my sum of PowerPyx's per-computer lines is 198 (unverified arithmetic). Per-zone line sums: NMD 31, LOB 29, HWL 28, EXT 2, PSY 17, GUT 8, ARB 4, CRQ 33, DST 6, CGB 6, LFS 8, PWR 10, SHB 10, BRG 6. In-game only the total is shown. Shuttle Bay e-mails are available only late in the main story, and free roam ends before the finale. [location inventory incomplete] (PowerPyx's line items were not individually verified).
  _source: P1 research (prey_p1.result.md) 2026-10-19, P1[2]; P2 research P2:R58 https://www.powerpyx.com/prey-all-email-locations-press-sneak-trophy/ · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression · missable: yes · achievement: press_sneak · achievement-hidden: no · trigger_type: collection · conflicts: 195 / 198 / 185_

## Keycards, keycodes, safes

- Samurai Gamers says 35 keycards (its tables show 36 rows, per a summarized fetch); DTGRE lists six; MapGenie counts 45 keycard markers, 26 keycodes, 8 passwords and 24 safes. Eleven keycodes are static (see `puzzles/static_keycodes.md`); the rest are random per playthrough. Per-card rows by body/room are in `nav/architecture.md` (Locks and Keys). [location inventory incomplete]
  _source: P2 research (prey_p2.result.md) 2026-10-19, P2:R44 https://samurai-gamers.com/prey/all-keycard-locations-prey/, P2:R45 https://www.dtgre.com/2017/05/all-keycard-locations-keycodes-and.html, P2:R68 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression · conflicts: 35 / 36 / 6 / 45_

> **Cross-system dependency** -- see `dependencies.md` DEP-012.
> **Cross-system dependency** -- see `dependencies.md` DEP-013.
> **Cross-system dependency** -- see `dependencies.md` PON-003.
> **Cross-system dependency** -- see `dependencies.md` SEQ-005.
> **Cross-system dependency** -- see `dependencies.md` DEP-016.

## Sources

- P1[2] https://www.powerpyx.com/prey-trophy-guide-roadmap/ ; P1[13] https://www.dtgre.com/2017/05/prey-2017-smugglers-ring-dead-drop.html ; P1[14] https://www.pcgames.de/Prey-2017-Spiel-57339/Tipps/Alle-Fundorte-der-Sternenbeuger-Buecher-Video-Guide-1227366/ (de) ; P1[15] https://www.supercheats.com/ps4/prey-2017/1271/all-starbender-locations/ ; P1[32] https://www.reddit.com/r/prey/comments/1jmf4rj/using_the_attract_nightmare_audio_log_when/ ; P1[35] https://powerpyx.com/prey-all-missing-persons-locations-employees
- P2:R39 https://primagames.com/eguides/prey-eguide/introduction/talos-i-tour ; P2:R44 ; P2:R56 ; P2:R57 ; P2:R58 ; P2:R59 ; P2:R68 https://mapgenie.io/prey-2017/maps/talos
