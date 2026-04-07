# Architecture

Session Clock is 26 TypeScript modules, zero runtime dependencies, ~330 KB uncompressed JS (~100 KB gzip).

---

## Module Map

```
src/
├── main.ts          App orchestration, render loop, all UI wiring (~3500 lines)
├── renderer.ts      Canvas engine: 45+ theme draw functions, transitions, OffscreenCanvas
├── themes.ts        Typed theme definitions — palette, font, animation, quotes
├── features.ts      Zen Mode, templates, onboarding, rating, smart break, voice, lunar phase
├── easter.ts        20+ easter eggs — Konami, keywords, effects, milestone unlocks
├── integrations.ts  Spotify PKCE, Google Calendar, Notion, Todoist, Linear, GitHub
├── i18n.ts          8-language string system (EN/ES/FR/DE/JA/KO/PT/HI)
├── cmdpalette.ts    Command palette — 90+ items, fuzzy match, highlighted results
├── intelligence.ts  Streak, velocity score, peak hours, flow state, abandoned sessions
├── apis.ts          Notifications, MediaSession, Wake Lock, PiP, Share API, Battery
├── privacy.ts       Data management, incognito mode, auto-clear, JSON export
├── perf.ts          Adaptive quality tiers (LOW/MED/HIGH), FPS tracker, visibility API
├── sound.ts         Web Audio: 6 ambient tracks + binaural + ILD/ITD spatial audio
├── share.ts         1200×630 PNG focus card generator (Canvas 2D)
├── shop.ts          Token economy — earned per session minute, opt-in via Settings
├── focuslog.ts      Session log storage, GitHub-style heatmap, CSV export
├── pomodoro.ts      Pomodoro phases, SVG ring, configurable durations
├── weather.ts       Open-Meteo API, NOAA solar angle, circadian warmth overlay
├── timesync.ts      Cloudflare NTP probes + WorldTimeAPI fallback, ±ms precision
├── qr.ts            Pure TS GF(256) Reed-Solomon QR encoder (Version 2-M)
├── litclock.ts      288 time-matched literary quotes
├── utils.ts         Shared helpers: formatters, rnd(), easeIO, MAT_CHARS
└── types.ts         TypeScript interfaces: Theme, QualityTier, ClockMode, etc.
```

---

## Tech Stack

| Layer | Technology | Notes |
|---|---|---|
| Language | TypeScript 5 strict | Zero `any`, CodeQL clean |
| Build | Vite 5 + Terser | Toplevel mangle, console drop in production |
| Canvas | HTML5 Canvas 2D | OffscreenCanvas bg cache, Float32Array pools |
| Audio | Web Audio API | Zero audio files — all synthesised |
| Time | Cloudflare NTP + WorldTimeAPI | Multi-probe with fallback |
| Weather | Open-Meteo | Free, no API key required |
| Solar | NOAA Spencer formula | Local computation, no network call |
| QR | Custom GF(256) Reed-Solomon | Pure TypeScript, no library |
| Integrations | Spotify PKCE, GCal v3, Notion v1, Todoist v2, Linear GraphQL, GitHub v3 | All local auth |
| Cross-tab | BroadcastChannel API | Zero server |
| PWA | Web App Manifest + Service Worker | Offline-capable |
| Storage | `localStorage` only | No backend, no cookies, no analytics |
| Deploy | GitHub Actions → GitHub Pages | Zero-config push-to-deploy |

---

## Performance Architecture

### OffscreenCanvas Background Cache
The base gradient for every theme is painted **once** into an `OffscreenCanvas` at startup (or on theme/resize change) and composited via `drawImage()` each frame. This eliminates the most expensive per-frame operation — `createLinearGradient` + `fillRect` — from the render loop entirely.

### Float32Array Particle Pools
All particle systems (starfield, aurora, rain, dust) use pre-allocated `Float32Array` buffers laid out as `[x, y, vx, vy, r, alpha, ...]` structs. No object allocation per frame means no garbage collection pressure during animations.

### Canvas Context Optimisation
Main canvas created with `{ alpha: false }` — the browser skips alpha compositing for the entire layer, yielding 5–15% paint speedup with no visual difference.

### Adaptive Quality Tiers
`perf.ts` auto-detects device capability at startup using RAM, CPU cores, connection type, and DPR. Three tiers:
- **HIGH** — all effects, full particle count, all glows
- **MED** — 55% particles, every-other-frame expensive ops
- **LOW** — 25% particles, no glows, 20fps cap on expensive ops

Auto-downgrades on sustained low FPS or low battery. User can override in Settings → Display.

### Deterministic Animations
Theme canvas functions use deterministic math instead of `Math.random()` in hot paths. For example, Cyberpunk window lights use `(i * 137 + floor(tick * 0.5) * 31) % W` for position — same visual result as random, zero cost.

---

## CSS Variable Architecture

Every theme sets these variables on `:root`:

```css
--clr-text        /* all text */
--clr-accent      /* primary highlight */
--clr-accent-rgb  /* RGB components for rgba() use in animations */
--clr-accent2     /* secondary highlight */
--clr-track       /* progress bars, Pom ring */
--clr-btn-bg      /* button background */
--clr-btn-fg      /* button text */
--clr-pill        /* small UI surfaces */
--clr-panel       /* cards, modals */
--font-main       /* clock and heading font */
--glow            /* clock digit text-shadow */
--btn-radius      /* 99px for rounded, 3px for media themes */
--lb-h            /* letterbox bar height */
--spin-angle      /* animated @property for conic border */
```

`--clr-accent-rgb` is what makes the spinning border, breathing session card, ripple ring, focus outline, scrollbar tint, and flow badge pulse all automatically match the current theme's accent colour — entirely in CSS, no JavaScript per-frame.

---

## Security

- All dynamic content uses `textContent`/`createElement` — zero `innerHTML` of user-supplied data
- Spotify PKCE flow uses `URL()` constructor + `searchParams.set()` for all URL parameters — injection-safe by design
- Client ID sanitised to `[a-zA-Z0-9]` before use in any URL
- `localStorage.assign()` used instead of `location.href =` for all navigation
- Integration tokens obfuscated with XOR+base64 before storage
- **CodeQL** scans all pushes — zero alerts

---

## Contributing

1. Fork the repository
2. `npm install && npm run dev`
3. Make changes in `src/`
4. `npm run typecheck` must pass with zero errors (strict mode, no `any`)
5. Open a pull request

For new themes: add a definition to `src/themes.ts` and a draw function to `src/renderer.ts`. Follow the existing pattern — the `DRAW` dispatch object at the top of `renderer.ts` maps `bgType` strings to draw functions.

For new easter eggs: add a keyword handler to `src/easter.ts` and register it in the command palette in `src/cmdpalette.ts`.
