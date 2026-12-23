# Agile Loops run report: IAI, run 11 (smoothing Music Play)

- **Versions completed:** v290 to v325 (6 × 6). 35 rounds kept and one combined (v321). The last three rounds are verification and change nothing in the game; the game code of v325 is v322's.
- **Winning version:** v325, the release candidate (now the default).
- **Most successful change:** the men run in from outside the frame and land on the beat (v290, then v291, v293, v294, v306).
  - Before, between 111 of 124 and 511 of 579 men per song were first seen already standing inside the picture. Now none are, on all six songs.
  - It is a drawing offset only (`e.eo`): where a man is for the game, when he can be cut and when he dies are unchanged, so every cut in every song is on the same time as in v289.
- **Experiment moved away from:**
  - v321, a limit of two large gestures at once among the waiting men. Measured first: three or more at once happens in 2.7% of frames, and the limit removed 60% of all large gestures. Taken out; only the part that makes the shock step fade with distance was kept.
  - v305's first plan, spreading clumps of men apart in the drawing. Measured first: waiting men already stand 15 units or more apart (median 20 to 24). Dropped before building; the round went to the men about to be cut reacting first.
  - A kneeling wait for long quiets (planned for v321). The longest stretch he stands upright is now 4.0 s, so it would never be seen. Not built.
- **Couldn't verify:**
  - Nothing was seen on a real phone or by a person. Every film was read as stills in headless Chromium, which shows poses and spacing but not how motion feels at speed.
  - The ending was not tested in Listen Along.
  - Sound: nothing was listened to. The ending's timing against the audio is from the stepped clock, not from hearing it.
  - Frame cost on a real phone (software rendering only; no difference from v289 beyond noise).
  - Whether the pivot reads on a quick battle tap, where the turn lasts 190 ms and a cut usually covers it.

## What changed, by finding

1. **Entrances.** Men run in from outside the frame and arrive on the beat (v290), each in his own way (v291), their legs settle once on their marks instead of flickering between walking and waiting (v293), the ranks have depth on a phone (v294), and a man plants himself on arrival with a dip and dust (v306). Under reduced motion they fade in instead (v295).
2. **Recovery into the next guard.** He stays low between cuts instead of standing up and crouching again (v292); upright bobs on Look It Up fell from 67 to 3. In the battle the same low recovery follows a cut for 360 ms, 520 after Tsuiraku (v309).
3. **Standing life you can see on a phone.** His gestures when there is room (a hand to the brim, a breath, the guard eased out, a foot slid back; v296), a gust that crosses the field in the quiet (v297), the waiting men's big gestures and different ready stances (v298, v299), and the gathering before a big cut: he sinks, the hat tips, the scarf lifts (v300).
4. **Men who react.** A recoil step when the man beside them falls (v302), bracing as he gathers (v303), survivors give ground after a big cut (v304), the men a cut is about to take rear up, guard or lunge 0.34 s before it (v305). Share of frames in which a living man is doing something other than standing or walking: 42 to 57% (was 3 to 6%).
5. **Tsuiraku.** A crouch, then a black figure leaps to where he reappears with the scarf trailing, dust at his feet (v308, v312, v320).
6. **The pivot.** A turn is a body turning, with near and far limbs at different depths, in place of a flat flip through a line (v310); the men turn the same way (v311).
7. **An ending.** When the plan is spent the men who are left break and run, nearest first (v314); he sheathes for the last time, upright before him with his head bowed, straightens, and a gust crosses as he holds his hat (v315); the frame eases in and the card waits for him (v316); it is fitted to what is left of the song (v317); tested at its edges (v318), and it never comes up over a pause, while a tap after the music has ended brings it at once (v322).

## What was protected, and how it was checked on the final code (v324)

- Music Play sync: six songs at 390x844 and Look It Up at four more sizes and under reduced motion; cuts, misses, mean and largest distance from the planned time are identical to v289 (168, 74, 131, 160, 177, 53 cuts).
- Battle: state frame by frame equal to v289 on 33 situations at two sizes, apart from which sheathing flourish the idle clock picks, which differs between two runs of v289 itself.
- The blade rule: longest steel seen 23.0 of 46 units.
- Flashing: whole-screen brightness on seven moves equal to v289; he is outside the picture on the same 2 of 720 frames under alternating taps.
- Reduced motion: no drawing offsets, no leap figure, no pivot, no gust; poses at half.
- The game's dice: every new drawing uses its own dice.

## Cycle highlights
- Cycle 1 (v290-295): entrances, the low rest between cuts, depth in the ranks.
- Cycle 2 (v296-301): standing life: his gestures, wind, the men's gestures and stances, the gathering.
- Cycle 3 (v302-307): men who react: recoil, brace, giving ground, the marked men, planted arrival.
- Cycle 4 (v308-313): Tsuiraku's leap, the pivot for him and the men, the low recovery in the battle.
- Cycle 5 (v314-319): the ending: the rout, his last sheathing and the wind, the card and camera, fitting to the song's tail.
- Cycle 6 (v320-325): the leap's scarf, reactions thin with distance, the card and the pause, a last look, the matrix, release candidate.

## Starting brief for the next run
See `next_run_starting_brief` in `history/iteration-state.json`.
