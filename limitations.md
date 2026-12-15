# Prey -- Limitations & Blocked Sources

**status:** research-integrated <!-- scaffold | research-integrated | live-observed | reconciled -->
**last_reconciled:** 2026-12-15

Sources I found that look useful but couldn't fully fetch -- paywalls, Cloudflare, age gates, video-only content, etc. URLs preserved so the player (or another contributor) can open them in a real browser.

## How to read this file
- Each entry: topic, URL, block type, what I could glean, best alternative I did get to.
- Each per-topic file (in `puzzles/`, `nav/`, `items/`, `sections/`) also lists its own blocked sources at the bottom -- the player rarely needs to come hunting here.
- This file is the catch-all for sources that didn't fit a specific topic.

## Block types
- **paywall** -- content gated behind a subscription or article limit
- **cloudflare** -- Cloudflare bot challenge / 403 / 503 from WebFetch
- **video-only** -- YouTube or other video where the answer is shown visually; no readable text equivalent
- **age-gate** -- content blocked behind age verification
- **cookie-wall** -- popup or consent flow that broke the fetch
- **search-snippet-only** -- search engine returned a snippet but the page itself wasn't reachable
- **dead-link** -- URL was in another source but no longer resolves

- **robots-restriction** -- the external research runtime reports a robots access restriction
- **terms-restriction** -- a stated retrieval restriction was reported; preserve the actual evidence
- **javascript-dependent** -- useful content requires page execution the available tool did not perform
- **login-required** -- a signed-in session is required
- **access-not-checked** -- no content/access check was performed; never call this robots-blocked

## Companion tools

For every useful map, tracker, database or completion tool supplied, recalled or found:

- Name and URL if verified (otherwise mark unknown/unverified)
- Apparent coverage, evidence for it, and uncertainty; unread coverage is not confirmed game data
- Reason not read, access-check result, policy evidence if available, and check date
- How a person could use it, best readable alternative, and wider-spoiler warning where relevant

Merge repeated URLs with dated evidence retained. Read tools can also be recorded here when they offer a useful location fallback. Record an honest empty statement when no candidates were found; do not imply exhaustive discovery.

- **TrueAchievements "Missing Persons" crew list** -- https://www.trueachievements.com/a233750/missing-persons-achievement. Apparent coverage: crew, guests and volunteers on Talos I (267 listed, 265 needed), sorted by the map where each is first found. P2 read the per-zone counts through the local browser fetch (verdict ok, 2026-10-19); the names sit behind collapsed spoiler blocks and were not read. Counts are in `items/collectibles.md`; individual locations are not in the corpus. Spoiler status: names of crew are mostly progression.
- **TrueAchievements "Psychometry" list** -- https://www.trueachievements.com/a233752/psychometry-achievement. TranScribe titles by zone; read up to its truncation inside the Cargo Bay (55 names); a re-fetch with a higher limit would complete it (P2, 2026-10-19).
- **MapGenie "Prey Interactive Map -- Talos"** -- https://mapgenie.io/prey-2017/maps/talos. An interactive map found by P2. Page shell read through the local browser fetch (verdict ok, 2026-10-19); only category counts were read (neuromods 98, plans 79, chipsets 43, keycards 45, keycodes 26, passwords 8, safes 24, Starbender 16, black market 6, missing persons 270, audio 77, fabricators 12, recyclers 17, key items 36, upgrade kits 42, locked doors 111); marker positions were not. Free progress tracker needs a login; presets and profiles are paid. Use: a person can open it to see exact positions. Coverage beyond counts unconfirmed.
- **6fast MapGenie mirror (Chinese)** -- https://map.6fast.com/prey-2017/register. Only the register-page title was read.
- **PSNProfiles / PlayStationTrophies forum thread "Interactive Map for Prey (includes neuromods, missing persons, etc.)"** -- https://forum.psnprofiles.com/topic/103368-interactive-map-for-prey-includes-neuromods-missing-persons-etc/ ; https://www.playstationtrophies.org/forum/topic/324191-interactive-map-for-prey-includes-neuromods-missing-persons-etc/. Announces the MapGenie map. psnprofiles returned a Cloudflare "Just a moment" 403 on 2026-10-19; no bypass attempted. The second URL was not fetched.
- **Gamemappers "Prey 2017 Interactive Map"** -- https://gamemappers.com/prey-2017-map/. Self-described navigation tool; not fetched; coverage unknown.
- **Menu Maps wiki "Prey (2017)"** -- https://menumaps.fandom.com/wiki/Prey_(2017). Fan wiki organised by Talos I areas with screenshots (search snippet); not fetched.
- **Camzillasmom per-level collectible maps** -- e.g. https://camzillasmom.com/2017/prey_2017_deep_storage_level1_all_collectibles_with_maps@camzillasmom.html. Both URLs tried resolved to the site's homepage on 2026-10-19 (pages appear removed); an archive snapshot might help.
- **EarlyGuides maps** -- https://earlyguides.com/prey/maps. "Area progression" maps per a search snippet; not fetched; coverage unknown (P1).
- **Prima Games printed strategy guide / eGuide** -- https://primagames.com/eguides/prey-eguide ; print ISBN 9780744018165 (out of print per a retailer listing). Apparent coverage: maps of Talos I with weapons, audio recordings, chipsets, keycards and fabrication licenses; the eGuide navigation lists Quick Reference pages (Static Keycodes, Keycodes and Passwords, Missing Persons, Volunteers (18 Total), Press Sneak: Emails, Prism Master: The Starbender Cycle, Psychometry: Audio Log, Chipsets). Only "Talos I Tour" and part of "Detour" were read; the Quick Reference URLs are unknown. An account wall applies after the first three sections; no bypass attempted. Prima's typhon-abilities and endings pages returned a 403 / timed out in P1 (2026-10-19).
- No fan-made tracker app other than MapGenie was found; this does not prove none exists.

## Entries

### Steam Community achievement stats -- Prey achievement list
- Source: https://steamcommunity.com/stats/480490/achievements
- Block type: javascript-dependent (partial render; 26 of 58 rows shown, no hidden names)
- Why I think it has the answer: it is the canonical Steam list.
- What I could glean before the block: completion percentages for 26 achievements.
- Best alternative I did get to: TrueAchievements Windows list (https://www.trueachievements.com/game/Prey-Windows/achievements), which names all 58 including the hidden ones.

### Super Cheats -- Prey achievement list
- Source: https://www.supercheats.com/prey-2017/achievements
- Block type: cloudflare (WebFetch returned HTTP 403; the headless browser read it)
- What I could glean: the Xbox list, 57 entries with 23 secret names hidden; it shows a secret "Video Muted" not on the Windows list.
- Best alternative I did get to: TrueAchievements Windows list.

### Fandom "Chipsets" and other Fandom pages (P1)
- Source: https://prey.fandom.com/wiki/Chipsets (timed out at 100 s through the local browser fetch); https://prey.fandom.com/wiki/Reboot (Cloudflare challenge in P1; P2 later read it).
- Block type: cloudflare / timeout.
- Best alternative I did get to: Gamepressure chipset page (`items/upgrades.md`, partial).

### Other sources found but not read (P1 and P2, 2026-10-19)
- Samurai Gamers location guides (lobby, Hardware Labs, Psychotronics, Crew Quarters, Cargo Bay, Shuttle Bay, Deep Storage), Steam threads 4295944344108058497, 2741975115067132087, 1327844097121094447 and 1327844097125372791, DSOGaming 1.06 notes (https://dsogaming.com/?p=113661), GamingBolt mega guide, GosuNoob and DTGre neuromod pages, SuperCheats dead-drop and Q-Beam pages, Ludo.guide walkthrough parts, Shamus Young and Mediastinger lore pages, PCGames.de other Prey guides, GIGA key-card page 2, Gamepressure remaining mission pages, PowerPyx TranScribe and Missing Persons guides, Wikipedia (second half), speedrun.com Any% tutorials, and several YouTube full-game walkthroughs (no transcript text returned). Reason: budget, or search snippets only. A person can open each in a browser; they supply no confirmed locations.
- Video segments (source class c) were not transcribed for any topic; because of this P2 marked nothing "Confirmed" and the corpus does not either.
- Russian deep sources (StopGame.ru walkthrough text) were mostly not reached; StopGame Life Support and Lobby code pages were read.
- A second Reddit title search (r/prey settings tips) was refused by the permission system during P1 research; Reddit coverage of settings is missing. The r/prey Attract-Nightmare thread was read through its RSS feed (16 comments, coverage unknown); the beginner post (6 comments) was read in P2.

## Contradicted across sources (kept as both values; none resolved)

- Free roam ends "until Before I Give You The Key" (PowerPyx trophy guide) versus "after The Repo Man begins" (PowerPyx Missing Persons page) -- `nav/architecture.md`, `sections/m13_m17_finale.md`.
  _source: P1 research (prey_p1.result.md) 2026-10-19, P1[2], P1[35] · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game_
- A Cargo Hold card row in the `nav/architecture.md` locks table (L68) comes from one summarized keycard page and is unconfirmed: the holder and the door it opens are not known, and an earlier wording of the row was dropped as implausible.
  _source: P2 research (prey_p2.result.md) 2026-10-19, P2:R44 · capture: web_fetch · confidence: low · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game_
- Turret hostility threshold: more than two Typhon powers (wiki), one tier-one power (Steam poster), two or more (unread Prima snippet) -- `mechanics.md`.
- Mouse 3 (weapon wheel) cannot be rebound (PCGamingWiki) versus "mouse 3 is now a functional keybinding" (unread DSOGaming 1.06 snippet) -- `controls.md`.
- Armory: static code 8714 versus sparing Aaron Ingram -- `nav/psy.md`. Reactor room: static code 3845 versus Reactor Access keycard or roof hatch -- `nav/pwr.md`. Trauma Center keycard location (four versions) -- `nav/lob.md`. Thorstein's office passcode 1951 versus random -- `nav/hwl.md`. Main-lift unlock: reactor reset (wiki) versus repair from the Arboretum side (Gamepressure) -- `nav/lob.md`. Fuel Storage Key zone (G.U.T.S., Cargo Bay or Shuttle Bay) -- `nav/gut.md`. Power Plant airlock location -- `nav/pwr.md`. Bridge placement (under the Arboretum versus Executive deck) -- `nav/brg.md`.
- Calvino's stash: "scale" (TrueAchievements) versus "heater" (Gamepressure) versus "radio console" (PowerPyx) -- `puzzles/calvino_workshop_stash.md`.
- Starbender book 5 (Cargo Bay) and book 6 (Crew Quarters Executive Suite versus Cargo Bay) -- `items/collectibles.md`.
- Crew, e-mail and keycard totals (267 / 268 / 270; 195 / 198 / 185; 35 / 36 / 6 / 45) -- `items/collectibles.md`. Year 2035 (wiki) versus 2032 (Steam store text) -- `sections/m01_m02_opening.md`. Main-quest order of "Keys to the Kingdom", "Deep Storage" and "General Access Key" differs among Fandom, Gamepressure and Samurai Gamers -- `nav/architecture.md`.
- P1 versus P2 per-zone crew counts: reconciled (P1 counts crew plus the 18 volunteers) -- `items/collectibles.md`.

## Unreachable / unverified

- **"Video Muted"** (Xbox-only secret achievement): not among the 26 visible Steam rows, not on VGTimes GOG page 1; the live Steam count of 58 matches the Windows list (which includes "Intrinsic Value"), so its existence on Steam is unlikely but is unconfirmed by name. Not an entry in `achievements.md`.
- **Steam achievement names**: the Steam stats page rendered only 26 of 58 rows and the public API returns internal names only; names are verified against the TrueAchievements Windows mirror, not the live Steam list.

- **Location inventories incomplete** (see the corpus files): individual crew positions, all TranScribes, all e-mails, most neuromods, fabrication plans, chipsets, upgrade kits, recyclers and fabricators, default key bindings, Survival-mode and New Game Plus details, an enemy pattern guide. Unlock chains marked incomplete: Wrench, GLOO Cannon, Silenced Pistol, Shotgun, Disruptor, EMP Charge, Typhon Lure, one more ammo and support item, the golden pistol and one side quest's contents.
- Gaps in the gate lists: the Lobby-to-Hardware-Labs door and what first opens the Arboretum-to-Bridge Grav Shaft (`key: unknown`, locks L67-L71 in `nav/architecture.md`).

## Always-blocked categories

None identified. All 48 base-game achievement triggers were resolved in `achievements.md`; the ten Mooncrash entries are deferred to P3.
