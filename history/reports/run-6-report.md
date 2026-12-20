# Agile Loops run report: IAI, run 6 — Music Play

- **Versions completed:** v156 to v191 (6 × 6). All 36 rounds were kept.
- **Winning version:** v191, the release candidate.
  - After the run, the PM added one hotfix, **v192**, which is now the default and what the artifact holds.
  - Inside the claude.ai artifact, Save poster now goes through the viewer's downloads capability. On a plain site it still uses the normal download link.
  - Before the release, the owner's download filename was also removed from the source comments of snapshots v175–v188 and from the timeline notes.
- **Most successful change:** the encounter director with momentum (v172 → v174 → v178).
  - Enemies are scored to the song, openings are sparse, and density builds with the song's momentum.
  - Men step in on the beat: 95–100% within 50 ms, up from 29–35%.
  - Combined with the song clock as master (stepped |max| 8.3 ms, 0 misses), this met Samuel's second request, which the midpoint review had judged only partly met.
- **Experiment moved away from:** the first demo track, "Ink and Thunder" (taiko, 126 BPM, v162).
  - Samuel supplied the song he wanted instead, so it became a banjo re-creation of "The Bait Shop Rag" (v168).
  - "Neon Tide" was then added as an original 128 BPM showcase (v173), because the 92 BPM rag shows the sync too slowly.
  - Also reversed: v174 moved the biggest set-piece to the first peak. v180 gave it back to the strongest drop.
- **Couldn't verify:**
  - Nothing heard by ear: the mix, the demo tracks, the sword sounds over music.
  - No real phone, tablet or GPU.
  - Real tab-audio and microphone capture; whether Spotify's DRM audio can be captured; real capture latency.
  - Capture inside the claude.ai artifact sandbox. It is handled as blocked, with a message to open the game in its own tab.

## How it was run

The main session acted as project manager. It wrote the briefs, integrated the work, reviewed each cycle, and kept the repo and the artifact.

| Role | Model | Delivered |
|---|---|---|
| Core integrator (one per cycle) | Opus | All 36 rounds; the only editor of the game |
| Demo composer | Sonnet | Ink and Thunder (retired); the Bait Shop Rag (piano, then banjo at Samuel's request); Neon Tide |
| Live-listen prototyper | Sonnet | The real-time beat tracker behind Listen along |
| Timing measurer | Sonnet | Contact timing for every draw (`leadFor`) |
| Film recorder | Sonnet | `film.py`: MP4 films with the song muxed in, plus contact sheets |
| Independent reviewers | Opus | Midpoint (v173) and final (v185). Final verdict: all three requests met, no release blockers |

## Cycle highlights

- **Cycle 1 (v156–161):**
  - Menu entry, file and drag loading, offline analysis.
  - Audio-clock sync and a beat-locked autopilot.
  - The drop set-piece; standoffs in quiet passages.
- **Cycle 2 (v162–167):**
  - Phrase director using the whole move palette, every move synced.
  - Phone sky: song title and a beat moon.
  - Music volume.
  - Hitstop made presentation-only in Music Play.
- **Cycle 3 (v168–173):**
  - Banjo demo.
  - Phrase shape; camera devices placed by the score.
  - Phone fighters 30% larger.
  - The MUSDIR encounter director.
  - Two demos.
- **Cycle 4 (v174–179):**
  - Momentum measure: sparse openings, ramping builds.
  - Song names from file tags.
  - Fewer emergency spawns.
  - Results poster with Save PNG.
  - Entrances on the beat.
  - A real Music Play button; edge-case messages.
- **Cycle 5 (v180–185):**
  - Drops ranked by impact.
  - Listen along (beta).
  - Per-section tempo.
  - Accent-driven reinforcements.
  - Portrait ink score lane.
  - Faster drops in Listen along.
- **Cycle 6 (v186–191):**
  - Score lane setting.
  - Memory and timer hardening.
  - Listen along relocks in about 3–5 s after a tempo change.
  - Release fixes from the final review.
  - Thinner peak crowd.
  - Release candidate.

## Final regression (v191)

| Check | Result |
|---|---|
| Harness | ERRORS none |
| play.py | ERRORS [] on desk and phone |
| Duel bench | Masher dies at 8.2–9.1 s; reader wins in 39.1 s with 0 HP lost |
| Sync (stepped), Never / Neon / Rag, desk and phone | 0 misses; p95 7.8–8.1 ms; max 8.3 ms |
| Entrances on the beat | Never: desk 100%, phone 97% |
| Listen along (simulated stream) | t120: 95% within 50 ms; Never 120–165 s: 100% within 50 ms |
| Featured versions | All open without console errors, and Music Play starts |

## Starting brief for the next run

Strongest: v192 (v191 plus the artifact poster-save hotfix).

**Protect:**
- The song clock as master.
- The Setsuna at 142.67 s and the Mugen at about 210 s in Never.
- Sparse openings and momentum-driven density.
- Entrances on the beat.
- Per-section tempo.
- The capture-refusal and sandbox paths.
- The results poster.
- The normal game.

**Open questions:**
1. A real-device session with sound.
2. Real Listen along on Spotify and YouTube tabs and a real microphone, to calibrate the latency.
3. Peaks still read busy on desktop. Try depth layers or background fights.
4. Samuel's verdict on the ink score lane.

**Ambitious direction:** an in-browser "music video export", or stages driven by the song (palette, weather and time of day from its key, tempo and sections).
