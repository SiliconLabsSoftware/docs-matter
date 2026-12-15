# Matter Groupcast

Groupcast is the group communication mechanism introduced with Matter 1.6.1. The Groupcast cluster is the recommended replacement for the legacy Groups cluster for configuring, managing, and using groups. It consolidates group membership, multicast addressing, group key management, and access control into a single cluster. In Matter 1.6.1, the legacy Groups commands continue to work alongside Groupcast.

## Overview

A group lets a controller or a switch send a single command to many devices at once, for example turning on all the lights in a room. Group messages are sent as IPv6 multicast, are encrypted with a group key, and are processed by every device that is a member of the group.

With the legacy Groups cluster, a controller had to use several clusters to set up a group on a device: the Groups cluster for membership, the Group Key Management cluster for keys, and the Access Control cluster for permissions. The Groupcast cluster provides one set of commands that does all of this.

The Groupcast cluster:

- Is implemented on the root endpoint (endpoint 0) only.
- Defines device roles: a node can be a Listener, a Sender, or both.
- Uses one shared multicast address for all groups by default, and allows a group to be configured with its own specific multicast address.

## Improvements Over the Legacy Groups Cluster

| Topic                         | Legacy Groups                                                                                                    | Groupcast                                                                                                 |
| ----------------------------- | ---------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| Configuration                 | Multiple clusters (Groups, Group Key Management, Access Control)                                                 | One cluster: `JoinGroup`, `LeaveGroup`, `UpdateGroupKey`, `ConfigureAuxiliaryACL`                         |
| Multicast address             | One address per group, scoped to the fabric and group ID                                                         | One shared IANA-assigned address (`FF05::FA`) for all groups by default; per-group addresses are optional |
| Multicast state on the device | One multicast group membership per operational group                                                             | One membership for all groups that use the shared address                                                 |
| Device roles                  | No distinction                                                                                                   | Listener, Sender, or both                                                                                 |
| Capacity                      | Group table entries scale with the number of fabrics multiplied by the number of endpoints with a Groups cluster | A single device-defined limit (`MaxMembershipCount`), independent of the number of endpoints              |
| Access control                | ACL entries must be created manually                                                                             | Optional automatic generation of auxiliary ACL entries per group                                          |
| Validation                    | None                                                                                                             | `GroupcastTesting` command and event to verify group communication                                        |

The shared multicast address reduces the number of multicast subscriptions a device must maintain. This matters for resource-constrained devices and for Thread networks, where Border Routers have a limited number of multicast registrations.

## Groupcast Cluster

The cluster ID is `0x0065`. The cluster is a utility cluster on the root endpoint and is a singleton on the node.

### Features

The device behavior is defined by the cluster FeatureMap.

| Feature        | Bit | Description                                                                                                                                                                                                                                           |
| -------------- | --- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Listener (LN)  | 0   | The device can join groups and receive multicast messages sent to those groups. Required for devices with endpoints that must react to group commands, such as lights.                                                                                |
| Sender (SD)    | 1   | The device can send multicast messages to groups it belongs to. Required for devices that control groups, such as switches. A Sender does not necessarily receive group messages.                                                                     |
| PerGroup (PGA) | 2   | The device can use a multicast address derived from the fabric and group ID instead of the shared IANA address. Used for groups that include devices from before Groupcast, or listeners that need network-level filtering such as low-power devices. |

At least one of Listener or Sender must be supported.

### Attributes

| Attribute          | Type       | Description                                                                                                                                                                                                              |
| ------------------ | ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Membership         | list       | The groups the node has joined. Each entry contains the group ID, the endpoints that are members of the group (Listener), the key set ID, whether auxiliary ACL entries are generated, and the multicast address policy. |
| MaxMembershipCount | uint16     | The maximum number of different group IDs the node can store across all fabrics. Minimum 10.                                                                                                                             |
| MaxMcastAddrCount  | uint16     | The maximum number of unique multicast addresses the node supports. Minimum 1, or minimum 4 if PerGroup is supported.                                                                                                    |
| UsedMcastAddrCount | uint16     | The number of multicast addresses currently in use. Includes the shared address if at least one group uses it.                                                                                                           |
| FabricUnderTest    | fabric-idx | The fabric currently running a Groupcast test, or 0 if testing is disabled.                                                                                                                                              |

### Commands

| Command               | Description                                                                                                                                                                                                                                                                                                   |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| JoinGroup             | Joins a group, creating it if it does not exist. Provides the group ID, the endpoints (empty for a Sender-only membership, 1 to 20 endpoints for a Listener), the key set ID, and optionally the key, the auxiliary ACL setting, whether to replace the existing endpoints, and the multicast address policy. |
| LeaveGroup            | Removes endpoints from a group, or removes the node from the group. A group ID of 0 applies to all groups of the accessing fabric. Replies with `LeaveGroupResponse` listing the endpoints that were removed.                                                                                                 |
| UpdateGroupKey        | Assigns a different key set to an existing group, optionally providing a new key.                                                                                                                                                                                                                             |
| ConfigureAuxiliaryACL | Enables or disables the automatic generation of auxiliary ACL entries for a group. Requires the Listener feature.                                                                                                                                                                                             |
| GroupcastTesting      | Enables or disables test mode for a limited duration (10 to 1200 seconds, default 60). In test mode the device generates `GroupcastTesting` events for received (Listener) or sent (Sender) group messages.                                                                                                   |

Endpoint 0 cannot be listed in the endpoints of a group. A group key is provided to the device as a 16-byte input key from which the operational group key is derived. Only the derived key is stored.

Group keys can also be managed through the Group Key Management cluster. Key sets created with Groupcast are visible in the Group Key Management cluster, and key sets created there can be assigned to a Groupcast group. To change the key material of an existing key set, use the Group Key Management cluster.

## Multicast Addressing

Groupcast supports two address policies, selected per group with the `McastAddrPolicy` field of the membership.

**IANA address (default):** all groups use the site-scoped IANA-assigned Matter multicast address `FF05::FA` on UDP port 5540. A device receives the traffic of all groups that use this address, including from other fabrics, and discards messages for which it has no matching group key. Controllers should use this policy by default.

**PerGroup address:** the group uses an address derived from the Fabric ID and Group ID:

```
FF35:0040:FD<upper 56 bits of Fabric ID>:<lower 8 bits of Fabric ID>00:<Group ID>
```

For example, Fabric ID `0x1122AABBCCDDEEFF` and Group ID `0x3344` give `FF35:0040:FD11:22AA:BBCC:DDEE:FF00:3344`.

This address provides network-level filtering, but the device must subscribe to one multicast address for each such group. The number of addresses is limited by `MaxMcastAddrCount`. Use this policy only when required, for example for groups that contain devices that predate Groupcast.

## Auxiliary ACL

When a group is joined with `UseAuxiliaryACL` set to true, or after `ConfigureAuxiliaryACL` is invoked for it, the device automatically adds entries to the auxiliary ACL of the Access Control cluster. These entries grant the Operate privilege on the group's endpoints to senders that use the group.

This avoids the controller having to write ACL entries for every group. An administrator can still manage ACL entries manually and can remove the generated entries at any time by setting `UseAuxiliaryACL` to false.

> **Note:** The auxiliary ACL grants Operate privilege at the endpoint level. After a firmware update that adds clusters to an endpoint, review whether the auxiliary ACL setting is still appropriate for your access policy.

The Root Node device type requires the Auxiliary feature of the Access Control cluster when the Listener feature is supported. Confirm that the Silicon Labs example applications enable it.

## Limits

The Groupcast limits supersede the legacy Groups cluster minimums when the Groupcast cluster is implemented:

- The device supports as many group memberships as reported by `MaxMembershipCount` (minimum 10).
- A single fabric can use at most half (rounded down) of `MaxMembershipCount`. With the default of 10, each fabric can use 5 groups. To support N groups on one fabric, set `MaxMembershipCount` to at least 2 x N.
- Every endpoint other than the root endpoint can be added to groups.
- At least four group key sets per fabric are supported.
- `MaxMcastAddrCount` is at least 1, or at least 4 when the PerGroup feature is supported.

## Device Types That Require Groups

Device types that require the Groups cluster, such as lights, continue to do so. On the node, this means:

- If any endpoint implements the Groups cluster, the root endpoint must implement the Groupcast cluster with the Listener feature.
- If any endpoint implements the Binding cluster, which is used by switches to control groups, the root endpoint must implement the Groupcast cluster with the Sender feature.

The Groupcast cluster is always on endpoint 0, regardless of the endpoints of the application.

> **Note:** These requirements are device conformance requirements. They require the Groupcast cluster to be present on the device type, and do not require the PerGroup feature. Use PerGroup addressing only if the device already has legacy groups configured and needs to keep them interoperable.

## Silicon Labs Implementation

### Enabling Groupcast in a Project

1. In the **ZCL Advanced Platform (ZAP)** tool, enable the **Groupcast** cluster as a server on endpoint 0 (the root node endpoint).
2. Select the features that match the device role (Listener, Sender, PerGroup). See the table below.
3. Generate the project. Enabling the cluster in ZAP installs the `Groupcast Cluster` component (`matter_groupcast`), which defines `CHIP_CONFIG_ENABLE_GROUPCAST=1`.

> **Note:** As with other clusters, enable the cluster in ZAP and do not install the component manually from the **Software Components** tab.

The Groupcast cluster is only registered when `CHIP_CONFIG_ENABLE_GROUPCAST` is set to 1. Without it, the cluster is not registered even if it is present in the ZAP configuration.

The following example applications include the Groupcast cluster:

| Application           | FeatureMap | Features         |
| --------------------- | ---------- | ---------------- |
| Lighting (Thread)     | 0x01       | Listener         |
| Closure (Thread)      | 0x01       | Listener         |
| Light Switch (Thread) | 0x06       | Sender, PerGroup |

### Configuration

| Configuration                                | Default                                          | Description                                                                                                                                                       |
| -------------------------------------------- | ------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `CHIP_CONFIG_ENABLE_GROUPCAST`               | 0 (set to 1 by the `matter_groupcast` component) | Enables the Groupcast cluster and the Groupcast behavior of the group data provider.                                                                              |
| Features (Listener, Sender, PerGroup)        | See above                                        | Selected in ZAP through the cluster FeatureMap.                                                                                                                   |
| `CHIP_CONFIG_MAX_GROUPCAST_MEMBERSHIP_COUNT` | 10                                               | Value reported by `MaxMembershipCount`. Each fabric can use half of it. Increase it if your product requires more groups. Each group consumes persistent storage. |
| `MaxMcastAddrCount`                          | 4                                                | Fixed in the current SDK. It is not configurable.                                                                                                                 |

`CHIP_CONFIG_MAX_GROUPCAST_MEMBERSHIP_COUNT` is not exposed as a component configuration option. Override it in the application's `include/CHIPProjectConfig.h` header (for example `examples/lighting-app/silabs/include/CHIPProjectConfig.h` in the Matter SDK):

```cpp
#define CHIP_CONFIG_MAX_GROUPCAST_MEMBERSHIP_COUNT 20
```

### Persistence

Group memberships and keys are stored in non-volatile memory by the group data provider. After a reboot, the device rejoins its multicast groups: the shared IANA address is joined once, and a per-group address is joined for each group that uses the PerGroup policy.

## Migration From the Groups Cluster

A device that previously implemented the Groups cluster keeps its existing groups after a firmware update to a Groupcast-enabled release. Existing group keys and multicast addressing continue to work, so already-configured groups, bindings, and automations keep working.

Existing groups appear in the `Membership` attribute of the Groupcast cluster as follows:

- The group ID, the endpoints (endpoint 0 is removed), and the key set are taken from the existing group configuration and the group key map.
- `HasAuxiliaryACL` is false, since existing groups already have working access control. An administrator can enable it per group with `ConfigureAuxiliaryACL`.
- `McastAddrPolicy` is PerGroup, so existing groups remain interoperable with devices that do not support Groupcast.

The default group data provider in the Matter SDK takes care of the migration. No application code or one-time migration step is required.

### Legacy Groups Commands in Matter 1.6.1

In Matter 1.6.1, the legacy Groups cluster still works, but Groupcast commands are the recommended way to manage groups. Applications SHOULD use the Groupcast commands (`JoinGroup`, `LeaveGroup`, `UpdateGroupKey`, `ConfigureAuxiliaryACL`) for group management.

The Groups and Groupcast commands operate on the same group data, so a group created with one command set is visible through the other.

### Legacy Groups Commands in Matter 1.7

In Matter 1.7, the Groups cluster is soft deprecated. The Groups commands are still part of the cluster, but they return `INVALID_IN_STATE` and take no action for `AddGroup`, `ViewGroup`, `GetGroupMembership`, and `AddGroupIfIdentifying`. `RemoveGroup` and `RemoveAllGroups` continue to work.

### Recommendations

- Use the Groupcast cluster commands for new group configuration, and read the `Membership` attribute to discover group configuration on devices that support it.
- Size `MaxMembershipCount` to hold both the groups migrated from the legacy configuration and the new groups. If it is too small, some existing groups can be lost during the migration.

## Controlling Groups

The following examples use `mattertool`/`chip-tool` on the Matter Hub to configure groups with the Groupcast cluster commands. The Groupcast cluster is on endpoint 0, so the destination endpoint is always `0`. Replace `<NodeID>` with the node ID of your device.

Mandatory command fields are positional arguments. Optional fields are passed as named options, for example `--Key`.

### Create a Group

Create group 1 with endpoint 1 as a member, using a new key set 42 and a 16-byte group key:

```sh
mattertool groupcast join-group 1 '[1]' 42 --Key hex:d0d1d2d3d4d5d6d7d8d9dadbdcdddedf <NodeID> 0
```

The key set ID must not already exist on the device. To join a group with an existing key set (for example one created through the Group Key Management cluster, or by a previous `join-group`), omit the `--Key` option.

To also generate the auxiliary ACL entries for the group, add `--UseAuxiliaryACL 1`. To use a per-group multicast address instead of the shared IANA address, add `--McastAddrPolicy 1` (requires the PerGroup feature):

```sh
mattertool groupcast join-group 1 '[1]' 42 --Key hex:d0d1d2d3d4d5d6d7d8d9dadbdcdddedf --UseAuxiliaryACL 1 <NodeID> 0
```

Read the `Membership` attribute to verify the group:

```sh
mattertool groupcast read membership <NodeID> 0
```

### Add and Remove Endpoints

Add endpoints 2 and 3 to the existing group 1. By default the listed endpoints are added to the existing members:

```sh
mattertool groupcast join-group 1 '[2,3]' 42 <NodeID> 0
```

To replace the member endpoints of the group with the listed endpoints, add `--ReplaceEndpoints 1`:

```sh
mattertool groupcast join-group 1 '[1,2]' 42 --ReplaceEndpoints 1 <NodeID> 0
```

Remove endpoint 2 from group 1:

```sh
mattertool groupcast leave-group 1 --Endpoints '[2]' <NodeID> 0
```

Remove the device from group 1 entirely. Omit `--Endpoints`:

```sh
mattertool groupcast leave-group 1 <NodeID> 0
```

A group ID of `0` removes the device from all the groups of the accessing fabric:

```sh
mattertool groupcast leave-group 0 <NodeID> 0
```

### Update a Group

Assign a different key set to group 1, providing a new key for the new key set 43:

```sh
mattertool groupcast update-group-key 1 43 --Key hex:a0a1a2a3a4a5a6a7a8a9aaabacadaeaf <NodeID> 0
```

To switch group 1 to an existing key set, omit `--Key`.

Enable or disable the automatic auxiliary ACL entries of group 1:

```sh
mattertool groupcast configure-auxiliary-acl 1 1 <NodeID> 0
mattertool groupcast configure-auxiliary-acl 1 0 <NodeID> 0
```

### Send a Group Command

To send a command to the group from chip-tool, the controller needs the same group key. Add the key set and bind it to the group on the controller, then send the command to the group node ID `0xFFFFFFFFFFFF<GroupID>`. For example, to toggle group 1 that uses key set 42 (`0x2A`) and the key above:

```sh
mattertool groupsettings add-keysets 0x002A 0 0x000000000021dfe0 hex:d0d1d2d3d4d5d6d7d8d9dadbdcdddedf
mattertool groupsettings bind-keyset 0x0001 0x002A
mattertool onoff toggle 0xFFFFFFFFFFFF0001 1
```

For more information on groupcasting with `mattertool`, see the Matter Scenes Quick Start Guide.
