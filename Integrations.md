# Integrations

Session Clock supports 7 optional integrations. All are **opt-in**, **local-only** (tokens are obfuscated and stored in `localStorage` — never sent to any server other than the respective service, or a small first-party OAuth proxy described below), and **disconnectable** at any time.

Access: **Settings → General → Integrations** or `Ctrl+K → settings`.

Most services support two ways to connect:
- **OAuth** (recommended) — register a small OAuth app with the service, paste in its Client ID, and sign in through that service's real login popup. No token to copy/paste, and it can be revoked from the service's own settings at any time.
- **Manual token** — paste a personal access token directly, for anyone who'd rather not register an OAuth app. Look for the "or paste a token manually ▾" link under the Connect button.

For every OAuth setup below, **use the exact redirect/callback URL Session Clock shows you in the Connect panel** — it's generated from wherever you're actually running the app (`window.location.origin + pathname`), so it's correct whether that's the production deployment or `localhost` during local dev. Don't hardcode a URL from documentation; the app always shows you the right one.

---

## Spotify

Shows your current track, lets you launch focus playlists, and (via the music dock) actually play audio in-page.

**Setup (OAuth only — Spotify doesn't support a plain personal token for this use case):**
1. Go to [developer.spotify.com/dashboard](https://developer.spotify.com/dashboard) and log in
2. Click **Create app**
3. Name it anything (e.g. "Session Clock")
4. Set **Redirect URI** to the exact URL shown in Session Clock's Spotify connect panel
5. Copy the **Client ID**
6. In Session Clock: Settings → Integrations → Spotify → paste Client ID → Connect
7. Authorise in the Spotify popup — you'll be redirected back automatically

**Features once connected:**
- Now-playing display with track and artist
- Play/pause control, plus a floating/PiP-poppable music dock with real in-page playback (Spotify Web Playback SDK)
- Launch a curated focus playlist (searches "Focus Deep Work", "Lo-Fi Beats" etc.)
- Feeds the [Now Playing → theme matching](Now-Playing) feature automatically

---

## Google Calendar & YouTube

Both share a single **"Connect Google"** flow (Google Identity Services), so you only sign in once for both. Calendar shows your upcoming events for the next 7 days, including private calendars — this replaced an older public-API-key method that could only read public calendars. YouTube pulls your Liked videos and playlists into the music dock (playback goes through the official IFrame Player API — Session Clock doesn't use any private/unofficial YouTube Music API).

**Setup:**
1. Go to [console.cloud.google.com](https://console.cloud.google.com) → Credentials
2. Create an **OAuth Client ID** of type "Web application"
3. Add the exact redirect URI shown in Session Clock's Google connect panel as an **Authorized redirect URI**
4. Copy the **Client ID**
5. In Session Clock: Settings → Integrations → Google Calendar (or YouTube) → paste Client ID → **Connect Google**
6. Sign in with the real Google popup — this connects both Calendar and YouTube at once

---

## Notion

Shows your incomplete Notion tasks from a connected database.

**What you need either way:** A Notion database shared with your integration, and its Database ID from the URL: `notion.so/[workspace]/[DATABASE_ID]?v=...`

**OAuth setup:**
1. Go to [notion.so/my-integrations](https://www.notion.so/my-integrations) → **New integration**, set it **public**
2. Add the exact redirect URI shown in Session Clock's Notion connect panel
3. Copy the **OAuth Client ID**
4. In Session Clock: Settings → Integrations → Notion → paste Client ID → Connect
5. Share your database with the integration, then paste its Database ID

**Manual token fallback:** click "or paste a token manually ▾" and use an **Internal Integration Token** (starts with `secret_`) from a private integration instead.

**Note on CORS:** Notion's API doesn't support direct browser requests. Session Clock routes Notion calls through a first-party Cloudflare Pages Function (`functions/api/notion/[[path]].ts`) rather than a third-party proxy, so this works out of the box on the live Cloudflare Pages deployment. If you self-host the static build elsewhere without an equivalent proxy, Notion calls will fail with a CORS error.

---

## Todoist

Shows today's and overdue tasks with one-tap completion.

**OAuth setup:**
1. Go to [developer.todoist.com/appconsole](https://developer.todoist.com/appconsole) → create an app
2. Add the exact OAuth redirect URL shown in Session Clock's Todoist connect panel
3. Copy the **Client ID**
4. In Session Clock: Settings → Integrations → Todoist → paste Client ID → Connect

**Manual token fallback:** click "or paste a token manually ▾" and paste your **API Token** from Todoist → avatar → Settings → Integrations.

**Features once connected:**
- Today's tasks and overdue items listed in the focus sidebar
- Tap any task to mark it complete (syncs to Todoist immediately)

---

## Linear

Shows your assigned open issues.

**OAuth setup:**
1. Go to [linear.app/settings/api/applications](https://linear.app/settings/api/applications) → create an OAuth app
2. Add the exact redirect URI shown in Session Clock's Linear connect panel
3. Copy the **Client ID**
4. In Session Clock: Settings → Integrations → Linear → paste Client ID → Connect

**Manual token fallback:** click "or paste a token manually ▾" and paste a **Personal API Key** (starts with `lin_api_`) from Linear → Settings → API → Personal API Keys.

---

## GitHub

Shows your assigned open issues and pull requests.

**OAuth setup:**
1. Go to [github.com/settings/developers](https://github.com/settings/developers) → **New OAuth App**
2. Set the **Authorization callback URL** to the exact URL shown in Session Clock's GitHub connect panel
3. Copy the **Client ID**
4. In Session Clock: Settings → Integrations → GitHub → paste Client ID → Connect

**Manual token fallback:** click "or paste a token manually ▾" and paste a classic **Personal Access Token** (starts with `ghp_`, scopes `repo` + `read:user`) from [github.com/settings/tokens](https://github.com/settings/tokens).

---

## Security Note

All tokens are XOR-obfuscated before being written to `localStorage`. This prevents casual reading in DevTools but is not cryptographic encryption — the obfuscation key is in the JavaScript bundle. Treat your browser's localStorage as you would a password manager entry: don't use Session Clock on shared computers for sensitive API tokens.

OAuth flows for Notion, Todoist, Linear, and GitHub are completed through a small first-party token-exchange proxy (`functions/api/oauth/token.ts`, a Cloudflare Pages Function — see [Architecture](Architecture)) since those providers require a client secret that can't safely live in a static site. Spotify and Google don't need this — Spotify uses a PKCE public-client flow, and Google Identity Services runs its token flow directly in the browser.

To disconnect any integration: Settings → Integrations → click the service → **Disconnect**.

