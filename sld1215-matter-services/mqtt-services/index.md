# MQTT Services

## Overview

MQTT is a lightweight publish/subscribe messaging protocol widely used in IoT. Devices and applications do not communicate directly. Each connects to a central MQTT broker, and the broker delivers published messages to every subscribed client.

MQTT Services connects a Matter device to an MQTT broker over a secure TLS connection (the "S" in MQTTS). It acts as a translation layer between the MQTT layer and the Matter layer:

| Direction        | MQTT layer                                              | Matter layer                                                           |
| ---------------- | ------------------------------------------------------- | ---------------------------------------------------------------------- |
| Device to broker | MQTT message published to an attribute topic            | Change to an allowed attribute in the Matter data model                |
| Broker to device | MQTT message received on a command topic                | Matter cluster command invoked on the device                           |

Matter attribute changes are translated into MQTT messages, and MQTT messages are translated into Matter commands. MQTT clients can therefore monitor and control the device without a Matter controller such as `chip-tool`. Matter controllers continue to work in parallel.

MQTT Services uses TLS 1.2 and FreeRTOS Heap3. For this reference application, configure MQTT Services alone, or MQTT Services together with [HTTPS OTA](../https-ota/index.md). See [Supported configurations](../index.md#supported-configurations).

## Features

- **Attribute Reporting** — Publishes an MQTT message to the broker whenever an allowed attribute changes.
- **Command Injection** — Translates MQTT messages received from the broker into Matter cluster commands and invokes them on the device.
- **TLS Transport Security** — Encrypts the broker connection with TLS 1.2. Optional server certificate verification through a CA certificate.
- **Client Authentication** — Supports MQTT username and password authentication, and mutual TLS with a client certificate and private key for brokers that require them.
- **Allow-List Filtering** — Accepts only the attributes and commands on the product allow-list. Messages for any other endpoint, cluster, attribute, or command are ignored.
- **Flexible Configuration Source** — Broker settings are set in Simplicity Studio or compiled into the firmware for development.

## Security

MQTT command injection is not authorized by the Matter fabric Access Control cluster. Protect the control path with:

- TLS to the broker, with a CA that verifies the broker certificate in production
- Broker access control limited to this device's `matterv1/{nodeId}/...` topics
- The product allow-list on the device

Leaving `SL_MATTER_MQTT_TLS_CA_CERTIFICATE` empty skips server certificate verification. Use that only for development.

## Supported Hardware and Software

- **Board and Reference application** — See [Matter Services - Prerequisites](../index.md#prerequisites)
- **Network** — Wi-Fi access point with an MQTT broker, such as Mosquitto, on the same LAN as the board
- **Tools** — `chip-tool` or another commissioning tool, and an MQTT client such as `mosquitto_pub` / `mosquitto_sub`

## Documentation

1. [Build and Configuration](./build-and-configuration.md) — Broker details, TLS settings, and provisioning.
2. [Testing](./testing.md) — Commissioning, attribute reports, command injection, and verification with `chip-tool`.

Before configuring MQTT Services, create the project by following the [Matter Services](../index.md) build guide.

## Runtime Flow

The service lifecycle is owned by `BaseApplication`, not by an application task.

1. After commissioning completes, or on `kWiFiConnectivityChange` with `kConnectivity_Established` while provisioned, `BaseApplication::OnPlatformEvent` calls `MatterMqttClient::Init()`.
2. The `MatterMqttClient` Init and Connect sequence runs Connect from `OnInitDone`. On Connect success, the MQTT layer initializes and subscribes to one wildcard command topic.
3. On `kWiFiConnectivityChange` with `kConnectivity_Lost`, `MatterMqttClient::Disconnect()` runs and the MQTT layer shuts down.
4. If the initial connection fails, or the connection to the broker drops (connection timeout), the MQTT layer shuts down and the client schedules a reconnect with exponential backoff, using the configured reconnect settings. Reconnect attempts are skipped while Wi-Fi is down. Refer to the description of [SL_MATTER_MQTT_RECONNECT_INTERVAL_MS and SL_MATTER_MQTT_RECONNECT_MAX_BACKOFF](./build-and-configuration.md#configure-manually)
5. Writes to allowed attributes publish MQTT reports. Inbound commands on the wildcard topic are checked for a valid topic format and filtered before they are injected as Matter commands.

Event types are defined in `third_party/matter_sdk/src/include/platform/CHIPDeviceEvent.h` (`DeviceEventType`). MQTT start and stop are registered through `PlatformMgr().AddEventHandler(OnPlatformEvent, 0)` in `BaseApplication`.

| Event (`DeviceEventType`) | Condition / payload                                   | Demo log                                                   |
| ------------------------- | ----------------------------------------------------- | ---------------------------------------------------------- |
| `kWiFiConnectivityChange` | `Result == kConnectivity_Established` and provisioned | `Matter MQTT: Wi-Fi connected, initializing client`        |
| `kWiFiConnectivityChange` | `Result == kConnectivity_Lost`                        | `Matter MQTT: Wi-Fi lost, disconnecting client`            |
| `kCommissioningComplete`  | Commissioning finished                                | `Matter MQTT: Commissioning complete, initializing client` |

These log lines mark when MQTT initialization starts. Attribute reports and command injection are handled by `MatterMqttBridge` after Connect succeeds.

Example log output after Connect succeeds, showing MQTT initialization, the fabric NodeId, the command subscription, and an attribute report:

```text
[0000:00:10.308][info][SVR] [MQTT-BRIDGE] Init (mqtt connected=1)
[0000:00:10.308][info][SVR] [MQTT-BRIDGE] MQTT device id ready: 0x000000000000002A
[0000:00:10.309][info][SVR] [MQTT-BRIDGE] subscribed command subscription nodeId=0x000000000000002A topic=matterv1/2A/+/+/cmd/+
...
[0000:01:04.314][info][SVR] [MQTT-BRIDGE] attribute publish #1 topic=matterv1/2A/1/201/attr/0 payload={"value":"2400"}
```

## Topics and Payloads

The v1 cloud contract uses uppercase hexadecimal endpoint, cluster, attribute, and command IDs. IDs have no `0x` prefix and no leading zeros. For example, fabric NodeId `0x000000000000002A` is topic node `2A`, and thermostat cluster `0x0201` is topic segment `201`.

After Connect, the service opens one command subscription:

- **Subscription topic** — `matterv1/{nodeId}/+/+/cmd/+`. The three `+` wildcards match the endpoint, cluster, and command ID levels.
- **Endpoint filtering** — Root endpoint `0` is rejected by `IsEndpointAllowed`. Any other endpoint must be configured and enabled, and the cluster command must pass the filter, before it is invoked.
- **Command dispatch** — Filtered inbound commands are dispatched into Matter invoke.

Topic formats:

| Direction        | Topic                                                                  |
| ---------------- | ---------------------------------------------------------------------- |
| Attribute report | `matterv1/{nodeId}/{endpoint}/{clusterId}/attr/{attributeId}`          |
| Command inject   | `matterv1/{nodeId}/{endpoint}/{clusterId}/cmd/{commandId}`             |

Attribute report payload (example):

```json
{"value":"2500"}
```

Command payload (strict JSON, no whitespace, string values only):

```json
{"args":{"<field>":"<value>"}}
```

Command arguments are passed as string values under `args` and map to the fields of the target command. Empty arguments use `{}`.

The decoder rejects whitespace and pretty-printed JSON. Use a single-line payload such as `{"args":{"mode":"1","amount":"1"}}`, not a multi-line formatted object.

Limits from the implementation contract include a maximum topic length of 160 bytes and a maximum payload length of 256 bytes.

For a worked example with the reference application, see [Testing](./testing.md).
