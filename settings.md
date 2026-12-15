# Prey -- Settings

**status:** research-integrated <!-- scaffold | research-integrated | live-observed | reconciled -->
**last_reconciled:** 2026-10-19
**research_run:** P1 2026-10-19

Organized by what the setting affects. Exact in-game menu tab names were not confirmed by the research (PCGamingWiki lists settings, not menu tabs), so no per-tab headings are given; menu paths are unverified until live observation. Source for all rows: PCGamingWiki (page last edited 2026-10-07) unless noted.

## Perception and difficulty-relevant settings

- FOV: 60-120 degrees horizontal in-game; it scales Vert- on ultrawide. `cl_hfov` in `game.cfg` (default 85.5656). The reticle sits below centre (`g_reticleYPercentage` default 0.575) and shifts further down on ultrawide, "making the game harder to play".
  _source: P1 research (prey_p1.result.md) 2026-10-19, P1[9] https://www.pcgamingwiki.com/wiki/Prey_(2017) · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_
- Exception to "anti-aliasing is cosmetic": turning anti-aliasing off or using FXAA disables object highlighting, the outline that helps spot interactables and possibly mimics.
  _source: P1 research (prey_p1.result.md) 2026-10-19, P1[9] · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_
- Motion blur has no in-game toggle in the PCGamingWiki capture; it is set by `autoexec.cfg` (`r_MotionBlur = 0`, or `r_MotionBlurCameraMotionScale = 0.0`).
  _source: P1 research (prey_p1.result.md) 2026-10-19, P1[9] · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_
- Frame rate is capped at 144 FPS. `sys_MaxFPS` in `game.cfg` changes it; a value of 0 caps at 60.
  _source: P1 research (prey_p1.result.md) 2026-10-19, P1[9] · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_
- No native HDR (mod only) and no colourblind mode. Subtitles and closed captions exist.
  _source: P1 research (prey_p1.result.md) 2026-10-19, P1[9] · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_
- Audio: separate volume sliders, but not all sounds, especially dialogue, follow them; setting any below 100 breaks the mix. There is no master volume.
  _source: P1 research (prey_p1.result.md) 2026-10-19, P1[9] · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_
- Difficulty and gameplay options include Story Mode and Survival Mode (added in patch 1.06). Survival adds weapon jamming. Weapon degradation and suit damage options change what Repair I does. Difficulty does not affect achievements. Oxygen and bleeding hazards are described only in an unread search snippet.
  _source: P1 research (prey_p1.result.md) 2026-10-19, P1[12] Steam news, P1[20], P1[11], P1[2] · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_

A second Reddit title search for settings tips (motion blur, FOV) was refused by the permission system in the research run, so Reddit coverage of settings is missing.
