# PS5 + Ubuntu

Historical notes from the Ubuntu gaming stack on this PlayStation 5, with **DualSense** typically over Bluetooth + Steam.

Live CachyOS work belongs in [`../ps5-cachyos/`](../ps5-cachyos/).

## Fixes

| Fix | Summary |
|-----|---------|
| [dualsense-bt-disconnect](fixes/dualsense-bt-disconnect/) | DualSense drops a few seconds into a game (Marvel Rivals). Workaround confirmed on Ubuntu: Steam PlayStation Controller Support **Disabled** |

## Scope notes

- This folder is the Ubuntu-era archive. Do not add new PS5 files here.
- The DualSense workaround was confirmed on Ubuntu (`Linux 7.1.7`). Re-check it on CachyOS before treating it as current.
- Prefer diagnosing BlueZ / kernel HID / Steam Input before changing system packages.
