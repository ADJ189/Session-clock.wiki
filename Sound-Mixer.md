# Sound Mixer

The mixer opens from **Settings → Sound → Ambient Sound Mixer**, or directly via its dedicated button. Every sound is synthesized live in the browser with the Web Audio API — there are no audio files to download, so tracks start instantly and loop seamlessly forever.

## Tracks (17)

| Track | Description |
|---|---|
| 🌧 Rain | Gentle rainfall on a window |
| 🏚 Rain on Roof | Heavier patter on a hard surface overhead |
| 📺 White Noise | Full-spectrum flat hiss |
| 🎛 Pink Noise | Softer, more natural-sounding hiss |
| 📻 Brown Noise | Deep, soothing rumble |
| 🌲 Forest | Wind, leaves, distant birds |
| ☕ Café | Warm murmur of a coffee shop |
| 🌊 Ocean | Waves rolling onto shore |
| 🔥 Fireplace | Crackling wood fire |
| 🍃 Wind | Open-air gusts, ebbing and flowing |
| ❄️ Snowfall | Soft hush and distant footsteps |
| ⌨️ Keyboard | Mechanical typing, in bursts |
| 📚 Library | Quiet room tone, rare page turns |
| ✈️ Airplane Cabin | Steady jet-engine drone, great for masking |
| 🚀 Spaceship | Deep engine drone, sci-fi hum |
| 🏕 Campfire | Bright outdoor fire under the stars |
| 🌊 Waves & Rocks | Surf crashing against the shore |

Each track has its own volume slider and optional spatial movement (rain sweeps, birds dart left/right, footsteps wander) — toggle spatial audio in the mixer.

## Night Mode
The mixer panel can auto-dim between 9pm–6am local time, or you can force it on/off with the moon button in the mixer header. Purely visual — doesn't affect volume.

## Crossfade Scenes
1. Play the mix you want for focused work, then hit **Save Focus mix**.
2. Play a different, calmer mix for breaks, then hit **Save Break mix**.
3. Turn on **Auto-switch with Pomodoro**.

From then on, starting a Pomodoro work phase crossfades (2.5s) into your Focus scene, and starting a break crossfades into your Break scene — no hard cuts.

## Output Meter
A live VU-style meter in the mixer shows overall output level, driven by the same audio analyser used for spatial positioning — no separate audio tap needed.
