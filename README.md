<p align="center">
  <img src="assets/matrixxrevived_logo.png" width="720" alt="MatrixxRevived">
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

### Build flags & overlays

Set these in your device's `matrixx_<codename>.mk`.

| Flag | Example | What it does |
|---|---|---|
| `MATRIXX_MAINTAINER` | `YourName` | Maintainer name shown in the ROM |
| `TARGET_INCLUDE_MATLOG` | `true` | Include the MatLog app |
| `TARGET_CUSTOM_UDFPS` | `true` | Device has an under-display fingerprint sensor |
| `WITH_GMS` | `true` | Build with Google apps |
| `WITH_EXTRA_GAPPS` | `true` | Include extra Google apps in GMS builds |
| `TARGET_INCLUDE_PIXEL_LAUNCHER` | `true` | Build Pixel Launcher |
| `TARGET_DEFAULT_PIXEL_LAUNCHER` | `true` | Make Pixel Launcher the default |
| `WITH_GMS_COMMS_SUITE` | `true` | Google Phone, Messages and Contacts |
| `WITH_GMS_AICORE` | `true` | Google AICore |
| `WITH_BCR` | `true` | Include Basic Call Recorder |
| `SURFACE_FLINGER_BOOST` | `true` | Smoother scrolling and fewer frame drops; keeps the CPU slightly more awake |
| `TARGET_OPTIMIZED_DEXOPT` | `true` | Optimized dexopt tuning (default `false`; recommended for high-end devices) |
| `BYPASS_CHARGE_SUPPORTED` | `true` | Bypass charging |
| `HBM_SUPPORTED` | `false` | High brightness mode |
| `HBM_NODE` | `/sys/class/backlight/panel0-backlight/hbm_mode` | Sysfs node for HBM |
| `USE_REALITY_ENGINE` | `true` | X Reality engine (careful on MediaTek: can cause a stuck display) |
| `PRODUCT_NO_CAMERA` | `true` | Drop the default Aperture camera |

SurfaceFlinger refresh rate categories:

```make
$(call soong_config_set,surfaceflinger,frame_rate_category_high,120)
$(call soong_config_set,surfaceflinger,frame_rate_category_min,60)
```

Limit the refresh rate on AOD and ambient display (SystemUI overlay, if supported):

```xml
<integer name="config_aodMaxRefreshRate">60</integer>
```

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
