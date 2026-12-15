# Matter over Wi-Fi Neutral-less Switch

This page explains how Matter over Wi-Fi neutral-less switches work on the Silicon Labs SiWG917 SoC platform, including power constraints, operational scenarios, and Matter device type selection.

## Overview

Neutral-less smart switches are designed to retrofit existing wall-switch installations where a neutral wire is not available. Because the switch draws its operating power through the connected load, strict current-draw limits are required when the load is turned off to prevent visible flickering of the connected lighting.

On the Silicon Labs **SiWG917 SoC** platform, neutral-less switch applications are built with Matter over Wi-Fi and [Intermittently Connected Device (ICD)](./wifi-sleepy-end-device.md) support to keep average current draw within hardware limits during normal operation.

## Power Constraints

To maintain reliable operation and avoid visible light flickering when the switch is logically **off**:

- **Off-state current limit**: The average current draw must not exceed **30 mA at 3.3 V for more than 250 ms**.
- **Short TX bursts**: Brief current spikes (such as during Wi-Fi transmission) are acceptable because bulk capacitors in the hardware design buffer temporary increases. Exceeding 30 mA for longer than 250 ms, however, can cause noticeable flicker.
- **On-state operation**: When the switch is logically **on**, the device has full power availability. No limits in the average current draw.

## Matter Device Type Selection

In Matter terminology, a *Switch* device type sends commands to control another device. A neutral-less smart switch, however, receives commands (such as On/Off or Level Control) from a Matter controller and directly controls the connected load (for example, through a solid-state relay).

- **Matter 1.4 and later**: A wall-mounted switch used to retrofit an existing installation should use the **Mounted On/Off Control** (`MountedOnOffControl`) or **Mounted Dimmable Control** device type. A Mounted On/Off Control is a fixed device that provides power to a connected device or power circuit and switches that power on or off. This device type is intended for wall-mounted or hardwired load controllers.
- **Prior to Matter 1.4**: Devices can use the device type of the controlled load (for example, On/Off Light).

> **Note**: Starting with Matter 1.4, **Mounted On/Off Control** (or **Mounted Dimmable Control**) is the recommended device type for wall-mounted retrofit switches and is used by Silicon Labs sample applications. Prior to Matter 1.4—or when targeting load-specific ecosystem automations (for example, room-wide "All Lights On/Off" presets)—configure the device type of the controlled load:
>
> - A light switch controlling lighting: **Mounted On/Off Control** / **Mounted Dimmable Control** (Matter 1.4+) or **Light**
> - A switch controlling a bathroom fan: **Mounted On/Off Control** (Matter 1.4+) or **Fan**
> - A switch controlling a wall outlet: **Mounted On/Off Control** (Matter 1.4+) or **Outlet**


## Limitations

Consider the following limitations when designing a Matter over Wi-Fi neutral-less switch:

- **Wi-Fi standards**: 802.11b-only access points are not supported. Neutral-less switching requires data rates of 6 Mbps or higher.
- **Security**: Only WPA2-Personal and WPA3-Personal are supported.
- **Radio hardware**: The current power figures are based on the SiWx917 radio board. Other radio modules may need retuning to meet the 30 mA / 250 ms off-state limit.
- **Signal strength**: Operation at RSSI below approximately −85 dBm is not guaranteed.
- **Temperature**: At elevated temperatures, power-limit compliance may degrade, and power budget failures may occur.
- **RF environment**: In hostile RF conditions, such as dense networks or high interference, rare cases may still exceed a 30 mA average over a 250 ms window.

## Building with Simplicity Studio

To build a Matter over Wi-Fi Neutral-less Switch application in Simplicity Studio:

1. Create a Matter over Wi-Fi project for your SiWG917 SoC board using the **New Project Wizard**; see [Building the 917 SoC Matter Accessory Devices Using Simplicity Studio](/matter/{build-docspace-version}/matter-wifi-getting-started-example/getting-started-with-soc#building-the-917-soc-matter-accessory-devices-using-simplicity-studio).
2. Enable ICD support by installing the `ICD Management` cluster and its components (`matter_icd_management` and `matter_icd_core`, as applicable), as described in [Building with ICD Functionality](./wifi-sleepy-end-device.md#building-with-icd-functionality).
3. Navigate to the **Software Components** tab and install the **Neutral-less Switch Wi-Fi** component.
4. Open `sl_net_application_profile_config.h` and set `SL_NET_APP_PROFILE` to `SL_NET_APP_PROFILE_NEUTRAL_LESS_SWITCH`:

   ```c
   #define SL_NET_APP_PROFILE SL_NET_APP_PROFILE_NEUTRAL_LESS_SWITCH
   ```

5. *(Recommended for power measurements)* Install the `matter_platform_low_power` component to disable the CLI, LCD/display, UART, and logging peripherals.
6. Build and flash the application, then commission the device to a Matter ecosystem over BLE + Wi-Fi.
7. Measure power consumption with the Simplicity Studio Energy Profiler or an external power meter, as described in [Power Measurements for Wi-Fi Devices](./wifi-sleepy-end-device.md#power-measurements-for-wi-fi-devices).

## Related Documentation

- [Matter over Wi-Fi Intermittently Connected Devices (ICD)](./wifi-sleepy-end-device.md)
- [Reducing Power Consumption for ICD End Devices](./optimizing-power-sleepy-device.md)
