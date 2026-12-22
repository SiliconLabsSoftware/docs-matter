# MQTT Services — Testing

## Prerequisites

Complete the [Build and Configuration](./build-and-configuration.md) instructions, then build and flash the image to the BRD4338A board. See [Build and Flash](../index.md#build-and-flash).

This procedure uses the Thermostat reference application. The following endpoint `1`, cluster `0x201` attributes and command are on its allow-list:

| Direction        | Path IDs                                                                                                | Topic                                               |
| ---------------- | ------------------------------------------------------------------------------------------------------- | --------------------------------------------------- |
| Attribute report | LocalTemperature `0`, OccupiedCoolingSetpoint `0x11`, OccupiedHeatingSetpoint `0x12`, SystemMode `0x1C` | `matterv1/{nodeId}/1/201/attr/{attrId}`             |
| Command inject   | SetpointRaiseLower `0`                                                                                  | `matterv1/{nodeId}/1/201/cmd/0`                   |

`{attrId}` is `0`, `11`, `12`, or `1C`. The `SetpointRaiseLower` command takes `mode` (enum, decimal: `0` heat, `1` cool, `2` both) and `amount` (int8) arguments.

Required tools:

- `chip-tool` or another commissioning tool
- An MQTT broker, such as Mosquitto, reachable from the board
- `mosquitto_sub` and `mosquitto_pub`, or another MQTT client
- Serial terminal attached to the device console

## 1. Commission and Check the Device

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

## 2. Verify MQTT Services Logs and Note the NodeId

After Connect, the console shows MQTT initialization, the fabric NodeId, and the single wildcard command subscription. Use the NodeId from this log when building MQTT topics. In the example below, `0x000000000000002A` is topic node `2A`.

```text
[0000:00:10.308][info][SVR] [MQTT-BRIDGE] Init (mqtt connected=1)
[0000:00:10.308][info][SVR] [MQTT-BRIDGE] MQTT device id ready: 0x000000000000002A
[0000:00:10.309][info][SVR] [MQTT-BRIDGE] subscribed command subscription nodeId=0x000000000000002A topic=matterv1/2A/+/+/cmd/+
...
[0000:01:04.314][info][SVR] [MQTT-BRIDGE] attribute publish #1 topic=matterv1/2A/1/201/attr/0 payload={"value":"2400"}
```

## 3. Publish SetpointRaiseLower

Publish to the concrete command topic. NodeId `0x000000000000002A` is topic node `2A`. The payload must be strict JSON with no whitespace. For the topic and payload format, see [Topics and Payloads](./index.md#topics-and-payloads).

```bash
mosquitto_pub -h example.com -p 8883 --cafile ./certs/ca.crt -i external_publisher -q 0 \
  -t "matterv1/2A/1/201/cmd/0" \
  -m '{"args":{"mode":"1","amount":"1"}}'
```

> **Note:** Do not send pretty-printed JSON. A payload with spaces or newlines is rejected.

## 4. Verify the Command with chip-tool

`mode` `1` selects the cooling setpoint and `amount` `1` is `+0.1°C`. Setpoint attributes are in `0.01°C`, so the occupied cooling setpoint written as `2500` becomes `2510`. Using a single-setpoint mode keeps the result unambiguous, because mode `2` (both) updates the cooling and heating setpoints together.

```bash
chip-tool thermostat read occupied-cooling-setpoint 1 1
# Expect "2510" value as output in chip-tool log
```
