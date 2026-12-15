# Prey -- Achievements

**status:** research-integrated <!-- scaffold | research-integrated | live-observed | reconciled -->
**last_reconciled:** 2026-12-15
**research_run:** P1 2026-10-19 (P2 added no achievement triggers)
**stub_source:** Steam (names taken from the TrueAchievements Windows mirror; the Steam stats page rendered only 26 of 58 rows) <!-- Which platform's canonical list was fetched. -->
**stub_fetched:** 2026-10-19
**stub_count:** 58 (48 base game + 10 Mooncrash DLC)
**stub_live_recount:** 2026-10-19 -- Steam Web API `GetGlobalAchievementPercentagesForApp` (appid 480490) returned 58 achievements by API name (`NEW_ACHIEVEMENT_1_0`..`1_31` = 32, `2_0`..`2_15` = 16, `3_01`..`3_10` = 10), i.e. 48 base-game plus 10 Mooncrash. The count agrees with this file. The API returns internal names only, not display names, so a NAME-level comparison against the live list could not be made: coverage reads "count verified against live Steam; names unverified against the live list".
**coverage:** 58 stubs / 48 resolved / 10 deferred (Mooncrash DLC, P3) / 0 unreachable.

## Why this file exists

This file is the corpus's single source of truth for "what achievements does this game have, and what do I need to do for each one." The reader consults it when the player asks any achievement-class question -- by name, by category, or by "what am I about to miss." The reader treats this file as authoritative for trigger conditions, point-of-no-return windows and missability. Achievement names are cited verbatim; descriptions are paraphrased. Hidden achievements' names may themselves be spoilers; the reader gates the whole entry by the player's tiers.

Design note (zipper pass, accepted as design): other files restate parts of an achievement entry along a different axis. `puzzles/achievement_setups.md` holds the hint ladder for ability and tool setups, `items/collectibles.md` holds collection totals and location inventories, and `mechanics.md` holds the run-restriction rules. Those restatements are separate entry points to the same facts, not independent sources; this file stays the home for trigger conditions, windows and missability.

Roadmap advice from the PowerPyx guide: make manual saves at each new area and plan on at least 2.5 playthroughs. Difficulty does not affect achievements.

Platform-list note: the Xbox list shows a secret "Video Muted" that the Windows list does not; the Windows list shows "Intrinsic Value". The Steam API count of 58 matches the Windows list (which includes "Intrinsic Value"), so "Video Muted" is treated as Xbox-only and is recorded in `limitations.md`, not here.

## Genre vocabulary

No `genre:` overlay is used in this corpus.

## Progression

### Know Thine Enemy

- **id:** know_thine_enemy
- **hidden:** no
- **trigger_type:** progression
- **trigger:** acquire any Typhon power; needs the Psychoscope from Detour plus a scan.
- **missable:** no
- **ponr-window:** n/a
- **prereqs:** Psychoscope (Detour)
- **vector-binding:** `puzzles/achievement_setups.md`
- **source:** P1 research (prey_p1.result.md) 2026-10-19, P1[1] https://steamcommunity.com/stats/480490/achievements, P1[2]
- **confidence:** high
- **enemy-tier:** 1
- **puzzle-tier:** 1
- **spoiler:** progression

### Open Says She

- **id:** open_says_she
- **hidden:** yes
- **trigger_type:** progression
- **trigger:** automatic when the Deep Storage voice lock opens (100% of Danielle Sho's samples). Platform name "Open Says She"; PowerPyx writes "Open She Says".
- **missable:** no
- **ponr-window:** n/a
- **prereqs:** Gathering Echoes
- **vector-binding:** `puzzles/voice_lock_gathering_echoes.md`, `sections/m07_arboretum_crew.md`
- **source:** P1 research (prey_p1.result.md) 2026-10-19, P1[2], P1[26]
- **confidence:** high
- **enemy-tier:** 1
- **puzzle-tier:** 1
- **spoiler:** progression

### Know Thy Self

- **id:** know_thy_self
- **hidden:** no
- **trigger_type:** progression
- **trigger:** spend a neuromod on any Human ability; earliest possible during Break Out.
- **missable:** no
- **ponr-window:** n/a
- **prereqs:** a neuromod
- **vector-binding:** `puzzles/achievement_setups.md`
- **source:** P1 research (prey_p1.result.md) 2026-10-19, P1[1], P1[2]
- **confidence:** high
- **enemy-tier:** 0
- **puzzle-tier:** 0
- **spoiler:** none

### Facsimile

- **id:** facsimile
- **hidden:** yes
- **trigger_type:** progression
- **trigger:** automatic when Morgan first meets January in person during Speak With January.
- **missable:** no
- **ponr-window:** n/a
- **prereqs:** Speak With January
- **vector-binding:** `sections/m03_m05_lobby_hardware.md`
- **source:** P1 research (prey_p1.result.md) 2026-10-19, P1[2], P1[26]
- **confidence:** high
- **enemy-tier:** 1
- **puzzle-tier:** 1
- **spoiler:** progression

## Branch

### I and Thou

- **id:** i_and_thou
- **hidden:** yes
- **trigger_type:** branch
- **trigger:** finish with an empathy score of +4 or more and no psychopath flag; the tally runs through the game and is totalled in the epilogue; the ending choice does not matter.
- **missable:** yes
- **ponr-window:** each +1 has its own window (see `mechanics.md`); killing Sarah Elazar, Igwe or Mikhaila sets the flag at once
- **prereqs:** saving Dahl, Igwe, Alex, Mikhaila and others (list in `mechanics.md`)
- **vector-binding:** `mechanics.md`
- **source:** P1 research (prey_p1.result.md) 2026-10-19, P1[2]
- **confidence:** medium
- **enemy-tier:** 3
- **puzzle-tier:** 3
- **spoiler:** story

### I and It

- **id:** i_and_it
- **hidden:** no
- **trigger_type:** branch
- **trigger:** kill every human yourself, including mind-controlled ones; stats must confirm each kill.
- **missable:** yes
- **ponr-window:** any human left alive or killed by something else; Igwe duplication bug in patches 1.00-1.01
- **prereqs:** a separate run from "Do No Harm"
- **vector-binding:** `mechanics.md`
- **source:** P1 research (prey_p1.result.md) 2026-10-19, P1[2], P1[26]
- **confidence:** high
- **enemy-tier:** 3
- **puzzle-tier:** 3
- **spoiler:** story

### Do No Harm

- **id:** do_no_harm
- **hidden:** no
- **trigger_type:** branch
- **trigger:** finish without killing any human; mind-controlled humans whose heads explode on their own do not count against it.
- **missable:** yes
- **ponr-window:** the first human kill
- **prereqs:** a human kill ends the attempt unless you reload a save
- **vector-binding:** `mechanics.md`
- **source:** P1 research (prey_p1.result.md) 2026-10-19, P1[1], P1[2]
- **confidence:** high
- **enemy-tier:** 0
- **puzzle-tier:** 0
- **spoiler:** none

### Split Affinity

- **id:** split_affinity
- **hidden:** no
- **trigger_type:** branch
- **trigger:** two full runs, one using only Typhon powers and one using only Human abilities. Reloading the same ending does not count, and an early exit that skips the credits does not count as a full run. Steam description not seen.
- **missable:** no
- **ponr-window:** n/a (needs two runs)
- **prereqs:** Combat Focus is a Human ability, not a Typhon power
- **vector-binding:** `mechanics.md`, `items/abilities.md`
- **source:** P1 research (prey_p1.result.md) 2026-10-19, P1[2]
- **confidence:** medium
- **enemy-tier:** 0
- **puzzle-tier:** 0
- **spoiler:** none

### Awkward Ride Home

- **id:** awkward_ride_home
- **hidden:** yes
- **trigger_type:** branch
- **trigger:** save before Igwe's death in This Side Up, rescue Igwe, keep everyone alive until Dahl's surgery (killing Cargo Bay security makes Igwe uncooperative), do the surgery, then kill every other human including Igwe and Alex, and escape after self-destruct on Dahl's shuttle with only Dahl aboard (crew list 0). Reported glitchy.
- **missable:** yes
- **ponr-window:** Igwe's rescue timer; Cargo Bay security deaths; Dahl's surgery
- **prereqs:** Adrift, This Never Happened route
- **vector-binding:** `sections/m13_m17_finale.md`
- **source:** P1 research (prey_p1.result.md) 2026-10-19, P1[2], P1[26]
- **confidence:** high
- **enemy-tier:** 3
- **puzzle-tier:** 3
- **spoiler:** story

### Push the Fat Guy

- **id:** push_the_fat_guy
- **hidden:** yes
- **trigger_type:** branch
- **trigger:** kill Alex (PowerPyx: stun him, then a pistol shot to the face); late game at the Alex confrontation.
- **missable:** yes
- **ponr-window:** the Alex confrontation (breaks "Do No Harm")
- **prereqs:** none
- **vector-binding:** `sections/m13_m17_finale.md`
- **source:** P1 research (prey_p1.result.md) 2026-10-19, P1[2], P1[16]
- **confidence:** high
- **enemy-tier:** 3
- **puzzle-tier:** 3
- **spoiler:** story

### Abandon Ship

- **id:** abandon_ship
- **hidden:** yes
- **trigger_type:** branch
- **trigger:** leave in Alex's escape pod (Arboretum) before finishing the mission; game over, no credits. Save first.
- **missable:** yes
- **ponr-window:** before finishing the mission
- **prereqs:** none
- **vector-binding:** `sections/m13_m17_finale.md`
- **source:** P1 research (prey_p1.result.md) 2026-10-19, P1[2], P1[26]
- **confidence:** high
- **enemy-tier:** 3
- **puzzle-tier:** 3
- **spoiler:** story

### Self-Incriminating

- **id:** self_incriminating
- **hidden:** yes
- **trigger_type:** branch
- **trigger:** Assist Mikhaila (2-hour limit), then Whistleblower (container 3232, G.U.T.S. Loading Bay; corpse under the bed), then Mikhaila's Father (Deep Storage, Hacking IV; choose Transfer Audio File, not delete); play it for Mikhaila in Morgan's Office.
- **missable:** yes
- **ponr-window:** deleting the audio file; Mikhaila's 2-hour limit
- **prereqs:** Mikhaila alive, Whistleblower
- **vector-binding:** `sections/m08_m11_deep_storage_cargo.md`, `sections/m12_reboot.md`
- **source:** P1 research (prey_p1.result.md) 2026-10-19, P1[2]
- **confidence:** medium
- **enemy-tier:** 2
- **puzzle-tier:** 2
- **spoiler:** late-game

### Brain Trust

- **id:** brain_trust
- **hidden:** yes
- **trigger_type:** branch
- **trigger:** January not killed, Igwe rescued (Adrift) and Mikhaila saved (Power Plant, during Reboot); the three meet in Morgan's Office. Pops on the way back to the Lobby during Keys to the Kingdom.
- **missable:** yes
- **ponr-window:** January's destruction; Igwe's timer; Mikhaila's 2-hour limit
- **prereqs:** Adrift, A Friend in Need route
- **vector-binding:** `sections/m13_m17_finale.md`
- **source:** P1 research (prey_p1.result.md) 2026-10-19, P1[2], P1[26]
- **confidence:** high
- **enemy-tier:** 3
- **puzzle-tier:** 3
- **spoiler:** story

### Best Served Cold

- **id:** best_served_cold
- **hidden:** yes
- **trigger_type:** branch
- **trigger:** kill "Will Mitchell" (Luka Golubkin) in the Crew Quarters kitchen. Conflicts with Do No Harm.
- **missable:** yes
- **ponr-window:** not stated by the sources; the cook is in the kitchen during Gathering Echoes
- **prereqs:** none
- **vector-binding:** `sections/m07_arboretum_crew.md`
- **source:** P1 research (prey_p1.result.md) 2026-10-19, P1[2], P1[26]
- **confidence:** high
- **enemy-tier:** 3
- **puzzle-tier:** 3
- **spoiler:** story

### Suicide by Proxy

- **id:** suicide_by_proxy
- **hidden:** yes
- **trigger_type:** branch
- **trigger:** destroy January in Morgan's Office at the second video during Speak With January. Reload afterwards: it voids Brain Trust.
- **missable:** yes
- **ponr-window:** Speak With January
- **prereqs:** none
- **vector-binding:** `sections/m03_m05_lobby_hardware.md`
- **source:** P1 research (prey_p1.result.md) 2026-10-19, P1[2], P1[26]
- **confidence:** medium
- **enemy-tier:** 3
- **puzzle-tier:** 3
- **spoiler:** story

### This Never Happened

- **id:** this_never_happened
- **hidden:** yes
- **trigger_type:** branch
- **trigger:** incapacitate Dahl non-lethally and do the neuromod-removal surgery without killing him.
- **missable:** yes
- **ponr-window:** before the finale cancels side missions (Incapacitate Dahl survives)
- **prereqs:** Incapacitate Dahl
- **vector-binding:** `sections/m13_m17_finale.md`
- **source:** P1 research (prey_p1.result.md) 2026-10-19, P1[2]
- **confidence:** medium
- **enemy-tier:** 3
- **puzzle-tier:** 3
- **spoiler:** story

## Mastery

### No Needles

- **id:** no_needles
- **hidden:** no
- **trigger_type:** mastery
- **trigger:** finish the full game with no neuromod installed: no Human abilities and no Typhon powers. An early exit that skips the credits does not count.
- **missable:** yes
- **ponr-window:** the first neuromod used
- **prereqs:** none
- **vector-binding:** `mechanics.md`
- **source:** P1 research (prey_p1.result.md) 2026-10-19, P1[2], P1[26]
- **confidence:** high
- **enemy-tier:** 0
- **puzzle-tier:** 0
- **spoiler:** none

### Mimic Massacre

- **id:** mimic_massacre
- **hidden:** no
- **trigger_type:** mastery
- **trigger:** kill 5 mimics within 5 seconds; suggested setup in Psychotronics Lab A with a Typhon Lure plus a Recycler Charge.
- **missable:** no
- **ponr-window:** n/a
- **prereqs:** Typhon Lure and Recycler Charge plans
- **vector-binding:** `puzzles/achievement_setups.md`
- **source:** P1 research (prey_p1.result.md) 2026-10-19, P1[1], P1[2]
- **confidence:** high
- **enemy-tier:** 1
- **puzzle-tier:** 1
- **spoiler:** progression

### Dead Calm

- **id:** dead_calm
- **hidden:** no
- **trigger_type:** mastery
- **trigger:** kill an enemy during Combat Focus (Human ability, Combat Focus I).
- **missable:** no
- **ponr-window:** n/a
- **prereqs:** Combat Focus I
- **vector-binding:** `puzzles/achievement_setups.md`
- **source:** P1 research (prey_p1.result.md) 2026-10-19, P1[1], P1[2]
- **confidence:** high
- **enemy-tier:** 0
- **puzzle-tier:** 0
- **spoiler:** none

### The Gates of Hell

- **id:** the_gates_of_hell
- **hidden:** yes
- **trigger_type:** mastery
- **trigger:** finish the Shipping and Receiving Cargo Bay B defence with no security officers lost; do Cargo Bay Defenses first and save before opening the door.
- **missable:** yes
- **ponr-window:** before the Cargo Bay B door opens
- **prereqs:** 3 turrets placed at the Loading Area
- **vector-binding:** `sections/m08_m11_deep_storage_cargo.md`
- **source:** P1 research (prey_p1.result.md) 2026-10-19, P1[2], P1[26]
- **confidence:** high
- **enemy-tier:** 1
- **puzzle-tier:** 1
- **spoiler:** progression

### Adrift

- **id:** adrift
- **hidden:** yes
- **trigger_type:** mastery
- **trigger:** rescue Igwe from container 2312 (dock it; open with his code, not the hacking mini-game) within the 7-minute This Side Up timer.
- **missable:** yes
- **ponr-window:** the timer
- **prereqs:** none
- **vector-binding:** `sections/m08_m11_deep_storage_cargo.md`
- **source:** P1 research (prey_p1.result.md) 2026-10-19, P1[17], P1[2]
- **confidence:** high
- **enemy-tier:** 1
- **puzzle-tier:** 1
- **spoiler:** progression

## Collection

### TranStar Gourmand

- **id:** transtar_gourmand
- **hidden:** no
- **trigger_type:** collection
- **trigger:** consume one of each food and drink type (about 31); full list by container in `items/consumables.md`.
- **missable:** yes
- **ponr-window:** PSY choices, Superfruit (Gardening Tips), and three story-tier items (see `items/consumables.md`)
- **prereqs:** none
- **vector-binding:** `items/consumables.md` [location inventory incomplete]
- **source:** P1 research (prey_p1.result.md) 2026-10-19, P1[2]
- **confidence:** medium
- **enemy-tier:** 2
- **puzzle-tier:** 2
- **spoiler:** late-game

### Missing Persons

- **id:** missing_persons
- **hidden:** no
- **trigger_type:** collection
- **trigger:** locate 265 of 267 crew in one playthrough (look closely until the yellow name shows).
- **missable:** yes
- **ponr-window:** before free roam closes (contested); Escape Attempt and Nicole Hague are the named missables (one more is story-tier)
- **prereqs:** none
- **vector-binding:** `items/collectibles.md` [location inventory incomplete]
- **source:** P1 research (prey_p1.result.md) 2026-10-19, P1[35]
- **confidence:** medium
- **enemy-tier:** 2
- **puzzle-tier:** 2
- **spoiler:** late-game

### Press Sneak

- **id:** press_sneak
- **hidden:** no
- **trigger_type:** collection
- **trigger:** read all e-mails (about 150-190; varies).
- **missable:** yes
- **ponr-window:** before free roam closes
- **prereqs:** none
- **vector-binding:** `items/collectibles.md` [location inventory incomplete]
- **source:** P1 research (prey_p1.result.md) 2026-10-19, P1[1], P1[2]
- **confidence:** medium
- **enemy-tier:** 1
- **puzzle-tier:** 1
- **spoiler:** progression

### Psychometry

- **id:** psychometry
- **hidden:** no
- **trigger_type:** collection
- **trigger:** listen to all TranScribes (about 65; varies). "Attract Nightmare" cannot be marked played until used.
- **missable:** yes
- **ponr-window:** before free roam closes
- **prereqs:** none
- **vector-binding:** `items/collectibles.md` [location inventory incomplete]
- **source:** P1 research (prey_p1.result.md) 2026-10-19, P1[1], P1[2], P1[32]
- **confidence:** medium
- **enemy-tier:** 1
- **puzzle-tier:** 1
- **spoiler:** progression

### Dear Future Self

- **id:** dear_future_self
- **hidden:** yes
- **trigger_type:** collection
- **trigger:** all 11 self-messages (3 story videos, 6 audio files on the PC in Morgan's Suite, "I Keep Having This Dream" in Alex's Office safe, "If Things go Sideways" in Alex's bunker).
- **missable:** yes
- **ponr-window:** the bunker item needs the Keys to the Kingdom bunker visit
- **prereqs:** Morgan's Suite key, Alex's Office safe access
- **vector-binding:** `items/collectibles.md`
- **source:** P1 research (prey_p1.result.md) 2026-10-19, P1[2]
- **confidence:** medium
- **enemy-tier:** 3
- **puzzle-tier:** 3
- **spoiler:** story

### Prism Master

- **id:** prism_master
- **hidden:** yes
- **trigger_type:** collection
- **trigger:** read all 6 Starbender books (books 1-5 have three spawn points each; book 6 one). Locations for books 5 and 6 are contested.
- **missable:** yes
- **ponr-window:** until free roam ends
- **prereqs:** none
- **vector-binding:** `items/collectibles.md` [location inventory incomplete]
- **source:** P1 research (prey_p1.result.md) 2026-10-19, P1[2], P1[14], P1[15]
- **confidence:** medium
- **enemy-tier:** 1
- **puzzle-tier:** 1
- **spoiler:** progression

### Black Market

- **id:** black_market
- **hidden:** yes
- **trigger_type:** collection
- **trigger:** open all 6 smuggler dead drops; free roam is needed for some.
- **missable:** yes
- **ponr-window:** until free roam ends
- **prereqs:** Talos Smuggling Ring quest (Lily Morris's TranScribe)
- **vector-binding:** `items/collectibles.md`
- **source:** P1 research (prey_p1.result.md) 2026-10-19, P1[13], P1[2]
- **confidence:** high
- **enemy-tier:** 1
- **puzzle-tier:** 1
- **spoiler:** progression

## Threshold

### Engineer

- **id:** engineer
- **hidden:** no
- **trigger_type:** threshold
- **trigger:** repair 20 objects (Grav Shafts, fabricators, recyclers, turrets, Operators, junctions); needs Repair I or higher.
- **missable:** no
- **ponr-window:** n/a
- **prereqs:** Repair I
- **vector-binding:** `puzzles/achievement_setups.md`
- **source:** P1 research (prey_p1.result.md) 2026-10-19, P1[1], P1[2]
- **confidence:** high
- **enemy-tier:** 0
- **puzzle-tier:** 0
- **spoiler:** none

### Shapeshifter

- **id:** shapeshifter
- **hidden:** no
- **trigger_type:** threshold
- **trigger:** mimic 20 or more unique objects with Mimic Matter.
- **missable:** no
- **ponr-window:** n/a
- **prereqs:** Mimic Matter I
- **vector-binding:** `puzzles/achievement_setups.md`
- **source:** P1 research (prey_p1.result.md) 2026-10-19, P1[1], P1[2]
- **confidence:** high
- **enemy-tier:** 1
- **puzzle-tier:** 1
- **spoiler:** progression

### Operator

- **id:** operator
- **hidden:** no
- **trigger_type:** threshold
- **trigger:** hack 20 hackable objects (Hacking I or higher). Unrelated to Operator robots.
- **missable:** no
- **ponr-window:** n/a
- **prereqs:** Hacking I
- **vector-binding:** `puzzles/achievement_setups.md`
- **source:** P1 research (prey_p1.result.md) 2026-10-19, P1[1], P1[11]
- **confidence:** high
- **enemy-tier:** 0
- **puzzle-tier:** 0
- **spoiler:** none

### Cold Dead Hands

- **id:** cold_dead_hands
- **hidden:** no
- **trigger_type:** threshold
- **trigger:** fully upgrade one weapon; needs Gunsmith II or Lab Tech II plus enough Weapon Upgrade Kits. Notes: boundary call between threshold and collection; the upgrade set is finite per weapon but the count of kits is the investment, so threshold.
- **missable:** no
- **ponr-window:** n/a
- **prereqs:** Gunsmith II or Lab Tech II
- **vector-binding:** `puzzles/achievement_setups.md`, `items/upgrades.md`
- **source:** P1 research (prey_p1.result.md) 2026-10-19, P1[1], P1[11], P1[29]
- **confidence:** high
- **enemy-tier:** 0
- **puzzle-tier:** 0
- **spoiler:** none

### Reduce, Reuse, Recycle

- **id:** reduce_reuse_recycle
- **hidden:** no
- **trigger_type:** threshold
- **trigger:** recycle 20 or more objects with one Recycler Charge; the Hardware Labs Ballistics Lab is the suggested spot.
- **missable:** no
- **ponr-window:** n/a
- **prereqs:** a Recycler Charge
- **vector-binding:** `puzzles/achievement_setups.md`
- **source:** P1 research (prey_p1.result.md) 2026-10-19, P1[1], P1[2]
- **confidence:** high
- **enemy-tier:** 0
- **puzzle-tier:** 0
- **spoiler:** none

## Discovery

### No Show

- **id:** no_show
- **hidden:** yes
- **trigger_type:** discovery
- **trigger:** jump into the helicopter blades on the first day.
- **missable:** yes
- **ponr-window:** the first day; replayable via a new game
- **prereqs:** none
- **vector-binding:** `sections/m01_m02_opening.md`
- **source:** P1 research (prey_p1.result.md) 2026-10-19, P1[2], P1[26]
- **confidence:** high
- **enemy-tier:** 0
- **puzzle-tier:** 0
- **spoiler:** none

### Mimesis

- **id:** mimesis
- **hidden:** no
- **trigger_type:** discovery
- **trigger:** use Mimic Matter to take the form of a Mimic; needs Mimic Matter I (scan a Mimic).
- **missable:** no
- **ponr-window:** n/a
- **prereqs:** Mimic Matter I
- **vector-binding:** `puzzles/achievement_setups.md`
- **source:** P1 research (prey_p1.result.md) 2026-10-19, P1[1], P1[2]
- **confidence:** high
- **enemy-tier:** 1
- **puzzle-tier:** 1
- **spoiler:** progression

### A Different Side of Yu

- **id:** a_different_side_of_yu
- **hidden:** no
- **trigger_type:** discovery
- **trigger:** scan your own Phantom Shift duplicate with the Psychoscope; needs Phantom Shift I (scan an Etheric Phantom).
- **missable:** no
- **ponr-window:** n/a
- **prereqs:** Phantom Shift I
- **vector-binding:** `puzzles/achievement_setups.md`
- **source:** P1 research (prey_p1.result.md) 2026-10-19, P1[1], P1[11]
- **confidence:** high
- **enemy-tier:** 1
- **puzzle-tier:** 1
- **spoiler:** progression

### Deprogramming

- **id:** deprogramming
- **hidden:** no
- **trigger_type:** discovery
- **trigger:** free a mind-controlled human with Mindjack.
- **missable:** no
- **ponr-window:** n/a
- **prereqs:** Mindjack (scan a Telepath or a mind-controlled human)
- **vector-binding:** `puzzles/achievement_setups.md`
- **source:** P1 research (prey_p1.result.md) 2026-10-19, P1[1], P1[11]
- **confidence:** high
- **enemy-tier:** 1
- **puzzle-tier:** 1
- **spoiler:** progression

### Tee One Up

- **id:** tee_one_up
- **hidden:** no
- **trigger_type:** discovery
- **trigger:** kill an enemy while it is held in Lift Field (scan a Poltergeist; PowerPyx mentions scanning 3).
- **missable:** no
- **ponr-window:** n/a
- **prereqs:** Lift Field
- **vector-binding:** `puzzles/achievement_setups.md`
- **source:** P1 research (prey_p1.result.md) 2026-10-19, P1[1], P1[2]
- **confidence:** high
- **enemy-tier:** 1
- **puzzle-tier:** 1
- **spoiler:** progression

### Escape Velocity

- **id:** escape_velocity
- **hidden:** no
- **trigger_type:** discovery
- **trigger:** launch yourself 20+ metres as a morphed object in normal gravity: Mimic Matter I plus Kinetic Blast I off the roof of Alex's Office.
- **missable:** no
- **ponr-window:** n/a (Exterior is zero-g; use the Arboretum hill before the last missions begin)
- **prereqs:** Mimic Matter I, Kinetic Blast I
- **vector-binding:** `puzzles/achievement_setups.md`
- **source:** P1 research (prey_p1.result.md) 2026-10-19, P1[2], P1[26]
- **confidence:** high
- **enemy-tier:** 1
- **puzzle-tier:** 1
- **spoiler:** progression

### It's Alive!

- **id:** its_alive
- **hidden:** no
- **trigger_type:** discovery
- **trigger:** create a Phantom with Phantom Genesis (Weaver scan) on a human corpse.
- **missable:** no
- **ponr-window:** n/a
- **prereqs:** Phantom Genesis
- **vector-binding:** `puzzles/achievement_setups.md`
- **source:** P1 research (prey_p1.result.md) 2026-10-19, P1[1], P1[11]
- **confidence:** high
- **enemy-tier:** 1
- **puzzle-tier:** 1
- **spoiler:** progression

### Thoughts Can Kill

- **id:** thoughts_can_kill
- **hidden:** no
- **trigger_type:** discovery
- **trigger:** use Psychoshock on a human (a mind-controlled human works; Telepath scan).
- **missable:** no
- **ponr-window:** n/a
- **prereqs:** Psychoshock
- **vector-binding:** `puzzles/achievement_setups.md`
- **source:** P1 research (prey_p1.result.md) 2026-10-19, P1[1], P1[2]
- **confidence:** high
- **enemy-tier:** 1
- **puzzle-tier:** 1
- **spoiler:** progression

### Ball Lightning

- **id:** ball_lightning
- **hidden:** no
- **trigger_type:** discovery
- **trigger:** drop 2 or more Operators at once with Electrostatic Burst. The PowerPyx author needed 5; reported glitchy; no reliable spot recovered.
- **missable:** no
- **ponr-window:** n/a
- **prereqs:** Electrostatic Burst
- **vector-binding:** `puzzles/achievement_setups.md`
- **source:** P1 research (prey_p1.result.md) 2026-10-19, P1[1], P1[2]
- **confidence:** medium
- **enemy-tier:** 1
- **puzzle-tier:** 1
- **spoiler:** progression

### Intrinsic Value

- **id:** intrinsic_value
- **hidden:** no
- **trigger_type:** discovery
- **trigger:** recycle yourself: throw a Recycler Charge and walk into it without Recycler Shielding. Reported glitchy. On the GOG list; not among the 26 visible Steam rows.
- **missable:** no
- **ponr-window:** n/a
- **prereqs:** Recycler Charge (Ballistics Lab has 2)
- **vector-binding:** `puzzles/achievement_setups.md`
- **source:** P1 research (prey_p1.result.md) 2026-10-19, P1[2], P1[26]
- **confidence:** medium
- **enemy-tier:** 0
- **puzzle-tier:** 0
- **spoiler:** none

### A Friend in Need

- **id:** a_friend_in_need
- **hidden:** yes
- **trigger_type:** discovery
- **trigger:** complete "Assist Mikhaila Ilyushin" (Power Plant, near the elevators past the coolant room) within the 2-hour limit and recover her booster shots.
- **missable:** yes
- **ponr-window:** two in-game hours
- **prereqs:** Reboot visit to the Power Plant
- **vector-binding:** `sections/m12_reboot.md`
- **source:** P1 research (prey_p1.result.md) 2026-10-19, P1[2], P1[26]
- **confidence:** high
- **enemy-tier:** 2
- **puzzle-tier:** 2
- **spoiler:** late-game

### You Rang?

- **id:** you_rang
- **hidden:** yes
- **trigger_type:** discovery
- **trigger:** get 2-3 Typhon powers, kill the spawned Nightmare, wait for January's "Mixed Signals" call, repair the HWL console (Repair III, 8 spare parts), install the chip on the exterior satellite, then play "Satellite Signal: Attract Nightmare". Does not work in the Exterior.
- **missable:** no
- **ponr-window:** n/a
- **prereqs:** Typhon powers; Repair III
- **vector-binding:** `puzzles/nightmare_satellite.md`
- **source:** P1 research (prey_p1.result.md) 2026-10-19, P1[2], P1[26], P1[32]
- **confidence:** high
- **enemy-tier:** 1
- **puzzle-tier:** 1
- **spoiler:** progression

### Makeup Exam

- **id:** makeup_exam
- **hidden:** yes
- **trigger_type:** discovery
- **trigger:** in the NMD Simulation Lab, reset the tests at the guard computer and solve rooms A, B and C with Kinetic Blast, Mimic Matter and Remote Manipulation, in that order.
- **missable:** no
- **ponr-window:** n/a
- **prereqs:** Typhon powers; post-Detour
- **vector-binding:** `puzzles/makeup_exam.md`
- **source:** P1 research (prey_p1.result.md) 2026-10-19, P1[2], P1[26]
- **confidence:** high
- **enemy-tier:** 1
- **puzzle-tier:** 1
- **spoiler:** progression

### Coffee Break

- **id:** coffee_break
- **hidden:** yes
- **trigger_type:** discovery
- **trigger:** in Calvino's Workshop (keycard from his corpse in space), put the Tumbler from the red toolbox on the scale or console across the room; a secret panel opens (2 neuromods plus a cabin keycard).
- **missable:** no
- **ponr-window:** n/a
- **prereqs:** Calvino's Workshop keycard
- **vector-binding:** `puzzles/calvino_workshop_stash.md`
- **source:** P1 research (prey_p1.result.md) 2026-10-19, P1[33], P1[2]
- **confidence:** high
- **enemy-tier:** 1
- **puzzle-tier:** 1
- **spoiler:** progression

### Gift to the World

- **id:** gift_to_the_world
- **hidden:** yes
- **trigger_type:** discovery
- **trigger:** Igwe alive; Igwe's call in Before I Give You The Key starts "Gustav Leitner"; play the "Leitner Music Sample" near the marked picture in Crew Quarters room 104 and bring the Connectome to Igwe.
- **missable:** yes
- **ponr-window:** while Igwe is alive after his call
- **prereqs:** Adrift
- **vector-binding:** `puzzles/leitner_connectome.md`
- **source:** P1 research (prey_p1.result.md) 2026-10-19, P1[2], P1[26]
- **confidence:** high
- **enemy-tier:** 2
- **puzzle-tier:** 2
- **spoiler:** late-game

## Deferred -- Mooncrash DLC (P3)

Ten Mooncrash achievements are out of scope for this phase. Each stays a scaffold stub with `deferred-to: P3`, reason "DLC-locked; P3 covers DLC content". Names are verbatim from the stub list.

### Galaxy Brain

- **id:** galaxy_brain
- **source:** TrueAchievements Windows list, https://www.trueachievements.com/game/Prey-Windows/achievements (name only)
- **confidence:** medium
- **enemy-tier:** 1
- **puzzle-tier:** 1
- **spoiler:** dlc:mooncrash
- **status:** scaffold
- **deferred-to:** P3

### Squad Goals

- **id:** squad_goals
- **source:** TrueAchievements Windows list, https://www.trueachievements.com/game/Prey-Windows/achievements (name only)
- **confidence:** medium
- **enemy-tier:** 1
- **puzzle-tier:** 1
- **spoiler:** dlc:mooncrash
- **status:** scaffold
- **deferred-to:** P3

### Cryptomancer

- **id:** cryptomancer
- **source:** TrueAchievements Windows list, https://www.trueachievements.com/game/Prey-Windows/achievements (name only)
- **confidence:** medium
- **enemy-tier:** 1
- **puzzle-tier:** 1
- **spoiler:** dlc:mooncrash
- **status:** scaffold
- **deferred-to:** P3

### Psychostatic Efficiency

- **id:** psychostatic_efficiency
- **source:** TrueAchievements Windows list, https://www.trueachievements.com/game/Prey-Windows/achievements (name only)
- **confidence:** medium
- **enemy-tier:** 1
- **puzzle-tier:** 1
- **spoiler:** dlc:mooncrash
- **status:** scaffold
- **deferred-to:** P3

### Quantum Leap

- **id:** quantum_leap
- **source:** TrueAchievements Windows list, https://www.trueachievements.com/game/Prey-Windows/achievements (name only)
- **confidence:** medium
- **enemy-tier:** 1
- **puzzle-tier:** 1
- **spoiler:** dlc:mooncrash
- **status:** scaffold
- **deferred-to:** P3

### I'm Your Biggest Fan

- **id:** im_your_biggest_fan
- **source:** TrueAchievements Windows list, https://www.trueachievements.com/game/Prey-Windows/achievements (name only)
- **confidence:** medium
- **enemy-tier:** 1
- **puzzle-tier:** 1
- **spoiler:** dlc:mooncrash
- **status:** scaffold
- **deferred-to:** P3

### Apex Predator

- **id:** apex_predator
- **source:** TrueAchievements Windows list, https://www.trueachievements.com/game/Prey-Windows/achievements (name only)
- **confidence:** medium
- **enemy-tier:** 3
- **puzzle-tier:** 3
- **spoiler:** dlc:mooncrash
- **status:** scaffold
- **deferred-to:** P3

### Three-Body Problem

- **id:** three_body_problem
- **source:** TrueAchievements Windows list, https://www.trueachievements.com/game/Prey-Windows/achievements (name only)
- **confidence:** medium
- **enemy-tier:** 1
- **puzzle-tier:** 1
- **spoiler:** dlc:mooncrash
- **status:** scaffold
- **deferred-to:** P3

### Contract Fulfilled

- **id:** contract_fulfilled
- **source:** TrueAchievements Windows list, https://www.trueachievements.com/game/Prey-Windows/achievements (name only)
- **confidence:** medium
- **enemy-tier:** 1
- **puzzle-tier:** 1
- **spoiler:** dlc:mooncrash
- **status:** scaffold
- **deferred-to:** P3

### No One Left Behind

- **id:** no_one_left_behind
- **source:** TrueAchievements Windows list, https://www.trueachievements.com/game/Prey-Windows/achievements (name only)
- **confidence:** medium
- **enemy-tier:** 1
- **puzzle-tier:** 1
- **spoiler:** dlc:mooncrash
- **status:** scaffold
- **deferred-to:** P3

## Sources

- https://steamcommunity.com/stats/480490/achievements (canonical Steam list; partial render on 2026-10-19)
- https://api.steampowered.com/ISteamUserStats/GetGlobalAchievementPercentagesForApp/v0002/?gameid=480490&format=json (live count 58, 2026-10-19)
- https://www.trueachievements.com/game/Prey-Windows/achievements (mirror used for the full name list)
- https://www.supercheats.com/prey-2017/achievements (Xbox list cross-check)
- https://www.powerpyx.com/prey-trophy-guide-roadmap/ (triggers); https://vgtimes.ru/games/prey/achievements-and-trophies/gog/ (GOG list, ru site with English names)
