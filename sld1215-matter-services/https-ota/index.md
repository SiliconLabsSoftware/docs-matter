# HTTPS OTA

## Overview

OTA (over-the-air) update allows a device to receive new firmware without a cable. Matter already supports OTA through its own transfer protocol (BDX). HTTPS OTA adds a second method: the device downloads the firmware image from a vendor-hosted web server over a secure TLS connection (the "S" in HTTPS). A download can be started from the device shell, or the device can check a server URL periodically. The server must support HTTP Range requests so that the image can be downloaded in parts.

HTTPS OTA operates alongside Matter BDX. The `https-ota` Matter shell commands start and manage HTTPS OTA downloads.

The HTTPS client supports TLS 1.3. This configuration uses FreeRTOS Heap3. For this reference application, configure HTTPS OTA together with [MQTT Services](../mqtt-services/index.md), or leave HTTPS OTA settings empty when evaluating MQTT alone. See [Supported configurations](../index.md#supported-configurations).

## Features

- **Vendor HTTPS Download** — Downloads the firmware image from a vendor-hosted HTTPS server, with no Matter controller required to transfer the update.
- **One-Shot Update** — Starts a single download on demand with the `https-ota url` shell command.
- **Periodic Update Check** — Checks a configured URL at a regular interval (every 24 hours by default). The URL is set at build time or at runtime with `https-ota default`.
- **Download Status and Abort** — Reports the state, offset, downloaded amount, percentage, and last result with `https-ota status`, and cancels an in-progress download with `https-ota abort`.
- **TLS Transport Security** — Encrypts the download with TLS. Supports optional server certificate verification with a CA certificate. If no CA is set, the CA at the default NWP certificate index is used.
- **HTTP Basic Authentication** — Supports an optional username and password for the OTA server.
- **Coexistence with Matter OTA** — Only one update runs at a time. An HTTPS OTA request is rejected while a Matter OTA download is in progress, and a Matter `AnnounceOTAProvider` is ignored while an HTTPS OTA download is active.
- **Flexible Configuration Source** — OTA server settings are set in Simplicity Studio or compiled into the firmware for development.

## Supported Hardware and Software

- **Board and reference application** — See [Matter Services - Prerequisites](../index.md#prerequisites).
- **Network** — Wi-Fi access point with a local HTTPS server that supports Range requests, on the same LAN as the board.
- **Tools** — `chip-tool` or another commissioning tool, and a serial terminal attached to the device console (Matter shell).

## Documentation

1. [Build and Configuration](./build-and-configuration.md) — OTA server details, TLS settings, and IPv4.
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
| `https-ota default <url>` | Overrides the periodic check URL in RAM for the current boot only. It does not modify the provisioned URL in persistent storage, which is loaded again after a reboot. |
| `https-ota status`        | Prints the state, offset, downloaded amount, percentage, and last result.                      |

```text
Usage: https-ota <url|abort|default|status>
  url <url>       Start one-shot HTTPS OTA (no NVM write)
  abort           Cancel in-progress HTTPS OTA
  default <url>   Set periodic check URL (RAM only, lost on reboot)
  status          Show state / progress / last result
```
