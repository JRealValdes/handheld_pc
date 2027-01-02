# PS5 + CachyOS

Live device folder for the Sony PlayStation 5 running CachyOS.

- Hostname: `ps5`
- DMI: `PlayStation 5` / Sony Interactive Entertainment
- CPU: AMD Custom Zen 2 (Oberon)
- Desktop: KDE Wayland
- Packages: `pacman`

## Fixes

_(none confirmed on CachyOS yet)_

## Historical Ubuntu work

The previous Linux install on this PS5 was Ubuntu. Those notes stay in [`../ps5-ubuntu/`](../ps5-ubuntu/).

The DualSense Bluetooth drop after launching Marvel Rivals was confirmed on Ubuntu (`Linux 7.1.7`). Re-test on CachyOS if the same symptom appears. Do not copy that workaround here until it is checked on this stack.

## Scope notes

- New PS5 files go under `devices/ps5-cachyos/`.
- Prefer diagnosing BlueZ / kernel HID / Steam Input before changing system packages.
