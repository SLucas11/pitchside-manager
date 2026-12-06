# Releasing a new version

1. Bump `version` in `PSAPP` near the top of `index.html` (e.g. `1.3.0` → `1.4.0`).
2. Set the same number in `version.json`, with short `notes` players will see.
3. Bump the cache name in `sw.js` (`pitchside-vN`).
4. Push to `main`. Installed apps show an update prompt on next launch, or via **Update game**.
