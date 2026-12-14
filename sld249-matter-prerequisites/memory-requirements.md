# Matter Flash and RAM Memory Requirements

Hardware that runs Matter protocol applications must provide enough flash and RAM for the Matter stack, network stacks, and the application. On Silicon Labs platforms, memory availability and partitioning also depend on the device family and on how shared resources are allocated between the application processor and the network processor.

This page summarizes **application Flash and RAM footprints** for Silicon Labs Matter over Wi-Fi SoC example applications on SiWx917. For board and kit selection, see [Matter Hardware Requirements](./hardware-requirements.md). For reducing image size, see [Code Size Savings](/matter/{build-docspace-version}/matter-overview-guides/code-size-savings).

## SiWx917 Platform Memory Map

SiWx917 SoC devices share flash and SRAM between the M4 application processor and the network wireless processor (NWP). Platform memory types, shared SRAM configuration options (for example, 320 KB for M4), flash layout, and related topics are described in [AN1416: SiWx917 SoC Memory Map](https://docs.silabs.com/wiseconnect/latest/wifi-siwx917-soc-memory-map/).

AN1416 covers the platform memory map. It does not list Matter example application footprints. The tables on this page provide those Matter-specific application numbers.

> **Note:** Leftover application RAM after static allocations is typically available to the heap (`.heap`). On SiWx917 Matter SoC builds, reserved RAM including heap commonly fills the configured M4 SRAM window (about 320 KB for the default Matter configuration).

## How These Numbers Were Measured

| Item | Value |
| --- | --- |
| Board | BRD4338A (SiWx917 Wi-Fi 6 and Bluetooth LE SoC) |
| Transport | Matter over Wi-Fi + BLE commissioning |
| Build type | Release with Link Time Optimization (LTO) (`toolchain_gcc_lto` + `make release`) |
| Tool | `arm-none-eabi-size -A` on the application `.out` |

**Flash** is the sum of application image sections stored in flash, including relocated code that is copied to RAM at startup (`text_ram`), read-only data, code (`.text`), initialized data (`.data`), and the application NVM reserve (`.nvm`). Debug sections are excluded.

**RAM** is the sum of sections that occupy application SRAM at runtime, including `text_ram`, `.data`, `.bss`, `.stack`, `.heap`, and uDMA buffers.

Values are in kilobytes (KB), rounded to one decimal place (1 KB = 1024 bytes).

## Matter Over Wi-Fi SoC (BRD4338A)

The following table lists memory requirements for Matter Wi-Fi SoC FreeRTOS example applications built for BRD4338A (Release + LTO).

| Sample | Flash (KB) | RAM (KB) |
| --- | ---: | ---: |
| Platform Template | 557.4 | 320.4 |
| Refrigerator | 610.4 | 320.4 |
| Air Quality Sensor | 614.4 | 320.4 |
| Fan Control | 615.0 | 320.4 |
| Range Hood | 616.5 | 320.4 |
| Oven | 620.1 | 320.4 |
| On/Off Plug | 638.6 | 320.4 |
| Closure | 638.8 | 320.4 |
| Thermostat | 642.4 | 320.4 |
| Multi Sensor | 643.1 | 319.4 |
| Lighting | 656.0 | 320.4 |
| Light Switch | 665.4 | 320.4 |
| Lock | 682.0 | 319.4 |
| EVSE | 686.4 | 320.4 |
| Thermostat (Dual Stack) | 757.1 | 320.4 |

### Notes

- Numbers are for the default Matter Extension example configuration on BRD4338A with LTO enabled and can change between Matter Extension releases and with optional components (LCD, Matter shell, logging, AWS/DIC, and similar features).
- Dual-stack thermostat includes additional stack content and therefore uses more flash than the single-stack thermostat example.
- For a custom device type that does not match an example exactly, start from the closest Matter example (for example, thermostat-like products can start from the Thermostat example).
- Shared non-application flash and SRAM layout details remain in [AN1416](https://docs.silabs.com/wiseconnect/latest/wifi-siwx917-soc-memory-map/).
- Enabling LTO is described in [Code Size Savings](/matter/{build-docspace-version}/matter-overview-guides/code-size-savings).
