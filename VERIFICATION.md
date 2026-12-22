# Verification

What was checked on the public build, how, and what came out. Run on 22 December 2026 against the original at commit `b978d07`, with Node 22, TypeScript 7.1.2 and headless Chrome (driven by Playwright 1.63).

The checks are in the repository and can be run again by anyone:

```
node docs/build-cues.mjs --check
node docs/verify-m1.mjs
node docs/verify-m2.mjs
node docs/verify-public.mjs --original <path to a checkout of the original>
node tools/browser-check.mjs                    # optional, needs Playwright
```

The first four need Node 20 or later and nothing else. `verify-public.mjs` compares the compiled JavaScript with a fresh compile when it can find a TypeScript compiler (`npm i --no-save typescript`, or `--tsc <path>`); without one it skips that single check and says so. `browser-check.mjs` is the only one that needs something installed, and nothing in the app depends on it.

## Results

| Check | What it covers | Result |
|---|---|---|
| `docs/build-cues.mjs --check` | The script in `src/announcer.ts` is `docs/elevenlabs-lines.txt`, word for word | 274 cues, up to date |
| `docs/verify-m1.mjs` | State machine, blank lineup, names, 2 to 12 limits, draft, score ledger, sell, swap, timers, refresh recovery, storage, ready code, narration rules, audio engine | 66 passed, 0 failed |
| `docs/verify-m2.mjs` | All eight games under a seeded bot at every size from 2 to 12, sold games, 143 whole nights, sudden death, winner stage, saves | 41 passed, 0 failed |
| `docs/verify-public.mjs --original …` | The audit of the public build (below) | 23 passed, 0 failed |
| `tools/browser-check.mjs` | The real page in a browser: blank load, photos, refresh, reset, 12 players, teams, mid-show edits, storage failures, six whole nights | 212 passed, 0 failed |
| Original checkout | `git status` in the original after everything above | clean, HEAD `b978d07` |

For reference, the original's own two suites, run unmodified on an untouched copy of the original before any work: `verify-m1.mjs` 63 passed and 1 failed (the failure is the original's own: its recording list names a file to delete that is not there), `verify-m2.mjs` 41 passed. Both were then adapted to the public build: every test that relied on the cast was replaced by one about the blank lineup, and the size ranges became 2 to 12.

## The ten acceptance checks

**1. Blank first load.** `browser-check` section 1: the page opens with zero players, no player card and no picture of a person in the document, an empty photo store, "0 of 12 players" on the entry screen and "Nobody yet" in the host menu. `verify-public` section 2: a new show has zero players and the code has no cast list (`ROSTER`, name matching and render paths are gone); section 7, with `--original`: the cast's names are read from the original's roster and from the names it has recordings of (20 name words), and none of them appears in any of the assembled clone's 28 text files or 524 file names, the clip list included. Two things are deliberately allowed there: the composer in the music credit (the licence requires it) and the GitHub account name in the site address.

**2. Two players, portrait and landscape photos.** `browser-check` section 2. A 900 × 1600 portrait and a 1600 × 900 landscape test picture, made of three coloured bands, are picked through the real file chooser. Each previews square and is stored as 640 × 640; reading the stored photo back shows the middle band in the centre and the outer bands at the edges, in the right order, so the crop is from the middle and nothing is stretched. Also checked: the crop arrows move the square; a sideways camera photo (EXIF orientation 6) is stored upright; a cut-out with transparent corners gets a solid background; photos are re-encoded (WebP here, a few kilobytes for the test pictures); a file that is not a picture is refused with a message; the photos appear on the lineup cards; after a refresh the same five players and their photos are back; one player can be removed (their photo is deleted from the store) and "Reset everybody" empties the lineup, the photo store and every saved copy that held a name.

**3. Twelve players, the thirteenth blocked, no overflow.** `browser-check` section 3 and the nights. Twelve players with names in several scripts join; the thirteenth gets *"The lineup is full: 12 players is the most. Remove someone to make room, or tap Lineup done."* and the entry screen says "Lineup full". With twelve in the lineup nothing leaves the window and no cards overlap at 1920 × 1080, 1366 × 768, 844 × 390, 390 × 844 and 360 × 640. A whole twelve-player night was played at 390 × 844 and an eight-player night at 844 × 390 with the layout checked on every screen (78 and 72 screens in the final run): nothing overflowed. One thing to know: on the smallest cards a long name ends in an ellipsis (see limitations).

**4. Uneven teams, shuffled teams, no empty team.** `browser-check` section 4 with 2, 5 and 12 players: the shuffle gives 1 v 1, 3 v 2 and 6 v 6; with uneven teams a player of the larger team can be sent across and the teams stay within one; two players can be traded by tapping them; "shuffle again" deals new teams; one player alone cannot start the show. `verify-m1`: 300 shuffles at every size from 2 to 12 never produce an empty team, and 4,000 random actions never leave one. `verify-m2`: 143 whole nights from 2 to 12 players end with nobody teamless and neither team empty, whatever was swapped or sold.

**5. Full playthrough of all eight games.** `browser-check` sections 5 and 6: six whole nights through the real controls, from the start screen to the winners' podium, with 2, 2, 3, 5, 8 and 12 players, at TV, laptop and phone sizes, in all three narrator settings. Every night completed all eight games without a stuck screen or a page error; the score added up; the podium showed exactly the winning team; the MVP was named. The nights between them exercised sold games, both swaps, byes, steals, a host tie ruling, and a level score that went to sudden death (section 6 steers a two-player night to 39–39 on purpose). `verify-m2` plays each game 132 times at every size from 2 to 12 and checks the ledger after every single step.

**6. Audio audit.** Three layers.
- *The clip list.* `verify-public` section 3: none of the 476 listed clips is a clip of a name (no `VAL__name__` file; no whole-line take of any of the 40 lines that show a name); the 83 value clips are the numbers zero to eighty and the two team names; a recorded variant exists only for lines whose every placeholder is a number, a team, a letter or a title. With `--original`: every listed clip exists in the original, nothing was added, and the 731 dropped entries are 16 names on their own, 712 takes of lines that say a name, and 3 others (see `DELETIONS.md`).
- *The code paths.* `line()` builds what a voice gets from the script and the non-name values only; a name handed in anywhere is dropped before a clip key or a spoken text is made. `verify-m1` and `verify-public` build all 274 lines with a marker name, called correctly and called wrongly: the marker is in the caption of the 40 name lines and in no speech text and no clip key. `verify-m1` then speaks every name line through the audio director in all three narrator settings, with every possible clip present and with none (240 runs): the name is on screen every time and in no voice, and under the default narrator a name line never reaches the device voice at all. `verify-public` scans every one of the 206 `line(…)` and `who(…)` calls in `src/main.ts` for a name passed as a spoken value (none), and confirms the device voice is reached in exactly one place, with the name-free text.
- *What was actually said.* In the six browser nights the device voice was replaced by a recorder. Across them it was handed 411 lines in the final run and none contained a player's name; no clip chosen was a name clip; no request carried a name. Every clip that was asked for exists (no 404).
- *The recordings themselves.* All 1,207 original clips were transcribed with a local speech recogniser (Whisper base, English). Among the 476 kept, none was heard to contain a cast name or a sound-alike, and the fixed lines were heard as their scripted words. Among the 731 dropped, 530 were heard with one. This is how the two defective pieces were found.

**7. Every retained asset exists; every deleted asset is unreferenced.** `verify-public` section 5 on the assembled clone: the 496 media files the code, the clip list and the service worker can ask for are all present, and no other media file is in the folder; the audio folder and the clip list agree exactly. Section 7: each of those files is byte-identical (SHA-256) to the original's, and none of the 795 files left behind is referenced by any code, style or list. In the browser, across every scenario, every request the page made was answered with a file (no 404), which also covers the service worker's offline list.

**8. Refresh and reset.** `browser-check` section 2: a refresh in the middle of entering players, with a name typed and a photo previewed but not yet scanned, brings back the five players who had joined, with their photos, and not the half-entered one. "Reset everybody" leaves zero players, zero photos in IndexedDB, no card or name anywhere in the page, and no saved copy holding a name; another refresh is still blank. "Start over" in the host menu does the same from anywhere in the show (it keeps one snapshot of names and scores, which "Hold: delete saved copies" removes; that is checked too). Section 4c: where the browser will not store photos, or anything, the show still runs and says so.

**9. Original untouched.** The original was cloned once and only ever read. `tools/assemble.mjs` opens it read-only and refuses to run if the two folders overlap. `git status` in the original was empty after every stage of the work and after the final run; nothing was pushed anywhere.

**10. TypeScript/JavaScript sync and syntax.** `verify-public` section 1: compiling `src/*.ts` with `tsconfig.json` reproduces the four committed `.js` files byte for byte (TypeScript 7.1.2, the same compiler that reproduces the original's committed JavaScript from the original's TypeScript); every script passes `node --check`. The original's two suites were adapted and pass (table above).

## Decisions made while building (please confirm)

1. **The narrator's default is the recordings alone.** A line that shows a name plays a recorded team call where one fits (16 lines) and is otherwise a caption with its sound effect (16 lines); 8 more are captions by design. The other two settings let the device's voice read a name-free wording of those lines. No setting can make any voice say a name. The default is one word in `src/state.ts` (`voiceSource`).
2. **A photo is optional.** A player without one gets a card with their initials, on every screen.
3. **The same name twice is refused** (compared without capitals or accents). Two people with one name add an initial.
4. **Teams stay within one player of each other**, as in the original. The host can put anyone on either team by trading two players, and with uneven teams by moving one. A free 4-against-2 split is not possible; say if it should be.
5. **A team of one is never offered a sale.** In the original a seller sits out; with a team of one that left nobody to play. The app says nobody is left to tempt and the game is played for ten.
6. **The opening bracket pays 8 points with two players and 9 with three.** The rule is unchanged (champion 5, runner-up 3, a point for each losing semifinalist); small brackets simply have fewer semifinalists. So a two-player night is out of 78. A change here is a rules decision, so it was not made.
7. **Two recorded pieces are not shipped** (`GAME7-RESULT-02.s1.mp3`, `FINALE-02.s2.mp3`). Each should be two words ("Team Santa," / "Team Grinch,") and runs 4.5 and 2.5 seconds, with false starts the recogniser could not make sense of. Nothing suggests a name, but what cannot be made out cannot be vouched for, so the app plays the same two words from the leaderboard line's recordings. These two clips are defective in the original as well.
8. **"Reset everybody" also deletes the saved copies** of the lineup (the backup of the last save and any snapshots), so no name stays on the device. "Start over" keeps its one safety snapshot of names and scores, as the original did, and the host menu can delete it.
9. **The site has its own storage and cache names** (`public-christmas-games:*`, IndexedDB `public-christmas-games`, caches `pcg-*`). Both sites will live on the same `github.io` address, where storage and caches are shared; the original's service worker deletes caches it does not recognise by its own prefix, and this one only ever deletes its own.
10. **Three fixes that go beyond the brief**, each because the public build would otherwise break: on a phone held upright the lineup now wraps into two rows (the original ran off both edges with more than seven players); the score-correction stepper in the host menu now reaches games 7 and 8 (the original stopped at 6); each backdrop is requested under one file name (the original also asked for alternative names, which were 404s and duplicate downloads).
11. **What still names a person or an account:** the composer in the music credit, which the CC BY licence requires, and the account name in the Pages address. Nothing else.

## Known limitations

- **Browsers.** Everything above ran in desktop Chrome. Safari on iPhone and iPad, and Firefox, were not run. The photo code has fallbacks for them (JPEG where WebP cannot be written; an `<img>` decode where `createImageBitmap` cannot turn a photo upright), but they are untested here. Worth five minutes on a real iPhone before going live: add a player with a photo straight from the camera roll, refresh, and play to the first game.
- **Nobody listened.** In the automated nights the recordings were fetched but played as silence, to make a night take a minute. The recordings were checked by machine transcription, not by ear.
- **HEIC photos** open in Safari. In other browsers an iPhone HEIC file is refused with a message that says to share it as a JPG.
- **Long names on small cards.** A name can be 24 characters. On the smallest cards (twelve players on a phone) names of about seven letters and more end in an ellipsis; on a TV a 24-letter name shrinks to very small type. Captions always show the full name. Short names read best.
- **The spoken rules still say "when your name is called"** in two recorded lines (the team draft and Grab the Mic). Names are now shown, not called. The lines were kept because no new voice clips may be made.
- **Team calls are terse.** Under the default narrator "Ada takes the throw!" is heard as "Team Santa". The fuller name-free sentences exist as text and are what the device voice reads in the other two settings. If they are ever recorded, they drop in as `<CUE-ID>.g.mp3` with no code change.
- **A few lines without a name were never recorded** in the original (some score read-outs, and "at least two contestants"). The device voice reads those, as it did in the original.
- **Some number recordings have long tails** (a few run four seconds for two words). They are the original's files, unchanged.
- **Per device.** Players and photos are stored in one browser on one device. They do not follow the host to another device, and a private window may forget them when it closes. That is the design, not a fault.
- **Not live yet.** The Pages address in the README is the expected one. Nothing was pushed; the service worker and the address should be looked at once on the real site.

## Manual test, step by step

Use the assembled clone, served over http (for example `python3 -m http.server` in the folder, then open `http://localhost:8000/`). Add `?speed=6` to the address to shorten narration while testing.

1. **Blank start.** Open the page in a fresh private window. Expect the start screen. Tap **Start the show**. Expect an empty scanner card, an empty name field, "0 of 12 players", no lineup. Hold the red Santa badge (top left) for a second, open **Players**: "Nobody yet".
2. **Two players with photos.** Type a name, tap **Add a photo**, choose a tall (portrait) photo. Expect a square preview on the scanner card and two arrows that slide the crop. Tap **Scan**. Expect the scan, then the player's card in the lineup with the photo. Repeat with a wide (landscape) photo. Expect both cards square, neither stretched.
3. **Refresh.** Reload the page. Expect both players and both photos back. (If the page says it recovered, tap **Resume the show**.)
4. **Duplicate.** Type the first name again in capitals, tap **Scan**. Expect "already in the lineup" and still two players.
5. **Edit and remove.** Tap a card in the lineup. Change the name, tap **Save changes**. Tap the card again, tap **Remove** (the ✕), save: the card shows initials. Tap a card, tap **Remove player**: one player left.
6. **Reset.** Press and hold **Reset everybody**, confirm by holding. Expect an empty lineup. Reload: still empty. In the browser's developer tools, Application, IndexedDB, `public-christmas-games`, `assets`: empty.
7. **Limits.** Add one player and tap **Lineup done**: refused, the narrator asks for at least two. Add players up to twelve (names only is quickest). Try a thirteenth: "The lineup is full: 12 players is the most." Check the lineup at your TV size and on a phone, upright and on its side: twelve cards, none cut off.
8. **Teams.** Remove players down to five, tap **Lineup done**, **Start**. After the speech and the draft expect 3 against 2. Tap a player on the team of three, tap **Move to …**: now 2 against 3. Tap one player on each team: they trade. Hold **Hold: shuffle again**: new teams. Tap **Lock teams**.
9. **A night.** Play through with **Start game 1** and the gold button each time. In each game tap the rulings as they come. Expect, in order: Christmas Rock Paper Scissors, Match the Cup, Candy Cane Sniper, Team Tic Tac Toe, Ball Roll, Chopstick Cup, Wrap a Teammate, Grab the Mic; a sell offer before games 2 to 8 when someone can be asked; a swap after games 2 and 4; a leaderboard after every game; then the final score, the winners and the MVP.
10. **Listen for names.** Throughout, captions show the players' names. No voice should ever say one. With the default narrator a name line is a team call ("Team Santa!") or silence with a sound effect. In the host menu, **Sound**, switch **Narrator** to *Recorded + device voice* and then *Device voice only* and play a game in each: the device voice reads sentences such as "Team Grinch takes the throw!", never a name.
11. **Mid-show correction.** Host menu, **Players**: change a name, add a photo. Expect the cards on stage to change at once, and no button to add or remove anyone.
12. **Start over.** Host menu, **Show**, **Start over…**, hold to confirm. Expect the opening screen and nobody in the lineup. Host menu, **Show**, **Hold: delete saved copies**. In developer tools, Application, Local Storage: only keys that begin `public-christmas-games:`, none holding a player's name.
13. **Nothing leaves.** With developer tools open on the Network tab, add a player with a photo and play a game. Expect only GET requests to the site's own address: the page, `assets/…` files and nothing else. No request appears when a photo is chosen.
14. **The original.** Open the original site in the same browser afterwards: its saved show and its cast are as they were.
