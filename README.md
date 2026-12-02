# KDE Wayland Keyboard Layout Switcher

Per-physical-keyboard layout switching on KDE Plasma Wayland using [kb-layout-daemon](https://github.com/aydiler/kb-layout-daemon).

## Verified environment
- Debian 13
- KDE Plasma 6.3.6 on Wayland
- kb-layout-daemon 0.2.2
- USB keyboard: Japanese (JP)
- Bluetooth keyboard: English (US)

## Important behavior
The active keyboard layout is system-wide and follows the most recently used physical keyboard. This does not provide simultaneous independent layouts for each keyboard.

The verified configuration uses passive mode.

## Documentation
- [Installation and configuration](docs/debian13-kde-wayland.md)

## Notes
- This is a configuration guide, not a fork of kb-layout-daemon.
- Only the environment described above has been verified.
- Device names, vendor/product IDs, permissions and KDE settings must be checked on each target system.
- Review udev permissions before applying rules.

## Upstream
https://github.com/aydiler/kb-layout-daemon
