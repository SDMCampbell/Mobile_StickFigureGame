# Agile Loops run report: IAI, run 13 (Make It Your Own)

- **Versions completed:** v366 to v401 (6 × 6). All 36 rounds kept. The last round is this report and changes nothing in the game; the game code of v401 is v400's.
- **Winning version:** v401, the release candidate of v400 (now the default).
- **What was asked (owner, 2026-12-24):** a tick box "Make It Your Own" at the bottom of Music Play, just above the song's line. Ticked, text appears in the sky below the moon and above the samurai and the men, "Tap along to make your own", encouraging the player to tap, and a new, blank timeline appears above the song's line. Each tap puts a symbol on that timeline where a slash will be. After the full song, a "My version" button plays the song through with the taps as the key for the attacks. A mockup came first; his answers to its three questions: the tap line is a close-up while the song plays and the whole song when it is paused or over; taps are kept on the device; whether My version needs the full song was left to the builder.
- **What exists now:**
  - The box, on a row above the song's line (press it, or Y). Ticked, the row steps up and a line of the last eight seconds appears under it; the sky says "Tap along to make your own" and, once he taps, answers with a word that changes as his count grows.
  - Every press anywhere on the screen (or Space, an arrow key, A or D) is a tap at that place in the song, drawn as a slash mark on the line and as a ring where the finger landed. Tapping over a stretch again replaces what was there.
  - Paused, the line becomes the whole song, on the pause screen's song bar. The end card has a YOUR TAPS row with the whole song's marks and a guarded Start over.
  - Taps are kept on the device per song (the twelve most recent songs), and are back when the song is picked again.
  - My version: on the end card, on the box's row once there are taps, or V. The song plays again and every tap is cut within half a frame of where it was tapped. A fast run of taps becomes one many-cut draw with a hit on each tap; a tap after a long silence is a standoff; a tap with room around it takes a great draw; a tap that falls where the game had a draw of its own takes that draw. Back to tapping returns to the place he was watching, box ticked.
- **Most successful change:** the plan written from his taps (v375, then v377 to v379 and v398). `mioPlan` writes the same kind of plan the game's own director writes, so everything built in earlier runs (the men walking in, the camera, the ring round the moon, the end of the song) works for his version without a second copy of any of it.
  - Ten songs, 1837 human-like taps: 1837 cut, each within 8.3 ms of its tap (v398).
  - A tap on every beat of five songs: 378, 430, 447, 334 and 192 taps, all cut (one tap of 430 was dropped as late in one of four runs made while the test machine was loaded).
  - Bursts of four fast taps on three songs: 150, 89 and 51 bursts, each one four-cut draw, on time.
- **The rule held every round:** with the box never ticked, Music Play is what it was in v365. All ten example songs have the same plan and cut times (167, 74, 121, 162, 174, 53, 54, 154, 124 and 54 cuts, no misses), and two songs compared frame by frame from runs made alone differ in 0 of 5607 and 0 of 3689 frames (v396, again on the final file in v400).
- **Experiments moved away from:**
  - v375's first plan, a plain step for every tap. It answered every tap but every cut looked the same; v377 to v379 gave taps the game's own draws, fast runs and standoffs.
  - v378, Midare for every fast run. Midare always makes four cuts, so runs of two or three taps got cuts nobody tapped. Kept: Kazekiri with one hit per tap, Midare only for exactly four.
  - A My version plate on the pause screen. Dropped before it was built: there is no room for a sixth plate on a phone held sideways. The row's button (v380) does the job.
  - v393's first speed figures. Frames measured one after another showed the feature doubling the frame time; measured in turn on the same frame it costs under 3%.
- **Decisions made by the builder, for the owner to judge by playing:**
  - My version needs no full song: any number of taps will do, and where his taps end the sky says so.
  - While he taps, the samurai fights the game's version of the song; his own cuts are seen in My version.
  - A hand that is steadily early or late (60% of taps within 35 ms of the same offset from the beat) is shifted onto the beat, by at most 120 ms (v383).
  - During a take, a press that lands on the box or the song's line within 1.2 s of the last tap counts as a tap (v389).
  - The phone buzzes for his taps, not for the game's kills, while the box is ticked (v387).
  - From the top (v395): ticked after the song has begun, with nothing tapped yet, the row offers one press back to the first bar.
- **Faults found on the way that are older than this run:**
  - The end card was fitted to the screen before its poster was drawn; on a tablet held sideways the rows ran 32 to 92 px under the buttons in v365. Fixed in v397.
  - At 568x320 the END SONG plate of the pause screen runs off the bottom of the frame (v365 the same). Left alone.
- **Couldn't verify:**
  - Anything on a real phone or tablet: the delay between a finger landing and the tap being recorded, the buzz, how tapping along feels, frame rate. All presses were scripted in headless Chromium.
  - The sound, by ear.
  - Turning the phone was done by resizing the window.
  - Screen readers were checked through the page's live and help lines, not with VoiceOver or TalkBack.

## Cycle highlights
- Cycle 1 (v366 to v371): the ask, piece by piece. The box, the sky words, a tap kept, the close-up line, words that answer, the whole-song line when paused.
- Cycle 2 (v372 to v377): taps kept on the device, the end card's YOUR TAPS row and Start over, the plan from his taps, the My version button, a draw of its own kind for each tap. At v377 the ask worked end to end.
- Cycle 3 (v378 to v383): fast runs as one draw, variety where a tap has room, My version from the row, the end card on short phones, the poster stamped MY VERSION, a steady delay taken out.
- Cycle 4 (v384 to v389): a mark for every tap of a run, where his taps end and back to that place, great draws tall and gold, the buzz, words that say what taps are for, stray presses during a take.
- Cycle 5 (v390 to v395): reduced motion and keyboard only, songs with no steady beat, storage that fails, speed, the whole-song line on every pause screen, From the top.
- Cycle 6 (v396 to v401): proof. Ten songs with the box untouched, the whole path on eight screens, My version on all ten songs, turning the phone and leaving the tab, the release candidate, this report.

## Starting brief for the next run
Make It Your Own is complete as asked and untested by a person. Start from what the owner says after playing it on his phone. Likely subjects, in the order they would matter:
1. Timing on a real phone. If his cuts feel early or late against the song, measure it (a short tap-to-the-click screen) and store an offset per device; the steady-delay correction of v383 only works on songs with a beat grid.
2. What the samurai does while he taps. Now he fights the game's version. The alternative is a cut on each tap as it is made; it was not built because a cut needs its wind-up before the tap, which a live tap cannot give.
3. More say per tap: the side of the screen choosing the side of the cut, a held press for a bigger draw. Both change what a tap is, so ask first.
4. Changing taps without replaying: undo the last tap, or move and delete marks on the pause screen's whole-song line.
5. Taking a version off the device: a code or link that carries the taps for a song, so another player can watch it.
6. Small things left: a tap can still be dropped as late under heavy load (1 in about 1700 in a loaded test); the END SONG plate at 568x320; the pause screen's row on short phones is shown but takes no press.
Owed by another thread, not this run: the version record for the tenth song (Chordy's Got a Kid in Sumter), as the next number after this run merges.
