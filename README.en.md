# ThinUPS

This repository distributes ThinUPS firmware and applications. The Gitee and GitHub mirrors share an [Ed25519-signed update manifest](updates/stable.json). See the [Chinese release notes](README.md) for all platforms.

## T36 firmware 1.0.29

**Download the APP HEX for T36 hardware 1.0** · [Gitee](https://gitee.com/thinova/thinups/raw/main/firmware/ThinUPS_T36_APP_1.0.29.hex) · [GitHub](https://raw.githubusercontent.com/Thinova/thinups/main/firmware/ThinUPS_T36_APP_1.0.29.hex)

This release improves Windows battery reporting and dual-host USB support. The standby display shows a continuous battery gauge, output power and a simplified cat animation.

Update Monitor first, then use its firmware page to check for updates. Keep external power and USB connected and power attached equipment independently. Start the update from one host only. Both USB connections will briefly drop. The Bootloader stays in place.

Devices already reporting 1.0.29 will not receive a same-version prompt. To install this build on such a device, check the model and hardware version and select the downloaded HEX manually.

HEX SHA-256 `50c3c64a61d8e40dddd76526ede779d64776dea4c067fd7487f522e506e7e015`

## macOS Monitor 2.0.19

**Download the universal ZIP for macOS 13 or later** · [Gitee](https://gitee.com/thinova/thinups/raw/main/apps/macos/2.0.19/ThinUPS_Monitor-macOS-universal2.zip) · [GitHub](https://raw.githubusercontent.com/Thinova/thinups/main/apps/macos/2.0.19/ThinUPS_Monitor-macOS-universal2.zip)

Supports Intel and Apple Silicon. The dashboard now adapts to window width and shows distinct USB and DC port icons. Compare input and total output power over one or five minutes. Battery settings have their own page with input validation and undo.

Extract the ZIP to a writable location such as `~/Applications`. Existing users can check for updates in the app. Updating Monitor does not flash the UPS. The app is ad-hoc signed and has not been notarized by Apple.

ZIP SHA-256 `64dcc338aa97c421df80de19e791b4c87bc6ecfd4f04d232f7647f15134b0b68`

## ThinUPS for fnOS 1.0.49

**Download ThinUPS.fpk** · [Gitee](https://gitee.com/thinova/thinups/raw/main/apps/fnos/1.0.49/ThinUPS.fpk) · [GitHub](https://raw.githubusercontent.com/Thinova/thinups/main/apps/fnos/1.0.49/ThinUPS.fpk)

The universal package requires fnOS 0.8.20 or later and is 84,112 bytes. Updating the app leaves UPS firmware unchanged.

- For a new installation or an upgrade from the original 1.0.33 or 1.0.34, sign in as an administrator and upload the FPK through App Center’s manual installation option.
- On 1.0.35 or later, open ThinUPS from the fnOS desktop as an administrator, check for app updates, and confirm version 1.0.49. If the update fails, install the FPK manually. Direct access on port 8787 is read-only.
- The dashboard shows input, battery, 5 V USB and 12 V DC readings. Compare input power with total output over the last minute or five minutes.

Firmware updates require separate confirmation. With a direct dual-HID connection, the T36 can enter the bootloader automatically for both online updates and local HEX files. In NUT mode or if switching fails, follow the prompt to hold the device button until BOOT appears. Keep external power and USB connected and power the NAS independently. This release improves USB write timing, skips offline NUT entries and refreshes the firmware version after reconnection.

FPK SHA-256 `d59ece41bea5fc5175c2632426d8fc6ffb11da6674960d609fa81a53a581ef59`
