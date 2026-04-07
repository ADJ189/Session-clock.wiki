# Integrations

Session Clock supports 6 optional integrations. All are **opt-in**, **local-only** (tokens are obfuscated and stored in `localStorage` — never sent to any server other than the respective service), and **disconnectable** at any time.

Access: **Settings → General → Integrations** or `Ctrl+K → settings`.

---

## Spotify

Shows your current track and lets you launch focus playlists.

**What you need:** A free Spotify Developer account to get a Client ID (takes ~2 minutes).

**Setup:**
1. Go to [developer.spotify.com/dashboard](https://developer.spotify.com/dashboard) and log in
2. Click **Create app**
3. Name it anything (e.g. "Session Clock")
4. Set **Redirect URI** to your app URL: `https://ADJ189.github.io/Accurate-Time-/` (or `http://localhost:5173/` for local dev)
5. Copy the **Client ID**
6. In Session Clock: Settings → Integrations → Spotify → paste Client ID → Connect
7. Authorise in the Spotify popup — you'll be redirected back automatically

**Features once connected:**
- Now-playing display with track and artist
- Play/pause control
- Launch a curated focus playlist (searches "Focus Deep Work", "Lo-Fi Beats" etc.)

---

## Google Calendar

Shows your upcoming events for the next 7 days.

**What you need:** A free Google Cloud API key with Calendar API enabled.

**Setup:**
1. Go to [console.cloud.google.com](https://console.cloud.google.com)
2. Create a project (or use an existing one)
3. Go to **APIs & Services → Library** → search "Google Calendar API" → Enable
4. Go to **APIs & Services → Credentials** → **Create Credentials → API Key**
5. Copy the API key
6. In Session Clock: Settings → Integrations → Google Calendar → paste API Key + Calendar ID
   - Calendar ID is usually your Google email address (e.g. `yourname@gmail.com`) or `primary`

**Note:** This uses a public read-only API key. It can only read calendars that are set to public, or your own calendar when accessed from a browser with your Google session active. For private calendars, OAuth would be needed — that's a future enhancement.

---

## Notion

Shows your incomplete Notion tasks from a connected database.

**What you need:** A Notion integration token and a database ID.

**Setup:**
1. Go to [notion.so/my-integrations](https://www.notion.so/my-integrations) → **New integration**
2. Name it (e.g. "Session Clock"), select your workspace, click Submit
3. Copy the **Internal Integration Token** (starts with `secret_`)
4. Open your Notion database → click `...` → **Add connections** → select your integration
5. Copy the **Database ID** from the URL: `notion.so/[workspace]/[DATABASE_ID]?v=...`
6. In Session Clock: Settings → Integrations → Notion → paste both fields → Connect

**Note:** Notion's API does not support direct browser requests (CORS). Session Clock uses a configurable proxy URL. For the hosted version at GitHub Pages, you may need to self-host a lightweight proxy — see the Architecture wiki page for details.

---

## Todoist

Shows today's and overdue tasks with one-tap completion.

**What you need:** Your Todoist API token.

**Setup:**
1. Open Todoist → click your avatar → **Settings → Integrations**
2. Scroll to **API token** → copy it
3. In Session Clock: Settings → Integrations → Todoist → paste token → Connect

**Features once connected:**
- Today's tasks and overdue items listed in the focus sidebar
- Tap any task to mark it complete (syncs to Todoist immediately)

---

## Linear

Shows your assigned open issues and PRs.

**What you need:** A Linear Personal API Key.

**Setup:**
1. Open Linear → **Settings → API → Personal API Keys** → Create key
2. Copy the key (starts with `lin_api_`)
3. In Session Clock: Settings → Integrations → Linear → paste key → Connect

---

## GitHub

Shows your assigned open issues and pull requests.

**What you need:** A GitHub Personal Access Token.

**Setup:**
1. Go to [github.com/settings/tokens](https://github.com/settings/tokens) → **Generate new token (classic)**
2. Check scopes: `repo` and `read:user`
3. Generate and copy the token (starts with `ghp_`)
4. In Session Clock: Settings → Integrations → GitHub → paste token → Connect

---

## Security Note

All tokens are XOR-obfuscated before being written to `localStorage`. This prevents casual reading in DevTools but is not cryptographic encryption — the obfuscation key is in the JavaScript bundle. Treat your browser's localStorage as you would a password manager entry: don't use Session Clock on shared computers for sensitive API tokens.

To disconnect any integration: Settings → Integrations → click the service → **Disconnect**.
