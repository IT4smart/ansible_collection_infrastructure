# proxmox_network

Network configuration of Proxmox VE hosts, driven entirely by variables:

- writes `/etc/network/interfaces` from `proxmox_network_interfaces`: physical NICs, Linux bridges
  (optionally VLAN-aware), Linux bonds, VLAN interfaces and Open vSwitch bridges, bonds and internal ports
- installs `ifupdown2` and, only if OVS types are used, `openvswitch-switch`
- applies changes with `ifreload -a`
- creates, changes and deletes SDN zones, VNets and subnets with `pvesh` and applies the SDN
  configuration (the "Apply" button in the web UI)

Both parts are optional and independent: set `proxmox_network_manage_interfaces: false` to manage
SDN only, and leave the SDN lists empty to manage the host network only.

## Supported versions

**Proxmox VE 9 or later only (Debian 13 "trixie" or later)**, like `proxmox_basics`. The role
asserts this before it changes anything.

## Requirements

- Control node: ansible-core 2.15 or later. No additional collections.
- Run the play with `become: true` (or as root): `/etc/network/interfaces` and `pvesh` need root.
- Facts must be gathered (version check).

The SDN part runs `pvesh` locally on the node. It needs no API user, password or token and no TLS
connection to the Proxmox API.

## Warning: network changes over SSH

A wrong `/etc/network/interfaces` cuts the host off the network, and Ansible reaches the host over
that network. The role therefore:

- validates the input before it changes anything (see [Validation](#validation)),
- checks the rendered file with the `ifupdown2` parser before it replaces the old one,
- keeps the previous file as `/etc/network/interfaces.<timestamp>~` (`proxmox_network_backup`).

Still, test new layouts on a host with console access (IPMI/iDRAC/iLO) first. If the management IP
changes, the SSH connection drops during `ifreload -a`: set `proxmox_network_apply: false` and
reboot the host, or apply the change from the console. Update `/etc/hosts` as well, because
Proxmox VE resolves the node name to its management IP.

The role owns `/etc/network/interfaces`: changes made in the web UI are overwritten on the next run.
Pending web UI changes (`/etc/network/interfaces.new`) are not touched; discard them in the web UI
("Revert") so that a later "Apply Configuration" there does not replace the role's file.

## Role variables

| Variable | Default | Description |
| -------- | ------- | ----------- |
| `proxmox_network_manage_interfaces` | `true` | Manage `/etc/network/interfaces`. |
| `proxmox_network_interfaces` | `[]` | Interfaces of the host, see below. Required if the file is managed. Usually in `host_vars`. |
| `proxmox_network_source_interfaces_d` | `true` | Append `source /etc/network/interfaces.d/*`. Required for SDN (PVE writes `interfaces.d/sdn`). |
| `proxmox_network_backup` | `true` | Keep the previous file as `/etc/network/interfaces.<timestamp>~`. |
| `proxmox_network_apply` | `true` | Run `ifreload -a` after a change. |
| `proxmox_network_sdn_zones` | `[]` | SDN zones, see below. |
| `proxmox_network_sdn_vnets` | `[]` | SDN VNets. |
| `proxmox_network_sdn_subnets` | `[]` | SDN subnets. |
| `proxmox_network_sdn_apply` | `true` | Run `pvesh set /cluster/sdn` after an SDN change. |

### `proxmox_network_interfaces`

A list in the order in which the interfaces appear in the file. `lo` is always added by the role.

| Key | Types | Description |
| --- | ----- | ----------- |
| `name` | all | Interface name (required, unique). |
| `type` | | `eth` (default), `bond`, `bridge`, `vlan`, `ovs_bridge`, `ovs_bond`, `ovs_intport`. |
| `auto` | all | Bring the interface up at boot (`auto` line). Default `true`. |
| `method` | all | `static` if `address` is set, otherwise `manual`. Also `dhcp`. |
| `address`, `gateway` | all | IPv4 address in CIDR notation and default gateway (at most one gateway per host). |
| `address6`, `gateway6`, `method6` | all | Adds an `inet6` stanza (default method `static`). |
| `mtu` | all | MTU (`ovs_mtu` for OVS types). |
| `ports` | `bridge`, `ovs_bridge` | List of ports. Empty bridge: `bridge-ports none`. OVS bonds and internal ports that name the bridge are added to `ovs_ports` automatically. |
| `stp`, `fd` | `bridge` | `false` / `0`. |
| `vlan_aware`, `vids` | `bridge` | VLAN-aware bridge, VLAN IDs (default `2-4094`). |
| `slaves` | `bond`, `ovs_bond` | List of member interfaces. |
| `bond_mode` | `bond`, `ovs_bond` | Default `active-backup`. For example `802.3ad`, or `balance-slb` / `balance-tcp` for OVS. |
| `miimon`, `xmit_hash_policy`, `primary` | `bond` | Default `miimon` is `100`. |
| `raw_device`, `vlan_id` | `vlan` | Parent interface and VLAN ID. Not needed for names like `eno1.60`; for names like `vlan60` the ID comes from the name. |
| `bridge` | `ovs_bond`, `ovs_intport` | OVS bridge the port belongs to (must be in the list). |
| `tag` | `ovs_intport` | VLAN tag of the internal port. |
| `ovs_options` | `ovs_bond`, `ovs_intport` | Additional `ovs_options`, for example `lacp=active`. |
| `options` | all | Further `ifupdown2` options as a mapping, for example `{post-up: "ethtool -K eno1 gro off"}`. Lists are joined with spaces. |
| `comment` | all | Comment, shown in the web UI. |

### SDN zones, VNets and subnets

Every entry holds the parameters of the Proxmox API (`/cluster/sdn/zones`, `/cluster/sdn/vnets`,
`/cluster/sdn/vnets/{vnet}/subnets`) under their API names, plus an optional `state: absent`. Only
the parameters listed are compared and set; others keep their current value. Booleans become `1`/`0`,
lists of values are joined with commas, lists of mappings (`dhcp-range`) are passed as repeated
options.

- Zone and VNet IDs: up to 8 characters, letters and digits, starting with a letter.
- Subnets are identified by `vnet` and `subnet` (network address in CIDR notation).
- The type of an existing zone cannot be changed; the role stops with an error. Delete the zone
  first (`state: absent`) and recreate it.
- Deletions run after all other changes in the order subnets, VNets, zones.

The SDN configuration is cluster-wide. In each cluster, only the first host of the play changes it,
and hosts that are not in a cluster manage their own. So one play can target several clusters and
standalone hosts. Define the SDN variables for all nodes of a cluster (for example in its
`group_vars`).

## Validation

Before it changes anything, the role stops with an error if `proxmox_network_interfaces`:

- is empty, or has no interface with an `address` or `method: dhcp`,
- has a duplicate or missing `name`, or contains `lo`,
- uses an unknown `type`,
- has an `ovs_bond`/`ovs_intport` whose `bridge` is not an `ovs_bridge` in the list,
- has a `vlan` without a dot in its name and without `raw_device`,
- has `ports`/`slaves` that are not lists,
- has more than one `gateway` or `gateway6`.

## Examples

Host with a management bridge, an OVS bridge over an active-backup bond for the VMs, a storage VLAN
with jumbo frames, and a VLAN zone with one VNet per VLAN:

```yaml
# host_vars/pve01.yml
proxmox_network_interfaces:
  - name: eno1
    auto: false
  - name: eno2
  - name: eno3
  - name: eno4
    mtu: 9000
  - name: vmbr0
    type: bridge
    address: 192.0.2.10/24
    gateway: 192.0.2.1
    ports: [eno1]
  - name: bond0
    type: ovs_bond
    bridge: vmbr1
    slaves: [eno2, eno3]
  - name: vmbr1
    type: ovs_bridge
  - name: vlan60
    type: vlan
    raw_device: eno4
    address: 198.51.100.10/24
    mtu: 9000
```

```yaml
# group_vars/cluster_a.yml
proxmox_network_sdn_zones:
  - {zone: vlans, type: vlan, bridge: vmbr1, ipam: pve}
proxmox_network_sdn_vnets:
  - {vnet: server, zone: vlans, tag: 100, alias: Server}
  - {vnet: client, zone: vlans, tag: 200, alias: Clients}
proxmox_network_sdn_subnets:
  - {vnet: server, subnet: 10.0.100.0/24, gateway: 10.0.100.1}
```

```yaml
- name: Configure Proxmox VE networking
  hosts: proxmox
  become: true
  roles:
    - role: it4smart.infrastructure.proxmox_network
```

Linux bond with LACP and a VLAN-aware bridge:

```yaml
proxmox_network_interfaces:
  - {name: enp1s0}
  - {name: enp2s0}
  - {name: bond0, type: bond, slaves: [enp1s0, enp2s0], bond_mode: 802.3ad, xmit_hash_policy: layer3+4}
  - {name: vmbr0, type: bridge, ports: [bond0], vlan_aware: true, address: 192.0.2.10/24, gateway: 192.0.2.1}
```

## Migration from the `ansible_infrastructure` version

The earlier version of this role had a fixed interface layout and used the external collection
`it4smart.proxmox` (Git, branch `main`) with the root password. It is replaced as follows:

| Before | Now |
| ------ | --- |
| `management_ip`, `management_subnetmask`, `management_gateway` | `address` and `gateway` of the bridge in `proxmox_network_interfaces` |
| `storage_ip`, `storage_subnetmask` | `address` of the storage `vlan` interface |
| Fixed NIC names (`eno1`–`eno4`, `ens2f*`, `ens3f*`) | Entries in `proxmox_network_interfaces` |
| `vlans` (one zone per VLAN, name derived from `name`) | `proxmox_network_sdn_zones`, `_vnets`, `_subnets` with explicit IDs. Usually one VLAN zone per bridge and one VNet per VLAN. |
| `proxmox_root_password`, `ansible_ssh_user@pam`, API calls from localhost | Not needed any more: `pvesh` on the node |
| SDN changes stayed pending | Applied automatically (`proxmox_network_sdn_apply`) |

Existing zones created by the earlier version keep working. Either list them with their current IDs,
or remove them with `state: absent` (subnets and VNets first) after creating the new layout.

## Tests

`molecule test` in this directory runs the role in a Debian 13 container: check mode on a fresh
host, the first run, an idempotence run, check mode again and the verifier. It compares the rendered
`/etc/network/interfaces` with `molecule/default/files/interfaces.expected` and parses it with
`ifupdown2`. `pvesh` is a stub (`molecule/default/files/pvesh`) that mimics the SDN API of PVE 9, so
the test covers the SDN change calculation and idempotence, but not a real Proxmox VE. `ifreload -a`
does not run in the container. Needs Docker and internet access to deb.debian.org, no credentials.
