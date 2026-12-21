# ansible_collection_infrastructure
Ansible Collection Infrastructure

## Requirements
- ansible-core 2.15 or later (`meta/runtime.yml`). `proxmox_basics` uses
  `ansible.builtin.deb822_repository`, which was added in ansible-core 2.15.
- `passlib` on the Ansible controller for `proxmox_iso` with the default
  `proxmox_iso_root_password_hashed: true`. Since ansible-core 2.17 the `password_hash`
  filter no longer falls back to Python's `crypt` module (`pip install passlib`).

## Roles
| Name | Description |
| ---- | ----------- |
| vm_pve | DEPRECATED. Clone and configure a virtual machine on proxmox. |
| os_basics | Default configuration |
| os_patching | Patching of Windows, Debian systems |
| proxmox_iso | Build an unattended Proxmox VE installer ISO with a generated answer file. |
| proxmox_basics | Baseline configuration of Proxmox VE 9 hosts: hostname, deb822 no-subscription repositories instead of the enterprise repositories, removes the "No valid subscription" banner from the web UI. See [roles/proxmox_basics/README.md](roles/proxmox_basics/README.md). |
| proxmox_network | Host network (`/etc/network/interfaces`: bridges, bonds, VLANs, Open vSwitch) and SDN zones, VNets and subnets of Proxmox VE 9 hosts. See [roles/proxmox_network/README.md](roles/proxmox_network/README.md). |
| proxmox_storage | NFS storage and local LVM thin pools (volume group, thin pool and `lvmthin` storage) of Proxmox VE 9 hosts. See [roles/proxmox_storage/README.md](roles/proxmox_storage/README.md). |
