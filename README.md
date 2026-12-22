# Halcyon for Samsung Galaxy M23 5G (m23xq)

[![Download Halcyon for M23](https://img.shields.io/sourceforge/dt/halcyon-m23xq.svg)](https://sourceforge.net/projects/halcyon-m23xq/files/17/)
[![Latest release](https://img.shields.io/github/v/release/luizpaulo2005/halcyon-m23xq)](https://github.com/luizpaulo2005/halcyon-m23xq/releases/latest)

Unofficial Halcyon builds for the Samsung Galaxy M23 5G (SM-M236B, m23xq).

## Current build: Halcyon 17

| | |
|---|---|
| **Device** | Samsung Galaxy M23 5G (SM-M236B, m23xq) |
| **Tested on** | SM-M236B/DS, Brazilian variant only. Galaxy F23 5G (SM-E236B) is untested. |
| **Android** | 17 (security patch 2026-12-01) |
| **Kernel** | Linux 4.19 |
| **Based on** | Halcyon 17.0 (CallaLily), akifakif32's m23xq sources and Aflaungos' sm7225 kernel |
| **Build type** | user, signed with private release keys, GMS included |
| **Status** | Beta |
| **Maintainer** | [luizpaulo2005](https://github.com/luizpaulo2005) |

## Requirements

- Unlocked bootloader. **Unlocking trips Knox permanently.**
- **Latest stock firmware (One UI 6.1, Android 14).** Tested with baseband `M236BXXSEEZB1`. These builds don't include firmware (modem, bootloader). Flash the latest stock firmware for your region first.

## Downloads

- **ROM zip:** [SourceForge](https://sourceforge.net/projects/halcyon-m23xq/files/17/). The zip is larger than GitHub's 2 GiB limit.
- **Images and source manifest:** [GitHub Releases](https://github.com/luizpaulo2005/halcyon-m23xq/releases)
- **Mirror and build info:** [rom.hub](https://romhub.luizp.com.br/projects/halcyon-m23xq)
- **Support and discussion:** [XDA thread](https://xdaforums.com/t/rom-17-unofficial-halcyon-17-for-samsung-galaxy-m23-5g-m23xq.4814080/)

| File | Use |
|---|---|
| `recovery-vbmeta.tar` | Recovery and vbmeta for Odin (AP slot) |
| `recovery.img` | Recovery (Heimdall) |
| `vbmeta.img` | Verified boot metadata (Heimdall) |
| `boot.img` | Kernel (already inside the zip) |
| `dtbo.img` | Device tree overlay (already inside the zip) |
| `build-manifest.xml` | Exact commit of every repository in the build |
| `sha256sums.txt` | Checksums of every file, including the ROM zip |

## What works

- Boot, SELinux Enforcing, file-based encryption
- 120 Hz display
- Wi-Fi (5 GHz), Bluetooth
- Cameras (photo and 1080p video), audio, microphone
- Sensors, charging (5000 mAh capacity and battery temperature fixed)
- USB (adb)
- Advanced restart menu (includes Download mode)
- Google apps and Play Store

## Known issues

- Calls, SMS, mobile data, VoLTE, Wi-Fi calling, NFC, MTP and fingerprint were not tested on this build.
- Play Integrity fails out of the box because no keybox is shipped. Halcyon's PIF and attestation options are under **Settings > Spoofing**.
- Vibration didn't work on the test unit, but that unit doesn't vibrate in the Samsung bootloader either (hardware fault). Reports from other units are welcome.

Please report other issues with logs.

## Installation

Clean install. Your bootloader must be unlocked. **This wipes all your data.**

1. Make sure the phone is on the latest stock firmware.
2. Download the zip and either `recovery-vbmeta.tar` (Odin) or `recovery.img` and `vbmeta.img` (Heimdall).
3. Enter Download Mode: power off, hold **Volume Up + Volume Down** and plug in the USB cable, then press **Volume Up** to continue.
4. Flash recovery and vbmeta **without rebooting**:
   - **Odin (Windows):** put `recovery-vbmeta.tar` in **AP**, untick **Auto Reboot** in Options, then press Start.
   - **Heimdall (Linux/macOS):**
     ```
     heimdall flash --RECOVERY recovery.img --VBMETA vbmeta.img --no-reboot
     ```
5. Hold **Volume Down + Power** until the screen turns off, then **immediately** hold **Volume Up + Power** to boot into recovery. If stock boots first, it restores its own recovery and you need to repeat step 4.
6. In recovery: **Factory reset > Format data / factory reset**.
7. **Apply update > Apply from ADB**, then on your computer:
   ```
   adb sideload halcyon_m23xq-CallaLily.17.0-<date>-GMS-signed.zip
   ```
8. **Reboot system now.** The first boot takes a few minutes.

## Updating

From a previous signed build of this ROM: Recovery > **Apply update > Apply from ADB** > `adb sideload` the new zip > Reboot. No wipe needed.

## Changes in these builds

### December 2026 (17.0-20261221)

- First public signed user build (`CallaLily.17.0.20261221-1717-GMS`), December 2026 security patch.
- Adapted akifakif32's m23xq device tree to Halcyon 17 and moved advanced restart actions (including Download mode) to the framework overlay.
- Updated to Aflaungos' sm7225 kernel with the rev 04 battery temperature fix (`b2c5bac`), `boot_wlan` node and f2fs large dirty buffer config.
- Fixed reported battery design capacity from 4500 mAh to 5000 mAh in the m23xq DTS.
- Included krazey's IMS stack and CarrierSettings (`main`).
- Signed with private release keys.

## Sources

- Device tree: [luizpaulo2005/android_device_samsung_m23xq](https://github.com/luizpaulo2005/android_device_samsung_m23xq/tree/halcyon-seventeen)
- Vendor: [luizpaulo2005/android_vendor_samsung_m23xq](https://github.com/luizpaulo2005/android_vendor_samsung_m23xq/tree/17.0)
- Kernel: [luizpaulo2005/android_kernel_samsung_m23xq](https://github.com/luizpaulo2005/android_kernel_samsung_m23xq/tree/seventeen)
- Samsung hardware: [luizpaulo2005/android_hardware_samsung](https://github.com/luizpaulo2005/android_hardware_samsung/tree/lineage-24.0)
- IMS: [krazey/ImsStack](https://github.com/krazey/ImsStack), [krazey/ImsMedia](https://github.com/krazey/ImsMedia) and [krazey/CarrierSettings](https://github.com/krazey/CarrierSettings)
- Local manifest: [m23xq.xml](m23xq.xml)
- Halcyon: [halcyonproject](https://github.com/halcyonproject)

## Credits

- Halcyon team
- akifakif32 for the m23xq device and vendor sources
- Aflaungos for the sm7225 kernel
- krazey for the IMS modules
- LineageOS
