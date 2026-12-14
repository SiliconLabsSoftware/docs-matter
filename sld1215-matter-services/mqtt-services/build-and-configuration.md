# MQTT Services — Build and Configuration

## Prerequisite

Create the SiWx917 BRD4338A dual-stack thermostat project (`matter_wifi_soc_thermostat_dual_stack_freertos`) before changing these settings. Follow the [Matter Services](../index.md) build guide.

## Build Configuration

Configure the broker details below before the [build and flash](../index.md) step. After flashing, continue to [Testing](./testing.md).

### Provisioning

Provisioning is the primary configuration method and is intended for production. For development builds, the same values can be compiled into the firmware instead. See [Developer Notes: Header Defines](#developer-notes-header-defines).

Leave `SL_MATTER_ENABLE_MQTT_BRIDGE_DEFAULT_VALUES` at `0` and write the broker details to the device with `provision.py`. MQTT Services reads them from persistent storage at startup. For details on the tool, see [Matter Provisioning](/matter/{build-docspace-version}/matter-provisioning/).

Run the commands from the `provision` folder of the Matter extension. `provision.py` requires Simplicity Commander and SEGGER J-Link, as described in Matter Provisioning. Because `provision.py` loads the Generator Firmware (`si917_core.rps`) onto the board, flash the application image after provisioning, or pass it with `-pf`.


| Parameter               | Short | Description                                                  |
| ----------------------- | ----- | ------------------------------------------------------------ |
| `--mqtt_server_address` | `-ma` | DNS name or IPv4 of the broker (up to 128 characters).       |
| `--mqtt_server_port`    | `-mo` | Broker port, for example `8883`.                             |
| `--mqtt_client_id`      | `-mi` | MQTT client ID.                                              |
| `--mqtt_username`       | `-mu` | Broker username. Optional.                                   |
| `--mqtt_password`       | `-mw` | Broker password. Optional.                                   |
| `--mqtt_root_ca`        | `-mr` | Path to the CA certificate file that signed the broker cert. |
| `--mqtt_client_cert`    | `-mc` | Path to the client certificate file, for mutual TLS.         |
| `--mqtt_client_key`     | `-mk` | Path to the client private key file, for mutual TLS.         |
| `--mqtt_tls_enabled`    | `-mt` | MQTT TLS on or off. TLS is on unless provisioned otherwise.  |


`SL_MATTER_MQTT_CLIENT_PORT` and `SL_MATTER_MQTT_TLS_HOSTNAME` cannot be provisioned, and `SL_MATTER_MQTT_RECONNECT_*` always comes from the header. If the TLS hostname is left empty, the server address is used, so the provisioned address must match the broker certificate.

The parameter definitions are in `mqtt-parameters.yaml`, and `--buffer_size` (`-bz`) sets the maximum size of one argument.

1. Write the server address, port, client ID, and credentials:
  ```bash
   python3 ./provision.py write \
     --mqtt_server_address "example.com" \
     --mqtt_server_port "8883" \
     --mqtt_client_id "matter-mqtt-client" \
     --mqtt_username "<username>" \
     --mqtt_password "<password>" \
     --buffer_size 1024 \
     --params ./mqtt-parameters.yaml \
     --device si917 \
     -gf ./images/si917_core.rps
  ```
2. Read the values back to verify them:
  ```bash
   python3 ./provision.py read \
     mqtt_server_address,mqtt_server_port,mqtt_client_id,mqtt_username,mqtt_password \
     --buffer_size 1024 \
     --params ./mqtt-parameters.yaml \
     --device si917 \
     -gf ./images/si917_core.rps
  ```
3. Write the CA certificate. Certificates are larger, so a bigger buffer is required:
  ```bash
   python3 ./provision.py write \
     --mqtt_root_ca ./certs/ca.crt \
     --buffer_size 2048 \
     --params ./mqtt-parameters.yaml \
     --device si917 \
     -gf ./images/si917_core.rps
  ```
4. Read the CA certificate back. The tool saves it to the specified path. Compare that file with `./certs/ca.crt`:
  ```bash
   python3 ./provision.py read \
     mqtt_root_ca \
     --mqtt_root_ca ./certs/ca_readback.crt \
     --buffer_size 2048 \
     --params ./mqtt-parameters.yaml \
     --device si917 \
     -gf ./images/si917_core.rps
  ```

For mutual TLS, write `--mqtt_client_cert` and `--mqtt_client_key` the same way as the CA certificate, one command per file.

> **Note:** `--buffer_size` has a hard limit of 4096 bytes, so a single provisioning command cannot carry more than that. Provision certificates one at a time (the CA certificate, then the client certificate, then the client key), each in its own command, instead of combining them with the other values.

## Build, Flash, and Test

1. Build and flash the image. See [Build and Flash](../index.md#build-and-flash).
2. Test MQTT Services. See [Testing](./testing.md).

## Developer Notes: Header Defines

For development builds, the broker details can be compiled into the firmware instead of provisioned.

**Configure in Simplicity Studio**

1. Open the project `.slcp` file.
2. Select the **Software Components** tab.
3. Search for **Matter MQTT Service**.

   ![Matter MQTT Service component in Software Components](../images/matter_mqtt_service_config_component.png)

4. Select **Configure**. The Matter MQTT Service configuration page opens.

   ![Matter MQTT Service configuration page](../images/mqtt_service_config.png)

5. Turn on **Enable MQTT bridge default values**, then fill in the fields.

**Configure manually**

Alternatively, set `SL_MATTER_ENABLE_MQTT_BRIDGE_DEFAULT_VALUES` to `1` in `config/sl_matter_mqtt_config.h` and set the symbols below.

A provisioned value takes precedence over a header value. With the default `0`, header values are ignored. `SL_MATTER_MQTT_RECONNECT_*` always applies.


| Symbol                                  | Example                                                           | Description                                                                                                                                         |
| --------------------------------------- | ----------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| `SL_MATTER_MQTT_BROKER_ENDPOINT`        | `"192.168.50.145"`                                                | DNS name or IPv4 address of the broker. Literals use `sl_net_inet_addr`; otherwise a DNS lookup is performed. Must be reachable from the board.     |
| `SL_MATTER_MQTT_BROKER_PORT`            | `8883`                                                            | Broker TCP port. Use `8883` for TLS and `1883` for plain MQTT.                                                                                      |
| `SL_MATTER_MQTT_CLIENT_ID`              | `"matter-mqtt-client"`                                            | MQTT client ID. Must be unique on the broker.                                                                                                       |
| `SL_MATTER_MQTT_CLIENT_PORT`            | `5003`                                                            | Local source port.                                                                                                                                  |
| `SL_MATTER_MQTT_TLS_ENABLED`            | `1`                                                               | `1` enables TLS. `0` connects without TLS.                                                                                                          |
| `SL_MATTER_MQTT_TLS_HOSTNAME`           | `"example.com"`                                                   | Hostname for TLS SNI and certificate check (CN/SAN). Must match the broker certificate, or TLS fails. Defaults to `SL_MATTER_MQTT_BROKER_ENDPOINT`. |
| `SL_MATTER_MQTT_TLS_CA_CERTIFICATE`     | `"-----BEGIN CERTIFICATE-----\n...\n-----END CERTIFICATE-----\n"` | PEM of the CA that signed the broker certificate. Empty (`""`) skips server verification.                                                           |
| `SL_MATTER_MQTT_TLS_CLIENT_CERTIFICATE` | `""`                                                              | Client certificate in PEM format. Used for mutual TLS only when the client key is also set.                                                         |
| `SL_MATTER_MQTT_TLS_CLIENT_KEY`         | `""`                                                              | Client private key in PEM format. Used for mutual TLS only when the client certificate is also set.                                                 |
| `SL_MATTER_MQTT_CLIENT_USERNAME`        | `""`                                                              | Broker username. Empty (`""`) skips the username.                                                                                                   |
| `SL_MATTER_MQTT_CLIENT_PASSWORD`        | `""`                                                              | Broker password. Empty (`""`) skips the password.                                                                                                   |
| `SL_MATTER_MQTT_RECONNECT_INTERVAL_MS`  | `5000`                                                            | Base backoff interval in milliseconds, used when Connect fails while Wi-Fi is up. Delay = `interval * (1 << retryCount)`.                           |
| `SL_MATTER_MQTT_RECONNECT_MAX_BACKOFF`  | `5`                                                               | Maximum backoff shift. Caps `retryCount` in `(1 << retryCount)`. Maximum delay = `interval * (1 << max)`, up to 32x the base interval by default.   |


For a LAN broker over IPv4, also set `CHIP_DEVICE_CONFIG_ENABLE_IPV4` to `1` in `config/sl_matter_wifi_config.h`.

TLS credential macros are PEM string literals with `\n` at the end of each line. In a header, a multi-line certificate is written as one string literal split across lines with a trailing `\`. Leave `""` to skip a credential.

[Back to Build, Flash, and Test](#build-flash-and-test)