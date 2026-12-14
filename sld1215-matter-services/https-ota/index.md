# HTTPS OTA — SiWx917 Dual-Stack Thermostat

## Overview

OTA (over-the-air) update allows a device to receive new firmware without a cable. Matter already supports OTA through its own transfer protocol (BDX). HTTPS OTA adds a second method: the thermostat downloads the firmware image from a vendor-hosted web server over a secure TLS connection (the "S" in HTTPS). A download can be started from the device shell, or the device can check a server URL periodically. The server must support HTTP Range requests so that the image can be downloaded in parts.

HTTPS OTA operates alongside Matter BDX. The `https-ota` Matter shell commands start and manage HTTPS OTA downloads.

The HTTPS client supports TLS 1.3. This configuration uses FreeRTOS Heap3. Both Matter Services features must be configured before building. See [MQTT Services](../mqtt-services/index.md).

## Features

- **Vendor HTTPS Download** — Downloads the firmware image from a vendor-hosted HTTPS server, with no Matter controller required to transfer the update.
- **One-Shot Update** — Starts a single download on demand with the `https-ota url` shell command.
- **Periodic Update Check** — Checks a configured URL at a regular interval (every 24 hours by default). The URL is set at build time, provisioned, or set at runtime with `https-ota default`.
- **Download Status and Abort** — Reports the state, offset, downloaded amount, percentage, and last result with `https-ota status`, and cancels an in-progress download with `https-ota abort`.
- **TLS Transport Security** — Encrypts the download with TLS. Optional server certificate verification through a CA certificate, which defaults to the CA at the NWP certificate index when none is provisioned.
- **HTTP Basic Authentication** — Supports an optional username and password for the OTA server.
- **Coexistence with Matter OTA** — Only one update runs at a time. An HTTPS OTA request is rejected while a Matter OTA download is in progress, and a Matter `AnnounceOTAProvider` is ignored while an HTTPS OTA download is active.
- **Flexible Configuration Source** — OTA server settings are compiled into the firmware for development, or provisioned into persistent storage for production.

## Supported Hardware and Software

- **Board** — SiWx917 BRD4338A
- **Application** — Dual-stack Thermostat (`matter_wifi_soc_thermostat_dual_stack_freertos`)
- **Network** — Wi-Fi access point with a local HTTPS server that supports Range requests, on the same LAN as the board
- **Tools** — `chip-tool` or another commissioning tool, and a serial terminal attached to the device console (Matter shell)

## Documentation

1. [Build and Configuration](./build-and-configuration.md) — Wi-Fi and IPv4 settings, OTA server details, TLS settings, and provisioning.
2. [Testing](./testing.md) — Image preparation, one-shot download, periodic URL, abort, and coexistence with Matter OTA.

Before configuring HTTPS OTA, create the project by following the [Matter Services](../index.md) build guide.

## Runtime Flow

1. `VendorOTARequestor` starts and initializes the HTTPS OTA client when connectivity is established.
2. The Matter shell `https-ota` commands queue one-shot or periodic OTA work on the application or system layer. The commands do not block while the download runs.

The `https-ota url` command replies when the work is queued. Download progress and RESULT lines appear in the device log.

| Shell command             | Behavior                                                                                       |
| ------------------------- | ---------------------------------------------------------------------------------------------- |
| `https-ota url <url>`     | Queues a one-shot vendor HTTPS OTA request on the application or system layer. Does not write to NVM. |
| `https-ota abort`         | Cancels an in-progress HTTPS OTA request.                                                      |
| `https-ota default <url>` | Sets the periodic check URL in RAM. The URL is lost on reboot.                                 |
| `https-ota status`        | Prints the state, offset, downloaded amount, percentage, and last result.                      |

```text
Usage: https-ota <url|abort|default|status>
  url <url>       Start one-shot HTTPS OTA (no NVM write)
  abort           Cancel in-progress HTTPS OTA
  default <url>   Set periodic check URL (RAM only, lost on reboot)
  status          Show state / progress / last result
```

HTTPS in this project is vendor OTA through `VendorOTARequestor` and `HttpsDownloader`. This build does not include a separate HTTPS PUT/GET/POST demo or a `certs/cacert.h` path.
