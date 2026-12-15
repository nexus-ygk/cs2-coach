# Changelog

## v1.4.0 (2026-12-15)
### Fixed
- Leetify's public API now needs a key: added a Leetify API key box (with a "test key" button) and clear errors for missing/invalid keys, rate limits and private profiles.
- Guest mode no longer fails silently: Pollinations' free tier rejects many browser requests (HTTP 400/402). The app now explains it, shows the wait time on rate limits, and offers Retry / Switch to Puter / Use Gemini key.
- Gemini key is no longer stored in localStorage (kept in memory for the tab only); any previously saved key is removed.
- Win rate showed 0% when unknown; now shows "–". Custom `/id/` Steam URLs get a helpful message.

### Added
- Manual stats form (no Leetify key needed).
- Squad is saved between visits.
- Retry button on failed replies; Overpass map chip; version in footer.
- Release workflow that attaches a ready-to-use site zip to every GitHub release.

## v1.3
- Rounded glass UI. (v1.2: HUD, killfeed, hero art.)
