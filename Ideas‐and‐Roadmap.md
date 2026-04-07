# Ideas & Roadmap

A living list of potential features, their feasibility, and current status. Community ideas are welcome — open an issue with the `idea` label.

---

## In Progress / Recently Shipped

| Feature | Status | Notes |
|---|---|---|
| Zen Mode | ✅ Shipped | `Z` key, breathing rings, cursor disappears |
| Voice Timer | ✅ Shipped | Web Speech API, Chrome/Edge |
| Smart Break Calculator | ✅ Shipped | Uses session data + distraction count + velocity |
| Weather-aware theme suggestions | ✅ Shipped | Rain → Common Room, snow → Nordic, etc. |
| Lunar Phase | ✅ Shipped | Pure math, shown in UTC pill tooltip |
| Project Hail Mary / Evangelion / Akira themes | ✅ Shipped | Canvas animations |
| Full RGB/HSL colour picker | ✅ Shipped | Gradient canvas, hue strip, hex/rgb/hsl inputs |
| 8-language i18n | ✅ Shipped | EN ES FR DE JA KO PT HI |
| 6 integrations | ✅ Shipped | Spotify, GCal, Notion, Todoist, Linear, GitHub |

---

## High Feasibility — Planned

These are confirmed buildable with the current architecture and no new dependencies.

### Export to Notion Daily Note
**One-click push of today's focus log to Notion as a formatted daily note.** Already have the Notion integration wired. Need a "push to Notion" button in the focus log that creates/appends a page with session list, total minutes, streak, and top task.
- **Effort:** Small (1–2 hours)
- **Dependency:** Existing Notion integration

### Thermal Flow Heatmap
**A richer visualisation of focus energy across the day** — not just a contribution grid but a flowing heat map showing intensity (session quality × duration) per hour. Same Canvas 2D tech as the current heatmap.
- **Effort:** Medium (3–4 hours)
- **Dependency:** None — existing session data

### Weather-Matched Sound Suggestion
**When it starts raining, suggest Rain ambient.** Already have `isRaining()` from Open-Meteo. Just wire a once-per-weather-change suggestion toast: *"It's raining outside — want to switch to rain sounds?"*
- **Effort:** Tiny (30 min)

### Streak Freeze Token
**Spend shop tokens to protect a streak.** If you miss a day but have a freeze token, your streak is preserved. Adds meaningful spend value to the shop.
- **Effort:** Small
- **Dependency:** Existing shop system

### Custom Break Sounds
**Let users assign a specific ambient track to play only during Pomodoro breaks.** Currently the ambient track stays the same. A separate "break sound" setting adds ritual to transitions.
- **Effort:** Small

### Full Keyboard Navigation
**Every element navigable by Tab + Enter with clear focus rings.** Current focus-visible styles exist but not all interactive elements are properly ordered.
- **Effort:** Medium

---

## Medium Feasibility — Needs Design

These are possible but require more design thought before building.

### Collaborative Focus Rooms (P2P)
**Two people share a session code and see each other's focus state as a small dot.**
- Use WebRTC data channels (no server needed) — but signalling needs a tiny server or a free service like PeerJS
- **Verdict:** Possible with PeerJS (free), but adds an external dependency and reliability concerns

### Smart Theme of the Day
**Every morning, a contextual theme suggestion based on weather + season + your historical peak-performance themes.**
- Already have weather data and session history
- Needs: which themes you've rated highest on which days
- **Verdict:** High feasibility once we add per-theme rating tracking

### Focus Journal
**A one-sentence end-of-session reflection stored alongside the session log.**
- Simple: add a text field to the completion rating modal
- Exportable with the CSV log
- **Verdict:** Very easy to build; question is whether it adds friction

### Keyboard Piano Easter Egg
**Play musical notes by pressing letter keys when no session is running.** Web Audio API already available. Each theme could have its own scale (C major for Forest, chromatic for Matrix, pentatonic for Akira).
- **Verdict:** Fun, easy, low risk

---

## Low Feasibility / Parked

| Idea | Why parked |
|---|---|
| **Memory Palace mode** (spatial task rooms) | Interaction model unclear for web; better as a native app |
| **AI-generated break content** | Requires an API key and network call; breaks zero-backend philosophy |
| **Multiplayer leaderboard** | Needs a backend; contradicts privacy-first design |
| **iOS/Android native app** | Out of scope; the PWA handles mobile well |

---

## Community Ideas

Open an issue tagged `idea` to suggest something. The most-upvoted ideas get prioritised. Include:
- What problem it solves
- How you imagine it working
- Whether it fits the zero-backend / privacy-first philosophy
