# 居合 IAI — a one/two-button samurai game

A browser action game built around iaijutsu: every attack is a draw from the sheath. It plays with two inputs (left and right) on desktop or a phone, and scales from a close-up duel at wave 1 to cutting through whole ranks by wave 10.

The whole game is one self-contained file, `public/index.html`. There is no build step and the page loads nothing from the network; the one exception is Music Play's example song in `public/music/`, fetched only when a player picks it.

## Play

Open `public/index.html` in a browser, or serve the folder (the example song needs it served):

```
python3 -m http.server 8000 --directory public
```

| Input | Move |
|---|---|
| Tap ◀ / ▶ (A, ←, J / D, →, K; or touch either side) | Senkō: flash-step through the ranks. Now and then the step stops time (Setsuna) |
| Tap in rhythm | Shukuchi: chained steps, faster and further |
| Hold ● / ●● / ●●● | Midare flurry / Tsuiraku (vanish, then fall on the thickest group) / Kazekiri line cut |
| Both sides: tap / hold / long hold | Kamaitachi (vanish, sheathe, a wave of cuts both ways) / Kasumi / Senba (stationary draws) |
| Full meter, hold to the red ring | Mugen |
| Gold ring on an Oni or the Ronin | Release as it shuts to counter |

Settings (O on the title or pause screen): reduced motion, screen shake, blood, sound, and kill-cam strength.

The title is a close-up of the samurai smoking a pipe in the rain, with one line of controls. BEGIN drops the pipe and the camera draws back into the fight. In Music Play (bring a song and he fights to it on his own) the ring round the moon shows each cut before he makes it, riding round to the red mark at the top. The game reads the song first: its beat and bars, its drops, where it is sung, and the hook that comes back; when the hook returns, the fight returns to what it did the first time. The three kinds of passage are staged differently: where the song is sung his draws are plain; in a loud instrumental passage (a solo) they take their showpiece forms; and in a quiet instrumental passage the camera draws back, the cuts thin out, and he fills the time between them with movement: flash steps about the field, leaps over the men, and dodges of the cuts they aim at him, which never land.

Make It Your Own: in Music Play a tick box just above the song's line lets the player tap out their own version of the fight. Ticked, the sky says "Tap along to make your own", and every press anywhere on the screen (or Space, an arrow key, A or D) is a tap, marked on a line of its own above the song's line: a close-up of the last few seconds while the song plays, the whole song when it is paused or over. The taps are kept on the device, per song; tapping over a stretch again replaces what was there. My version, on the end card and on the box's row, then plays the song with a cut on every tap: a fast run of taps becomes one many-cut draw, a tap after a long silence a standoff, and a tap that falls where the game had a draw of its own takes that draw. Steady tapping is read in figures so that the fight does not repeat itself: a few quick steps, then a Kamaitachi or a Kasumi on one tap, a leap where there is room, or a Midare spread over four taps with a different cut on each. A version need not cover the whole song: the box can be ticked half way through or unticked before the end, and My version then plays only the part that was made. It starts two and a half seconds before the first tap, jumps over any stretch where the box was off, and after the last tap the fight ends and the music fades. With the box never ticked, Music Play is exactly what it was.

## What's in the repo

- `wrangler.jsonc`: tells Cloudflare to serve `public/` as the site.
- `public/`: the site. Only this folder is deployed. It holds `index.html`, the current game (v406), and `music/`, the example songs for Music Play (Doog Goes Round, Look It Up, Country Yeet, Chord's Prayer, Dani's Eyebrow, Benjamin Button Disease, Just Did That, Mute Me, Bud, Athena Bean (Piano Brass) and Chordy's Got a Kid in Sumter, the owner's own).
- `history/`: the development archive. It is not deployed and nothing in the game links to it.
  - `history/versions/vN/index.html`: a snapshot of every iteration, v0 to v406 (v363 was a testing build that was not released and has no snapshot).
  - `history/timeline.json`: notes on what each iteration changed and why.
  - `history/iteration-state.json`: checkpoint for the Agile Loops iteration runs that produced the snapshots.
  - `history/reports/`: write-ups of individual iteration runs.

## Deploying

Serve `public/` as a static site with no build command. On Cloudflare Pages, set the build output directory to `public`.
