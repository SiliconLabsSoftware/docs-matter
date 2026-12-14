# HTTPS OTA — SiWx917 Dual-Stack Thermostat

## Prerequisite

Create the SiWx917 BRD4338A dual-stack thermostat project (`matter_wifi_soc_thermostat_dual_stack_freertos`) before changing these settings. Follow [Matter Services](../index.md).

## Description

OTA (over-the-air) update lets a device receive new firmware without a cable. Matter already supports OTA through its own transfer protocol (BDX). HTTPS OTA adds a second way: the thermostat downloads the firmware image from your own web server over a secure TLS connection (the "S" in HTTPS). You can start a download from the device shell, or let the device check a server URL periodically. The server must support Range requests, so the image can be downloaded in parts.

This topic describes how to configure and test vendor HTTPS OTA over HTTPS alongside Matter BDX. Use the `https-ota` Matter shell commands to start and manage HTTPS OTA.


TLS 1.3 is supported for the HTTPS client. This configuration uses FreeRTOS Heap3. Configure the [MQTTS bridge](../mqtts-bridge/index.md) as well before building.

## Software and Hardware Requirements

- SiWx917 kit
- Wi-Fi access point
- Local HTTPS server that supports Range requests, on the same LAN as the board
- `chip-tool` or another commissioning tool
- Serial terminal attached to the device console (Matter shell)

## Build Configuration

Set up Wi-Fi and the OTA server details below before you [build and flash](../index.md#build-and-flash). Configure the HTTPS OTA settings for your LAN server, then continue to [How to Test](#how-to-test).

### Wi-Fi / IPv4 (`slc/config/sl_matter_wifi_config.h`)


| Symbol                           | Default (source) | Set to                         | Description                                                                                               |
| -------------------------------- | ---------------- | ------------------------------ | --------------------------------------------------------------------------------------------------------- |
| `CHIP_DEVICE_CONFIG_ENABLE_IPV4` | `0`              | `1` when the OTA URL uses IPv4 | Enable IPv4 on the TCP/IP stack. The generated BRD4338A dual-stack project under `out/` sets this to `1`. |




### OTA server details: header or provisioning

The downloader needs the OTA URL and, optionally, credentials and a CA certificate. The `SL_MATTER_ENABLE_HTTPS_OTA_DEFAULT_VALUES` setting in `slc/config/sl_matter_https_ota_config.h` decides where they come from:

| Value         | Where the OTA server details come from                                                                                                                                                              | Use it when                                                                                |
| ------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| `0` (default) | Persistent storage on the device only. The values in the header are ignored, so you must [provision them](#option-2-provision-the-values-on-the-device-production) to use a periodic URL, credentials, or a CA. | **Use for production.** You want to change the server without rebuilding, or keep credentials out of the firmware. |
| `1`           | The values in the header are compiled in ([Option 1](#option-1-set-the-values-in-the-header-development)). Storage is still checked first, and a header value is used only if that setting was not provisioned. | **Use for development.** You want a fixed build that works on any board without provisioning. |

### Option 1: Set the values in the header (development)

Use this option for development. Do not use it for production, because the OTA URL and credentials are compiled into the firmware image.

Set `SL_MATTER_ENABLE_HTTPS_OTA_DEFAULT_VALUES` to `1`, then update these definitions in `slc/config/sl_matter_https_ota_config.h` to match your HTTPS OTA server. The dual-stack thermostat project includes `matter_https_ota`. The URL host can be a DNS name or an IPv4 address; IPv6 URL hosts are not supported. Use this format: `https://host[:port]/path`. Every symbol below except `SL_MATTER_HTTPS_OTA_PERIODIC_TIMEOUT` is applied only when the flag is `1`.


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
#define SL_MATTER_ENABLE_HTTPS_OTA_DEFAULT_VALUES 1
#define SL_MATTER_HTTPS_OTA_PERIODIC_TIMEOUT OTA_PERIODIC_TIMEOUT
#define SL_MATTER_HTTPS_OTA_DEFAULT_URL "https://192.168.50.145:8443/image.ota"
#define SL_MATTER_HTTP_TLS_HOSTNAME "example.com"
#define SL_MATTER_HTTP_TLS_CA_CERTIFICATE \
    "-----BEGIN CERTIFICATE-----\n" \
    "...\n" \
    "-----END CERTIFICATE-----\n"
```

### Option 2: Provision the values on the device (production)

Use this option for production.

Leave `SL_MATTER_ENABLE_HTTPS_OTA_DEFAULT_VALUES` at `0`. Write the OTA server details to the device with `provision.py`. The downloader reads them from persistent storage when it starts, and the provisioned URL becomes the periodic check URL. For the tool itself, see [Matter Provisioning](/matter/{build-docspace-version}/matter-provisioning/).

Run the commands from the `provision` folder of the Matter extension. `provision.py` needs Simplicity Commander and SEGGER J-Link, as described in Matter Provisioning. Because `provision.py` loads the Generator Firmware (`si917_core.rps`) onto the board, flash your application image after provisioning, or pass it with `-pf`.

| Parameter          | Short | Replaces header symbol              | Description                                                       |
| ------------------ | ----- | ----------------------------------- | ----------------------------------------------------------------- |
| `--https_ota_url`  | `-hu` | `SL_MATTER_HTTPS_OTA_DEFAULT_URL`   | OTA image URL, `https://host[:port]/path` (up to 256 characters). |
| `--https_username` | `-hn` | `SL_MATTER_HTTP_CLIENT_USERNAME`    | HTTP basic-auth username. Optional.                               |
| `--https_password` | `-hp` | `SL_MATTER_HTTP_CLIENT_PASSWORD`    | HTTP basic-auth password. Optional.                               |
| `--https_root_ca`  | `-hr` | `SL_MATTER_HTTP_TLS_CA_CERTIFICATE` | Path to the CA certificate file that signed the server cert.      |

`SL_MATTER_HTTP_TLS_HOSTNAME` cannot be provisioned, and `SL_MATTER_HTTPS_OTA_PERIODIC_TIMEOUT` always comes from the header. The TLS hostname is taken from the host in the OTA URL, so the provisioned URL host must match the server certificate. If no CA is provisioned, the CA already at the default NWP certificate index is used.

The parameter definitions are in `https-parameters.yaml`, and `--buffer_size` (`-bz`) sets the maximum size of one argument.

1. Write the OTA URL and credentials:

   ```bash
   python3 ./provision.py write \
     --https_ota_url "https://example.com/image.ota" \
     --https_username "<username>" \
     --https_password "<password>" \
     --buffer_size 1024 \
     --params ./https-parameters.yaml \
     --device si917 \
     -gf ./images/si917_core.rps
   ```

2. Read the values back to check them:

   ```bash
   python3 ./provision.py read \
     https_ota_url,https_username,https_password \
     --buffer_size 1024 \
     --params ./https-parameters.yaml \
     --device si917 \
     -gf ./images/si917_core.rps
   ```

3. Write the CA certificate. Certificates are larger, so use a bigger buffer:

   ```bash
   python3 ./provision.py write \
     --https_root_ca ./certs/ca.crt \
     --buffer_size 2048 \
     --params ./https-parameters.yaml \
     --device si917 \
     -gf ./images/si917_core.rps
   ```

4. Read the CA certificate back. The tool saves it to the path you give, so compare that file with `./certs/ca.crt`:

   ```bash
   python3 ./provision.py read \
     https_root_ca \
     --https_root_ca ./certs/ca_readback.crt \
     --buffer_size 2048 \
     --params ./https-parameters.yaml \
     --device si917 \
     -gf ./images/si917_core.rps
   ```

> **Note:** `--buffer_size` has a hard limit of 4096 bytes, so a single provisioning command cannot carry more than that. When you provision a certificate, it is recommended to provision it on its own (step 3), separate from the URL and credentials (step 1), instead of combining them in one command.

HTTPS in this project is vendor OTA via `VendorOTARequestor` / `HttpsDownloader`. This build does not include a separate HTTPS PUT/GET/POST demo or a `certs/cacert.h` path.

## Runtime flow

1. `VendorOTARequestor`  starts and initializes the HTTPS OTA client when connectivity is established.
2. The Matter shell `https-ota` commands queue one-shot or periodic OTA work on the app or system layer. The commands do not block while the download runs.

The `https-ota url` command replies when the work is queued. Download progress and RESULT lines appear in the device log.


| Shell command             | Behaviour                                                                         |
| ------------------------- | --------------------------------------------------------------------------------- |
| `https-ota url <url>`     | Queues a one-shot vendor HTTPS OTA request on the app or system layer. Does not write to NVM. |
| `https-ota abort`         | Cancels an in-progress HTTPS OTA request.                                                    |
| `https-ota default <url>` | Sets the periodic check URL in RAM. The URL is lost on reboot.                           |
| `https-ota status`        | Prints the state, offset, downloaded amount, percentage, and last result.                       |


```text
Usage: https-ota <url|abort|default|status>
  url <url>       Start one-shot HTTPS OTA (no NVM write)
  abort           Cancel in-progress HTTPS OTA
  default <url>   Set periodic check URL (RAM only, lost on reboot)
  status          Show state / progress / last result
```



## How to Test



### 1. Prepare the image and server

1. Generate a multi-image OTA file with a software version greater than the version of the software currently flashed on the device.
2. Place the OTA file on the server.
3. Start an HTTPS server that supports Range requests.
4. Note the URL, including the host, port, and path. Use this format: `https://<url>:<port>/<path-to-ota-file>.ota`.
5. Ensure the TLS hostname and CA certificate (set in the header or provisioned) match the server certificate, or leave the CA certificate empty to use the default NWP index.



### 2. Commission and check the thermostat

After flashing the image on the BRD4338A board, run the following from `chip-tool`:

```bash
# Commission device using chip-tool
chip-tool pairing ble-wifi 1 <SSID> <PSK> 20202021 3840
# Expect successful commissioning in chip-tool log

```

Commissioning brings Wi-Fi up. HTTPS OTA starts from `VendorOTARequestor` once connectivity is established.

### 3. Confirm the HTTPS client is ready

Connectivity must be established before the HTTPS OTA client can initialize. Wait for client initialization before starting a download. The device log should include messages similar to these:

```text
[0000:00:12.801][info][DL] [HTTPS] TLS CA loaded at index: 0
[0000:00:12.801][info][DL] [HTTPS] client init success
```



### 4. Start a one-shot download

From the Matter shell, run:

```text
matterCli> https-ota url <url>
```

For example: `https-ota url https://<url>:<port>/<path-to-ota-file>.ota`

The shell accepts the command when the work is queued. Use `https-ota status` to inspect the state, progress, and last result.

Verify that the device log shows the download started. For example:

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

When the download finishes, verify that the log reports a successful result, applies the image, and initiates a soft reset. For example:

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



### 6. Set a periodic URL or abort a download

To set the periodic check URL in RAM, run:

```text
matterCli> https-ota default <url>
```

For example: `https-ota default https://otaserver.com:8443/image.ota`

To cancel an in-progress download, run:

```text
matterCli> https-ota abort
```

When the periodic timer starts a download, the log shows the periodic URL. The rest of the download follows the one-shot flow:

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

The supplied logs show that an HTTPS OTA request fails while a Matter OTA download is in progress:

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

