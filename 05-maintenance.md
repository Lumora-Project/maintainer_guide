# 5. Maintenance

## Branches

- Device repos: branch `17` (Android 17, LineageOS 24.0). `17.2` = QPR2, later.
- Keep LineageOS history; merge upstream, do not copy files.

## Commits

- One change per commit.
- Subject: `<device>: <what>`, e.g. `lavender: Update fingerprint HAL`.
- Body: why, and what you tested.

## Changelog

- One file per device: [`OTA/changelog/<codename>.md`](https://github.com/Lumora-Project/OTA/tree/main/changelog), newest release on top.
- Send changes as a pull request to OTA.

## Before every release

- [ ] Clean build from a fresh `repo sync`
- [ ] Boots after a clean flash and after an update (dirty flash)
- [ ] SELinux enforcing, no new denials (`adb shell dmesg | grep avc`)
- [ ] Calls, SMS, mobile data, Wi-Fi, Bluetooth, GPS
- [ ] Camera, fingerprint, audio, sensors
- [ ] Settings > About phone shows the right device details
- [ ] Monthly security patch merged

## Sources

- Device, vendor and kernel repos public (GPL for the kernel).
- `LUMORA_KERNEL_SOURCE` points to the kernel you ship.
