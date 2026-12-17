# proxmox_storage

Storage of Proxmox VE hosts, driven entirely by variables:

- **NFS**: defines one shared NFS storage and sets the kernel receive buffers for NFS
  (`/etc/sysctl.d/90-nfs.conf`)
- **Local LVM thin pools**: creates a volume group (if missing) and a thin pool on the host and
  defines it as storage of type `lvmthin`, for example a second local thin pool next to `local-lvm`

Both parts are optional and independent. Storages are only created or changed, never deleted.

## Supported versions

**Proxmox VE 9 or later only (Debian 13 "trixie" or later)**, like `proxmox_basics` and
`proxmox_network`. The role asserts this before it changes anything.

## Requirements

- Control node: ansible-core 2.15 or later, `community.general` (`lvg`, `lvol`).
- Run the play with `become: true` (or as root): LVM and `pvesh` need root.
- Facts must be gathered (version check).

The storage definitions are written with `pvesh` locally on the node. The role needs no API user,
password or token and no TLS connection to the Proxmox API.

## Role variables

| Variable | Default | Description |
| -------- | ------- | ----------- |
| `proxmox_storage_name` | `data` | Storage ID of the NFS storage, mounted at `/mnt/pve/<ID>`. |
| `proxmox_storage_type` | `nfs` | Type of that storage. Only `nfs` is supported. |
| `proxmox_storage_server` | `""` | NFS server. The NFS storage is only managed if server or export is set. |
| `proxmox_storage_export` | `""` | NFS export path, for example `/export/pve`. |
| `proxmox_storage_content` | `[iso, images, snippets]` | Content types of the NFS storage. |
| `proxmox_storage_options` | `rw,rsize=1048576,…` | NFS mount options. |
| `proxmox_storage_lvmthin` | `[]` | Local LVM thin pools, see below. Usually in `host_vars`. |
| `proxmox_storage_lvmthin_size` | `95%FREE` | Default size of a new thin pool. |

### LVM thin pools

| Key | Required | Description |
| --- | -------- | ----------- |
| `storage` | yes | Storage ID, for example `local-thin2`. |
| `vgname` | yes | Volume group. It is created if it does not exist; an existing VG is never changed. |
| `thinpool` | yes | Name of the thin pool LV. |
| `devices` | for a new VG | Block devices for a new VG, for example `[/dev/sdb]`. Ignored if the VG exists. |
| `size` | no | Size of the thin pool, as for `lvcreate`: `500g` or `95%FREE`. Default `proxmox_storage_lvmthin_size`. |
| `metadata_size` | no | Size of the pool metadata (`--poolmetadatasize`), for example `2g`. Only used on creation. |
| `content` | no | `images`, `rootdir` or both (default). |
| `nodes` | no | Nodes the storage is available on. Default: see [Clusters](#clusters). |
| `disable` | no | `true` disables the storage. Default `false`. |

A second thin pool in the existing `pve` volume group (needs free space in the VG):

```yaml
proxmox_storage_lvmthin:
  - storage: local-thin2
    vgname: pve
    thinpool: data2
    size: 200g
```

A thin pool on a new, empty disk:

```yaml
proxmox_storage_lvmthin:
  - storage: vmdata
    vgname: vmdata
    thinpool: thin
    devices: [/dev/disk/by-id/nvme-SAMSUNG_MZ1L21T9HCLS-00A07_S665NE0R123456]
    metadata_size: 4g
```

Use stable paths from `/dev/disk/by-id/` rather than `/dev/sdX`: the kernel may assign `sdX`
names in a different order after a reboot.

## Safety

`community.general.lvg` runs `pvcreate -f` and removes PVs that are not listed from a VG with
`vgreduce --force`. The role therefore:

- only creates **missing** volume groups and never passes an existing VG to `lvg`,
- refuses to use a device that has any signature (file system, partition table, RAID, LVM),
  checked with `wipefs --no-act`. Check the device and wipe it manually (`wipefs -a`) if it really
  is the right one,
- never shrinks a thin pool (`shrink: false`).

A percentage of `FREE` is recalculated on every run: if the VG grows later, the next run extends the
pool. Use an absolute `size` if that is not wanted, and set `size` explicitly if several pools share
one VG (each `95%FREE` takes 95 % of what the previous one left).

Extending an existing VG with new devices, resizing metadata and deleting pools or storages are not
supported by the role.

## Clusters

All nodes of a cluster share `/etc/pve/storage.cfg`. The first host of the play in each cluster
(or each standalone node) writes the storage definitions for all hosts of that cluster, so that
nodes do not create the same storage at the same time.

- Hosts that define the same storage ID must define it identically (`vgname`, `thinpool`,
  `content`, `nodes`, `disable`), otherwise the role fails before changing anything.
- Without `nodes`, a local thin pool is limited to the hosts of the play that define it. Nodes
  already listed in an existing storage are kept, so running the role on one node at a time adds
  nodes. An existing storage without a node list (all nodes) is left as it is.
- Settings that cannot be changed after creation (`type`, `vgname`, `thinpool`, NFS `export`)
  make the role fail with a message; use another storage ID.

## Changes compared to earlier versions

The NFS part used a `proxmox_storage` module that does not exist in `community.general` 9.x and
connected to the API with `proxmox_root_password`. It now uses `pvesh` on the host:

- `proxmox_root_password` is no longer used.
- The NFS storage is only managed if `proxmox_storage_server` or `proxmox_storage_export` is set.
- The content types are set with `proxmox_storage_content`.
- The sysctl settings are applied immediately (`sysctl -p`).

## Example

```yaml
- hosts: proxmox
  become: true
  roles:
    - role: it4smart.infrastructure.proxmox_storage
      vars:
        proxmox_storage_server: 10.0.0.10
        proxmox_storage_export: /export/pve
        proxmox_storage_lvmthin:
          - storage: local-thin2
            vgname: vmdata
            thinpool: thin
            devices: [/dev/disk/by-id/ata-EXAMPLE_DISK_SERIAL]
```
