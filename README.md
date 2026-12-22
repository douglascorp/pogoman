# Pokemon GO Man

A browser-based, two-lane pixel runner timed to the supplied Cacola track.

## Run

Serve this folder over localhost (rather than opening the HTML directly, which can prevent the browser from loading local audio). From a WSL terminal in the project directory, run `python3 server.py`, then open `http://localhost:8765` in a modern browser and press **Start game**. The soundtrack is already bundled at `assets/the-angel.mp3`; users do not need to upload it. Keep the `assets` folder beside `index.html`. The included server supports audio range requests for playback and test checkpoint jumps.

## Publish on GitHub Pages

The site is static; GitHub Pages serves `index.html` and the `assets` folder directly, so `server.py` is only needed for local play. A GitHub Actions workflow at `.github/workflows/pages.yml` deploys these files whenever you push to the `main` branch.

1. Create a GitHub repository. The bundled soundtrack is about 76 MB, below GitHub's 100 MB per-file limit. Since Pages makes it public on the web, only publish it if you have the right to redistribute it.
2. In a WSL terminal, run the following from the project directory, replacing the remote URL with the one for your repository:

   ```sh
   cd ~/pokemon
   git init -b main
   git add index.html README.md server.py assets .github
   git commit -m "Add Pokemon GO Man game"
   git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
   git push -u origin main
   ```

3. In the repository on GitHub, open **Settings → Pages** and choose **GitHub Actions** as the build and deployment source.
4. Open the **Actions** tab and wait for **Deploy to GitHub Pages** to finish. GitHub will show the published URL in the workflow run and under **Settings → Pages**; it will usually be `https://YOUR-USERNAME.github.io/YOUR-REPOSITORY/`.

After deployment, open the published URL and test soundtrack playback and the test checkpoints. Future pushes to `main` deploy automatically.

## Controls

- **Left / Right arrow** (or **A / D**): switch lanes. Press toward a nearby Pokestop to collect 1–3 Poke Balls.
- **Catch Pokemon** button or **Space**: catch a Pokemon for 100 XP only when it reaches the player in the same lane. Clicking a Pokemon works when you are lined up with it.
- **Left / Right arrow** (or **A / D**): dodge cars and road hazards. You start with 3 hearts; hits cost one, and losing all three ends the run. Collected Pokestops have a 1% chance to restore one missing heart, up to 3.
- Obstacle collisions use swept checks between simulation steps, and changing lanes checks for a collision before the move, so dodging after entering an obstacle no longer avoids a hit.
- **Fullscreen** button: expand the game screen to fill the display. Press **Esc** or use **Exit fullscreen** to return.
- **Soundtrack** button: pause or resume the soundtrack; use the volume slider to adjust its level. The soundtrack position cannot be scrubbed during a run.
- Pokemon, Pokestops, and obstacles spawn more frequently as game pace increases, with a cap to keep the stream manageable; activity also becomes denser during later sections. The final challenge gets a near-continuous Pokemon stream. Press toward a Pokestop when it is beside you to collect 1–3 balls.
- Levels 1–70 require about 40,000 XP (around 401 catches) and are tuned for roughly 45–50 minutes at the current spawn rate if you catch about 75–84% of Pokemon. Spawn rates are not reduced to pace leveling. The icon shows **WAIT** until a Pokemon reaches the catch zone, then **CATCH**.
- The environment follows 11 soundtrack-timed Kanto-inspired areas: Viridian Fields, Pewter Path, Cerulean Waters, Vermilion Coast, Celadon Gardens, Fuchsia Safari, Saffron Crossing, Cinnabar Island, Victory Road, and Indigo Plateau, followed by an unnamed late section beginning at 48:45. The unnamed section fades to black from 48:42–48:45 and begins after the fade. Its story box shows only “But Niantic had other plans.” and does not reveal the internal section name. Palette and terrain transitions take less than a second; area titles appear briefly on entry except for the unnamed section. The story box hides at the 49:49 cutscene and returns at 53:34 with “But he was filled with determination.” Later events are unchanged.
- Levels 10, 20, 30, 40, 50, 60, and 70 trigger side-panel Niantic milestone notifications. Each notification types in independently and does not pause gameplay.
- Horror presentation follows the actual soundtrack timestamp. The first five minutes remain completely normal; very subtle sprite and background anomalies build gradually through 40:00. Corruption disappears from 40:00 until 49:25, then gradually returns visually until the background fade begins at 49:39.5. Popups, black Poké Balls, and audio distortions remain absent during this return. The background fades to black from 49:39.5 to 49:49 and stays black until the 49:49 cutscene.
- Earlier horror stages add brief corrupted system messages, occasional visual freezes, short audio dropouts/pitch distortions, and a recurring non-collectible black Poké Ball from 35:00 to 40:00. The black ball is visual only and disappears before reaching the player. The separate final-challenge glitch popups start after the 53:34 checkpoint.
- After the first cutscene, glitch patches appear in a lane with a visible **DODGE** warning. Cars and glitches stay in the lane where they spawn. Pokestops turn blood red from the 53:34 checkpoint onward. Collisions cost a heart.
- At 49:49, gameplay pauses under a darkened screen for a soundtrack-timed notification until 50:00. Its header appears at 49:50, the message types in from 49:51, briefly glitches at 49:54, shows a final warning at 49:56, displays a readable corrupted message from 49:58 to 49:59, and then clears.
- A brief fade to black runs from 48:42 to 48:45; the unnamed late section begins at 48:45.
- During the final challenge, one large glitch-text message appears for 1 second every 18 seconds. Each popup shows a single message, with the message changing on each appearance. The effect follows the song timestamp and does not change collisions.
- Strong, brief screen-corruption flashes are triggered by detected soundtrack beat onsets during the final challenge. A visible background flash pulses on each 155 BPM beat from 53:31.5 to 54:39, behind gameplay objects. These effects are visual only and do not affect collisions.
- The final Level 79 XP target is 7,000 XP (70 catches) before the song-end hold activates.
- At 90% of Level 79 XP, a near-Level-80 phase darkens the background, adds brief beat-synchronized corruption behind gameplay objects, adds staggered car/glitch obstacle pairs, shows the black Poké Ball once, and occasionally glitches the level display. The pace quickly increases to 6x and stays there for most of the phase; when it reaches 6x, the pace tracker changes to a question mark. The player, Poké Balls, PokéStops, and obstacles remain bright and unobscured.
- An original pixel-corruption figure briefly appears behind the player during the 49:49 blackout and trails just behind the player during the final challenge. It is a visual effect only and has no collision.
- Final-phase cars and road glitches spawn from the top of the screen on the normal hazard schedule and keep moving with elapsed soundtrack time. There is a two-second hazard-free gap at the start of the final challenge, and a replacement spawns from the top if no active hazard remains. Spawn checks prevent overlapping collision windows across both lanes, including in the near-Level-80 obstacle combinations, so a lane stays available to dodge. A red tint covers the gameplay screen during the final challenge. Pokemon arrive about once per second, with Pokestops and visual glitches adding activity between hazards.
- A red timer appears during the late-game sequence. After the first cutscene, it becomes unboxed blood-red text with no pulse. Filling the final XP bar holds it just short of Level 80; survive until the song ends to win.
- On failure, gameplay freezes and the soundtrack stops. A brief black screen with a few corrupted pixels and a synthesized shutdown sound precedes the centered **NIANTIC SYSTEM NOTIFICATION / SESSION TERMINATED** message; the restart control appears with the notice.
- On reaching Level 80, the victory screen says **you did it**, remains for about two seconds, then flickers away to reveal the black Poké Ball and a brief red final-challenge-style **ITS NOT OVER** popup. After around 10 seconds on black, credits appear for Owen Zaverucha and the song by Cacola.
- Progression and visual effects follow the soundtrack playback position; pausing freezes them, and lag is simulated against elapsed song time. Speed is capped separately from obstacle density, while Pokemon and Pokestop spawn rates keep their own progression.
- Screen glitches are rendering effects only and do not alter collision boxes.
- The Nintendo NES font from Font Meme is used throughout. Its included font files are licensed CC BY-NC-SA 3.0; see [assets/fonts/license.txt](./assets/fonts/license.txt) and [assets/fonts/readme.txt](./assets/fonts/readme.txt).
- Story and status messages appear in the **Message Center** over the lower-left grass within the game area, including fullscreen. Its panel stays clear of the road and Pokestop lane.
- Type **pokemongo2026** to reveal the test menu and jump to each horror-phase start (00:00, 05:00, 10:00, 15:00, 20:00, 25:00, 30:00, 35:00, 40:00, 45:00, and 49:00), plus the 49:49 cutscene, 53:34 checkpoint, a **Near Level 80** checkpoint at 5,850 XP, and a **5 Seconds Before Victory** checkpoint for testing the ending. Each checkpoint displays a note describing its expected effects, including deliberately subtle or paused phases. Once unlocked, the test menu remains available after restarting.
- Test-menu soundtrack jumps wait for the media seek to finish before playback resumes, keeping timed cues tied to the soundtrack position.
- Milestone test buttons load one level before Levels 10, 20, 30, 40, 50, 60, and 70 with enough XP that one normal 100-XP catch triggers the corresponding notification.
- At 47:01, a calm side-panel Niantic notification begins typing and remains through 47:42, with longer pacing for the family and speaking lines. The 47:01 and 47:42 test-menu checkpoints cover the start and end.
- From 50:56 through 51:21, “STOP,” “CLOSE THE APP,” and “WE KNOW WHERE YOU ARE” repeat in a compact center-left panel. Test-menu checkpoints are available at 50:56 and 51:21.

The game's progression is synchronized to the soundtrack. The late-game sequence uses the provided track's playback position and lasts until the song ends.
