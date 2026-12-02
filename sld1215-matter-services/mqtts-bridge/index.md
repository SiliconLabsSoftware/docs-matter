# MQTTS Bridge — SiWx917 Dual-Stack Thermostat

## Description

Build a SiWx917 BRD4338A Wi-Fi Thermostat app to evaluate the Matter MQTTS bridge:

- **Matter thermostat** — BLE commission, control over Wi-Fi
- **Dual stack** — Matter + MQTTS on host LwIP
- **MQTT bridge** — auto-connect after commission / Wi-Fi up; publish filtered attribute reports; inject thermostat commands from MQTT

The same dual-stack project also includes [HTTPS OTA](../https-ota/index.md). This guide covers the MQTTS bridge.

**Project name:** `matter_wifi_soc_thermostat_dual_stack_freertos`

This demo uses TLS 1.2 for MQTT authentication and FreeRTOS Heap3 for memory management. TLS 1.3 is supported for the HTTPS client, and is not used by the MQTTS client.

## Runtime flow (BaseApplication + Matter shell)

Service lifecycle is owned by `BaseApplication` (not a thermostat AppTask demo):

1. After commissioning completes, or on `kWiFiConnectivityChange` with `kConnectivity_Established` while provisioned, `BaseApplication::OnPlatformEvent` calls `MatterMqttClient::Init()`.
2. `MatterMqttClient` Start / Init / Connect chain: Connect runs from `OnInitDone`. On Connect success, the MQTT bridge inits and subscribes to command topics.
3. On `kWiFiConnectivityChange` with `kConnectivity_Lost`, `MatterMqttClient::Disconnect()` runs and the bridge shuts down.
4. If Connect fails while Wi-Fi is still up (broker down / unreachable), Connect retries with exponential backoff from `SL_MATTER_MQTT_RECONNECT_*`.
5. Filtered thermostat attribute writes publish MQTT reports. Inbound MQTT command topics inject Matter commands (e.g. `SetpointRaiseLower`).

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
- `slc/config/sl_matter_mqtt_config.h` (broker endpoint, port, client id, client port, TLS, TLS credentials, username, password, reconnect backoff)

### Connectivity / commissioning logs (`BaseApplication::OnPlatformEvent`)

Event types come from `third_party/matter_sdk/src/include/platform/CHIPDeviceEvent.h` (`DeviceEventType`). MQTT start/stop is registered via `PlatformMgr().AddEventHandler(OnPlatformEvent, 0)` in `BaseApplication`.

| Event (`DeviceEventType`) | Condition / payload | Demo log |
| ------------------------- | ------------------- | -------- |
| `kWiFiConnectivityChange` | `Result == kConnectivity_Established` and provisioned | `Matter MQTT: Wi-Fi connected, initializing client` |
| `kWiFiConnectivityChange` | `Result == kConnectivity_Lost` | `Matter MQTT: Wi-Fi lost, disconnecting client` |
| `kCommissioningComplete` | Commissioning finished | `Matter MQTT: Commissioning complete, initializing client` |

These prints mark when MQTT Init is kicked. Attribute reports and command injection are handled by `MatterMqttBridge` after Connect succeeds.

### Wi-Fi / IPv4 (`slc/config/sl_matter_wifi_config.h`)

| Symbol | Default (source) | Generated dual-stack example | Description |
| ------ | ---------------- | ---------------------------- | ----------- |
| `CHIP_DEVICE_CONFIG_ENABLE_IPV4` | `0` | `1` | Enable IPv4 on the TCP/IP stack. Dual-stack MQTT demos that use an IPv4 broker need this set to `1`. |

### MQTTS / bridge (`slc/config/sl_matter_mqtt_config.h`)

Set these in `sl_matter_mqtt_config.h`. `MatterMqttClient` includes that header. Values must match your LAN broker:

| Symbol | Default (source) | Description |
| ------ | ---------------- | ----------- |
| `SL_MATTER_MQTT_BROKER_ENDPOINT` | `""` | DNS name or IPv4 string for connect. Literals use `sl_net_inet_addr`; otherwise DNS resolve. Must be reachable from the board. |
| `SL_MATTER_MQTT_BROKER_PORT` | `8883` | Broker TCP port. Use `8883` for TLS, `1883` for plain MQTT. |
| `SL_MATTER_MQTT_CLIENT_ID` | `"matter-mqtt-client"` | MQTT client ID. |
| `SL_MATTER_MQTT_CLIENT_PORT` | `5003` | Local source port. |
| `SL_MATTER_MQTT_TLS_ENABLED` | `1` | `1` enables TLS. `0` connects without TLS. |
| `SL_MATTER_MQTT_TLS_HOSTNAME` | `SL_MATTER_MQTT_BROKER_ENDPOINT` | Hostname for TLS SNI / cert check (CN/SAN). Must match the broker cert or TLS fails. |
| `SL_MATTER_MQTT_TLS_CA_CERTIFICATE` | `""` | PEM of the CA that signed the broker cert. Empty skips server verification. |
| `SL_MATTER_MQTT_TLS_CLIENT_CERTIFICATE` | `""` | Client certificate PEM for mutual TLS. Used only when the client key is also set. |
| `SL_MATTER_MQTT_TLS_CLIENT_KEY` | `""` | Client private key PEM for mutual TLS. Used only when the client certificate is also set. |
| `SL_MATTER_MQTT_CLIENT_USERNAME` | `""` | Broker username. Empty skips a username. |
| `SL_MATTER_MQTT_CLIENT_PASSWORD` | `""` | Broker password. Empty skips a password. |
| `SL_MATTER_MQTT_RECONNECT_INTERVAL_MS` | `5000` | Base delay (ms) for exponential backoff when Connect fails while Wi-Fi is up. Delay = `interval * (1 << retryCount)`. |
| `SL_MATTER_MQTT_RECONNECT_MAX_BACKOFF` | `5` | Caps `retryCount` used in `(1 << retryCount)`. Max delay = `interval * (1 << max)` (default up to 32x base). |

Example filled values from a generated BRD4338A dual-stack project (replace with your LAN):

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

This build does not register a shell `demo mqtt` subscribe/publish path. After Connect, the bridge:

- Subscribes to `matter/v1/{nodeId}/ep/{endpoint}/cluster/+/cmd/+` per non-root endpoint
- Publishes attribute reports on filtered changes
- Dispatches inbound command topics into Matter invoke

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
| IPv4 | `CHIP_DEVICE_CONFIG_ENABLE_IPV4` | `0` | `1` when the broker uses IPv4 |

### MQTT — `slc/config/sl_matter_mqtt_config.h`

| Field | `#define` | Source default | Customer need to set |
| ----- | --------- | -------------- | -------------------- |
| Broker endpoint | `SL_MATTER_MQTT_BROKER_ENDPOINT` | `""` | MQTTS DNS name or IPv4 |
| Broker port | `SL_MATTER_MQTT_BROKER_PORT` | `8883` | `8883` for TLS, `1883` for plain MQTT |
| Client ID | `SL_MATTER_MQTT_CLIENT_ID` | `matter-mqtt-client` | Unique client ID |
| Client port | `SL_MATTER_MQTT_CLIENT_PORT` | `5003` | Local source port |
| TLS | `SL_MATTER_MQTT_TLS_ENABLED` | `1` | `0` to disable TLS |
| TLS hostname | `SL_MATTER_MQTT_TLS_HOSTNAME` | `SL_MATTER_MQTT_BROKER_ENDPOINT` | Must match the broker cert |
| User / pass | `SL_MATTER_MQTT_CLIENT_USERNAME` / `SL_MATTER_MQTT_CLIENT_PASSWORD` | `""` / `""` | Broker auth; leave empty if unused |
| CA | `SL_MATTER_MQTT_TLS_CA_CERTIFICATE` | `""` | PEM of the CA that signed the broker cert |
| Client cert/key | `SL_MATTER_MQTT_TLS_CLIENT_CERTIFICATE` / `SL_MATTER_MQTT_TLS_CLIENT_KEY` | `""` / `""` | PEM pair for mutual TLS; leave empty if unused |
| Reconnect base | `SL_MATTER_MQTT_RECONNECT_INTERVAL_MS` | `5000` | Base backoff interval (ms) |
| Reconnect cap | `SL_MATTER_MQTT_RECONNECT_MAX_BACKOFF` | `5` | Max backoff shift |

## Software and Hardware Requirements

- SiWx917 kit
- Wi-Fi AP
- Mosquitto (or other MQTT broker)
- `chip-tool` or other commissioning tool
- Serial terminal attached to the device console (Matter shell)

Steps to install Mosquitto on a Linux machine.

> **Note:** The broker must be on the **same LAN** as the board.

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

### Matter shell (UART) behaviour

Open a serial terminal to the device console. Matter shell is enabled for this dual-stack thermostat build (`matter_shell` / `ENABLE_CHIP_SHELL`).

From `MatterShell.cpp`:

- `chip::startShellTask()` creates a dedicated FreeRTOS/`osThread` task named `shell` (below-normal priority) that runs `chip::Shell::Engine::Root().RunMainLoop()`.
- Shell I/O is over UART. Device logs are typically on JLink RTT, so keep both open while testing.
- Built-in Silabs registrations from `MatterShell.cpp`:
  - `memory heap` — prints used / total heap and high watermark (`sl_memory_get_*`)
  - `silabs …` — dispatches to Silicon Labs CLI when `SL_CATALOG_CLI_PRESENT`
  - `watchdog starve` — only when watchdog test builds are enabled
- This build does not register `demo mqtt` shell commands. MQTT is automatic after connect.

Useful shell help:

```text
help
memory
memory heap
```

| Shell command | Behaviour |
| ------------- | --------- |
| `memory heap` | Immediate heap usage print on the shell streamer |

### MQTT bridge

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

On Connect success the bridge subscribes to command topics and starts publishing filtered attribute reports. Thermostat filters (endpoint `1`, cluster `0x201`):

| Direction | Path ids | Topic shape |
| --------- | -------- | ----------- |
| Attribute report | LocalTemperature `0`, OccupiedCoolingSetpoint `0x11`, OccupiedHeatingSetpoint `0x12`, SystemMode `0x1C` | `matter/v1/{nodeId}/ep/1/cluster/201/attr/{attrId}` |
| Command inject | SetpointRaiseLower `0` | `matter/v1/{nodeId}/ep/1/cluster/201/cmd/0` |

`{nodeId}` is uppercase hex without `0x` or leading zeros (fabric NodeId once known).

Attribute report payload:

```json
{"value":"2500"}
```

Command payload (strict JSON, no whitespace; string values only):

```json
{"args":{"mode":"1","amount":"10"}}
```

`mode` / `amount` map to Thermostat `SetpointRaiseLower` (`mode` enum decimal, `amount` int8). Empty args use `{}`.

#### Steps

1. Note the device NodeId after commissioning (chip-tool / fabric table / bridge subscribe log).
2. On the host, subscribe to attribute reports, for example:

```bash
mosquitto_sub -h <IP-or-hostname> -p 8883 --cafile ca.crt \
  -t 'matter/v1/+/ep/+/cluster/+/attr/+' -v
```

3. Change a filtered attribute with chip-tool (example cooling setpoint):

```bash
chip-tool thermostat write occupied-cooling-setpoint 2500 1 1
```

4. Expect a broker message on a topic like `matter/v1/<NODE>/ep/1/cluster/201/attr/11` with payload `{"value":"2500"}`.
5. Inject a thermostat command from the host:

```bash
mosquitto_pub -h <IP-or-hostname> -p 8883 --cafile ca.crt \
  -t 'matter/v1/<NODE>/ep/1/cluster/201/cmd/0' \
  -m '{"args":{"mode":"1","amount":"10"}}'
```

6. Confirm the device applies the command (setpoint change / device log) and that a follow-up attribute report may appear if the filtered attribute changes.

Optional: use `memory heap` on the UART shell before/after MQTT traffic to observe heap usage.

### Pass criteria

Same flash image:

- Matter commission and thermostat R/W work
- MQTT connects after commission / Wi-Fi up; filtered attribute writes appear on MQTT report topics; inbound command topics inject thermostat commands
- Broker-down Connect failures retry with configured backoff while Wi-Fi stays up; Wi-Fi loss disconnects MQTT
- UART Matter shell remains responsive (`memory heap`) while the bridge runs

Evaluation demo only.

## CHANGELOG

Changes reflected in this guide:

| Commit / area                    | Change                                                                                                                                                          |
| -------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| MQTT bridge + `MatterMqttClient` | Replaced AppTask `mqtt_example` / shell `demo mqtt` with BaseApplication-driven MQTT client + Matter MQTT bridge (attribute reports / command inject).          |
| MQTT reconnect                   | `SL_MATTER_MQTT_RECONNECT_INTERVAL_MS` / `SL_MATTER_MQTT_RECONNECT_MAX_BACKOFF` exponential backoff while Wi-Fi is up.                                          |
| Wi-Fi IPv4                       | Dual-stack generated project enables `CHIP_DEVICE_CONFIG_ENABLE_IPV4`.                                                                                          |
| Matter shell                     | Documented `MatterShell.cpp` task / `memory heap` / UART behaviour. This build does not register `demo mqtt`.                                                   |
| `997c85ff362` (#1165)            | Earlier Matter service demos moved from `BaseApplication` to thermostat `AppTask` (superseded by bridge lifecycle above).                                       |
| `5326af6972d` (#1221)            | MQTT Start/Init/Connect and disconnect-on-Wi-Fi-loss behaviour (now in `MatterMqttClient` / `BaseApplication`).                                                 |
| `8b4fdab490` (#1239)             | MQTT DNS: endpoint + TLS hostname model.                                                                                                                        |
| `9ecd72f5` (#1070)               | SiWx917 Matter platform switches FreeRTOS heap from Heap4 to Heap3 (`freertos_heap_3`).                                                                         |
