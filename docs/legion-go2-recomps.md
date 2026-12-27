# Legion Go 2 game dumps and recomps

Durable layout on this SteamOS machine. Builds stay on the internal SSD. Original dumps stay on the SD card. Never delete a dump as part of a recomp update.

## Folder architecture

| Role | Path |
|------|------|
| Original dumps | `/run/media/deck/LeGoSDCard/Library/<platform>/<game>/` |
| EmuDeck view | `/run/media/deck/LeGoSDCard/Emulation/roms/<shortname>` → `../../Library/<platform>` |
| Recomp projects | `/home/deck/Games/Recomps/<platform>/<game>/` |
| NAS source | `smb://…@100.88.128.69/Media/Videojuegos/Biblioteca videojuegos/<platform>/` |

Do not leave installers or dumps in `~/Downloads`.

## Current games

| Game | Dump | Recomp |
|------|------|--------|
| Zelda OoT (Switch 2) | `Library/Nintendo Switch 2/The Legend of Zelda Ocarina of Time/*.nup` | `Games/Recomps/Nintendo Switch 2/The Legend of Zelda Ocarina of Time/` |
| inFamous 2 (PS3, `BCES01143`) | `Library/Sony PlayStation 3/inFamous 2/` (`PS3_GAME`) | `Games/Recomps/Sony PlayStation 3/inFamous 2/` |

EmuDeck PS3: `Emulation/roms/ps3` → `Library/Sony PlayStation 3`.

## Shared build handling

Taken from the Zelda Longshot workflow on this Legion Go 2:

1. Desktop Mode. The machine stays awake.
2. Turn the screen off with `kscreen-doctor --dpms off`. Do not suspend, hibernate, or lock.
3. Wait until the build finishes. Do not start a second build.
4. Do that recomp's post-build steps.
5. Turn the screen on with `kscreen-doctor --dpms on`. If something failed, turn it on anyway and say what is not ready.

While a PGO / shader / autoplay window is open, do not touch it.

## Zelda

Managed in its own Cursor workspace:

`/home/deck/Games/Recomps/Nintendo Switch 2/The Legend of Zelda Ocarina of Time`

Personal skill: `~/.cursor/skills/longshot-recomp-steam/SKILL.md`  
Project rule there: `.cursor/rules/longshot-recomp.mdc`

Do not copy Longshot wrapper, save, or `.nup` steps onto other recomps.

## inFamous 2

Port: SamiEnazi/infamous2-port. Operate with `./inf2.sh`, not by editing port files.

Skill: `.cursor/skills/infamous2-recomp-steam/SKILL.md`

Dump: `BCES01143` Europe folder with `PS3_GAME`. NAS also has the Europe ISO and `Patches/*.pkg`. The port downloads Sony updates itself.

This first install used `--link-game`: `game/disc` points at the SD dump. Keep the SD card inserted.

## inFamous 2 first build (2026-12-27)

- Done when `setup.log` ends with the shaders step and `./inf2.sh status --json` reports `installed: true`. `work/launcher-built-with.txt` was absent after this install; do not wait for that file.
- The last installer step prepares shaders (`preparing the game's shaders`). Wait for it.
- `--no-pgo` still compiled with the release PGO profile. No autoplay window opened.
- Launch with `tools/play.sh`. The binary is `work/port/build/Infamous2Recomp`.
- Saves folders are created on first play. Missing before that is normal.
- Steam shortcut `Infamous 2 Recomp` starts `tools/play.sh`. Appid `3828793118`, Steam user `909627337`.
- The older non-Steam entry `inFamous 2` still launches RPCS3. Leave it.
- Add the shortcut with the port's `tools/steam_shortcut.py` while Steam is closed, then start Steam again. Artwork comes from the dump's `PS3_GAME/ICON0.PNG` and `PIC1.PNG`.
- `shortcuts.vdf` mixes `AppName`/`Exe` and `appname`/`exe`. Read the keys case-insensitively. Keep the file executable.
