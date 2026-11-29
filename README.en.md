# TWRP 4.0.0 · ZTE SM88XX

**Device tree for Red Magic 11 Pro+ (NX809J) / Nubia Z80 Ultra**

[简体中文](README.md) | English

Device tree for ZTE SM88XX — Qualcomm SM8850, `canoe` platform — used to build a TWRP 4.0.0 `recovery` image from source.
TWRP sources come from [TWRP-Test/platform_manifest_twrp_aosp](https://github.com/TWRP-Test/platform_manifest_twrp_aosp).

## Device

| Item | Value |
| --- | --- |
| Platform | Qualcomm SM8850 (`canoe`, Adreno 840) |
| Architecture | arm64 / armv8-a, CPU variant `oryon` |
| Models | Red Magic 11 Pro+ (NX809J); Nubia Z80 Ultra is closely related |
| Display | 1216 × 2688, `portrait_hdpi`, 120 Hz |
| Recovery | TWRP 4.0.0, device version `KSN` |
| Partition layout | super 18907922432 bytes, dynamic partitions on erofs |
| Crypto | FBE + metadata decryption (fscrypt policy v2) |
| Kernel | **Not** included in the recovery image (`BOARD_EXCLUDE_KERNEL_FROM_RECOVERY_IMAGE := true`) |

## Test status

- **Red Magic 11 Pro+ (NX809J)** — verified on a real device
- **Nubia Z80 Ultra** — **untested**. The hardware is close enough that it may work, but you take the risk

## Confirmed working

1. Touch
2. Fastboot (fastbootd)
3. Battery level display
4. Data decryption
5. Native TWRP backup and restore
6. File manager
7. One-tap root
8. Partition backup
9. Partition restore
10. One-tap boot into 9008 (EDL) mode
11. One-tap disable Magisk modules (handy when a module has been installed incorrectly)
12. OTA update — not tested (no OTA package available)

## Helper scripts

Advanced features live in `recovery/root/system/bin/nf/` and run from the TWRP terminal:

| Script | Purpose |
| --- | --- |
| `nf_menu.sh` | Text menu entry point for the features below |
| `nf_backup.sh` | `dd` each partition into an `.img`, then verifies it with an MD5 read-back; defaults to `/sdcard/TWRP/BF<timestamp>/` |
| `nf_restore.sh` | Writes a backed-up `.img` back to its partition |
| `nf_magisk_install.sh` | Patches the **current slot**'s `init_boot` with Magisk v31.1 and writes it back |
| `nf_magisk_off.sh` | Disables all Magisk modules |
| `nf_edl.sh` | Switches the device into 9008 (EDL) download mode |
| `nf_ota.sh` | Extracts and flashes individual partitions from an OTA package (needs `payload-dumper-go`) |
| `nf_selftest.sh` | One-shot self test of the backup / restore / Magisk patch chain |

## Things worth knowing

- **Root ships without the installer.** `nf_magisk_install.sh` only patches Magisk v31.1 into `init_boot`; the APK is deliberately kept out of the ramdisk to avoid bloating it. Put `Magisk-v31.1.apk` at `/sdcard/Magisk-v31.1.apk` first — the script copies it to the root of internal storage so you can open and install it after booting into the system.
- **Backups are raw `dd` images.** They land in `/sdcard/TWRP/`, which lives on the userdata partition — **formatting data wipes them**, so copy anything important to a PC. Calibration and baseband partitions (`persist`, `modemst1`, `modemst2`, `fsg`, …) are not in the default list; name them explicitly if you need them.
- **OTA support is partition-level only.** `nf_ota.sh` writes raw partitions found under `/dev/block/by-name`; logical partitions inside super (system, product, vendor, …) are skipped, so it cannot apply a full OTA package. It is meant for refreshing `boot`, `init_boot`, `vendor_boot`, `dtbo` and similar.
- **The image carries no kernel.** Once you flash `recovery`, booting still depends on the stock `boot` / `vendor_boot`. Do not touch those at the same time or the device will not start.

## Building

### Option 1 — GitHub Actions (recommended)

The `TWRP 16 Builder` workflow is already configured. Open the Actions tab, hit **Run workflow**, and use the defaults — they match this device:

| Input | Default |
| --- | --- |
| `TWRP_MANIFEST_URL` | `https://github.com/TWRP-Test/platform_manifest_twrp_aosp` |
| `TWRP_MANIFEST_BRANCH` | `twrp-16.0` |
| `DEVICE_PATH` | `zte/sm88XX` |
| `DEVICE_NAME` | `sm88XX` |
| `LUNCH_TARGET` | `sm88XX-aosp_current-eng` |
| `BUILD_PARTITION` | `recovery` |

Output: `recovery.img`, uploaded as a build artifact.

### Option 2 — Local build

Ubuntu 22.04 recommended, 16 GB RAM and 200 GB disk at minimum, with `git`, `repo` and the usual build dependencies installed.

```bash
repo init -u https://github.com/TWRP-Test/platform_manifest_twrp_aosp -b twrp-16.0
repo sync -c -j8

git clone https://github.com/yztyq/android_device_zte_sm88XX-twrp.git device/zte/sm88XX

source build/envsetup.sh
lunch twrp_sm88XX-aosp_current-eng
mka recoveryimage
```

Result: `out/target/product/sm88XX/recovery.img`

## Flashing

> ⚠️ An unlocked bootloader is required. Writing the wrong partition can leave the phone unbootable — make sure you have the stock images to fall back on first.

This build targets the **`recovery` partition on slot B**, matching `flash_test_twrp_touch_recovery_b.bat`:

```bash
fastboot flash recovery_b recovery.img

fastboot reboot recovery
```

To go back to stock, use `restore_nx809j_slot_b_stock.bat`. It writes only these seven slot-B partitions and leaves userdata, metadata, persist, super, modem and EFS alone:

```
boot_b  vendor_boot_b  init_boot_b  recovery_b  dtbo_b  vbmeta_b  vbmeta_system_b
```

Have the `images` folder from your ZTEToolBox backup ready before running it — the script first issues `fastboot --set-active=b`.

## Repository layout

```
BoardConfig.mk                platform, partitions, crypto, display and TWRP switches
twrp_sm88XX.mk                product definition (PRODUCT_NAME := twrp_sm88XX)
device.mk / AndroidProducts.mk / Android.bp / Android.mk
libinit/                      platform libinit (libinit_zte_sm88XX)
recovery/root/system/bin/nf/  helper scripts (backup, restore, Magisk, EDL, OTA)
recovery/root/lib/firmware/   touch and haptics firmware
recovery/root/init.recovery.* recovery init scripts
prebuilt/                     prebuilt components
.github/workflows/build.yml   CI build pipeline
*.bat                         flash and rollback scripts
```

## Feedback

Report bugs to **@倚窗听雨潜** on Coolapk (酷安). Most likely only bug fixes from here on, no new features.

## Credits

- [Team Win Recovery Project](https://twrp.me/)
- [TWRP-Test/platform_manifest_twrp_aosp](https://github.com/TWRP-Test/platform_manifest_twrp_aosp)
- SebaUbuntu's TWRP device tree generator
- OrangeFox Recovery Project
- Qualcomm open source, Nubia / Red Magic kernel and device contributors

## License

```
SPDX-License-Identifier: Apache-2.0
```
