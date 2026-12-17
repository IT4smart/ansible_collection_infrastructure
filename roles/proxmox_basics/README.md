# proxmox_basics

Baseline configuration of Proxmox VE hosts without a subscription:

- sets the hostname to `inventory_hostname_short`
- removes the enterprise repositories (PVE and Ceph) and adds `pve-no-subscription`, all in deb822 format
- optionally switches Ceph to its `no-subscription` repository
- migrates one-line (`deb …`) entries left by earlier versions of this role or by Proxmox VE 8
- removes the "No valid subscription" dialog from the web UI and keeps the patch after updates (apt hook)

## Supported versions

**Proxmox VE 9 or later only (Debian 13 "trixie" or later).** The role asserts this before it
changes anything and stops with an error on older systems.

Proxmox VE 8 (Debian 12) is not supported: it reached end of life in August 2026 according to the
[Proxmox VE FAQ](https://pve.proxmox.com/pve-docs/chapter-pve-faq.html), and it uses the one-line
repository format. Upgrade such hosts to Proxmox VE 9 first.

## Requirements

- **Control node: ansible-core 2.15 or later** (`min_ansible_version` in `meta/main.yml`),
  because `ansible.builtin.deb822_repository` was added in 2.15.
- Target: Proxmox VE 9 or later, with `python3-debian` (for `deb822_repository`) and `python3-apt`.
  The official Proxmox VE ISO installs both; the role installs `python3-debian` if it is missing.
- Target: the Proxmox archive keyring at `proxmox_basics_keyring`, also installed by the ISO.
- Facts must be gathered (the suite comes from `ansible_distribution_release`).

## What the role changes

| File in `/etc/apt/sources.list.d/` | Action |
| ---------------------------------- | ------ |
| `pve-enterprise.sources` | Removed. It is a conffile of `pve-manager`; dpkg does not recreate a deleted conffile on updates. |
| `ceph.sources` | Removed if it points to `enterprise.proxmox.com`. With `proxmox_basics_ceph_no_subscription: true` it is rewritten to the no-subscription repository instead. |
| `proxmox.sources` | Created with `pve-no-subscription` (file name recommended by the Proxmox documentation). |
| `*.list`, `/etc/apt/sources.list` | One-line entries for `pve-enterprise`, enterprise `ceph-*` and `pve-no-subscription` are removed. Files left empty by earlier role runs are deleted. |
| `download_proxmox_com_debian_pve.sources` | Removed. `apt modernize-sources` creates it from the `.list` file of earlier role runs. |

`proxmox.sources` and, if enabled, `ceph.sources` are fully managed: stanzas added there by hand
(for example `pve-test` through the web UI) are overwritten.

The apt cache is updated after the repository changes: immediately if a repository changed,
otherwise only when it is older than `proxmox_basics_apt_cache_valid_time`. A second run reports
`changed=0`.

### Why `state: absent` instead of `Enabled: no`

Both survive package updates the same way: dpkg keeps a deleted conffile deleted, and it keeps a
modified one. Only when a new package ships a changed conffile (for example a new suite at a major
upgrade) does dpkg ask in both cases. `absent` does not rewrite the vendor file into the module's
format and needs no copy of the enterprise URI and suite in this role.

### Ceph release

A fresh Proxmox VE 9.3 installation ships `ceph.sources` with the enterprise repository of
**Ceph Tentacle** (20.2), which is also the default of `pveceph install`. Ceph Squid (19.2) is still
available but reached its estimated end of upstream support in September 2026.

If `ceph.sources` already names a release (for example `ceph-squid`), the role keeps that release
when it switches to no-subscription, so that apt does not pull an unplanned Ceph major upgrade.
`proxmox_basics_ceph_release` is only used when no release is configured yet.

### HTTPS for download.proxmox.com

The Proxmox documentation lists `http://download.proxmox.com` for the no-subscription repositories.
The server also serves them over HTTPS with a valid certificate, and this role uses HTTPS by default
(IT4smart policy). Proxmox does not document HTTPS for this host, so a certificate problem on their
side would make `apt update` fail. Integrity does not depend on the transport: apt checks the
OpenPGP signature against `Signed-By`.

## Role variables

| Variable | Default | Description |
| -------- | ------- | ----------- |
| `proxmox_basics_remove_subscription_banner` | `true` | Remove the "No valid subscription" dialog. |
| `proxmox_basics_keyring` | `/usr/share/keyrings/proxmox-archive-keyring.gpg` | Keyring for `Signed-By`. |
| `proxmox_basics_enterprise_repository_name` | `pve-enterprise` | Name of the PVE enterprise `.sources` file to remove. |
| `proxmox_basics_no_subscription_repository_name` | `proxmox` | Name of the `.sources` file for `pve-no-subscription`. |
| `proxmox_basics_no_subscription_uris` | `[https://download.proxmox.com/debian/pve]` | URIs of the PVE no-subscription repository. |
| `proxmox_basics_no_subscription_components` | `[pve-no-subscription]` | Components of the PVE repository. |
| `proxmox_basics_ceph_repository_name` | `ceph` | Name of the Ceph `.sources` file. |
| `proxmox_basics_ceph_no_subscription` | `false` | Configure the Ceph no-subscription repository. |
| `proxmox_basics_ceph_release` | `tentacle` | Ceph release if `ceph.sources` names none. |
| `proxmox_basics_ceph_no_subscription_uri_base` | `https://download.proxmox.com/debian` | Base URI; `/ceph-<release>` is appended. |
| `proxmox_basics_ceph_no_subscription_components` | `[no-subscription]` | Components of the Ceph repository. |
| `proxmox_basics_apt_cache_valid_time` | `3600` | Maximum age of the apt cache in seconds when no repository changed. |

The suite always comes from `ansible_distribution_release`, so the role gathers facts.

## Example

```yaml
- name: Configure Proxmox VE hosts
  hosts: proxmox
  become: true
  roles:
    - role: it4smart.infrastructure.proxmox_basics
      vars:
        proxmox_basics_ceph_no_subscription: true
```

## Tests

`molecule test` in this directory runs the role in a Debian 13 container whose apt sources match a
fresh Proxmox VE 9.3 installation (plus legacy entries for the migration). The sequence runs check
mode on the fresh host, the first run, an idempotence run, check mode again and the verifier. It
needs Docker and internet access to deb.debian.org and download.proxmox.com, but no credentials.
