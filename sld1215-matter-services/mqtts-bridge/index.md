# MQTTS Bridge — SiWx917 Dual-Stack Thermostat

## Prerequisite

Create the SiWx917 BRD4338A dual-stack thermostat project (`matter_wifi_soc_thermostat_dual_stack_freertos`) before changing these settings. Follow [Matter Services](../index.md).

## Description

MQTT is a lightweight messaging protocol widely used by IoT devices. Devices and applications do not talk to each other directly. They publish messages to a central MQTT broker, and the broker delivers them to anyone subscribed. The MQTTS bridge connects the thermostat to an MQTT broker over a secure TLS connection (the "S" in MQTTS). Once connected, the thermostat reports its changes to the broker, and you can control it by sending commands to the broker, without a Matter controller.

The MQTTS bridge does the following:

- **MQTT bridge** — auto-connect after commission and after disconnection; publish filtered attribute reports; inject filtered thermostat commands from MQTT

The MQTTS client uses TLS 1.2 and FreeRTOS Heap3. Configure [HTTPS OTA](../https-ota/index.md) before building.

## Software and Hardware Requirements

- SiWx917 kit
- Wi-Fi access point
- Mosquitto (or other MQTT broker) on the same LAN as the board
- `chip-tool` or another commissioning tool

## Build Configuration

Set up Wi-Fi and the broker details below before you [build and flash](../index.md#build-and-flash). Configure them for your LAN broker, then continue to [How to Test](#how-to-test).

### Wi-Fi / IPv4 (`slc/config/sl_matter_wifi_config.h`)


| Symbol                           | Default (source) | Set to                        | Description                                                                                               |
| -------------------------------- | ---------------- | ----------------------------- | --------------------------------------------------------------------------------------------------------- |
| `CHIP_DEVICE_CONFIG_ENABLE_IPV4` | `0`              | `1` when the broker uses IPv4 | Enable IPv4 on the TCP/IP stack. The generated BRD4338A dual-stack project under `out/` sets this to `1`. |




### Broker details: header or provisioning

The bridge needs the broker address, credentials, and certificates. The `SL_MATTER_ENABLE_MQTT_BRIDGE_DEFAULT_VALUES` setting in `slc/config/sl_matter_mqtt_config.h` decides where they come from:


| Value         | Where the broker details come from                                                                                                                                                                              | Use it when                                                                                                        |
| ------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| `0` (default) | Persistent storage on the device only. The values in the header are ignored, so you must [provision them](#option-2-provision-the-values-on-the-device-production) before the bridge can connect.               | **Use for production.** You want to change the broker without rebuilding, or keep credentials out of the firmware. |
| `1`           | The values in the header are compiled in ([Option 1](#option-1-set-the-values-in-the-header-development)). Storage is still checked first, and a header value is used only if that setting was not provisioned. | **Use for development.** You want a fixed build that works on any board without provisioning.                      |




### Option 1: Set the values in the header (development)

Use this option for development. 

Set `SL_MATTER_ENABLE_MQTT_BRIDGE_DEFAULT_VALUES` to `1`, then set the following in `slc/config/sl_matter_mqtt_config.h`. `MatterMqttClient` includes that header. Values must match your LAN broker. Every symbol below except `SL_MATTER_MQTT_RECONNECT_*` is applied only when the flag is `1`.


| Symbol                                  | Default (source)                 | Set to                                    | Description                                                                                                                    |
| --------------------------------------- | -------------------------------- | ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| `SL_MATTER_MQTT_BROKER_ENDPOINT`        | `""`                             | MQTTS DNS name or IPv4                    | DNS name or IPv4 string for connect. Literals use `sl_net_inet_addr`; otherwise DNS resolve. Must be reachable from the board. |
| `SL_MATTER_MQTT_BROKER_PORT`            | `8883`                           | `8883` for TLS, `1883` for plain MQTT     | Broker TCP port.                                                                                                               |
| `SL_MATTER_MQTT_CLIENT_ID`              | `"matter-mqtt-client"`           | Unique client ID                          | MQTT client ID.                                                                                                                |
| `SL_MATTER_MQTT_CLIENT_PORT`            | `5003`                           | Local source port                         | Local source port.                                                                                                             |
| `SL_MATTER_MQTT_TLS_ENABLED`            | `1`                              | `0` to disable TLS                        | `1` enables TLS. `0` connects without TLS.                                                                                     |
| `SL_MATTER_MQTT_TLS_HOSTNAME`           | `SL_MATTER_MQTT_BROKER_ENDPOINT` | Must match the broker cert                | Hostname for TLS SNI / cert check (CN/SAN). Must match the broker cert or TLS fails.                                           |
| `SL_MATTER_MQTT_TLS_CA_CERTIFICATE`     | `""`                             | PEM of the CA that signed the broker cert | Empty skips server verification.                                                                                               |
| `SL_MATTER_MQTT_TLS_CLIENT_CERTIFICATE` | `""`                             | Client certificate PEM, or empty          | Used for mutual TLS only when the client key is also set.                                                                      |
| `SL_MATTER_MQTT_TLS_CLIENT_KEY`         | `""`                             | Client private key PEM, or empty          | Used for mutual TLS only when the client certificate is also set.                                                              |
| `SL_MATTER_MQTT_CLIENT_USERNAME`        | `""`                             | Broker username, or empty                 | Empty skips a username.                                                                                                        |
| `SL_MATTER_MQTT_CLIENT_PASSWORD`        | `""`                             | Broker password, or empty                 | Empty skips a password.                                                                                                        |
| `SL_MATTER_MQTT_RECONNECT_INTERVAL_MS`  | `5000`                           | Base backoff interval (ms)                | Base delay when Connect fails while Wi-Fi is up. Delay = `interval * (1 << retryCount)`.                                       |
| `SL_MATTER_MQTT_RECONNECT_MAX_BACKOFF`  | `5`                              | Max backoff shift                         | Caps `retryCount` used in `(1 << retryCount)`. Max delay = `interval * (1 << max)` (default up to 32x base).                   |


Example filled values (replace with your LAN):

```c
#define CHIP_DEVICE_CONFIG_ENABLE_IPV4 1

#define SL_MATTER_ENABLE_MQTT_BRIDGE_DEFAULT_VALUES 1
#define SL_MATTER_MQTT_BROKER_ENDPOINT "192.168.50.145"
#define SL_MATTER_MQTT_BROKER_PORT 8883
#define SL_MATTER_MQTT_TLS_ENABLED 1
#define SL_MATTER_MQTT_TLS_HOSTNAME "example.com"
#define SL_MATTER_MQTT_TLS_CA_CERTIFICATE \
    "-----BEGIN CERTIFICATE-----\n" \
    "...\n" \
    "-----END CERTIFICATE-----\n"
#define SL_MATTER_MQTT_TLS_CLIENT_KEY ""
#define SL_MATTER_MQTT_TLS_CLIENT_CERTIFICATE ""
#define SL_MATTER_MQTT_CLIENT_ID "matter-mqtt-client"
#define SL_MATTER_MQTT_CLIENT_PORT 5003
#define SL_MATTER_MQTT_CLIENT_USERNAME ""
#define SL_MATTER_MQTT_CLIENT_PASSWORD ""
#define SL_MATTER_MQTT_RECONNECT_INTERVAL_MS 5000
#define SL_MATTER_MQTT_RECONNECT_MAX_BACKOFF 5
```

TLS credential macros are PEM string literals with `\n` at the end of each line. Leave `""` to skip a credential.

### Option 2: Provision the values on the device (production)

Use this option for production.

Leave `SL_MATTER_ENABLE_MQTT_BRIDGE_DEFAULT_VALUES` at `0`. Write the broker details to the device with `provision.py`. The bridge reads them from persistent storage when it starts. For the tool itself, see [Matter Provisioning](/matter/{build-docspace-version}/matter-provisioning/).

Run the commands from the `provision` folder of the Matter extension. `provision.py` needs Simplicity Commander and SEGGER J-Link, as described in Matter Provisioning. Because `provision.py` loads the Generator Firmware (`si917_core.rps`) onto the board, flash your application image after provisioning, or pass it with `-pf`.


| Parameter               | Short | Replaces header symbol                  | Description                                                   |
| ----------------------- | ----- | --------------------------------------- | ------------------------------------------------------------- |
| `--mqtt_server_address` | `-ma` | `SL_MATTER_MQTT_BROKER_ENDPOINT`        | DNS name or IPv4 of the broker (up to 128 characters).        |
| `--mqtt_server_port`    | `-mo` | `SL_MATTER_MQTT_BROKER_PORT`            | Broker port, for example `8883`.                              |
| `--mqtt_client_id`      | `-mi` | `SL_MATTER_MQTT_CLIENT_ID`              | MQTT client ID.                                               |
| `--mqtt_username`       | `-mu` | `SL_MATTER_MQTT_CLIENT_USERNAME`        | Broker username. Optional.                                    |
| `--mqtt_password`       | `-mw` | `SL_MATTER_MQTT_CLIENT_PASSWORD`        | Broker password. Optional.                                    |
| `--mqtt_root_ca`        | `-mr` | `SL_MATTER_MQTT_TLS_CA_CERTIFICATE`     | Path to the CA certificate file that signed the broker cert.  |
| `--mqtt_client_cert`    | `-mc` | `SL_MATTER_MQTT_TLS_CLIENT_CERTIFICATE` | Path to the client certificate file, for mutual TLS.          |
| `--mqtt_client_key`     | `-mk` | `SL_MATTER_MQTT_TLS_CLIENT_KEY`         | Path to the client private key file, for mutual TLS.          |
| `--mqtt_tls_enabled`    | `-mt` | `SL_MATTER_MQTT_TLS_ENABLED`            | MQTT TLS on or off. TLS is on unless you provision otherwise. |


`SL_MATTER_MQTT_CLIENT_PORT` and `SL_MATTER_MQTT_TLS_HOSTNAME` cannot be provisioned, and `SL_MATTER_MQTT_RECONNECT_*` always comes from the header. If the TLS hostname is left empty, the bridge uses the server address, so the provisioned address must match the broker certificate.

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
2. Read the values back to check them:
  ```bash
   python3 ./provision.py read \
     mqtt_server_address,mqtt_server_port,mqtt_client_id,mqtt_username,mqtt_password \
     --buffer_size 1024 \
     --params ./mqtt-parameters.yaml \
     --device si917 \
     -gf ./images/si917_core.rps
  ```
3. Write the CA certificate. Certificates are larger, so use a bigger buffer:
  ```bash
   python3 ./provision.py write \
     --mqtt_root_ca ./certs/ca.crt \
     --buffer_size 2048 \
     --params ./mqtt-parameters.yaml \
     --device si917 \
     -gf ./images/si917_core.rps
  ```
4. Read the CA certificate back. The tool saves it to the path you give, so compare that file with `./certs/ca.crt`:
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

> **Note:** `--buffer_size` has a hard limit of 4096 bytes, so a single provisioning command cannot carry more than that. When you provision certificates, it is recommended to provision them one by one (the CA certificate, then the client certificate, then the client key), each in its own command, instead of combining them in one command with the other values.

## Runtime flow

Service lifecycle is owned by `BaseApplication` (not a thermostat AppTask demo):

1. After commissioning completes, or on `kWiFiConnectivityChange` with `kConnectivity_Established` while provisioned, `BaseApplication::OnPlatformEvent` calls `MatterMqttClient::Init()`.
2. `MatterMqttClient` Start / Init / Connect chain: Connect runs from `OnInitDone`. On Connect success, the MQTT bridge inits and subscribes to one wildcard command topic.
3. On `kWiFiConnectivityChange` with `kConnectivity_Lost`, `MatterMqttClient::Disconnect()` runs and the bridge shuts down.
4. If the connection fails while Wi-Fi remains available, the client retries using the configured backoff settings.
5. Filtered thermostat attribute writes publish MQTT reports. Inbound commands on the wildcard topic are checked for a valid topic format and filtered before they inject Matter commands (for example `SetpointRaiseLower`).

Event types come from `third_party/matter_sdk/src/include/platform/CHIPDeviceEvent.h` (`DeviceEventType`). MQTT start/stop is registered via `PlatformMgr().AddEventHandler(OnPlatformEvent, 0)` in `BaseApplication`.


| Event (`DeviceEventType`) | Condition / payload                                   | Demo log                                                   |
| ------------------------- | ----------------------------------------------------- | ---------------------------------------------------------- |
| `kWiFiConnectivityChange` | `Result == kConnectivity_Established` and provisioned | `Matter MQTT: Wi-Fi connected, initializing client`        |
| `kWiFiConnectivityChange` | `Result == kConnectivity_Lost`                        | `Matter MQTT: Wi-Fi lost, disconnecting client`            |
| `kCommissioningComplete`  | Commissioning finished                                | `Matter MQTT: Commissioning complete, initializing client` |


These prints mark when MQTT Init is kicked. Attribute reports and command injection are handled by `MatterMqttBridge` after Connect succeeds.

After Connect, the bridge opens one command subscription:

- Subscription topic: `matter/v1/{nodeId}/ep/+/cluster/+/cmd/+`. Each `+` matches one topic level (endpoint, cluster, or command).
- Root endpoint `0` is rejected by `IsEndpointAllowed`. Any other endpoint must be configured and enabled, and the cluster command must pass the filter, before invoke.
- Filtered inbound commands dispatch into Matter invoke.

Publish a command on a concrete topic. The thermostat filter below is what the wildcard matches for `SetpointRaiseLower`.

Thermostat filters (endpoint `1`, cluster `0x201`):


| Direction        | Path ids                                                                                                | Topic shape                                         |
| ---------------- | ------------------------------------------------------------------------------------------------------- | --------------------------------------------------- |
| Attribute report | LocalTemperature `0`, OccupiedCoolingSetpoint `0x11`, OccupiedHeatingSetpoint `0x12`, SystemMode `0x1C` | `matter/v1/{nodeId}/ep/1/cluster/201/attr/{attrId}` |
| Command inject   | SetpointRaiseLower `0`                                                                                  | `matter/v1/{nodeId}/ep/1/cluster/201/cmd/0`         |


Every id in a topic is uppercase hex with no `0x` prefix and no leading zeros. `{attrId}` is `0`, `11`, `12`, or `1C`. A fabric NodeId of `0x000000000000002A` is topic node `2A`. Cluster `0x0201` is topic segment `201`.

Attribute report payload:

```json
{"value":"2500"}
```

Command payload (strict JSON, no whitespace; string values only):

```json
{"args":{"mode":"2","amount":"1"}}
```

`mode` / `amount` map to Thermostat `SetpointRaiseLower` (`mode` enum decimal, `amount` int8). Empty args use `{}`.

## How to Test



### 1. Commission and check the thermostat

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



### 2. Bridge logs

After Connect, the console shows bridge init, the fabric NodeId, and the one wildcard command subscription. A later attribute report uses that same node id on the wire (`2A`).

```text
[0000:00:10.308][info][SVR] [MQTT-BRIDGE] Init (mqtt connected=1)
[0000:00:10.308][info][SVR] [MQTT-BRIDGE] MQTT device id ready: 0x000000000000002A
[0000:00:10.309][info][SVR] [MQTT-BRIDGE] subscribed command subscription nodeId=0x000000000000002A topic=matter/v1/2A/ep/+/cluster/+/cmd/+
...
[0000:01:04.314][info][SVR] [MQTT-BRIDGE] attribute publish #1 topic=matter/v1/2A/ep/1/cluster/201/attr/0 payload={"value":"2400"}
```



### 3. Publish SetpointRaiseLower

Publish the concrete command topic. NodeId `0x000000000000002A` is topic node `2A`.

```bash
mosquitto_pub -h example.com -p 8883 --cafile ./certs/ca.crt -i external_publisher -q 0 \
  -t "matter/v1/2A/ep/1/cluster/201/cmd/0" \
  -m '{"args":{"mode":"2","amount":"1"}}'
```



### 4. Verify the command with chip-tool

`mode` `2` is Both and `amount` `1` is `+0.1°C`. Setpoint attributes are in `0.01°C`, so the occupied cooling setpoint written as `2500` becomes `2510`.

```bash
chip-tool thermostat read occupied-cooling-setpoint 1 1
# Expect "2510" value as output in chip-tool log
```

