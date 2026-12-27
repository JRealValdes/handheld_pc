# Lenovo Legion Go 2

SteamOS handheld (DMI product `{83N0,83N1}`). Input stack: **InputPlumber** + **hid-lenovo-go** + **steamos-manager**.

## Fixes

| Fix | Summary |
|-----|---------|
| [gyroscope-imu-udev](fixes/gyroscope-imu-udev/) | Gyro knowledge + fixes; script currently covers Case A (stock udev IMU attrs, including after a Windows boot clears them) |
| [suspend-wake](fixes/suspend-wake/) | Open: s2idle stuck — optional settle; dumps only with `--debug` |
| [resume-gamepad](fixes/resume-gamepad/) | Open: after resume the game loses the pad; Legion button / Steam OS still work |

Game dumps and recomps (Zelda, inFamous 2): [`docs/legion-go2-recomps.md`](../../docs/legion-go2-recomps.md).

## Official stack notes

- Package: `inputplumber` → `/usr/bin/inputplumber`
- Device profile: `/usr/share/inputplumber/devices/50-legion_go_2.yaml`
- Targets (steamos-manager): `deck-uhid`, `keyboard`, `mouse`  
  → `/usr/share/steamos-manager/devices/legion-go-series.toml`
- Controller USB PID (XInput attached): `17ef:61eb`
