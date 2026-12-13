# 居合 IAI — a one/two-button samurai game

A browser action game built around iaijutsu: every attack is a draw from the sheath. It plays with two inputs (left and right) on desktop or a phone, and scales from a close-up duel at wave 1 to cutting through whole ranks by wave 10.

The whole game is one self-contained file, `index.html`. There is no build step and it loads nothing from the network.

## Play

Open `index.html` in a browser, or serve the folder:

```
python3 -m http.server 8000
```

| Input | Move |
|---|---|
| Tap ◀ / ▶ (A, ←, J / D, →, K; or touch either side) | Senkō: flash-step through the ranks |
| Tap in rhythm | Shukuchi: chained steps, faster and further |
| Hold ● / ●● / ●●● | Midare flurry / Tsukiage launcher / Kazekiri line cut |
| Both sides: tap / hold / long hold | Kamaitachi / Kasumi / Senba (stationary draws) |
| In the air: tap / hold | Sky cut / falling star |
| Full meter, hold to the red ring | Mugen |
| Gold ring on an Oni or the Ronin | Release as it shuts to counter |

Settings (O on the title or pause screen): reduced motion, screen shake, blood, sound, and kill-cam strength.

## What's in the repo

- `index.html`: the current game (v112).
- `versions/vN/index.html`: a playable snapshot of every iteration, v0 to v112.
- `versions/timeline.json`: notes on each iteration. The in-game ◆ VERSIONS screen (V on the title) reads this.
- `iteration-state.json`: checkpoint for the Agile Loops iteration runs that produced the snapshots.

## Deploying as a static site

Any static host works: serve the repository root as-is, with no build command. If you don't want the development history on the public site, leave `versions/` out of the deploy; the game itself only needs `index.html`.
