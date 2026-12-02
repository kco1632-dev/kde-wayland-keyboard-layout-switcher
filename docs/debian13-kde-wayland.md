# Debian 13 + KDE Plasma Wayland

## Scope
Tested on Debian 13, KDE Plasma 6.3.6, Wayland, with one USB Japanese keyboard and one Bluetooth English keyboard.

The layout is system-wide and switches according to the most recently used physical keyboard. It is not simultaneous per-device layout isolation.

## 1. Identify keyboard devices
```bash
cat /proc/bus/input/devices
udevadm info --query=property --name=/dev/input/eventX
```
Replace eventX with the candidate device. Confirm ID_INPUT_KEYBOARD=1 and check ID_BUS, ID_VENDOR_ID, ID_MODEL_ID and NAME. Some physical keyboards expose additional system-control or consumer-control event interfaces; do not treat those as ordinary keyboard interfaces.

## 2. udev permissions
Example rule structure:
```udev
SUBSYSTEM=="input", KERNEL=="event*", ENV{ID_INPUT_KEYBOARD}=="1", ENV{ID_BUS}=="usb", ENV{ID_VENDOR_ID}=="04d9", ENV{ID_MODEL_ID}=="1603", OWNER="YOUR_USER", MODE="0600"
SUBSYSTEM=="input", KERNEL=="event*", ENV{ID_INPUT_KEYBOARD}=="1", ENV{ID_BUS}=="bluetooth", OWNER="YOUR_USER", MODE="0600"
SUBSYSTEM=="misc", KERNEL=="uinput", OWNER="YOUR_USER", MODE="0600"
```
Replace YOUR_USER and the example USB IDs with values verified on the target machine. Restrict the Bluetooth rule further when suitable device IDs are available. These rules grant access to selected devices; do not grant broad input-device access without review.

## 3. Enable uinput
```bash
sudo modprobe uinput
echo uinput | sudo tee /etc/modules-load.d/kb-layout-daemon.conf
```

## 4. Build the daemon
Upstream: https://github.com/aydiler/kb-layout-daemon
Tested revision: b14b0dc7f732c12e08179b11d426cecaae9b19ba
```bash
git clone https://github.com/aydiler/kb-layout-daemon.git
cd kb-layout-daemon
git checkout b14b0dc7f732c12e08179b11d426cecaae9b19ba
cargo build --release --locked
sudo install -m 0755 target/release/kb-layout-daemon /usr/local/bin/kb-layout-daemon
```

## 5. Device-name matching adjustment
The tested build uses exact, trimmed, case-insensitive matching in both find_keyboards and match_keyboard_config, instead of substring matching:
```rust
name.trim().eq_ignore_ascii_case(kb.name.trim())
name.trim().eq_ignore_ascii_case(kb_config.name.trim())
```
Inspect the source around both functions before applying this change. Upstream revisions may differ.

## 6. KDE and daemon configuration
Configure both Japanese (JP) and English (US) layouts in KDE. Ensure the layout indices in the daemon configuration match the KDE layout order. Use the actual device names reported on the target system.

The tested daemon mode is:
```toml
mode = "passive"
```
Follow the configuration format supplied by the checked-out daemon revision for the keyboard entries.

## 7. User service verification
Check that ExecStart points to the installed binary, /usr/local/bin/kb-layout-daemon.
```bash
systemctl --user status kb-layout-daemon.service --no-pager
journalctl --user -u kb-layout-daemon.service -n 30 --no-pager
```

## 8. Functional test
Press a key on each physical keyboard in turn. Confirm that the expected system-wide layout becomes active and test punctuation and symbols.

## Security and portability
Back up existing udev rules before changing them. Reconnect devices after reloading rules and verify ownership and permissions. Do not copy device IDs, event numbers or user names from another machine without checking them locally.

This guide has been verified only on the environment described above. Other distributions, desktop environments and keyboard models have not been verified.
