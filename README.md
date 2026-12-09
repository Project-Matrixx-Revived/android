<p align="center">
  <img src="https://raw.githubusercontent.com/Matrixx-Revived-Devices/android_vendor_MatrixxRevivedOTA/17/assets/banner.jpg" width="720" alt="MatrixxRevived">
</p>

# MatrixxRevived

**MatrixxRevived** continues Project Matrixx on **Android 17**, based on **LineageOS 24.0**.
It carries Matrixx's features and design forward onto the new Android release.

- Version: **12.5 "Resurgence"**
- Base: LineageOS `lineage-24.0` / AOSP `android-17.0.0_r1`
- Source: https://github.com/Project-Matrixx-Revived
- Devices & OTA: https://github.com/Matrixx-Revived-Devices

## Requirements

- 64-bit Linux (Ubuntu 22.04+ or similar), ~400 GB free disk, 32 GB+ RAM recommended
- `git`, `git-lfs`, `repo`, and the usual AOSP build packages
  (see https://source.android.com/docs/setup/start/requirements)

## Getting the source

```bash
mkdir matrixxrevived && cd matrixxrevived
repo init -u https://github.com/Project-Matrixx-Revived/android -b 17 --git-lfs
repo sync -c -j$(nproc --all) --force-sync --no-clone-bundle --no-tags
```

## Building

```bash
. build/envsetup.sh
breakfast <codename>          # or: lunch matrixx_<codename>-cp2a-userdebug
m matrixx -j$(nproc --all)
```

The flashable zip ends up in `out/target/product/<codename>/MatrixxRevived-*.zip`.

### Build options

Set these in your device's `matrixx_<codename>.mk` or export them before building:

| Flag | Values | What it does |
|---|---|---|
| `WITH_GMS` | `true` / `false` | Build with Google apps (Gapps) or vanilla |
| `WITH_BCR` | `true` / `false` | Include Basic Call Recorder |
| `TARGET_BOOT_ANIMATION_RES` | e.g. `1080` | Boot animation resolution |

## Becoming a maintainer

1. Bring up your device tree with `matrixx_<codename>.mk` inheriting `vendor/matrixx/config/common_full_phone.mk`.
2. Build, test, and keep your trees public under your account or the Devices org.
3. Generate the OTA entry with `vendor/matrixx/build/tools/createjson.sh <codename>`
   and open a pull request to the
   [OTA repo](https://github.com/Matrixx-Revived-Devices/android_vendor_MatrixxRevivedOTA).

## Credits

- [Project Matrixx](https://github.com/ProjectMatrixx) and its contributors: the original ROM this project continues
- [LineageOS](https://github.com/LineageOS): base
- [crDroid](https://github.com/crdroidandroid): Launcher3 and many features
- [AxionAOSP](https://github.com/AxionAOSP): axion-sdk and features
- [The Android Open Source Project](https://source.android.com)
- Everyone whose commits are carried in these repos
