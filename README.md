# ansible_collection_infrastructure
Ansible Collection Infrastructure

## Roles
| Name | Description |
| ---- | ----------- |
| vm_pve | DEPRECATED. Clone and configure a virtual machine on proxmox. |
| os_basics | Default configuration |
| os_patching | Patching of Windows, Debian systems |
| proxmox_iso | Build an unattended Proxmox VE installer ISO with a generated answer file. |
| proxmox_basics | Baseline configuration of Proxmox VE 9 hosts: hostname, deb822 no-subscription repositories instead of the enterprise repositories, removes the "No valid subscription" banner from the web UI. See [roles/proxmox_basics/README.md](roles/proxmox_basics/README.md). |
