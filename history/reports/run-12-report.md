# Agile Loops run report: IAI, run 12 (instrumental parts in Music Play)

- **Versions completed:** v327 to v362 (6 × 6). All 36 rounds kept. The last round is this report and changes nothing in the game; the game code of v362 is v361's.
- **Winning version:** v362, the release candidate (now the default).
- **What was asked (owner, 2026-12-24):** "Let's do 1, but then when there are quiet instrumental parts we'll do a hybrid 2/3/4 where he does still do some attacks, but he does a lot more movement during the instrumental parts while the camera pans out - so he's doing a lot of flash steps around, dodges, jumps all around, etc." Read as: sung parts keep plainer cuts; loud instrumental parts (solos) take the showpiece draws; quiet instrumental parts get a drawn-back camera, fewer cuts and a lot of movement between them.
- **Most successful change:** the quiet part's movement (v333 to v336, then shaped in cycles 3 to 5). In a quiet instrumental passage the frame draws back and, between the cuts, he flash-steps to either side of the waiting men, leaps over their heads, and when a man swings at him he sways back from it, ducks under it, leaps over the man or is suddenly behind him.
  - Doog Goes Round's 50 s of quiet parts now hold 22 flash steps, 10 leaps, 5 ducks, a sway and 8 swings by the men: 8.9 movements in every 10 s, where v326 had him standing on his mark.
  - It is a drawing offset only (`MUS.ro`): where he is for the game never changes, he is home at least 0.42 s before every cut, and every cut in every song lands on the same time as in v326.
- **Experiment moved away from:**
  - v356, first two tries. Men walked straight through him in 18% of the frames of a quiet part. Swaying aside as they passed never fired, and forbidding every place that lay in a walking man's road halved the movement (8.5 to 5.4 moves in 10 s; Country Yeet 7.3 to 3.0). Kept instead: leaps avoid such places, and when a walker reaches him he slips behind the man or leaps home over him. Overlap fell to 2% and the movement stayed at 8.9.
  - v338's rule that reduced motion keeps v326's staging in a quiet part. Reversed in v355: the standoff's black bars and slow creep were themselves motion; the quiet part now gets the wide frame, still, and none of the movement.
  - v346's ring step at 7 units on every bar: not visible on a phone. Kept at 11 units and every other bar at fast tempos; it is still a small thing.
- **A fault found on the way that is older than this run (v358):** with the kill camera set to Off, the time-stop draw was released 465 ms early, and on wide screens about 65 flash steps a song about 145 ms early. The release timing allowed for a slow-motion camera that the setting had switched off. Fixed; with the default setting nothing changes.
- **Couldn't verify:**
  - Nothing was seen on a real phone or by a person. Films were read as stills in headless Chromium, which shows poses, spacing and framing but not how the movement feels at speed, or whether it is too much.
  - Sound: the four new movement sounds were measured (17 to 24 dB under a cut), not heard.
  - Frame cost on a real phone. In software drawing the quiet part costs no more per frame than v326 (median 2.9 to 3.1 ms against 3.2 to 3.3).
  - How the voice detector's mistakes look in play. A solo sax or piano can read as singing (measured in v326), and such a passage is then staged as sung.
  - Whether the ring step and the opening gust can be seen at all on a phone.

## What changed

1. **The song's parts (v327).** Every bar is sung, solo (unsung and loud), quiet (unsung and quiet for at least two bars and 3.5 s) or a short gap (`musParts`). The plan writes the part onto each cut.
2. **Sung parts are plain; solos are showpieces (v327 to v331).** Where it is sung, draws are taken plain. In a solo every draw that has a showpiece version takes it, and every other step through a rank is the vanishing step. A solo of four bars or more starts the phrase again. A song that is mostly instrumental has no solo: the share falls back to three in ten so the showpieces stay special. On the six example songs: 0, 0, 1, 4, 0 and 12 showpieces in the sung parts (Benjamin Button Disease has no solo, so it keeps the old three in ten), and 33 of 52, 9 of 11, 5 of 8, 10 of 14, 15 of 22 in the solos.
3. **The quiet part's frame (v333, v347, v349, v357).** The camera draws back (to 0.7, 0.8 on an upright phone), sooner in a short passage, with a gust and a breath as it opens. No black bars or slow creep there. The kill camera setting is respected.
4. **The movement (v334 to v336, v339 to v343, v348, v350, v354, v356).** Flash steps to places beside waiting men, leaps over them (the man ducks and looks up), a flurry of three flash steps inside one unit. Choreographed as approach, the man's cut, the answer: the answers go round five (sway, duck, sway, leap over, flash to the far side). Men who walk through his place are slipped behind or leapt over. He appears 42 to 46 units from a man, never on top of one.
5. **The quiet part's cuts (v337, v345).** Men come onto the field early so there is somebody to move among; the cuts go round four kinds of lone-man step, every other one a showpiece.
6. **Small things (v341, v346, v351).** Four quiet sounds for the movement; the waiting men step in and back with the bar; one afterimage a step, and none on leaps, when the device is struggling.
7. **Holding its shape (v344, v353).** On landscape and desktop screens the reach is capped and he never leaves the picture (nearest 198 px from an edge; 32 px on an upright phone).
8. **Reduced motion (v338, v352, v355).** None of the movement; the quiet part gets the wide frame, still. Switched on in the middle of a move, he is on his mark at once.
9. **A copied cut knows its source (v360).** For checking the hook's repeats.

## What was protected, and how it was checked on the final code (v360, v361)

- Music Play sync: six songs at 390x844, 844x390 and 1280x800, and under reduced motion: every planned cut made (upright: 167, 74, 121, 162, 174, 53), misses 0, largest distance from the beat 17.3, 24.0, 22.0, 20.0, 18.3, 8.7 ms, the same as v326. Camera setting light, cinematic and off: the same.
- Six older test songs played from files: 96, 92, 260, 73, 95, 96 cuts all made, largest 21.7 ms.
- The hook's repeats (v326): 108 copied cuts on five songs, each the same draw drawn the same way as its source.
- Battle: state frame by frame against v326 on 52 situations at two sizes: 91 of 104 identical, 13 differ only in the test clock's column, as a build does against itself.
- The blade rule: longest steel seen 23 of 46 units, over every move and over two songs' quiet parts.
- Interruptions: skip away mid-movement and back, quit mid-leap and start a battle, pause mid-leap, mid-swing and mid-duck, the ending's edge cases: 0 errors.

## Cycle highlights
- Cycle 1 (v327-332): the parts of a song; plain where sung, showpieces in the solo, the vanishing step.
- Cycle 2 (v333-338): the quiet part: the wide frame, flash steps, the leap, the dodge, men to move among.
- Cycle 3 (v339-344): choreography, the sway that clears the stroke, sounds, the man under the leap, the duck, wide screens.
- Cycle 4 (v345-350): the quiet part's cuts in kinds, the ring's step, the flurry, the wind, most cuts dodged in place.
- Cycle 5 (v351-356): trying to break it: frame cost, pause and seek, files, room beside a man, reduced motion's frame, men walking through him.
- Cycle 6 (v357-362): the camera setting, the older timing fault with it off, notes and README, the matrix, release candidate, this report.

## Where to see it
Doog Goes Round opens with 36 s of quiet part and has another at 50 s; its solos are at 41 s, 109 s, 168 s and 252 s. Country Yeet has quiet parts at the very start, at 11 s and from 161 s to the end, and a solo at 150 s. Look It Up and Dani's Eyebrow have no quiet part, so only their solos differ.

## Starting brief for the next run
See `next_run_starting_brief` in `history/iteration-state.json`.
