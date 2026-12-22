# THE LAST EXIT

A two-player, turn-taking psychological horror story for desktop and mobile browsers. Built with vanilla HTML, CSS and JavaScript. No build step, backend, account, analytics or external game runtime is required.

## Story: Dead Air

A storm traps overnight hosts Lehar and Ishan and their radio crew inside the isolated WNDR station. Impossible calls arrive from future broadcasts, and the station’s sealed rooms appear to remember a disaster the crew cannot agree on. Choices shape trust, crew separation, and what the final broadcast reveals. The story has four endings; the cast can be separated or betrayed, but nobody dies.

## Run locally

Open `index.html` in Chrome. For the closest GitHub Pages experience, serve the folder with any static server (for example `python3 -m http.server 8000`) and visit `http://localhost:8000`.

## Publish with GitHub Pages

1. Create a GitHub repository (for example `the-last-exit`).
2. Put the contents of this folder at the repository root: `index.html`, `styles.css`, `story.js`, `game.js`, `assets/` and this README.
3. Push to the default branch.
4. In GitHub, open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**, select the default branch and `/ (root)`, then Save.
6. Wait for the Pages deployment. The site URL will be shown in Settings → Pages.

No GitHub Actions workflow is required for this static site. If the repository is named `username.github.io`, the site will publish at the root domain; otherwise it will normally publish under `https://username.github.io/repository-name/`.

## Gameplay

- 12 decisions, with turns: HER (1–2), YOU (3–4), HER (5–6), YOU (7–8), HER (9–10), BOTH (11–12).
- Every decision reveals a consequence before the next question.
- Choice effects are tracked privately as `trust`, `clarity` and `noise`.
- Story clues are collected in the left-hand record panel on wider screens.
- Four endings are selected from accumulated stats and story flags.
- Progress is saved in browser `localStorage` under `the-last-exit-save-v2`. The previous Bellwether save is cleared because its clues and flags do not apply to Dead Air.
- Sound is optional and opt-in. It includes a synthesized low ambient drone and soft choice/transition cues; browsers require a user gesture before audio can start. The control reports when sound is unavailable.

## Files

- `index.html` — page structure and screen containers.
- `styles.css` — responsive visual system, typography, transitions and reduced-motion handling.
- `story.js` — all 12 authored scenes, player turns, choices, consequences, clues and flags.
- `game.js` — state machine, local save/resume, turn handoff, hidden stats, ending selection and optional Web Audio.
- `assets/road.webp` — original generated storm-road key art.
- `assets/motel.webp` — original generated dim interior key art used for station scenes.
- `HANDOFF-CODEX.md` — implementation guide and next-step brief for Codex.

## Save data and privacy

The game stores only story progress and choices in the current browser profile. It does not transmit data anywhere. Clearing site data or using a different browser/device will not carry the save across. Use **Start over** in the game to erase the local save.

## Editing the story

Edit `window.LAST_EXIT_STORY` in `story.js`. Keep 12 entries and preserve the `chapter`, `time`, `scene`, `title`, `turn`, `text` and `choices` fields. Each choice may contain `label`, `hint`, `result`, `effects`, `clue` and `flags`. The engine currently uses `trust`, `clarity` and `noise` for ending selection.

## Known limitations

- This is a static single-player-device experience, not network multiplayer.
- The two participants take turns physically handing over the same device.
- The soundscape is synthesized, starts only after the player enables it, and has no external audio files or autoplay.
- Google Fonts are loaded remotely when internet is available; system fallbacks are included.
