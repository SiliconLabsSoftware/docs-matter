# HTTPS OTA — SiWx917 Dual-Stack Thermostat

## Prerequisite

Create the SiWx917 BRD4338A dual-stack thermostat project (`matter_wifi_soc_thermostat_dual_stack_freertos`) before you change these settings. Follow [Matter Services](../index.md).

## Description

Configure vendor HTTPS OTA:

- **HTTPS OTA** — vendor OTA over HTTPS (`https-ota` shell) alongside Matter BDX

TLS 1.3 is supported for the HTTPS client. This configuration uses FreeRTOS Heap3. Configure the [MQTTS bridge](../mqtts-bridge/index.md) as well before a successful build.

## Software and Hardware Requirements

- SiWx917 kit
- Wi-Fi AP
- Local HTTPS server that supports Range requests, on the same LAN as the board
- `chip-tool` or other commissioning tool
- Serial terminal attached to the device console (Matter shell)

Edit the headers below before you [build and flash](../index.md#build-and-flash). Point them at your LAN OTA server, then continue at [How to Test](#how-to-test).

### Wi-Fi / IPv4 (`slc/config/sl_matter_wifi_config.h`)


| Symbol                           | Default (source) | Set to                         | Description                                                                                               |
| -------------------------------- | ---------------- | ------------------------------ | --------------------------------------------------------------------------------------------------------- |
| `CHIP_DEVICE_CONFIG_ENABLE_IPV4` | `0`              | `1` when the OTA URL uses IPv4 | Enable IPv4 on the TCP/IP stack. The generated BRD4338A dual-stack project under `out/` sets this to `1`. |




### HTTPS OTA (`slc/config/sl_matter_https_ota_config.h`)

Update these defines to match your HTTPS OTA server. Dual-stack thermostat includes `matter_https_ota`. Host in the URL may be DNS or IPv4 (no IPv6): `https://host[:port]/path`.


| Symbol                                 | Default (source)                         | Set to                                                                     | Description                                                                                            |
| -------------------------------------- | ---------------------------------------- | -------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| `SL_MATTER_HTTPS_OTA_PERIODIC_TIMEOUT` | same as `OTA_PERIODIC_TIMEOUT` (`86400`) | Periodic check interval (seconds)                                          | Periodic HTTPS OTA check interval.                                                                     |
| `SL_MATTER_HTTPS_OTA_DEFAULT_URL`      | `""`                                     | `https://host[:port]/path`, or leave empty and set it later with the shell | Compile-time default periodic URL. Leave `""` to skip periodic checks until shell `https-ota default`. |
| `SL_MATTER_HTTP_TLS_HOSTNAME`          | `""`                                     | Must match the server cert; empty uses the URL host                        | Hostname for TLS SNI / Host header. Should match server cert CN/SAN.                                   |
| `SL_MATTER_HTTP_TLS_CA_CERTIFICATE`    | `""`                                     | PEM CA, or leave empty for the default NWP index                           | PEM CA used by the HTTPS OTA downloader.                                                               |
| `SL_MATTER_HTTP_CLIENT_USERNAME`       | `""`                                     | Basic-auth username, or empty                                              | Optional HTTP basic-auth username. Leave empty if unused.                                              |
| `SL_MATTER_HTTP_CLIENT_PASSWORD`       | `""`                                     | Basic-auth password, or empty                                              | Optional HTTP basic-auth password. Leave empty if unused.                                              |


Example filled values (replace with your LAN):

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

## Runtime flow

1. HTTPS OTA client Start / Init runs from `VendorOTARequestor` on connectivity.
2. One-shot / periodic OTA is driven by the Matter shell `https-ota` commands. The shell queues the work onto the app / system layer and does not block on the download.

`https-ota url` replies once the work is queued. Download progress and RESULT lines appear in the device log.


| Shell command             | Behaviour                                                                         |
| ------------------------- | --------------------------------------------------------------------------------- |
| `https-ota url <url>`     | Queues one-shot vendor HTTPS OTA onto the app / system layer. Does not write NVM. |
| `https-ota abort`         | Cancels in-progress HTTPS OTA.                                                    |
| `https-ota default <url>` | Sets the periodic check URL (RAM only, lost on reboot).                           |
| `https-ota status`        | Prints state / offset / downloaded / percent / last result.                       |


```text
Usage: https-ota <url|abort|default|status>
  url <url>       Start one-shot HTTPS OTA (no NVM write)
  abort           Cancel in-progress HTTPS OTA
  default <url>   Set periodic check URL (RAM only, lost on reboot)
  status          Show state / progress / last result
```



## How to Test



### 1. Prepare the image and server

1. Generate a multi-image OTA file with a software version greater than the flashed software version.
2. Place the OTA file on the server.
3. Start an HTTPS server that supports Range requests.
4. Note the URL, including host, port, and path: `https://<url>:<port>/<path-to-ota-file>.ota`.
5. Ensure `SL_MATTER_HTTP_TLS_HOSTNAME` / `SL_MATTER_HTTP_TLS_CA_CERTIFICATE` match the server certificate, or leave the CA empty to use the default NWP index.



### 2. Commission and check the thermostat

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

### 3. Confirm the HTTPS client is ready

Wait for client init before starting a download. Expect logs similar to:

```text
[0000:00:12.801][info][DL] [HTTPS] TLS CA loaded at index: 0
[0000:00:12.801][info][DL] [HTTPS] client init success
```



### 4. Start a one-shot download

From the Matter shell:

```text
matterCli> https-ota url <url>
```

For example: `https-ota url https://<url>:<port>/<path-to-ota-file>.ota`

The shell accepts the command once the work is queued. Use `https-ota status` to inspect state, progress, and the last result.

Verify the device log for a successful download start:

```text
[0000:02:39.027][info][SWU] [HTTPS-OTA] using passed url=https://<url>:<port>/<path-to-ota-file>.ota
[0000:02:39.028][info][SWU] Stopping the Periodic Query timer
[0000:02:39.032][info][SWU] HandlePrepareDownload: started
[0000:02:41.350][info][DL] [HTTPS] GET response: status=0x0 http_code=206 data_len=1024 end_of_data=1
[0000:02:41.351][info][SWU] [HTTPS-OTA] header accepted: vendor=65521 product=32782 version=2
[0000:02:41.351][error][SWU] Processed header successfully
[0000:02:41.352][info][SWU] Selected processor with tag: 1
[0000:02:41.352][info][SWU] Process WiFi Block
[0000:02:43.721][info][DL] [HTTPS] GET response: status=0x0 http_code=206 data_len=1024 end_of_data=1
[0000:02:43.722][info][SWU] Process WiFi Block
[0000:02:46.018][info][DL] [HTTPS] GET response: status=0x0 http_code=206 data_len=1024 end_of_data=1
[0000:02:46.019][info][SWU] Process WiFi Block
[0000:02:48.415][info][DL] [HTTPS] GET response: status=0x0 http_code=206 data_len=1024 end_of_data=1
[0000:02:48.416][info][SWU] Process WiFi Block
[0000:02:50.713][info][DL] [HTTPS] GET response: status=0x0 http_code=206 data_len=1024 end_of_data=1
[0000:02:50.713][info][SWU] Process WiFi Block
[0000:02:53.073][info][DL] [HTTPS] GET response: status=0x0 http_code=206 data_len=1024 end_of_data=1
[0000:02:53.074][info][SWU] Process WiFi Block
```



### 5. Confirm apply and the new version

When the download finishes, verify:

```text
.
.
.
[0000:37:43.764][info][DL] [HTTPS] GET response: status=0x0 http_code=206 data_len=567 end_of_data=1
[0000:37:43.775][info][SWU] [HTTPS-OTA] RESULT: PASS
[0000:37:43.775][info][SWU] Process WiFi Block
[0000:37:44.072][error][SWU] HandleFinalize begin
[0000:37:44.073][info][SWU] Finalize Action

[0000:37:44.073][info][SWU] OTA image downloaded successfully
[0000:37:44.074][info][SWU] HandleApply: started
[0000:37:44.079][info][SWU] HandleApply: Finished and Soft Reset initiated
```

After the soft reset, verify the updated software version:

```text
[0000:00:01.765][info][DL] STARTUP EVENT
[0000:00:01.768][info][SVR] Current Software Version String: 2.0
[0000:00:01.769][info][SVR] Current Software Version: 2
.
.
.
```



### 6. Periodic URL and abort

Update the periodic check URL in RAM:

```text
matterCli> https-ota default <url>
```

For example: `https-ota default https://otaserver.com:8443/image.ota`

Cancel a download that is still in progress:

```text
matterCli> https-ota abort
```

When the periodic timer starts a download, the log uses the periodic URL. The rest of the download matches the one-shot path:

```text
[0000:01:31.356][info][SWU] [HTTPS-OTA] using periodic url=https://otaserver.com:8443/image.ota
[0000:01:31.357][info][SWU] Stopping the Periodic Query timer
[0000:01:31.362][info][SWU] HandlePrepareDownload: started
[0000:01:33.733][info][SWU] [HTTPS-OTA] header accepted: vendor=65521 product=32782 version=2
[0000:01:33.734][error][SWU] Processed header successfully
[0000:01:33.735][info][SWU] Selected processor with tag: 1
[0000:01:33.735][info][SWU] Process WiFi Block
```



### 7. Coexistence with Matter OTA

When a Matter OTA download is already in progress, an HTTPS OTA request fails:

```text
[0000:00:53.299][info][SWU] [HTTPS-OTA] using passed url=https://192.168.50.145:8443/image.ota
[0000:00:53.300][error][SWU] [HTTPS-OTA] RESULT: FAIL busy db
[0000:00:53.301][error][SWU] [HTTPS-OTA] StartUpdate failed: db
```

When an HTTPS OTA download is already in progress, a Matter `AnnounceOTAProvider` is ignored:

```text
[0000:11:13.591][info][EM] >>> [E:9390r S:50623 M:197495668] (S) Msg RX from 1:000000000001B669 [373B] to 0000000000000002 --- Type 0001:08 (IM:InvokeCommandRequest) (B:71)
[0000:11:13.595][info][SWU] [HTTPS-OTA] active: ignoring AnnounceOTAProvider
[0000:11:13.605][info][EM] <<< [E:9390r S:50623 M:178968964 (Ack:197495668)] (S) Msg TX from 0000000000000002 to 1:000000000001B669 [373B] [UDP:[fe80::e65f:1ff:fede:c5de%wl0]:36405] --- Type 0001:09 (IM:InvokeCommandResponse) (B:67)
```

