# Codex handoff — THE LAST EXIT

## Product brief
Build and maintain a polished, short, two-player pass-the-device psychological horror game called **THE LAST EXIT**. It is an original story, not an adaptation of any existing television series. The experience is intended for two people sitting together and alternating decisions in Chrome.

## Current implementation
This repository is a complete static MVP using vanilla HTML/CSS/JS:

- `index.html`: semantic app shell, start/game/ending screens.
- `styles.css`: minimalist dark reading layout, readable responsive typography, visible keyboard focus and reduced-motion support.
- `story.js`: 12 complete story decisions and choice branches.
- `game.js`: state machine, player turn labels, choice reveal, autosave/resume, clue journal, hidden stats, four endings and optional Web Audio ambience.
- `assets/road.webp`, `assets/motel.webp`: original generated visual assets, optimized to WebP.

There is no bundler, framework, backend, API, analytics or server requirement. GitHub Pages can serve the repository root directly.

## Narrative design
Tone: cinematic ensemble horror with suspense, supernatural ambiguity, and emotionally consequential choices. No character deaths or graphic violence.

Premise: a storm traps two overnight hosts and their radio crew at isolated WNDR. Calls arrive from impossible times, a sealed studio appears inside the station, and the crew disagrees about an old evacuation broadcast. Choices affect trust, separation, and which parts of the station’s truth the players uncover.

Turn order:
1–2 HER; 3–4 YOU; 5–6 HER; 7–8 YOU; 9–10 HER; 11–12 BOTH.

The game tracks hidden `trust`, `clarity`, `noise` plus story `flags` and collected `clues`. Four endings are selected in `game.js` by `ending()`.

## Constraints
- Keep it static and dependency-light. Do not add a backend or require login.
- Preserve localStorage save/resume and make schema changes versioned (`the-last-exit-save-v3`, etc.) with migration or safe reset. Dead Air uses v2 and clears the incompatible Bellwether v1 save.
- Keep all story choices deterministic and testable.
- Keep the interface readable on a phone and laptop.
- Avoid autoplay audio. Sound remains opt-in, with a synthesized ambient drone and soft choice/transition cues; report gracefully if Web Audio is unavailable.
- Respect `prefers-reduced-motion`.
- No graphic violence, explicit sexual content, or cheap jump scares. Suspense and emotional stakes are the intended experience.
- Keep the story original. Do not use copyrighted characters, dialogue, logos, locations, or plots from existing properties.

## Recommended next tasks
1. **QA pass:** exercise all 36 choice buttons, all 12 transitions, resume after refresh, restart, all four endings and narrow mobile widths.
2. **Narrative branching:** add small conditional callbacks in selected scenes based on prior flags, but avoid multiplying into dozens of separate story paths. Earlier clues should visibly pay off later.
3. **Accessibility:** ensure focus-visible styles, keyboard choice navigation, live announcements for outcomes, sufficient contrast and a no-sound path.
4. **Visual polish:** optionally add a small set of additional original environment illustrations (archive, bridge, memory room) and map them to scene IDs. Optimize all art to WebP/AVIF and lazy-load noncritical assets.
5. **Audio polish:** optionally add a tiny, original, loopable ambience file, with explicit mute control and no autoplay. Keep current synthesized tone as fallback.
6. **Testing:** add a lightweight browser test plan or Playwright tests if a test runner is introduced. Do not add a framework solely for tests unless it materially improves reliability.
7. **Persistence UX:** add an optional export/import save code if the players want to move a save between devices; not required for current release.

## QA checklist
- [ ] Fresh load shows title screen and Begin.
- [ ] Begin opens decision 1 and displays HER TURN.
- [ ] Each choice reveals a consequence and prevents double submission.
- [ ] Continue advances exactly one decision.
- [ ] Turn order is HER, HER, YOU, YOU, HER, HER, YOU, YOU, HER, HER, BOTH, BOTH.
- [ ] Clues accumulate without duplicates.
- [ ] Refresh preserves the current decision/result state.
- [ ] Continue saved story resumes correctly.
- [ ] Start over clears the local save after confirmation.
- [ ] Final decision renders exactly one ending.
- [ ] Ending recap includes recent decisions.
- [ ] Sound starts only after user action, is audible at a gentle level, can be muted, and reports when Web Audio is unavailable.
- [ ] Layout works at 360px wide and on desktop.
- [ ] No console errors or missing asset requests.

## Deployment
GitHub Pages: Settings → Pages → Deploy from a branch → default branch → `/ (root)`. The project is already structured for root deployment. If deploying from a project subpath, all asset paths are relative (`assets/...`) and should continue to work.
