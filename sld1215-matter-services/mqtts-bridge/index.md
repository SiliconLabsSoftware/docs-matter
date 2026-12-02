# MQTTS Bridge — SiWx917 Dual-Stack Thermostat

## Description

Build a SiWx917 BRD4338A Wi-Fi Thermostat app to evaluate the Matter MQTTS bridge:

- **Matter thermostat** — BLE commission, control over Wi-Fi
- **Dual stack** — Matter + MQTTS on host LwIP
- **MQTT bridge** — auto-connect after commission / Wi-Fi up; publish filtered attribute reports; inject thermostat commands from MQTT

**Project name:** `matter_wifi_soc_thermostat_dual_stack_freertos`

This demo uses TLS 1.2 for MQTT authentication and FreeRTOS Heap3 for memory management. TLS 1.3 is not used by the MQTTS client.

The same image also needs [HTTPS OTA](../https-ota/index.md) configured before a successful build. This guide covers the MQTTS bridge.

## Software and Hardware Requirements

- SiWx917 kit
- Wi-Fi AP
- Mosquitto (or other MQTT broker) on the same LAN as the board
- `chip-tool` or other commissioning tool
- Serial terminal attached to the device console (Matter shell)

## Create and configure

1. Create the Studio project as described in [Creating Thermostat Demo in Studio](../index.md#creating-thermostat-demo-in-studio).
2. Edit the headers below **before** you build and flash. Point them at your LAN broker.
3. Configure [HTTPS OTA](../https-ota/index.md) as well. A successful build needs both services configured.
4. [Build and flash](../index.md#build-and-flash), then continue at [How to Test](#how-to-test).

### Wi-Fi / IPv4 (`slc/config/sl_matter_wifi_config.h`)

| Symbol | Default (source) | Set to | Description |
| ------ | ---------------- | ------ | ----------- |
| `CHIP_DEVICE_CONFIG_ENABLE_IPV4` | `0` | `1` when the broker uses IPv4 | Enable IPv4 on the TCP/IP stack. The generated BRD4338A dual-stack project under `out/` sets this to `1`. |

### MQTTS / bridge (`slc/config/sl_matter_mqtt_config.h`)

Set these in `sl_matter_mqtt_config.h`. `MatterMqttClient` includes that header. Values must match your LAN broker.

| Symbol | Default (source) | Set to | Description |
| ------ | ---------------- | ------ | ----------- |
| `SL_MATTER_MQTT_BROKER_ENDPOINT` | `""` | MQTTS DNS name or IPv4 | DNS name or IPv4 string for connect. Literals use `sl_net_inet_addr`; otherwise DNS resolve. Must be reachable from the board. |
| `SL_MATTER_MQTT_BROKER_PORT` | `8883` | `8883` for TLS, `1883` for plain MQTT | Broker TCP port. |
| `SL_MATTER_MQTT_CLIENT_ID` | `"matter-mqtt-client"` | Unique client ID | MQTT client ID. |
| `SL_MATTER_MQTT_CLIENT_PORT` | `5003` | Local source port | Local source port. |
| `SL_MATTER_MQTT_TLS_ENABLED` | `1` | `0` to disable TLS | `1` enables TLS. `0` connects without TLS. |
| `SL_MATTER_MQTT_TLS_HOSTNAME` | `SL_MATTER_MQTT_BROKER_ENDPOINT` | Must match the broker cert | Hostname for TLS SNI / cert check (CN/SAN). Must match the broker cert or TLS fails. |
| `SL_MATTER_MQTT_TLS_CA_CERTIFICATE` | `""` | PEM of the CA that signed the broker cert | Empty skips server verification. |
| `SL_MATTER_MQTT_TLS_CLIENT_CERTIFICATE` | `""` | Client certificate PEM, or empty | Used for mutual TLS only when the client key is also set. |
| `SL_MATTER_MQTT_TLS_CLIENT_KEY` | `""` | Client private key PEM, or empty | Used for mutual TLS only when the client certificate is also set. |
| `SL_MATTER_MQTT_CLIENT_USERNAME` | `""` | Broker username, or empty | Empty skips a username. |
| `SL_MATTER_MQTT_CLIENT_PASSWORD` | `""` | Broker password, or empty | Empty skips a password. |
| `SL_MATTER_MQTT_RECONNECT_INTERVAL_MS` | `5000` | Base backoff interval (ms) | Base delay when Connect fails while Wi-Fi is up. Delay = `interval * (1 << retryCount)`. |
| `SL_MATTER_MQTT_RECONNECT_MAX_BACKOFF` | `5` | Max backoff shift | Caps `retryCount` used in `(1 << retryCount)`. Max delay = `interval * (1 << max)` (default up to 32x base). |

Example filled values (replace with your LAN):

```c
#define CHIP_DEVICE_CONFIG_ENABLE_IPV4 1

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

## Runtime flow

Service lifecycle is owned by `BaseApplication` (not a thermostat AppTask demo):

1. After commissioning completes, or on `kWiFiConnectivityChange` with `kConnectivity_Established` while provisioned, `BaseApplication::OnPlatformEvent` calls `MatterMqttClient::Init()`.
2. `MatterMqttClient` Start / Init / Connect chain: Connect runs from `OnInitDone`. On Connect success, the MQTT bridge inits and subscribes to command topics.
3. On `kWiFiConnectivityChange` with `kConnectivity_Lost`, `MatterMqttClient::Disconnect()` runs and the bridge shuts down.
4. If Connect fails while Wi-Fi is still up (broker down / unreachable), Connect retries with exponential backoff from `SL_MATTER_MQTT_RECONNECT_*`.
5. Filtered thermostat attribute writes publish MQTT reports. Inbound MQTT command topics inject Matter commands (for example `SetpointRaiseLower`).

Event types come from `third_party/matter_sdk/src/include/platform/CHIPDeviceEvent.h` (`DeviceEventType`). MQTT start/stop is registered via `PlatformMgr().AddEventHandler(OnPlatformEvent, 0)` in `BaseApplication`.

| Event (`DeviceEventType`) | Condition / payload | Demo log |
| -------------------------- | ------------------- | -------- |
| `kWiFiConnectivityChange` | `Result == kConnectivity_Established` and provisioned | `Matter MQTT: Wi-Fi connected, initializing client` |
| `kWiFiConnectivityChange` | `Result == kConnectivity_Lost` | `Matter MQTT: Wi-Fi lost, disconnecting client` |
| `kCommissioningComplete` | Commissioning finished | `Matter MQTT: Commissioning complete, initializing client` |

These prints mark when MQTT Init is kicked. Attribute reports and command injection are handled by `MatterMqttBridge` after Connect succeeds.

After Connect, the bridge:

- Subscribes to `matter/v1/{nodeId}/ep/{endpoint}/cluster/+/cmd/+` per non-root endpoint
- Publishes attribute reports on filtered changes
- Dispatches inbound command topics into Matter invoke

Thermostat filters (endpoint `1`, cluster `0x201`):

| Direction | Path ids | Topic shape |
| --------- | -------- | ----------- |
| Attribute report | LocalTemperature `0`, OccupiedCoolingSetpoint `0x11`, OccupiedHeatingSetpoint `0x12`, SystemMode `0x1C` | `matter/v1/{nodeId}/ep/1/cluster/201/attr/{attrId}` |
| Command inject | SetpointRaiseLower `0` | `matter/v1/{nodeId}/ep/1/cluster/201/cmd/0` |

`{nodeId}` is uppercase hex without `0x` or leading zeros (fabric NodeId once known). In the logs below, `0x000000000000002A` is topic node `2A`.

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

Open a serial terminal to the device console before you commission. Matter shell is enabled for this dual-stack thermostat build (`matter_shell` / `ENABLE_CHIP_SHELL`).

From `MatterShell.cpp`:

- `chip::startShellTask()` creates a dedicated FreeRTOS/`osThread` task named `shell` (below-normal priority) that runs `chip::Shell::Engine::Root().RunMainLoop()`.
- Shell I/O is over UART. Device logs are typically on JLink RTT, so keep both open while testing.
- Built-in Silabs registrations from `MatterShell.cpp`:
  - `memory heap` — prints used / total heap and high watermark (`sl_memory_get_*`)
  - `silabs …` — dispatches to Silicon Labs CLI when `SL_CATALOG_CLI_PRESENT`
  - `watchdog starve` — only when watchdog test builds are enabled

MQTT starts on its own after connect. This build does not register a `demo mqtt` shell command.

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

### 2. Confirm the bridge connects

After commissioning and Wi-Fi is up, wait for connectivity-driven start. Expect logs similar to:

```text
Matter MQTT: Commissioning complete, initializing client
MatterMqttClient: starting service
MatterMqttClient: initializing client
MatterMqttClient: connecting to <broker-endpoint>:<port>
```

On Connect failure with Wi-Fi still up:

```text
Next MQTT broker reconnect in 5000 ms
```

Backoff grows until `SL_MATTER_MQTT_RECONNECT_MAX_BACKOFF`.

On Connect success the bridge inits, records the NodeId, and subscribes to command topics. Expect logs similar to:

```text
[0000:00:10.308][info][SVR] [MQTT-BRIDGE] Init (mqtt connected=1)
[0000:00:10.308][info][SVR] [MQTT-BRIDGE] MQTT device id ready: 0x000000000000002A
[0000:00:10.309][info][SVR] [MQTT-BRIDGE] subscribed command subscription nodeId=0x000000000000002A ep=1 topic=matter/v1/2A/ep/1/cluster/+/cmd/+
```

Use that NodeId (`2A` here) in the topics below.

### 3. Watch an attribute report

On the host, subscribe to attribute reports:

```bash
mosquitto_sub -h <IP-or-hostname> -p <port> --cafile /path/to/ca.crt \
  -t 'matter/v1/+/ep/+/cluster/+/attr/+' -v
```

Change a filtered attribute with chip-tool (cooling setpoint):

```bash
chip-tool thermostat write occupied-cooling-setpoint 2500 1 1
```

Expect a broker message on `matter/v1/2A/ep/1/cluster/201/attr/11` with payload `{"value":"2500"}`.

### 4. Inject a thermostat command

Publish `SetpointRaiseLower` from the host:

```bash
mosquitto_pub -h <hostname of mqtt broker> -p <port> --cafile /path/to/ca.crt -i external_publisher -q 0 \
  -t "matter/v1/2A/ep/1/cluster/201/cmd/0" \
  -m '{"args":{"mode":"2","amount":"1"}}'
```

Confirm the device applies the command. A follow-up attribute report is logged on the device, for example:

```text
[0000:01:04.314][info][SVR] [MQTT-BRIDGE] attribute publish #1 topic=matter/v1/2A/ep/1/cluster/201/attr/0 payload={"value":"2400"}
```
