# Agile Loops run report: IAI, run 10 (animation)

- **Versions completed:** v251 to v286 (6 × 6). All 36 rounds were kept; five rounds of the last cycle were verification that changed nothing in the game.
- **Winning version:** v286, the release candidate (now the default; its game code is v281's).
- **Most successful change:** the chance variations built as different drawings of the same move (v254 Uragiri, then v260 Tsumuji, v261 Kuruma, v263 Kagero, v264 Maikaze, v267 Kawarimi).
  - Each one replaces how a move looks and never when it lands. With a variation forced, the game's state is equal frame by frame to the plain move in fifteen line-ups at two screen sizes.
  - In Music Play every cut stays where it was: on two whole songs every cut's distance from its planned time is identical to v250's (168 cuts, mean +0.07 ms; 131 cuts, mean -0.22 ms).
  - The teleport came out of the same idea three ways: Uragiri (he is gone and standing behind the man), Kawarimi (a man mid-swing cuts an afterimage and is cut from behind), and the Kage's own blink behind the samurai (v269), which is the one round that changes what the player has to do. An arena bot with a 250 or 400 ms reaction lost no life to a blink in any of its runs (5 to 17 blinks in each).
- **Experiment moved away from:** v279, a faster head turn as the cue that a Kage is behind him. Filmed before and after, the two strips could not be told apart, so it was taken out and he now turns his whole body. Also not attempted: a teleport feint for the Ronin, because no bot of mine can fight his duel and its fairness could not have been measured.
- **Couldn't verify:**
  - Nothing was seen on a real phone or by a person. Every film strip was read frame by frame in headless Chromium, which shows poses and spacing but not how the motion feels at speed.
  - Whether a person reads the Kage's side switch in time (the bot always knows the side).
  - Sound: which sounds fire on which frame was logged; nobody has listened.
  - Frame cost on a real phone (software rendering only; no difference from v250 beyond noise).
  - Whether running enemies' feet slide.

## What changed, by request

1. **Smoother, with in-between frames and detail:** tweened poses for every cut (v251), a three-drawing step (v252), the blade seen going home (v253), cloth that trails and settles (v255), standing life (v256), footwork with planted feet (v277); for the enemies a coil, chop and recovery (v257), a walk (v258), reactions to being hit (v259, v271), the archer's draw and the Kage's dive (v272); the samurai's own hurt and fall (v262).
2. **New attack animations by chance:** Tsumuji (Midare), Kuruma (Tsuiraku), Kagero (Kazekiri), Maikaze (Kamaitachi), about three times in ten, never twice running, each with its own name plate (v268), in battle and in Music Play (v265).
3. **Teleports behind you:** Uragiri on a tap at a lone man (v254, Music Play form v266), Kawarimi when that man is mid-swing (v267), chain links that blink from the fourth (v273), and the Kage who does it to you from wave 4 (v269, v270, v274, v279).

## Cycle highlights
- Cycle 1 (v251-256): the samurai's own motion: tweens, the step, noto, the first teleport, cloth, standing life.
- Cycle 2 (v257-262): the enemies move and react; Tsumuji and Kuruma; the samurai's hurt.
- Cycle 3 (v263-268): Kagero, Maikaze, the variations in Music Play, Kawarimi, name plates.
- Cycle 4 (v269-274): the Kage teleports behind you, measured as fair; archer and Kage animated through; blink chain links; a hide that slow motion could stretch was capped.
- Cycle 5 (v275-280): frame cost, reduced motion, footwork, sounds, the turn to face the Kage, a full review pass.
- Cycle 6 (v281-286): verification at every screen size and setting; one fix (Kagero waits for the camera on an upright phone); release candidate.

## Starting brief for the next run
Starting brief for a future run (after run 10, v251-v286, animation). Strongest: v286 (release candidate; the game code is v281's). Protect: hit timing and input timing (same.js: per-frame state equal to v268 with variations silenced, and each forced variation equal to its plain move), Music Play sync (every cut's offset from its planned time identical to v250 on two songs: 168 cuts mean +0.07 ms on song 0, 131 cuts mean -0.22 ms on song 2), the rule that anything hiding the samurai is capped in real time, reduced motion (turned figures and hidden runs off; Uragiri, Kawarimi with its afterimage, Tsumuji and the Kage's blink stay), the variations' odds table VAR and 'never twice running', the 450 ms tell on the Kage's blink. Open: (1) Samuel has not yet played any of run 10; his taste decides the odds in VAR (0.3 each, Kawarimi 0.6 when a man is mid-swing, Kage blink 0.4) and whether any variation should go. (2) Human checks nobody could do here: whether a person reads the Kage's side switch in time on a phone, how the new swishes and the blink's chime sound, frame rate on a real phone. (3) On an upright phone plain Kazekiri outruns the camera for about 11 frames (older than this run); Kagero now waits for the camera, the plain move does not. (4) Kasumi, Senba and Mugen have no variation. Ambitious direction worth trying: give the Ronin a teleport feint in the duel, which needs a duel bot first so its fairness can be measured the way the Kage's was; or a second enemy with a signature move of its own (the Oni or the spearman). Tools: project files 'Test scripts run 10' (film.js, same.js, ver.js, kb.js, lum.js, freq.js, keys.js, play3.js with mpsum.py, mfilm.js, bot.js, perf.js, feat.js, fin.py).
