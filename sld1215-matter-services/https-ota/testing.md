# HTTPS OTA — Testing

## Prerequisites

Complete the [Build and Configuration](./build-and-configuration.md) steps, then build and flash the image to the BRD4338A board. For more information to build and flash the image, see [Build and Flash](../index.md#build-and-flash).

Required tools:

- `chip-tool` or another commissioning tool
- Local HTTPS server that supports Range requests, on the same LAN as the board
- Serial terminal attached to the device console (Matter shell)

## 1. Prepare the Image and Server

1. Generate a multi-image OTA file with a software version greater than the version of the software currently flashed on the device. For SiWx917 SoC steps and `ota_multi_image_tool.py` examples, see [Matter 917 SOC OTA Software Update](/matter/{build-docspace-version}/matter-ota/03-ota-software-update-soc#multi-chip-ota-images-for-siwx917-ncp-soc).
2. Place the OTA file on the server.
3. Start an HTTPS server that supports Range requests.
4. Note the URL, including the host, optional port, and path, in the format `https://<host>[:<port>]/<path-to-ota-file>.ota`.
5. Ensure that the TLS hostname and CA certificate (set in Studio or the header) match the server certificate, or leave the CA certificate empty to use the default NWP index.

## 2. Commission the Device

After flashing the image on the BRD4338A board, run the following from `chip-tool`:

```bash
# Commission device using chip-tool
chip-tool pairing ble-wifi 1 <SSID> <PSK> 20202021 3840
# Expect successful commissioning in chip-tool log
```

Commissioning brings up Wi-Fi. The HTTPS OTA client initializes once connectivity is established. A download does not start automatically. Request it from the Matter shell, as described in [Start a One-Shot Download](#4-start-a-one-shot-download).

## 3. Confirm the HTTPS Client Is Ready

Connectivity must be established before the HTTPS OTA client can initialize. Wait for client initialization before starting a download. The device log should include messages similar to the following:

```text
[0000:00:12.801][info][DL] [HTTPS] TLS CA loaded at index: 0
[0000:00:12.801][info][DL] [HTTPS] client init success
```

## 4. Start a One-Shot Download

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

## 5. Confirm Apply and the New Version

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

## 6. Set a Periodic URL or Abort a Download

To override the periodic check URL for the current boot, run:

```text
matterCli> https-ota default <url>
```

For example: `https-ota default https://otaserver.com:8443/image.ota`

This command does not change the provisioned URL in persistent storage. After a reboot, the provisioned URL is used again.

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

## 7. Coexistence with Matter OTA

An HTTPS OTA request fails while a Matter OTA download is in progress:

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
