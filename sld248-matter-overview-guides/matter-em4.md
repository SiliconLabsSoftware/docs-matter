# EM4 Low Power Mode for Matter over Thread

This page explains how to enable Energy Mode 4 (EM4) on Matter over Thread Long Idle Time (LIT) Intermittently Connected Devices (ICDs).

EM4 applies to Matter over Thread only. It does not apply to Matter over Wi-Fi. EM4 is validated only on the Multi Sensor example.

## Overview

EM4 is the deepest sleep mode on EFR32 devices. A Matter over Thread LIT ICD can enter EM4 during a long idle period and draw less current than it does in EM2.

EM4 does not retain RAM. When the device leaves EM4, it reboots, restores its stored commissioning data, and rejoins the Thread network. Persistent subscriptions, which sample applications enable by default, let the device re-establish its subscription after that reboot. See [Persistent Subscriptions](/matter/{build-docspace-version}/matter-overview-guides/matter-icd#persistent-subscriptions).

Short Idle Time (SIT) ICDs do not enter EM4. They stay in EM2 and continue to poll the Thread network. See [Matter Over Thread ICD End Devices](/matter/{build-docspace-version}/matter-overview-guides/ot-icd-end-device).

## When the device enters EM4

The device enters EM4 only when both of the following are true:

- The ICD is operating as a LIT ICD.
- The expected idle time is at least 90 percent of the ICD Idle Mode Duration.

A device stays in Short Idle Time until a controller registers as an ICD client. Commission the device with ICD registration so it can operate as a LIT ICD. See [Matter ICD](/matter/{build-docspace-version}/matter-overview-guides/matter-icd).

For a LIT device, set the Thread slow-poll interval to the idle duration. In `sl_matter_icd_config.h`, the slow-poll interval is in milliseconds and the idle duration is in seconds. In other words, set `SL_TRANSPORT_IDLE_INTERVAL` equal to `SL_IDLE_MODE_DURATION_S` times 1000. A shorter poll keeps the radio waking and the device does not enter EM4. Recommended LIT values are in [Long Idle ICDs](/matter/{build-docspace-version}/matter-overview-guides/matter-icd#long-idle-icds).

## Wake-up

The device can leave EM4 in either of these ways:

- The backup real-time counter (BURTC) compare timer expires at the end of the scheduled idle interval.
- You press Button 0, when the project includes that button.

Any EM4 wake source causes the device to reboot.

If you remove button support to save power, Button 0 can no longer wake the device. The BURTC timer still wakes it.

## Enable EM4

EM4 is validated only on the Multi Sensor example over Matter over Thread. Other sample applications have not been tested with EM4.

1. Create or open the Matter over Thread project in Simplicity Studio.
2. Install **Ultra Low Power Mode** (`matter_em4`). In the Software Components tab, find it under **Matter → Platform → Low-power**. This component enables EM4 sleep and requires ICD support and **Low Power Mode** (`matter_platform_low_power`), which removes the shell, display, and UART logging. See [Power Saving Components](/matter/{build-docspace-version}/matter-overview-guides/matter-icd#power-saving-components).
3. Configure the project as a LIT ICD, including an idle duration long enough for the device to reach the EM4 threshold. See [Long Idle ICDs](/matter/{build-docspace-version}/matter-overview-guides/matter-icd#long-idle-icds).
4. Build the project and flash the image.

An active debug session can keep the device from entering EM4. Disconnect the debugger before you measure sleep current. Start the Energy Profiler capture from Energy Profiler itself; see [Using Simplicity Studio's Energy Profiler with Matter](/matter/{build-docspace-version}/matter-references/matter-ep).

## Bootloader and OTA considerations

- **Internal bootloader:** Use the internal storage bootloader to achieve the lowest sleep current.
- **OTA image size:** When using OTA updates with the internal storage bootloader, also install **Matter No Debug** (`matter_no_debug`) to disable debug logging and reduce image size so both the running and downloaded images fit in internal flash. See [Creating the Bootloader for Use in Matter OTA](/matter/{build-docspace-version}/matter-ota/01-ota-bootloader) and [Code Size Savings](/matter/{build-docspace-version}/matter-overview-guides/code-size-savings).
