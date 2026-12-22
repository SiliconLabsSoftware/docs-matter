# HTTPS OTA — Build and Configuration

## Prerequisites

Create the reference application project in Simplicity Studio before configuring HTTPS OTA. Follow the [Matter Services](../index.md#build-guide) build guide to create the project.

Configure HTTPS OTA only when evaluating MQTT Services and HTTPS OTA together. For an MQTT-only evaluation, leave the HTTPS OTA fields empty. See [Supported configurations](../index.md#supported-configurations).

## Build Configuration

Configure the OTA server details below before building and flashing the image. To build and flash image, see [build and flash](../index.md#build-and-flash). After flashing, continue to [Testing](./testing.md).

### Provisioning (Primary)

Provisioning is the primary configuration method for production. For details on the tool, see [Matter Provisioning](/matter/{build-docspace-version}/matter-provisioning/). For development builds, the same values can be compiled into the firmware instead. See [Developer Notes: Header Defines](#developer-notes-header-defines).

Use `provision.py` to write the OTA server details to the device. The downloader reads these values from persistent storage at startup., and the provisioned URL becomes the periodic check URL.

Run the commands from the `provision` folder of the Matter extension. `provision.py` requires Simplicity Commander and SEGGER J-Link, as described in Matter Provisioning.

| Parameter          | Short | Description                                                       |
| ------------------ | ----- | ----------------------------------------------------------------- |
| `--https_ota_url`  | `-hu` | OTA image URL, `https://host[:port]/path` (up to 256 characters). |
| `--https_username` | `-hn` | HTTP basic-auth username. Optional.                               |
| `--https_password` | `-hp` | HTTP basic-auth password. Optional.                               |
| `--https_root_ca`  | `-hr` | Path to the CA certificate file that signed the server cert.      |

`SL_MATTER_HTTP_TLS_HOSTNAME` cannot be provisioned, and `SL_MATTER_HTTPS_OTA_PERIODIC_TIMEOUT` always comes from the header. The TLS hostname is taken from the host in the OTA URL. The URL host must therefore match the server certificate. If no CA is provisioned, the CA already at the default NWP certificate index is used.

The parameter definitions are in `https-parameters.yaml`, and `--buffer_size` (`-bz`) sets the maximum size of one argument.

1. Write the OTA URL and credentials:

   ```bash
   python3 ./provision.py write \
     --https_ota_url "https://example.com/image.ota" \
     --https_username "<username>" \
     --https_password "<password>" \
     --buffer_size 1024 \
     --params ./https-parameters.yaml \
     --device si917
   ```

2. Read the values back to verify them:

   ```bash
   python3 ./provision.py read \
     https_ota_url,https_username,https_password \
     --buffer_size 1024 \
     --params ./https-parameters.yaml \
     --device si917
   ```

3. Write the CA certificate. Certificates are larger, so a bigger buffer is required:

   ```bash
   python3 ./provision.py write \
     --https_root_ca ./certs/ca.crt \
     --buffer_size 2048 \
     --params ./https-parameters.yaml \
     --device si917
   ```

4. Read the CA certificate back. The tool saves it to the specified path. Compare that file with `./certs/ca.crt`:

   ```bash
   python3 ./provision.py read \
     https_root_ca \
     --https_root_ca ./certs/ca_readback.crt \
     --buffer_size 2048 \
     --params ./https-parameters.yaml \
     --device si917
   ```

> **Note:** `--buffer_size` has a hard limit of 4096 bytes, so a single provisioning command cannot carry more than that. Provision a certificate on its own (step 3), separate from the URL and credentials (step 1), instead of combining them in one command.

## Build, Flash, and Test

1. To build and flash the image, see [Build and Flash](../index.md#build-and-flash).
2. To test HTTPS OTA, see [Testing](./testing.md).

## Developer Notes: Header Defines

For development builds, the OTA server details can be compiled into the firmware instead of provisioned.

**Configure in Simplicity Studio**

1. Open the project `.slcp` file.
2. Select the **Software Components** tab.
3. Search for **Matter HTTPS Vendor OTA**.

   ![Matter HTTPS Vendor OTA component in Software Components](../images/matter_https_vendor_ota_config_component_search.png)

4. Select **Configure**. The Matter HTTPS Vendor OTA configuration page opens.

   ![Matter HTTPS Vendor OTA configuration page](../images/https_ota_config.png)

5. Turn on **Enable HTTPS OTA default values**, then fill the fields.

### Configure manually

Alternatively, set `SL_MATTER_ENABLE_HTTPS_OTA_DEFAULT_VALUES` to `1` in `config/sl_matter_https_ota_config.h` and set the symbols below.

Provisioned values take precedence over header-defined values.
With the default `0`, the compile-time URL and credential values below are ignored. `SL_MATTER_HTTPS_OTA_PERIODIC_TIMEOUT` always applies.

The URL host can be a DNS name or an IPv4 address (IPv6 is not supported), in the format `https://host[:port]/path`. Do not leave production credentials compiled into the image.

| Symbol                                 | Example                                                              | Description                                                                                                                                         |
| -------------------------------------- | -------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| `SL_MATTER_HTTPS_OTA_PERIODIC_TIMEOUT` | `OTA_PERIODIC_TIMEOUT`                                               | Periodic HTTPS OTA check interval in seconds. Defaults to `OTA_PERIODIC_TIMEOUT` (`86400`).                                                         |
| `SL_MATTER_HTTPS_OTA_DEFAULT_URL`      | `"https://192.168.50.145:8443/image.ota"`                            | Default periodic URL in the format `https://host[:port]/path`. Leave `""` to skip periodic checks until the shell command `https-ota default` is used. |
| `SL_MATTER_HTTP_TLS_HOSTNAME`          | `"example.com"`                                                      | Hostname for TLS SNI and the Host header. Must match the server certificate CN/SAN. Empty (`""`) uses the URL host.                                 |
| `SL_MATTER_HTTP_TLS_CA_CERTIFICATE`    | `"-----BEGIN CERTIFICATE-----\n...\n-----END CERTIFICATE-----\n"`    | PEM CA used by the HTTPS OTA downloader. Empty (`""`) uses the CA at the default NWP certificate index.                                             |
| `SL_MATTER_HTTP_CLIENT_USERNAME`       | `""`                                                                 | Optional HTTP basic-auth username. Leave empty if unused.                                                                                           |
| `SL_MATTER_HTTP_CLIENT_PASSWORD`       | `""`                                                                 | Optional HTTP basic-auth password. Leave empty if unused.                                                                                           |

Example values (replace with the LAN settings):

```c
#define SL_MATTER_ENABLE_HTTPS_OTA_DEFAULT_VALUES 1
#define SL_MATTER_HTTPS_OTA_PERIODIC_TIMEOUT OTA_PERIODIC_TIMEOUT
#define SL_MATTER_HTTPS_OTA_DEFAULT_URL "https://192.168.50.145:8443/image.ota"
#define SL_MATTER_HTTP_TLS_HOSTNAME "example.com"
#define SL_MATTER_HTTP_TLS_CA_CERTIFICATE \
    "-----BEGIN CERTIFICATE-----\n" \
    "...\n" \
    "-----END CERTIFICATE-----\n"
#define SL_MATTER_HTTP_CLIENT_USERNAME ""
#define SL_MATTER_HTTP_CLIENT_PASSWORD ""
```

TLS credential macros are PEM string literals with `\n` at the end of each line. In a header, a multi-line certificate is written as one string literal split across lines with a trailing `\`. Leave `""` to skip a credential.

For manufacturing flows that store credentials outside the firmware image, see [Matter Provisioning](/matter/{build-docspace-version}/matter-provisioning/).
