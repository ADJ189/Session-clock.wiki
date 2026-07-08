# Session Clock Wiki

> **Note for ADJ:** GitHub wikis live in a separate repo (`Accurate-Time-.wiki.git`) that isn't part of this codebase, so these pages can't be pushed automatically — copy/paste each file in this `wiki/` folder into the corresponding page at `https://github.com/ADJ189/Accurate-Time-/wiki`, then delete this folder from the main repo if you'd rather not ship it. `Home.md` → the wiki's Home page, `Themes.md` → a new "Themes" page, `Sound-Mixer.md` → a new "Sound-Mixer" page, `Now-Playing.md` → a new "Now-Playing" page.

Session Clock is a cinematic focus timer: a Pomodoro/session timer wrapped in 96 animated, sound-designed themes, each pulled from a distinct show, film, or mood.

## Pages
- **[Themes](Themes)** — full list of all 96 themes by category
- **[Sound Mixer](Sound-Mixer)** — ambient tracks, crossfade scenes, night mode
- **[Now Playing](Now-Playing)** — Spotify/soundtrack theme-matching
- **Keyboard Shortcuts** — *(existing page, unchanged this release)*
- **Easter Eggs** — *(existing page, unchanged this release)*

## What Session Clock does
- A precision countdown/Pomodoro timer with fully custom work/break/long-break lengths
- 96 animated canvas themes, each with its own bespoke intro transition and (for TV/film/anime themes) rotating quotes
- A synthesized ambient sound mixer — 13 tracks, no audio files, all generated live via the Web Audio API
- Session intelligence: streaks, flow-state detection, configurable break reminders
- Zen Mode, Calm Mode, Focus Mode, Kiosk Mode, and an always-on-top mini clock (Document Picture-in-Picture)
- Runs entirely client-side — no backend, no account, no tracking. Everything is stored in `localStorage` on your device.

## Version
Current: **8.1.0** — see [CHANGELOG.md](https://github.com/ADJ189/Accurate-Time-/blob/main/CHANGELOG.md) in the main repo for the full history.


