# Releasing a new version

1. Bump `version` in `PSAPP` near the top of `index.html` (e.g. `1.3.0` → `1.4.0`).
2. Set the same number in `version.json`, with short `notes` players will see.
3. Bump the cache name in `sw.js` (`pitchside-vN`).
4. Push to `main`. Installed apps show an update prompt on next launch, or via **Update game**.

## Player database

- Playable leagues: `LG` (clubs) and `RP` (real squads), with summer moves in `TR`. A move to `-` sends the player to the free-agent pool.
- World leagues (no fixtures, but in the transfer market): `WLG` (clubs) and `WRP` (well-known players). The rest of each squad is generated.
- Free agents are players with `fa:1` and no club. The pool is topped up and aged every summer.
