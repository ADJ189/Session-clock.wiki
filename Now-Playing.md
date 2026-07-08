# Now Playing → Theme

Turn on **Settings → Sound → Now Playing → Theme → Auto-switch Theme** and Session Clock will switch to a matching theme when it recognizes what you're listening to — Hans Zimmer's *Interstellar* score switches you to the Interstellar theme, the *Stranger Things* theme song switches you to Stranger Things, and so on for about 30 recognized soundtracks and shows.

## Two ways to feed it

**Spotify (automatic)** — reuses the existing Spotify connection under Settings → General → Integrations (OAuth, your own Client ID, no password ever touches this app). Once connected, Now Playing checks your currently-playing track automatically.

**Manual (works with anything)** — type what's playing into the box in Settings → Sound → Now Playing, whether that's from Apple Music, YouTube Music, a vinyl record, or Spotify without connecting the integration. Press Enter or click away to match it.

## Why not Apple Music / YouTube Music directly?

- **Apple Music** requires a developer token signed server-side with a private key (MusicKit JS). That can't be done securely from a static site with no backend — Session Clock intentionally doesn't fake this.
- **YouTube Music** has no official public "now playing" API.

The manual override covers both in practice — type the song or soundtrack name and it matches the same way Spotify auto-detection does.

## Matching
Matching is a simple keyword check against the track title and artist (e.g. "interstellar", "hans zimmer" → Interstellar theme). It's intentionally lightweight — a fun ambience feature, not a music metadata service — so it recognizes well-known soundtracks and theme songs rather than every possible track.
