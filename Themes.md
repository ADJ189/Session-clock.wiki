# Themes

Session Clock has 63+ animated canvas themes across 6 categories. Every theme is a complete visual world — custom font, colour palette, canvas animation, transition effect, and curated quotes.

Switch themes: click any swatch in the bottom panel, press `T` to cycle, or search by name in `Ctrl+K`.

---

## Natural

Themes drawn from the real world — time of day, weather, and physical environments.

| Theme | Description | Animation |
|---|---|---|
| **Aurora** | Northern lights, deep space | Particle aurora curtains |
| **Sunrise** | Golden hour warmth | Radial gradient sunrise bloom |
| **Forest** | Deep green canopy | Floating pollen particles |
| **Ocean** | Teal depths | Wave oscillation |
| **Candy** | Soft pastels | Slow-drifting shapes |
| **Nordic** | Clean Scandinavian (light) | Minimal particles |
| **Midnight** | Deep purple night | Shooting stars |
| **Lemon** | Bright morning yellow (light) | Light bokeh |
| **Blueprint** | Technical drawing grid | Animated grid lines |
| **Living** | Conway's Game of Life | Live cellular automaton |
| **Common Room** | Warm amber evening | Dust motes |
| **SMPTE Timeline** | Broadcast colour bars | Scrolling bars |
| **Air-Gapped Terminal** | Green phosphor CRT | Scanline flicker |
| **Literary Clock** | Time-matched book quotes | Gentle text fade |

---

## TV Shows 📺

| Theme | Show | Accent |
|---|---|---|
| **Severance** | Severance | Cold cyan |
| **Mr. Robot** | Mr. Robot | Hacker green |
| **House of the Dragon** | House of the Dragon | Dragonfire orange |
| **Moon Knight** | Moon Knight | Silver moonlight |
| **Supernatural** | Supernatural | Amber and dark |
| **The Mentalist** | The Mentalist | Warm red |
| **The Sopranos** | The Sopranos | Deep burgundy |
| **Dark** | Dark | Turquoise cave |
| **Breaking Bad** | Breaking Bad | Chemistry blue |
| **Stranger Things** | Stranger Things | Red particle rain |

---

## Movies 🎬

| Theme | Film | Animation |
|---|---|---|
| **Cyberpunk 2077** | Cyberpunk 2077 | Neon rain, city skyline |
| **2001: A Space Odyssey** | 2001 | HAL 9000 eye, starfield, monolith |
| **Tenet** | Tenet | Reversible entropy shards |
| **Interstellar** | Interstellar | Wormhole + distant stars |
| **Oppenheimer** | Oppenheimer | Atomic flash, debris |
| **Dune** | Dune | Sand drift, spice orange |
| **The Matrix** | The Matrix | Green code rain |
| **Blade Runner 2049** | Blade Runner 2049 | Rain, haze |
| **Inception** | Inception | Folding city planes |
| **The Godfather** | The Godfather | Rose petals |
| **Project Hail Mary** | Project Hail Mary | Bioluminescent astrophage organisms, Tau Ceti |

---

## Anime ⛩

| Theme | Series | Animation |
|---|---|---|
| **One Piece** | One Piece | Gold ocean shimmer |
| **Attack on Titan** | Attack on Titan | Titan dust storm |
| **Death Note** | Death Note | Ink spread, falling pages |
| **Evangelion** | Neon Genesis Evangelion | AT Field hexagons, NERV scan line |
| **Akira** | Akira | Psychic rings, neo-Tokyo rain, city silhouette |

---

## Animated Shows 🎨

| Theme | Show | Network | Animation |
|---|---|---|---|
| **Futurama** | Futurama | Fox/Hulu | Warp stars, New New York skyline, planet glow |
| **Family Guy** | Family Guy | Fox | Quahog window lights, Drunken Clam neon, amber night |
| **Rick and Morty** | Rick and Morty | Adult Swim | Rotating portal rings, green particles, space portal transition |
| **The Simpsons** | The Simpsons | Fox | Springfield sky, drifting clouds, power plant glow, couch zoom |
| **South Park** | South Park | Comedy Central | Colorado blizzard, mountain ridge silhouette, snowflakes |
| **The Boondocks** | The Boondocks | Adult Swim | Suburban tree line, golden hour sunset glow |
| **Archer** | Archer | FX | ISIS office glass lines, desk lamp spotlight, Lana flash |
| **Bob's Burgers** | Bob's Burgers | Fox | Ocean Avenue waves, teal neon, street lamp warmth |


---

## F1 Teams 🏎

| Theme | Team | Palette |
|---|---|---|
| **Red Bull Racing** | Red Bull | Navy and red |
| **Scuderia Ferrari** | Ferrari | Rosso Corsa red |
| **Mercedes-AMG** | Mercedes | Petronas teal and silver |
| **McLaren** | McLaren | Papaya orange |
| **Aston Martin F1** | Aston Martin | British racing green |

---

## Secret & Unlockable 🔒

| Theme | How to Unlock |
|---|---|
| **8-BIT** | Enter the Konami Code: `↑↑↓↓←→←→BA` |
| **Phoenix** | Complete 100 sessions |
| **The Bear** | Type `thebear` anywhere |
| **Project Hail Mary** | Type `hailmary` or `ryland` |
| **Evangelion** | Type `nerv` or `shinji` |
| **Akira** | Type `kaneda` or `tetsuo` |

---

## How Themes Work

Every theme definition in `src/themes.ts` specifies:
- `baseBg` — 2–3-stop base gradient painted to OffscreenCanvas once
- `bgType` — canvas animation function (e.g. `cyberpunk`, `hal9000`, `hailmary`)
- `font` — Google Font or system font loaded per-theme
- `accent` / `accent2` — primary and secondary highlight colours
- `panel` / `pill` / `btnBg` — UI surface colours
- `glow` — CSS `text-shadow` for clock digits
- `transition` — named entry animation (e.g. `hailmary_warp`, `eva_alert`)
- `quotes` — curated quotes shown in the info strip

The CSS variable `--clr-accent-rgb` is set alongside each theme, enabling `rgba()` animations for glow, rings, and scrollbar tints throughout the UI — all entirely driven by the current theme with no JavaScript per-frame updates.

---

## Custom Themes

Press `G` or open **Settings → Custom Theme Builder** to create your own theme.

The builder includes a full HSL picker (2D gradient canvas + hue strip), hex/RGB/HSL text inputs, 15 quick-pick swatches, and fields for all six colour slots: Main Accent, Accent 2, Text, Button Text, Background, and Panel. Save up to 10 custom themes to localStorage.


