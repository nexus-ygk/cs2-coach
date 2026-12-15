# CS2 Coach

**Open it online: https://nexus-ygk.github.io/cs2-coach/**

Free AI chat coach for Counter-Strike 2: load Leetify stats for you and your squad (up to 5), then ask for practice plans, map strats, economy calls and role advice.

## Features
- **Three AI modes**
  - **Guest**: no sign-in, no key (via Pollinations' free tier, about 1 reply every 45 s per network). The free service is often unavailable from browsers; when it fails, the app tells you why and offers one-click switches.
  - **Puter**: sign in with a free Puter account, no API key.
  - **Gemini**: your own free key from [Google AI Studio](https://aistudio.google.com/app/apikey).
- **Squad intel**: load players by Steam64 ID or `steamcommunity.com/profiles/<id>` URL with a free [Leetify API key](https://leetify.com/app/developer), or **enter stats manually** (no key needed). Your squad is remembered between visits.
- HUD scoreboard, killfeed, map quick-picks (all 8 Active Duty maps incl. Overpass), Copy, Retry on failed replies and Export chat as Markdown.

## Privacy
API keys (Gemini and Leetify) are kept **in memory for the open tab only**, never saved to storage, and only sent to Google or Leetify. Older versions saved the Gemini key in localStorage; v1.4.0 deletes it on load.

## Download / run locally
Go to [Releases](https://github.com/nexus-ygk/cs2-coach/releases/latest), download `cs2-coach-site-<version>.zip` (or Source code zip), unzip and open `index.html` in a browser (Puter sign-in works best from the online version).

Not affiliated with Valve or Leetify. by w8eyzzz
