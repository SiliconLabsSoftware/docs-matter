# Matter over Wi-Fi Long Idle Time (LIT) Intermittently Connected Devices (ICD)

This page describes Matter over Wi-Fi Long Idle Time (LIT) Intermittently Connected Devices (ICDs), how they save power, and how to configure and build a LIT ICD application.

## Overview

Matter introduces **Long Idle Time (LIT)** support for Intermittently Connected Devices (ICDs). LIT allows battery-powered devices, such as sensors, to stay in extended sleep periods of up to 18 hours. It suits low-power applications, such as the Matter Wi-Fi Multi-Sensor application, that only need to report status or attribute changes periodically.

### Disconnect and Reconnect Behavior

During Idle Mode, the device disconnects from the Wi-Fi access point (AP) and enters deep sleep. It reconnects only when it has something to send, such as an attribute change report or a subscription report. The reconnection time is part of the wake-up cost.

Reconnecting uses energy, so the Idle Mode duration determines whether LIT saves power:

- **Short Idle Mode durations** (for example, 10 minutes): The reconnection energy can outweigh the sleep savings compared with Listen Interval-based SIT sleep.
- **Longer Idle Mode durations**: LIT disconnect/reconnect sleep provides lower average power consumption than SIT sleep, compared with a 1-second Listen Interval.

## Configuration

### ICD Configuration Parameters

Configure the LIT ICD behavior through the ICD Management Cluster attributes. Set them in the `ICD Server Configuration` component in Simplicity Studio, or directly in `sl_matter_icd_config.h` (the values below are the Multi-Sensor application defaults):

```cpp
#define SL_IDLE_MODE_DURATION_S 3600    // Idle Mode Duration in seconds (increase for LIT power savings)
#define SL_ACTIVE_MODE_DURATION_MS 0    // Active Mode Duration in milliseconds
#define SL_ACTIVE_MODE_THRESHOLD 5000   // Active Mode Threshold in milliseconds (minimum 5000 ms for LIT)
```

Enable LIT ICD support in `ICDServerBuildConfig.h` by setting the following defines to `1` (enabled by default in the Multi-Sensor application):

```cpp
#define CHIP_CONFIG_ENABLE_ICD_LIT 1
#define CHIP_CONFIG_ENABLE_ICD_UAT 1
#define CHIP_CONFIG_ENABLE_ICD_CIP 1
```

For a detailed description of the ICD Management Cluster attributes, the Check-In Protocol, and User Active Mode Trigger behavior, see [Matter Intermittently Connected Devices (ICD)](/matter/{build-docspace-version}/matter-overview-guides/matter-icd).

### Multi-Sensor Application and Hardware Considerations

The Matter Wi-Fi Multi-Sensor sample application supports LIT ICD operation on SiWx917 SoC development kits (Pro Kit / WPK and Explorer Kit).

- **Onboard sensors vs. simulated values**: On Pro Kits with the onboard `Si7021` temperature and humidity sensor, the application reads real sensor values. Kits without an onboard sensor use simulated values, which are reported more frequently and increase power consumption.
- **UULP pin limitation**: In deep sleep, only Ultra-Ultra-Low-Power (UULP) peripherals can wake the SiWx917 SoC. On the development kit, `BTN0` is mapped to a UULP pin, but `BTN1` is not and cannot wake the device. Account for this when you trigger user actions, such as occupancy toggles or User Active Mode triggers, while the device is asleep.

## Building with LIT ICD Functionality

To build a Matter over Wi-Fi LIT ICD application, such as the Wi-Fi Multi-Sensor app, in Simplicity Studio:

1. Create a Matter over Wi-Fi project for your SiWx917 SoC board (Pro Kit or Explorer Kit) using the **New Project Wizard**; see [Building the 917 SoC Matter Accessory Devices Using Simplicity Studio](/matter/{build-docspace-version}/matter-wifi-getting-started-example/getting-started-with-soc#building-the-917-soc-matter-accessory-devices-using-simplicity-studio).
2. Enable ICD support by installing the `ICD Management` cluster and its components (`matter_icd_management`, `matter_icd_core`, and `matter_icd_checkin_sender`, which is mandatory for LIT), as described in [Building with ICD Functionality](./wifi-sleepy-end-device.md#building-with-icd-functionality).
3. Enable the LIT device configurations in `ICDServerBuildConfig.h`, and set the ICD configurations in `sl_matter_icd_config.h` or in the `ICD Server Configuration` component based on the application.
4. *(Recommended for power measurements)* Install the `matter_platform_low_power` component to disable the CLI, LCD/display, UART, and logging peripherals.
5. Build and flash the application, then commission the device to a Matter ecosystem over BLE + Wi-Fi.

   > **Note**: A LIT-capable device operates in SIT mode until a Matter controller/ecosystem registers as an ICD client (Check-In Protocol). Ensure your ecosystem or controller supports LIT ICD client registration when testing LIT sleep behavior.

6. Measure power consumption with the Simplicity Studio Energy Profiler or an external power meter, as described in [Power Measurements for Wi-Fi Devices](./wifi-sleepy-end-device.md#power-measurements-for-wi-fi-devices).
