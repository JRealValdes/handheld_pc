---
name: infamous2-recomp-steam
description: >-
  Wait for an inFamous 2 recomp build on the Legion Go 2, then finish post-build
  checks and Steam shortcut state. Use when the user says they are building or
  updating inFamous 2, asks you to do your part after the build, or asks if the
  port is ready to play.
---

# inFamous 2 recomp on SteamOS

Read `docs/legion-go2-recomps.md` as well. Decisions there win if this file and that doc disagree.

Port docs: `AGENTS.md` and `docs/CLI.md` inside the port folder. Operate with `./inf2.sh`. Do not edit port files. Do not run `inf2` as root.

## Current play setup

Update this section after each successful install or update.

- Port: `/home/deck/Games/Recomps/Sony PlayStation 3/inFamous 2`
- Version at first move: v0.7.7
- Dump: `/run/media/deck/LeGoSDCard/Library/Sony PlayStation 3/inFamous 2` (`BCES01143`)
- First install flags seen: `--disc` that dump, `--link-game`, `--no-pgo`
- Built: 2026-12-27, v0.7.7, `Infamous2Recomp` + `libInfamous2Game.so`
- `game/disc` is a symlink to the SD dump. Keep the SD card in.
- Saves: `<port>/game/gamedata/dev_hdd0/home/00000001/savedata` and `<port>/saves-backup/`
- Setup log: `<port>/work/logs/setup.log`
- Launch: `<port>/tools/play.sh` (also `Play inFAMOUS 2` and the desktop entry `inFAMOUS 2 (PC port)`)
- Steam user `909627337`
- Steam shortcut name: `Infamous 2 Recomp`
- Appid `3828793118`
- Shortcut exe: `"<port>/tools/play.sh"`
- The older non-Steam entry `inFamous 2` still launches RPCS3. Leave it.
- Add or retarget Steam with the port's `tools/steam_shortcut.py` while Steam is closed. That tool only appends; it does not rewrite other entries.

## When the user says the build is underway

1. Turn the screen off. On this KDE Wayland session: `kscreen-doctor --dpms off`. Do not suspend, hibernate, or lock. The machine stays awake.
2. Detect the job. A running build looks like `setup.sh`, `tools/setup.sh`, `tools/install_gui.sh`, `inf2.sh install`, `cmake`, `ninja`, or `clang++` under the port folder. Progress is in `work/logs/setup.log`.
3. If nothing is running, the build may already be finished. Check `setup.log` mtime and `./inf2.sh status --json`. Do not wait for `work/launcher-built-with.txt`; it was missing after the 2026-12-27 install.
4. Do the post-build steps below.
5. Turn the screen on with `kscreen-doctor --dpms on`. Tell the user in chat that it is ready to switch to Gaming mode and play. If something failed, turn the screen on anyway and say what is not ready.

Do not start a second `install` while `setup-running` (exit 69).

## While waiting

- Do not close the installer, zenity progress window, shader-prepare step, or a PGO autoplay window.
- With `--link-game`, do not unmount or eject the SD card.
- Poll `work/logs/setup.log`. The last step is `preparing the game's shaders`. Done when setup exits and the log shows the game built, or `./inf2.sh status --json` reports `data.installed` true.
- `--no-pgo` can still compile with the release PGO profile. That is not a local autoplay.

## After the build

1. Confirm `./inf2.sh status --json`: `ok` and `data.installed` true. Read `data.folders`.
2. If PGO ran, wait until that autoplay ends. Do not kill it.
3. If the installer or game is still open and files must be checked, quit only leftover setup windows. Do not kill a play session the user started. Unsaved progress is lost.
4. Confirm the non-Steam shortcut `Infamous 2 Recomp` points at this port's `tools/play.sh`. Do not rewrite other shortcuts, including the RPCS3 entry `inFamous 2`. If Steam rewrote the list, re-read `shortcuts.vdf`. Keys may be `AppName`/`Exe` or `appname`/`exe`. To add a missing shortcut, quit Steam (`steam -shutdown`), run `tools/steam_shortcut.py add --user 909627337 --name "Infamous 2 Recomp" --exe <port>/tools/play.sh --start-dir <port> --art <dump>/PS3_GAME`, then `steam -silent`. Keep `shortcuts.vdf` executable.
5. Confirm `game/disc` still resolves to the SD dump when `--link-game` was used. Never delete that dump or the NAS copy.
6. Confirm existing saves were not deleted. Missing save folders before the first play are normal.
7. Update **Current play setup** in this file.
8. Turn the screen on and say it is ready for Gaming mode.

## Updates

`./inf2.sh update` installs a newer port. After it finishes, run the same post-build checks. Do not move the port folder after Steam was pointed at it unless the shortcut is retargeted.

## Never

- Never download the game, a license, a disc key, or PS3 firmware yourself. `inf2 install` / `update` may fetch Sony updates and firmware.
- Never delete, move, or overwrite saves or `saves-backup`.
- Never share a built game.
- Never copy Zelda Longshot wrapper, `.nup`, or save-slot steps onto this port.
