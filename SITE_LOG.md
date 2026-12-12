# Site update log

Each update records where every source project stood, so the next update only looks at what changed after this point.

## 2026-10-05 (initial build)

- Asteroid Miner: `3bd3c78` (2026-10-05)
- Vivarium: `e40e279` (2026-09-13)
- isfl-football-sim: `f370297` (2026-08-13)
- gamedev-studio-site: `9cc74fd` (2026-08-27)
- Rhythm Reader.html: modified 2026-10-05
- Fret Driller: `432fb38` (2026-10-05), live at /fret-driller/
- Asteroid Miner: not launched yet, no player numbers

## 2026-10-20

- Vivarium: `1a213e0` (2026-10-12)
- Fret Driller: `b457cfe` (2026-10-16), live at /fret-driller/
- Rhythm Reader: `4a3d7f1` (2026-10-07), now its own public repo, live at /rhythm-reader/
- isfl-football-sim: `5949409` (2026-08-27, README only)
- gamedev-studio-site: `2d267c2` (2026-08-27, README only)
- NFL Predictor (private repo, public page only): `303cf89` (2026-10-20); REPORT.md 2026-10-14, metrics_test.json 2026-10-14, latest picks_2026_wk07.json. Section added from REPORT.md.
- Asteroid Miner: not launched yet, no player numbers

## 2026-10-25

- Fret Driller: `6e6fb3e` (2026-10-25), live at /fret-driller/. Added the Jam page (backing band, chord tones by degree, chord parser).
- Vivarium: `f794f0e` (2026-10-20). Predator brains, guided tour and perf pass already covered by the 2026-10-20 evolved-brains section; no change.
- Rhythm Reader: `4a3d7f1` (2026-10-07), no change.
- NFL Predictor (private repo, public page only): `da96f21` (2026-10-25), weekly refreshes only; REPORT.md still 2026-10-14, held-out numbers unchanged.
- Asteroid Miner: no commits since the last update; not launched yet, no player numbers.
- Experience: added Computer Networks TA and Complex Problems student leader roles, set the Northrop SWE internship to Jun–Aug 2026, added the setup-time result. All from the current resume.
- resume.pdf: replaced with the current resume (Google Doc "Resume 1.7", exported 2026-10-25).

## 2026-10-28

- Asteroid Miner: `00c3a94` (2026-10-28) on `krish/overnight-2026-09-30`. Added two product beats (onboarding, design record) and refreshed engineering from updates 10-06 to 10-13 and DESIGN.md. Still not launched, no player numbers. Game screenshots are still from August.
- Vivarium: `f794f0e`. Text already current as of 10-20; swapped in a Mixed-mode screenshot showing brains.
- Fret Driller: `6e6fb3e`. Jam text already added 10-25; swapped in a Jam screenshot with the new theme.

## 2026-10-31

- Fret Driller: `646c918` (2026-10-30), live at /fret-driller/. Added a Jam paragraph: 23 tracks, 12 grooves, five chord sounds, Roman-numeral presets with a key picker, key cycle, My tracks. Screenshot unchanged.
- NFL Predictor (private repo, public page only): `e3fad57` (2026-10-30). REPORT.md correction of 2026-10-26 (leak found by the test suite): held-out accuracy 66.3% → 66.2%, log-loss 0.6242 → 0.6244. Added the leakage-test, sign-in picks/leaderboard and ratings/playoff-odds bullets from README.md and the public page. Calibration table and the 170-disagreement split are still the pre-correction REPORT.md figures (the report didn't restate them).
- Vivarium: `f794f0e`, no change.
- Rhythm Reader: `4a3d7f1`, no change.
- isfl-football-sim: `5949409`, no change.
- gamedev-studio-site: `2d267c2`, no change (no new devlog posts).
- All six Pages sites return 200 and the site links to each.

## 2026-11-05

- Built on `site-update/2026-10-31` (PR #2, still open), so this branch includes that update.
- Vivarium: `786be69` (2026-11-04) on `claude/sweet-planck-lhh90j`; `main` and the live game are still `f794f0e`. Added a "From game to research instrument" block from `docs/SUMMARY.md`: MVT result (6 paired seeds, plastic, mostly evolved), many-eyes null, measurement traps, Field tab (focal/scan/trays), class link, handouts, cloud+local session split. Marked as not in the live build yet. Date chip now Sept – Nov 2026. No new screenshot (Field tab not captured).
- Fret Driller: `f9ff54b` (2026-11-02) is 10 commits ahead of `origin/main` and unpushed (hardening run: 120 Node tests, Bossa Db/Ab crash fix, damaged-save recovery, phone fixes). Live site still `646c918`, so no site change. Add a tests/hardening line once pushed.
- NFL Predictor (private repo, public page only): `622217a` (2026-11-05), weekly refreshes and scores through week 9 only; REPORT.md still 2026-10-26, no change.
- Asteroid Miner: no commits since the last update.
- Rhythm Reader `4a3d7f1`, isfl-football-sim `5949409`, gamedev-studio-site `2d267c2`: no change.

## 2026-11-07

- Added to `site-update/2026-11-05` (PR #3, still open, stacked on #2) instead of opening a third PR.
- Vivarium: `1683c54` (2026-11-04) on `claude/sweet-planck-lhh90j` (vivarium PR #1, open); `main` and the live game still `f794f0e`. Cycle 50 (`5dc49c7`) corrected "mostly evolved" to "partly mechanical, reliably evolved"; the foraging beat now says so. Added the cycle 48–49 risk result (no extra caution even right after sensing a threat). Field tab now has four methods (mark–recapture, `58d51a4`), a class results page (`cf5fb68`), an instructor quick-start (`e5d53c7`) and AA contrast (`05c260b`). Stats: 4 methods, 50 cycles over three days (LOOP_LOG, Nov 2–4).
- Fret Driller: local `f9ff54b` still 10 commits ahead and unpushed; `origin/main` and the live site still `646c918`. No change.
- NFL Predictor (private repo, public page only): `52da531` (2026-11-06). Weekly refreshes plus a training-window change (`0e18a60`, train from 2007); REPORT.md and metrics_test.json still 2026-10-26, so no site change.
- gamedev-studio-site: `2d267c2` (master), no new devlog posts.
- Rhythm Reader `4a3d7f1`, isfl-football-sim `5949409`: no change.
- All six Pages sites return 200.

## 2026-12-05

- Added to `site-update/2026-11-05` (PR #3, still open, stacked on #2) instead of opening another PR.
- Fret Driller: `ff06f2c` (2026-11-25), live at /fret-driller/. The 10 hardening commits from 2026-11-02 are now pushed, plus `ff4b70c` (Jam first: song forms, called key changes, big screen, part mutes; drills and Stats under Practice) and `ff06f2c` (mid-range bass layer). Lead sentence now follows the README ("a backing band ... with fretboard drills on the side"); dropped the old Learn/Drill menu line. Added a Jam paragraph and a tests/hardening paragraph (139 tests, from `node --test`). Screenshot unchanged (still the Jam page).
- Vivarium: `origin/main` still `f794f0e`; `claude/sweet-planck-lhh90j` still `1683c54` (vivarium PR #1 still open). No change.
- NFL Predictor (private repo, public page only): `5d558d3` (2026-12-04), weekly refreshes and scores through week 13 only; REPORT.md and metrics_test.json still 2026-10-26, so no site change.
- Asteroid Miner devlog (gamedev-studio-site): `2d267c2`, no new posts.
- Rhythm Reader `4a3d7f1`, isfl-football-sim `5949409`: no change.
- All six Pages sites return 200 and the site links to each.

## 2026-12-12

- Added to `site-update/2026-11-05` (PR #3, still open, stacked on #2) instead of opening another PR.
- Vivarium: `9d5f3cb` (2026-12-05) on `claude/sweet-planck-lhh90j` (vivarium PR #1 still open); `main` and the live game still `f794f0e`. Cycle 51 (`9d5f3cb`) resolved the MVT cue: visible-food quality carries 62–97% of the same animals' rich−poor difference in the leave decision, but hiding it barely changes GUDs, so most of the GUD habitat effect is the landscape. Replaced the "cue is still open" sentence. Stat 50 → 51 cycles (dropped "over three days", since cycle 51 ran a month later). Classroom bullet: per-method Field how-to text and Chromium/Firefox/WebKit at desktop and phone sizes (`1b56db7`). Date line now Nov – Dec 2026. Arena phone-scroll fix (`30d5651`) and the Q3/Q4 log entries (`3334e06`) not mentioned.
- NFL Predictor (private repo, public page only): `4a34f5a` (2026-12-11). Public page gained a week-by-week live table of record and log-loss for the model, Vegas and Krish (`2c8ffaf`); added one sentence. REPORT.md and metrics_test.json still 2026-10-26, so held-out numbers unchanged. Latest picks_2026_wk14.json.
- Fret Driller: `ff06f2c`, no change.
- Asteroid Miner devlog (gamedev-studio-site): `2d267c2`, no new posts.
- Rhythm Reader `4a3d7f1`, isfl-football-sim `5949409`: no change.
- All six Pages sites return 200 and the site links to each.
