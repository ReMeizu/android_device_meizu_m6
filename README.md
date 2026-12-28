# Meizu M6 (meizu_m6)

Device tree for the Meizu M6 for LineageOS 20.0.

## Specifications

| | |
| --- | --- |
| Model | M711 |
| SoC | MediaTek MT6750 |
| CPU | 8x ARM Cortex-A53 |
| Display | 720 x 1280 |
| Kernel | Linux 3.18 (prebuilt) |

## Status

- Treble product with a real /vendor partition; a complete ROM and hardware
  run for this branch are not verified yet.
- Boot, display and touch: untested
- Wi-Fi and Bluetooth: untested
- SIM, LTE and calls: untested
- Camera and audio: untested
- Sensors and fingerprint: untested
- GPS: location fix unverified
- SELinux: permissive

## Building

Project members can use [meizu_m6.xml](https://github.com/ReMeizu/android_local_manifests_meizu/blob/lineage-20.0/meizu_m6.xml).
It includes private repositories, so for a public checkout place this branch at
`device/meizu/meizu_m6` in a LineageOS 20.0 tree and supply the dependencies below.

Required external inputs:

- matching legacy MediaTek framework/HAL adaptations for the platform;
- vendor blobs in `device/meizu/meizu_m6/proprietary/` (paths in
  `vendor-blobs.mk`);
- kernel source at `kernel/meizu/meizu_m6` (used for headers);
- prebuilt kernel at `device/meizu/meizu_m6/prebuilt/Image.gz-dtb`.

```sh
source build/envsetup.sh
breakfast meizu_m6
brunch meizu_m6
```

## Shared product rules

Sync [device/meizu/common](https://github.com/ReMeizu/android_device_meizu_common/tree/lineage-20.0)
alongside this tree. The MT6750 product rules use this board's init, radio,
sensor and Wi-Fi files. Its own BoardConfig keeps the display and partition sizes.
