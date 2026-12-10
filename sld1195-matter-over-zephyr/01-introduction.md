# Introduction

This guide explains how to develop and run Matter applications on Silicon Labs hardware using the Zephyr RTOS, the Simplicity SDK for Zephyr, and the Silicon Labs Matter SDK.

You'll use Zephyr development tools, including West, CMake, Kconfig, and devicetree, instead of the SLC project workflow. The Zephyr implementation also uses Zephyr storage services, such as NVS, instead of Silicon Labs NVM3.

To get started, [set up the Zephyr workspace](02-setup-zephyr.md), then [build the All-Devices application](03-all-devices-app.md).

## Supported Hardware

The following board targets have configurations in the Silicon Labs All-Devices application. Use the exact target name with `west build -b`.

### SiWx917

SiWx917 provides Matter over Wi-Fi. The SiWG917 network processor (NWP) runs separate WiseConnect connectivity firmware. Flash the NWP image that matches your Zephyr and `hal_silabs` release once per release, as described in [Set up the Zephyr workspace](02-setup-zephyr.md#flash-the-siwx917-nwp-firmware). The application image does not replace the NWP firmware. Without matching NWP firmware, the board can hang during Wi-Fi initialization (`sl_wifi_init`).

SiWx917 builds produce an `.rps` application image for the WiseConnect security bootloader. Flash with Simplicity Commander (directly or through `west flash`). J-Link cannot load the application image on SiWG917. Use `west attach -r jlink` only for debugging after the image is already flashed. Do not use `--sysbuild` or MCUboot for these boards as that path applies only to the EFR32 and MGM targets.

The All-Devices application includes board overlays for the following targets only:

| Board Target      | Radio Board |
| ----------------- | ----------- |
| `siwx917_rb4338a` | BRD4338A    |
| `siwx917_rb4342a` | BRD4342A    |

### EFR32xG24 and MGM240

The EFR32xG24 and MGM240 boards support Matter over Thread. Except for `xg24_ek2703a`, the application uses external MX25 flash for the secondary OTA image slot.

| Board Target     | Board    | Notes                                                                                                     |
| ---------------- | -------- | --------------------------------------------------------------------------------------------------------- |
| `xg24_dk2601b`   | BRD2601B | External OTA image slot.                                                                                  |
| `xg24_ek2703a`   | BRD2703A | No external flash. The example configuration does not support OTA or MCUboot; build without `--sysbuild`. |
| `xg24_rb4186c`   | BRD4186C | External OTA image slot.                                                                                  |
| `xg24_rb4187c`   | BRD4187C | External OTA image slot.                                                                                  |
| `xg24_rb4188a`   | BRD4188A | External OTA image slot.                                                                                  |
| `xgm240_rb4316a` | BRD4316A | External OTA image slot.                                                                                  |
| `xgm240_rb4317a` | BRD4317A | External OTA image slot.                                                                                  |
| `xgm240_rb4318a` | BRD4318A | External OTA image slot.                                                                                  |

### EFR32xG26 and MGM260

The EFR32xG26 and MGM260 boards support Matter over Thread. The application stores both image slots in internal flash.

| Board Target      | Board    | Notes                                                                         |
| ----------------- | -------- | ----------------------------------------------------------------------------- |
| `mgm260p_ek2713a` | BRD2713A |                                                                               |
| `mgm260p_rb4350a` | BRD4350A |                                                                               |
| `mgm260p_rb4351a` | BRD4351A | Only supports the latest A05 board revision, which is in the A01 kit revision |
| `xg26_dk2608a`    | BRD2608A |                                                                               |
| `xg26_ek2709a`    | BRD2709A |                                                                               |
| `xg26_rb4118a`    | BRD4118A |                                                                               |
| `xg26_rb4120a`    | BRD4120A |                                                                               |
| `xg26_rb4121a`    | BRD4121A |                                                                               |
