# Xiaomi Redmi Note 10 5G (camellia)

Device configuration for the Xiaomi Redmi Note 10 5G. The Redmi Note 10T 5G and
the POCO M3 Pro 5G are the same hardware under different names and are covered
by this tree.

```
#
# Copyright (C) 2026 The crDroid, LineageOS Project
#
# SPDX-License-Identifier: Apache-2.0
#
```

## Specifications

| | |
|---|---|
| SoC | MediaTek MT6833 Dimensity 700 |
| CPU | 2x2.2 GHz Cortex-A76 + 6x2.0 GHz Cortex-A55 |
| GPU | Mali-G57 MC2 |
| Memory | 4/6/8 GB LPDDR4X |
| Storage | 64/128 GB UFS 2.2, microSD |
| Display | 6.5" 1080x2400 IPS LCD, 90 Hz |
| Battery | 5000 mAh |
| Rear camera | 48 MP wide + 2 MP depth + 2 MP macro |
| Front camera | 8 MP |
| Shipped with | Android 11, MIUI 12 |

## Models covered

| Model | Name | SKU |
|---|---|---|
| M2103K19C | Redmi Note 10 5G | `camellia` |
| M2103K19I | Redmi Note 10T 5G | `camellia` |
| M2103K19G | Redmi Note 10 5G | `camellian` |
| M2103K19PI | POCO M3 Pro 5G | `camelliap` |
| M2103K19PG | POCO M3 Pro 5G | `camellianp` |

One build serves all five. Both touchscreen controllers, both fingerprint
readers, both backlight ICs, all five display panels and every camera module
combination are compiled in and selected at boot from the bootloader's hardware
IDs.

## Unofficial crDroid 12

## Related

- Kernel: [android_kernel_xiaomi_camellia](https://github.com/cristidclxvi/android_kernel_xiaomi_camellia) — 4.14.357-openela, branch `lineage-23.2`
- Connectivity modules: [android_kernel_modules_xiaomi_camellia](https://github.com/cristidclxvi/android_kernel_modules_xiaomi_camellia), branch `lineage-23.2`

The kernel branch started from MiCode's `camellian-t-oss` drop and has since
been merged up to the OpenELA 4.14.357 stable tag, so the MediaTek and Xiaomi
history is intact alongside upstream's.

The Wi-Fi, Bluetooth, GPS, FM and WMT/FEM modules are built from the sources in
the modules repository rather than shipped as prebuilt binaries. `lsmod` on a
running device lists exactly what that produces.
