# HTTPS OTA — SiWx917 Dual-Stack Thermostat

## Description

Build a SiWx917 BRD4338A Wi-Fi Thermostat app to evaluate vendor HTTPS OTA:

- **Matter thermostat** — BLE commission, control over Wi-Fi
- **Dual stack** — Matter on host LwIP; HTTPS OTA on NWP
- **HTTPS OTA** — vendor OTA over HTTPS (`https-ota` shell) alongside Matter BDX

The same dual-stack project also includes the [MQTTS bridge](../mqtts-bridge/index.md). This guide covers HTTPS OTA.

**Project name:** `matter_wifi_soc_thermostat_dual_stack_freertos`

TLS 1.3 is supported for the HTTPS client. This demo uses FreeRTOS Heap3 for memory management.

## Runtime flow (BaseApplication + Matter shell)

HTTPS OTA lifecycle:

1. HTTPS OTA client Start / Init runs from `VendorOTARequestor` on connectivity.
2. One-shot / periodic OTA is driven by the Matter shell `https-ota` commands (queued onto the app / system layer; shell does not block on download).

IPv4 for the dual-stack build is controlled by `CHIP_DEVICE_CONFIG_ENABLE_IPV4` in `sl_matter_wifi_config.h` (set to `1` in the generated BRD4338A dual-stack project under `out/`).

## Adding Wi-Fi and Matter Extension in Studio

1. Open Simplicity Studio V6 and install SISDK 2026.6 (do not install Matter and Wi-Fi SDK yet).
2. Once installed, open **SDKs** in settings and select **Add Extension**.

   ![Add Extension settings](../images/add-extension-settings.png)
3. Add the Matter and Wi-Fi extensions:

   ![Add Matter extension](../images/add-matter-extension.png)
   ![Add Wi-Fi extension](../images/add-wifi-extension.png)
   ![Browse extensions](../images/extensions-browse.png)
4. Once both extensions are added, the SDK should look like this:

   ![SDK with Matter and Wi-Fi extensions](../images/sdk-with-extensions.png)
5. Customize the demo in the Matter source. Open the Matter source as shown below:

   ![Matter source path](../images/matter-source-path.png)
6. Apply the changes below in:

- `slc/config/sl_matter_wifi_config.h` (IPv4 enable)
- `slc/config/sl_matter_https_ota_config.h` (periodic timeout, default URL, TLS hostname, TLS CA, optional HTTP basic-auth)

### Wi-Fi / IPv4 (`slc/config/sl_matter_wifi_config.h`)

| Symbol | Default (source) | Generated dual-stack example | Description |
| ------ | ---------------- | ---------------------------- | ----------- |
| `CHIP_DEVICE_CONFIG_ENABLE_IPV4` | `0` | `1` | Enable IPv4 on the TCP/IP stack. Dual-stack HTTPS OTA demos that use IPv4 OTA URLs need this set to `1`. |

### HTTPS OTA (`slc/config/sl_matter_https_ota_config.h`)

Update these defines to match your HTTPS OTA server. Dual-stack thermostat includes `matter_https_ota`. Host in the URL may be DNS or IPv4 (no IPv6): `https://host[:port]/path`.

| Symbol | Default (source) | Description |
| ------ | ---------------- | ----------- |
| `SL_MATTER_HTTPS_OTA_PERIODIC_TIMEOUT` | same as `OTA_PERIODIC_TIMEOUT` (`86400`) | Periodic HTTPS OTA check interval (seconds). |
| `SL_MATTER_HTTPS_OTA_DEFAULT_URL` | `""` | Compile-time default periodic URL. Leave `""` to skip periodic checks until shell `https-ota default`. |
| `SL_MATTER_HTTP_TLS_HOSTNAME` | `""` | Hostname for TLS SNI / Host header. Should match server cert CN/SAN. Leave `""` to use the host from the OTA URL. |
| `SL_MATTER_HTTP_TLS_CA_CERTIFICATE` | `""` | PEM CA used by the HTTPS OTA downloader. Leave `""` to use the CA already at the default NWP certificate index. |
| `SL_MATTER_HTTP_CLIENT_USERNAME` | `""` | Optional HTTP basic-auth username (source template). Leave empty if unused. |
| `SL_MATTER_HTTP_CLIENT_PASSWORD` | `""` | Optional HTTP basic-auth password (source template). Leave empty if unused. |

Example filled values from a generated BRD4338A dual-stack project (replace with your LAN):

```c
#define SL_MATTER_HTTPS_OTA_PERIODIC_TIMEOUT OTA_PERIODIC_TIMEOUT
#define SL_MATTER_HTTPS_OTA_DEFAULT_URL "https://192.168.50.145:8443/image.ota"
#define SL_MATTER_HTTP_TLS_HOSTNAME "example.com"
#define SL_MATTER_HTTP_TLS_CA_CERTIFICATE \
    "-----BEGIN CERTIFICATE-----\n" \
    "...\n" \
    "-----END CERTIFICATE-----\n"
```

HTTPS in this project is vendor OTA via `VendorOTARequestor` / `HttpsDownloader`. This build does not include a separate HTTPS PUT/GET/POST demo or a `certs/cacert.h` path.

## Creating Thermostat Demo in Studio

1. Go to **Home**, select **Matter** projects.

   ![Matter projects home](../images/matter-projects-home.png)
2. Filter projects with the **Dual** keyword and select the thermostat project.

   ![Filter Dual Stack Thermostat](../images/dual-stack-thermostat-filter.png)
3. Select target device **BRD4338A**.

   ![Select target BRD4338A](../images/select-target-brd4338a.png)
4. Configure the project as below.

   ![Configure project](../images/configure-project.png)
5. Once **Finish** is selected, the project is created.

   ![Project created](../images/project-created.png)
6. Sometimes generation fails during project creation. Force generate if generation fails.

   ![Force generate](../images/force-generate.png)
7. Once generation is successful, select **Open in VS Code**.
8. The project opens in VS Code. Select the build icon beside the project name to build.

   ![Open in VS Code and build](../images/open-vscode-build.png)
9. Build should complete successfully. You will see logs like below in the VS Code terminal.

   ![Build success logs](../images/build-success-logs.png)
10. If the device is attached to the workstation, select the flash icon beside the project name in Studio, or use Commander to flash the image.

    ![Flash device](../images/flash-device.png)

## Changes needed for validating the demo

Edit before build. Point defaults at **your** LAN.

### Wi-Fi — `slc/config/sl_matter_wifi_config.h`

| Field | `#define` | Source default | Customer need to set |
| ----- | --------- | -------------- | -------------------- |
| IPv4 | `CHIP_DEVICE_CONFIG_ENABLE_IPV4` | `0` | `1` when the OTA URL uses IPv4 |

### HTTPS OTA — `slc/config/sl_matter_https_ota_config.h`

| Field | `#define` | Source default | Customer need to set |
| ----- | --------- | -------------- | -------------------- |
| Periodic timeout | `SL_MATTER_HTTPS_OTA_PERIODIC_TIMEOUT` | `86400` (same as Matter OTA) | Periodic check interval (seconds) |
| OTA default URL | `SL_MATTER_HTTPS_OTA_DEFAULT_URL` | `""` | `https://host[:port]/path` (DNS or IPv4); or set later via shell |
| TLS hostname | `SL_MATTER_HTTP_TLS_HOSTNAME` | `""` | Must match server cert; empty uses URL host |
| TLS CA | `SL_MATTER_HTTP_TLS_CA_CERTIFICATE` | `""` | PEM CA, or leave empty for default NWP index |
| HTTP user / pass | `SL_MATTER_HTTP_CLIENT_USERNAME` / `SL_MATTER_HTTP_CLIENT_PASSWORD` | `""` / `""` | Basic auth if the OTA server requires it |

## Software and Hardware Requirements

- SiWx917 kit
- Wi-Fi AP
- Local HTTPS server that supports Range requests
- `chip-tool` or other commissioning tool
- Serial terminal attached to the device console (Matter shell)

Steps to set up a local HTTPS server on a Linux machine.

> **Note:** The HTTPS server must be on the **same LAN** as the board.

## How to Test

### Matter commissioning and basic thermostat commands

After flashing the image on the BRD4338A board, run the following from `chip-tool`:

```bash
# Commission device using chip-tool
chip-tool pairing ble-wifi 1 <SSID> <PSK> 20202021 3840
# Expect successful commissioning in chip-tool log

# Write to device using chip-tool
chip-tool thermostat write occupied-cooling-setpoint 2500 1 1
# Expect success in chip-tool log

# Read from device using chip-tool
chip-tool thermostat read occupied-cooling-setpoint 1 1
# Expect "2500" value as output in chip-tool log
```

Commissioning brings Wi-Fi up. HTTPS OTA starts from `VendorOTARequestor` once connectivity is established.

### Matter shell (UART) behaviour

Open a serial terminal to the device console. Matter shell is enabled for this dual-stack thermostat build (`matter_shell` / `ENABLE_CHIP_SHELL`).

From `MatterShell.cpp`:

- `chip::startShellTask()` creates a dedicated FreeRTOS/`osThread` task named `shell` (below-normal priority) that runs `chip::Shell::Engine::Root().RunMainLoop()`.
- Shell I/O is over UART. Device logs are typically on JLink RTT, so keep both open while testing.
- Built-in Silabs registrations from `MatterShell.cpp`:
  - `memory heap` — prints used / total heap and high watermark (`sl_memory_get_*`)
  - `silabs …` — dispatches to Silicon Labs CLI when `SL_CATALOG_CLI_PRESENT`
  - `watchdog starve` — only when watchdog test builds are enabled
- Additional commands are registered from `BaseApplication` init when shell is enabled, including `https-ota` when `SL_MATTER_ENABLE_HTTPS_OTA` is set.
- HTTPS is OTA-only via `https-ota`. This build does not register a `demo http` shell command.

Useful shell help:

```text
help
memory
memory heap
https-ota
```

Expected `https-ota` help text:

```text
Usage: https-ota <url|abort|default|status>
  url <url>       Start one-shot HTTPS OTA (no NVM write)
  abort           Cancel in-progress HTTPS OTA
  default <url>   Set periodic check URL (RAM only, lost on reboot)
  status          Show state / progress / last result
```

| Shell command | Behaviour |
| ------------- | --------- |
| `memory heap` | Immediate heap usage print on the shell streamer |
| `https-ota url <url>` | Queues one-shot vendor HTTPS OTA onto the app / system layer |
| `https-ota abort` | Cancels in-progress HTTPS OTA |
| `https-ota default <url>` | Sets periodic check URL (RAM only) |
| `https-ota status` | Prints state / offset / downloaded / percent / last result |

`https-ota url` replies once the work is queued; download progress and RESULT lines appear in the device log, not as a blocking shell completion.

### HTTPS OTA

#### Pre-conditions

1. Generate a multi image ota file with SW version greater than the flashed SW version.
2. Place the ota file in the server path.
3. Start HTTPS server that supports Range requests.
4. Get the url to the file including hostname, port and path. For example: `https://192.168.50.145:8443/image.ota`. Use your hostname, port and path instead of the example.
5. Ensure `SL_MATTER_HTTP_TLS_HOSTNAME` / `SL_MATTER_HTTP_TLS_CA_CERTIFICATE` match the server certificate setup (or leave CA empty to use the default NWP index).

#### Steps

1. After WiFi is up, wait for HTTPS OTA client init (VendorOTARequestor Start/Init on connectivity) before starting a download.
2. From Matter Shell, send a command of the format `https-ota url <url>`. For example: `https-ota url https://192.168.50.145:8443/image.ota`
3. Verify the Matter Shell accepts the command (queue path). Use `https-ota status` to inspect state / progress / last result.
4. Verify the device log is as below for a successful ota download start:

```text
[0000:04:47.321][info][SWU] [HTTPS-OTA] using passed url=https://192.168.50.145:8443/image.ota
[0000:04:47.322][info][SWU] Stopping the Periodic Query timer
[0000:04:47.328][info][SWU] HandlePrepareDownload: started
[0000:04:49.730][info][DL] HTTPS GET response: status=0x0 http_code=206 data_len=1024 end_of_data=1
[0000:04:49.732][info][SWU] [HTTPS-OTA] header accepted: vendor=65521 product=32782 version=2
[0000:04:49.733][error][SWU] Processed header successfully
[0000:04:49.733][info][SWU] Selected processor with tag: 1
[0000:04:49.734][info][SWU] Process WiFi Block
[0000:04:52.103][info][DL] HTTPS GET response: status=0x0 http_code=206 data_len=1024 end_of_data=1
[0000:04:52.104][info][SWU] Process WiFi Block
.
.
.

```

5. Once the download finishes, verify the device log is as below:

```text
.
.
.
[0000:37:43.764][info][DL] HTTPS GET response: status=0x0 http_code=206 data_len=567 end_of_data=1
[0000:37:43.775][info][SWU] [HTTPS-OTA] RESULT: PASS
[0000:37:43.775][info][SWU] Process WiFi Block
[0000:37:44.072][error][SWU] HandleFinalize begin
[0000:37:44.073][info][SWU] Finalize Action

[0000:37:44.073][info][SWU] OTA image downloaded successfully
[0000:37:44.074][info][SWU] HandleApply: started
[0000:37:44.079][info][SWU] HandleApply: Finished and Soft Reset initiated
```

6. Reset the board and verify the device log captures updated SW version.

```text
[0000:00:01.765][info][DL] STARTUP EVENT
[0000:00:01.768][info][SVR] Current Software Version String: 2.0
[0000:00:01.769][info][SVR] Current Software Version: 2
.
.
.
```

7. The default url for periodic checks can be updated with `https-ota default <url>`. For example, `https-ota default https://otaserver.com:8443/image.ota`.
8. OTA download in progress can be aborted with `https-ota abort`.
9. If the periodic retry timer triggers the ota download, verify the device log at the download start will be as below and the remaining steps stay the same.

```text
[0000:01:31.356][info][SWU] [HTTPS-OTA] using periodic url=https://otaserver.com:8443/image.ota
[0000:01:31.357][info][SWU] Stopping the Periodic Query timer
[0000:01:31.362][info][SWU] HandlePrepareDownload: started
[0000:01:33.733][info][SWU] [HTTPS-OTA] header accepted: vendor=65521 product=32782 version=2
[0000:01:33.734][error][SWU] Processed header successfully
[0000:01:33.735][info][SWU] Selected processor with tag: 1
[0000:01:33.735][info][SWU] Process WiFi Block
```

10. When a Matter OTA download is already in progress when a HTTPS OTA download is requested, verify the HTTPS OTA request fails with the device log as below:

```text
[0000:00:53.299][info][SWU] [HTTPS-OTA] using passed url=https://192.168.50.145:8443/image.ota
[0000:00:53.300][error][SWU] [HTTPS-OTA] RESULT: FAIL busy db
[0000:00:53.301][error][SWU] [HTTPS-OTA] StartUpdate failed: db
```

11. When a HTTPS OTA download is already in progress when a Matter OTA announcement arrives, verify that announcement is ignored `[HTTPS-OTA] active: ignoring AnnounceOTAProvider` with the device log as below:

```text
[0000:11:13.591][info][EM] >>> [E:9390r S:50623 M:197495668] (S) Msg RX from 1:000000000001B669 [373B] to 0000000000000002 --- Type 0001:08 (IM:InvokeCommandRequest) (B:71)
[0000:11:13.595][info][SWU] [HTTPS-OTA] active: ignoring AnnounceOTAProvider
[0000:11:13.605][info][EM] <<< [E:9390r S:50623 M:178968964 (Ack:197495668)] (S) Msg TX from 0000000000000002 to 1:000000000001B669 [373B] [UDP:[fe80::e65f:1ff:fede:c5de%wl0]:36405] --- Type 0001:09 (IM:InvokeCommandResponse) (B:67)
```

### Pass criteria

Same flash image:

- Matter commission and thermostat R/W work
- `https-ota url <url>` downloads a newer multi-image OTA over HTTPS (Range / HTTP 206) and applies after reset
- UART Matter shell remains responsive (`memory heap`, `https-ota status`) while the download runs

Evaluation demo only.

## CHANGELOG

Changes reflected in this guide:

| Commit / area        | Change                                                                                                                                                                                                               |
| -------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| HTTPS OTA config     | `sl_matter_https_ota_config.h` adds `SL_MATTER_HTTP_TLS_HOSTNAME`, `SL_MATTER_HTTP_TLS_CA_CERTIFICATE`, and optional HTTP basic-auth; removed standalone HTTPS PUT/GET/POST demo / `cacert.h` path for this project. |
| Wi-Fi IPv4           | Dual-stack generated project enables `CHIP_DEVICE_CONFIG_ENABLE_IPV4`.                                                                                                                                               |
| Matter shell         | Documented `MatterShell.cpp` task / `memory heap` / UART behaviour; `https-ota` remains the OTA trigger (no `demo http`).                                                                                            |
| `9ecd72f5` (#1070)   | SiWx917 Matter platform switches FreeRTOS heap from Heap4 to Heap3 (`freertos_heap_3`).                                                                                                                              |
| `39f97878` (#1190)   | HTTPS vendor OTA (`matter_https_ota`) on dual-stack thermostat: shell `https-ota`, periodic URL config, coexistence with Matter BDX.                                                                                 |
