# HTTPS OTA — Build and Configuration

## Prerequisite

Create the SiWx917 BRD4338A dual-stack thermostat project (`matter_wifi_soc_thermostat_dual_stack_freertos`) before changing these settings. Follow the [Matter Services](../index.md) build guide.

## Build Configuration

Configure Wi-Fi and the OTA server details below before the [build and flash](../index.md#build-and-flash) step. After flashing, continue to [Testing](./testing.md).

### Wi-Fi / IPv4 (`config/sl_matter_wifi_config.h`)

| Symbol                           | Example | Description                                                                                                                                      |
| -------------------------------- | ------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `CHIP_DEVICE_CONFIG_ENABLE_IPV4` | `1`     | Enables IPv4 on the TCP/IP stack. Set to `1` when the OTA URL uses IPv4. Defaults to `0`. The generated BRD4338A dual-stack project under `out/` sets this to `1`. |

### Provisioning (Primary)

Provisioning is the primary configuration method and is intended for production. For development builds, the same values can be compiled into the firmware instead. See [Developer Notes: Header Defines](#developer-notes-header-defines).

Leave `SL_MATTER_ENABLE_HTTPS_OTA_DEFAULT_VALUES` at `0` and write the OTA server details to the device with `provision.py`. The downloader reads them from persistent storage at startup, and the provisioned URL becomes the periodic check URL. For details on the tool, see [Matter Provisioning](/matter/{build-docspace-version}/matter-provisioning/).

Run the commands from the `provision` folder of the Matter extension. `provision.py` requires Simplicity Commander and SEGGER J-Link, as described in Matter Provisioning. Because `provision.py` loads the Generator Firmware (`si917_core.rps`) onto the board, flash the application image after provisioning, or pass it with `-pf`.

| Parameter          | Short | Description                                                       |
| ------------------ | ----- | ----------------------------------------------------------------- |
| `--https_ota_url`  | `-hu` | OTA image URL, `https://host[:port]/path` (up to 256 characters). |
| `--https_username` | `-hn` | HTTP basic-auth username. Optional.                               |
| `--https_password` | `-hp` | HTTP basic-auth password. Optional.                               |
| `--https_root_ca`  | `-hr` | Path to the CA certificate file that signed the server cert.      |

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

2. Read the values back to verify them:

   ```bash
   python3 ./provision.py read \
     https_ota_url,https_username,https_password \
     --buffer_size 1024 \
     --params ./https-parameters.yaml \
     --device si917 \
     -gf ./images/si917_core.rps
   ```

3. Write the CA certificate. Certificates are larger, so a bigger buffer is required:

   ```bash
   python3 ./provision.py write \
     --https_root_ca ./certs/ca.crt \
     --buffer_size 2048 \
     --params ./https-parameters.yaml \
     --device si917 \
     -gf ./images/si917_core.rps
   ```

4. Read the CA certificate back. The tool saves it to the specified path. Compare that file with `./certs/ca.crt`:

   ```bash
   python3 ./provision.py read \
     https_root_ca \
     --https_root_ca ./certs/ca_readback.crt \
     --buffer_size 2048 \
     --params ./https-parameters.yaml \
     --device si917 \
     -gf ./images/si917_core.rps
   ```

> **Note:** `--buffer_size` has a hard limit of 4096 bytes, so a single provisioning command cannot carry more than that. Provision a certificate on its own (step 3), separate from the URL and credentials (step 1), instead of combining them in one command.

## Build, Flash, and Test

1. Build and flash the image. See [Build and Flash](../index.md#build-and-flash).
2. Test HTTPS OTA. See [Testing](./testing.md).

## Developer Notes: Header Defines

For development builds, the OTA server details can be compiled into the firmware instead of provisioned.

**Configure in Simplicity Studio**

1. Open the project `.slcp` file.
2. Select the **Software Components** tab.
3. Search for **Matter HTTPS Vendor OTA**.

   ![Matter HTTPS Vendor OTA component in Software Components](../images/matter_https_vendor_ota_config_component_search.png)

4. Select **Configure**. The Matter HTTPS Vendor OTA configuration page opens.

   ![Matter HTTPS Vendor OTA configuration page](../images/https_ota_config.png)

5. Turn on **Enable HTTPS OTA default values**, then fill in the fields.

**Configure manually**

Alternatively, set `SL_MATTER_ENABLE_HTTPS_OTA_DEFAULT_VALUES` to `1` in `config/sl_matter_https_ota_config.h` and set the symbols below.

A provisioned value takes precedence over a header value. With the default `0`, header values are ignored. `SL_MATTER_HTTPS_OTA_PERIODIC_TIMEOUT` always applies.

The URL host can be a DNS name or an IPv4 address (IPv6 is not supported), in the format `https://host[:port]/path`. Do not use header values in production, because the URL and credentials are compiled into the image.

| Symbol                                 | Example                                                              | Description                                                                                                                                         |
| -------------------------------------- | -------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| `SL_MATTER_HTTPS_OTA_PERIODIC_TIMEOUT` | `OTA_PERIODIC_TIMEOUT`                                               | Periodic HTTPS OTA check interval in seconds. Defaults to `OTA_PERIODIC_TIMEOUT` (`86400`).                                                         |
| `SL_MATTER_HTTPS_OTA_DEFAULT_URL`      | `"https://192.168.50.145:8443/image.ota"`                            | Default periodic URL in the format `https://host[:port]/path`. Leave `""` to skip periodic checks until the shell command `https-ota default` is used. |
| `SL_MATTER_HTTP_TLS_HOSTNAME`          | `"example.com"`                                                      | Hostname for TLS SNI and the Host header. Must match the server certificate CN/SAN. Empty (`""`) uses the URL host.                                 |
| `SL_MATTER_HTTP_TLS_CA_CERTIFICATE`    | `"-----BEGIN CERTIFICATE-----\n...\n-----END CERTIFICATE-----\n"`    | PEM CA used by the HTTPS OTA downloader. Empty (`""`) uses the CA at the default NWP certificate index.                                             |
| `SL_MATTER_HTTP_CLIENT_USERNAME`       | `""`                                                                 | Optional HTTP basic-auth username. Leave empty if unused.                                                                                           |
| `SL_MATTER_HTTP_CLIENT_PASSWORD`       | `""`                                                                 | Optional HTTP basic-auth password. Leave empty if unused.                                                                                           |

TLS credential macros are PEM string literals with `\n` at the end of each line. In a header, a multi-line certificate is written as one string literal split across lines with a trailing `\`. Leave `""` to skip a credential.

[Back to Build, Flash, and Test](#build-flash-and-test)
