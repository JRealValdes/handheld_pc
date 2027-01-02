# Agent instructions — handheld_pc

This repository stores **tools and fixes** for handheld PCs (Steam Deck, Lenovo Legion Go 2, …).

## How to work here

1. Identify the **device** from the live machine (`devices/legion-go-2`, `devices/ps5-cachyos`, `devices/ps5-ubuntu`, `devices/steam-deck`, …).
   PS5 + CachyOS work goes in `devices/ps5-cachyos/`. `devices/ps5-ubuntu/` is the Ubuntu-era archive.
2. Prefer extending an existing fix folder over creating ad-hoc scripts in `$HOME/Downloads`.
3. Every fix folder should contain at least:
   - a runnable script or clear manual steps
   - `KNOWLEDGE.md` — durable context (root cause, verification, anti-patterns)
4. Keep system changes minimal. SteamOS already manages InputPlumber targets via `steamos-manager` for Legion Go (`deck-uhid`).
5. Game dumps and recomps on this Legion Go 2: read [`docs/legion-go2-recomps.md`](docs/legion-go2-recomps.md). If the user is building inFamous 2, follow `.cursor/skills/infamous2-recomp-steam/SKILL.md`. Zelda stays in its own workspace and the personal skill `longshot-recomp-steam`.

## When the user reports a regression

1. Read the device fix `KNOWLEDGE.md` before inventing a new theory.
   Legion Go 2 resume pad / stuck RB: `devices/legion-go-2/fixes/resume-gamepad/KNOWLEDGE.md` §0.
   User flow is Desktop + clock time + one-line symptom. **You** run
   `trace-legion-go2-resume-gamepad.sh find <HH:MM>` (not only `LATEST`), read `verdict.txt` /
   `diagnosis.txt` first when present, then the rest of that cycle. Diagnose H1 vs H2 before
   expanding repair. Do not ask them to run nudges in Gaming mode.
2. Run the fix script if one exists; if it fails, use its debug dump.
3. Do **not** reinstall custom InputPlumber binaries or set `GYRO_GAIN` multipliers unless stock paths are proven broken *and* documented.

## Anti-patterns (learned the hard way)

- Treating AMD SFH IIO `buffer/enable` failures as the Legion Go 2 gyro blocker (InputPlumber polls `*_raw`, not the IIO buffer).
- Multiplying controller gyro (already i16-scale) by large gains (e.g. 50) → saturation / jitter.
- Fighting `steamos-manager` target selection with extra systemd oneshots when `deck-uhid` already exposes gyro.

## Adding a new fix

```text
devices/<device>/fixes/<short-name>/
  README.md          # one-screen summary + how to run
  KNOWLEDGE.md       # full durable context
  fix-....sh         # optional automation
```

PS5 + CachyOS work goes under `devices/ps5-cachyos/`. Update the device `README.md` index and the root `README.md` table if needed.
