# ThinUPS

This repository distributes ThinUPS firmware and applications. The Gitee and GitHub mirrors share an [Ed25519-signed update manifest](updates/stable.json). See the [Chinese release notes](README.md) for all platforms.

The download folders contain only the latest stable release for each platform. Check for updates again before downloading to refresh any cached links.

## T36 firmware 1.0.32

**Download the APP HEX for T36 hardware 1.0** · [Gitee](https://gitee.com/thinova/thinups/raw/main/firmware/ThinUPS_T36_APP_1.0.32.hex) · [GitHub](https://raw.githubusercontent.com/Thinova/thinups/main/firmware/ThinUPS_T36_APP_1.0.32.hex)

The new defaults are 2600 mAh per cell, 48 mΩ combined internal resistance for the two cells in series, and 3.65 V nominal per cell (7.30 V for the pack).

The firmware uses these defaults when no valid settings are stored. Updating preserves valid settings. For older records without a nominal voltage, the firmware keeps the stored capacity and resistance and uses 3.65 V per cell. To change an existing configuration, read the current values in Monitor and save the settings for your cells.

Devices on 1.0.31 can upgrade directly. Update Monitor first, then check for updates on the firmware page. Keep external power and USB connected and power attached equipment independently. Start the update from one host only. Both USB connections will briefly drop. The Bootloader stays in place.

HEX SHA-256 `d1b55e49e7b597df8f8c577458973d5fb96e1a56a33ca3afab93a3c9aa248d6f`

## Windows Monitor 2.0.11

Windows 10 and 11 x64 · [Gitee ZIP](https://gitee.com/thinova/thinups/raw/main/apps/windows/2.0.11/ThinUPS_Monitor-windows-x64.zip) · [GitHub ZIP](https://raw.githubusercontent.com/Thinova/thinups/main/apps/windows/2.0.11/ThinUPS_Monitor-windows-x64.zip)

After switching to the bootloader, Monitor checks device identity and waits for stable version reports for at least five seconds before writing in 32-byte packets. If a packet times out, keep external power and USB connected. Confirm the device and restart the flash from the beginning or use online recovery. Do not force a return to the APP.

One T36 HW 1.0 test with Bootloader 1.2.8 passed local recovery to 1.0.29 followed by an online upgrade to 1.0.30. Both stages passed readback, reboot and telemetry checks.

**If you enabled power protection in an older version, uninstall the service from its power protection page before upgrading.** Replacing the app leaves the installed `ThinUPSMonitor` service running. Windows power settings now determine the low-battery action. Monitor still displays battery alerts.

The battery editor matches macOS and adds live validation, undo and a summary before writing. For two cells in series, enter the capacity of one cell and the sum of both internal resistances.

Extract the ZIP to a dedicated writable folder and run `ThinUPS_Monitor.exe`. The update manifest is signed with Ed25519. The executable has no Authenticode signature.

SHA-256 `35b5f8e1d8790502a13030ceab946837e9fa09ecf0b61eaebb5ddf63b21c0bb9`

## macOS Monitor 2.0.19

**Download the universal ZIP for macOS 13 or later** · [Gitee](https://gitee.com/thinova/thinups/raw/main/apps/macos/2.0.19/ThinUPS_Monitor-macOS-universal2.zip) · [GitHub](https://raw.githubusercontent.com/Thinova/thinups/main/apps/macos/2.0.19/ThinUPS_Monitor-macOS-universal2.zip)

Supports Intel and Apple Silicon. The dashboard now adapts to window width and shows distinct USB and DC port icons. Compare input and total output power over one or five minutes. Battery settings have their own page with input validation and undo.

Extract the ZIP to a writable location such as `~/Applications`. Existing users can check for updates in the app. Updating Monitor does not flash the UPS. The app is ad-hoc signed and has not been notarized by Apple.

ZIP SHA-256 `64dcc338aa97c421df80de19e791b4c87bc6ecfd4f04d232f7647f15134b0b68`

## ThinUPS Monitor for Raspberry Pi OS 1.4.4

**Download ThinUPS-Pi-1.4.4.tar.gz** · [Gitee](https://gitee.com/thinova/thinups/raw/main/apps/raspberrypi/1.4.4/ThinUPS-Pi-1.4.4.tar.gz) · [GitHub](https://raw.githubusercontent.com/Thinova/thinups/main/apps/raspberrypi/1.4.4/ThinUPS-Pi-1.4.4.tar.gz) · noarch, 49 KiB

Connect a T36 over USB to monitor battery level, power and runtime in the native GTK app and system tray on Raspberry Pi OS Desktop. You can edit battery settings, configure low-battery shutdown, update firmware online or restore a local HEX file.

**Low-battery shutdown has changed.** Version 1.4.4 fixes a problem that required interactive authentication during system updates. The upgrade keeps your on/off setting and threshold and removes the countdown. When the battery reaches or falls below the threshold, Monitor checks the UPS again. If it confirms low battery and discharge, the Pi shuts down immediately, even during a system update. Restoring mains power before the final check cancels shutdown. Once submitted, the request cannot be withdrawn.

**Upgrading from 1.4.0 or later** — Keep mains power connected. Open Updates & About (更新与关于), select Download and Upgrade (下载并升级) and authenticate when prompted. Monitor reopens automatically. The UPS firmware stays unchanged.

**First install or upgrade from an earlier version** — Sign in as your regular desktop user and check the SHA-256 hash in your download directory.

```sh
sha256sum ThinUPS-Pi-1.4.4.tar.gz
```

If the result matches `7463214faec1d79d1d3666e194b13c111099fc85b4f4520aba45063f3e379922`, install the package.

```sh
tar -xzf ThinUPS-Pi-1.4.4.tar.gz
cd ThinUPS-Pi-1.4.4
sudo bash install.sh
```

Launch ThinUPS Monitor from the application menu. Sign out and back in to start the tray icon. New installations have low-battery shutdown turned off and a preset threshold of 15%. Enable it only if this UPS powers the Pi.

## ThinUPS for Synology DSM 7 · 1.3.10-1

**Download ThinUPS-1.3.10-1.spk** · [Gitee](https://gitee.com/thinova/thinups/raw/main/apps/synology/1.3.10/ThinUPS-1.3.10-1.spk) · [GitHub](https://raw.githubusercontent.com/Thinova/thinups/main/apps/synology/1.3.10/ThinUPS-1.3.10-1.spk) · noarch, 120 KiB

The USB dashboard now shows “On battery · Discharging” when mains power drops, even if the battery is still at 100%. This fixes the lingering “Fully charged” label. Low battery and overload warnings remain visible.

SHA-256 `5ac843d226220c5760e7b982d86736fac16416e91d5844e82ccc29dafcb91cdc`

Requires DSM 7.0-41330 or later and Synology Python 3.9. Verify the checksum and use **Package Center → Manual Install**. This third-party SPK has no Synology signature. Stop any legacy MiniUPS service using port 8787 before installation.

- **First installation or upgrade from public version 1.3.7-1 or earlier** Use Package Center to install 1.3.10-1 manually once. Keep the existing ThinUPS package and v3 USB authorization task in place.
- **Starting with 1.3.8-1** When a newer release is available, open ThinUPS on the DSM desktop as an administrator. Choose **更新与关于 → 在线升级**, review the version and third-party package warning, then confirm. Monitoring pauses briefly. UPS firmware stays unchanged. If DSM closes the window, reopen ThinUPS from the main menu to verify the version. Manual installation remains available via **下载并校验 SPK**.
- Enable DSM USB UPS support for native power protection. The app reads the T36 vendor HID interface directly when permitted and falls back to local NUT for monitoring. One-click firmware updates require v3 USB authorization. For first-time setup, unpack the verified SPK and its package.tgz, and review usb-auto.sh and usb_access.py. In DSM Task Scheduler, create a user-defined task named ThinUPS-T36-USB using the full contents of usb-auto.sh. Schedule it every minute as root.
- Online firmware updates and local recovery now share a progress panel. The T36 upgrade from 1.0.28 to 1.0.30 was tested on DSM. Keep the adapter and USB cable connected and power the NAS independently. Output may briefly stop during firmware updates.

## ThinUPS for iStoreOS 1.3.3-r1

Choose the APK matching your router on iStoreOS 25.12. The x86_64 build was tested on an iStoreOS 25.12.6 router. The aarch64 build passed a container upgrade test.

- **x86_64** · [Gitee APK](https://gitee.com/thinova/thinups/raw/main/apps/istoreos/1.3.3/luci-app-thinups-1.3.3-r1-x86_64.apk) · [GitHub APK](https://raw.githubusercontent.com/Thinova/thinups/main/apps/istoreos/1.3.3/luci-app-thinups-1.3.3-r1-x86_64.apk) · 2.56 MiB
  - SHA-256 `1cbb3a07ae5ab25e24211cdc5a213c5fa581b29770a1a85564c5afc7f045242c`
- **aarch64** · [Gitee APK](https://gitee.com/thinova/thinups/raw/main/apps/istoreos/1.3.3/luci-app-thinups-1.3.3-r1-aarch64.apk) · [GitHub APK](https://raw.githubusercontent.com/Thinova/thinups/main/apps/istoreos/1.3.3/luci-app-thinups-1.3.3-r1-aarch64.apk) · 2.34 MiB
  - SHA-256 `12a560bc99c1eb38fd3b7c9e709878c4416f1465867d9ba274040fcf792992d2`

For a first install or an upgrade from 1.2.0 or earlier, verify the SHA-256 above and select the APK under **iStore → Manual installation**. These local packages have no iStore signature. On 1.3.x, use **Services → ThinUPS → Application update**. Updating the app briefly restarts monitoring and preserves the shutdown policy and UPS firmware.

- **Monitoring and protection** show battery charge, power and trends. Automatic router shutdown is off by default. Set a threshold and countdown to enable it. AC recovery, charge recovery or a lost connection cancels the countdown. Protection continues after the browser closes.
- **Direct USB** on a dual-HID T36 supports battery settings, online firmware updates and local APP HEX recovery. NUT mode supports monitoring and shutdown protection only. Power the router independently and keep the UPS adapter and USB connected during flashing. Output may briefly stop.
- **Automatic refresh** ThinUPS updates device readings every 3 seconds and checks shutdown protection every second. Update progress refreshes independently. Other LuCI pages keep their refresh toggle.

## ThinUPS for fnOS 1.0.53

**Download ThinUPS.fpk** · [Gitee](https://gitee.com/thinova/thinups/raw/main/apps/fnos/1.0.53/ThinUPS.fpk) · [GitHub](https://raw.githubusercontent.com/Thinova/thinups/main/apps/fnos/1.0.53/ThinUPS.fpk)

The universal package requires fnOS 0.8.20 or later and is 89,674 bytes. Updating the app briefly interrupts monitoring and preserves application data and UPS firmware.

**New battery settings.** Open ThinUPS from the fnOS desktop as an administrator. With a dual-HID T36 connected, check for “USB 直读” (direct USB) and open “参数设置” (Settings). You can read and write the capacity and nominal voltage of one cell and the combined internal resistance of the two cells in series. The app asks for confirmation, then reads the settings back to verify the write.

For two 2600 mAh cells rated at 25 mΩ each, enter 2600 mAh and 50 mΩ. Select the nominal voltage from the cell specifications. Writing is unavailable in NUT mode or through direct access on port 8787.

**If an older version reports error 10900**, download the FPK above, sign in as an administrator and use App Center’s manual installation option. Keep the existing app installed. Use the same option for a first installation or an upgrade from the original 1.0.33 or 1.0.34.

- Open ThinUPS from the fnOS desktop as an administrator. Under Updates & About, check for updates and select Download and Upgrade. Direct access on port 8787 is read-only.
- Starting with 1.0.50, ThinUPS displays the confirmation required by fnOS before installing an update. ThinUPS verifies the release manifest signature and file hash. This package has no fnOS platform signature and runs as root. Check the source, version and installation volume before approving.
- The updater waits for App Center to start the service to avoid duplicate launches. It retries the startup update check if installation was still in progress.

The dashboard shows input, battery, 5 V USB and 12 V DC readings and power trends. Firmware updates require separate confirmation. With a direct dual-HID connection, the T36 can enter the bootloader automatically. In NUT mode or if switching fails, follow the prompt to hold the device button until BOOT appears. Keep external power and USB connected and power the NAS independently.

FPK SHA-256 `234a748315152c1eec7eeeeca4ab9c45f47ac619412a5ea286745ecd70ac5a08`
