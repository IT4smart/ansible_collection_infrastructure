# CLAUDE.md — it4smart.infrastructure

Ansible collection by IT4smart GmbH (`it4smart.infrastructure`, see `galaxy.yml`) that provisions
and maintains Proxmox VMs plus Windows and Debian/Ubuntu servers. It contains only roles. There are
no playbooks, inventories or plugins in this repo: consumers include the roles from their own
playbooks, and those playbooks supply hosts, credentials and network data.

## Repository map

| Path | Purpose |
| ---- | ------- |
| `roles/os_basics/` | Baseline OS configuration. Windows: hostname, network profile, RDP + NLA, IPv6 off, power plan, optional .NET 4.8 (`dotnet48.yml`). Debian: IPv6 off, hostname, removes the template user `packer`, sudoers, sshd keepalive (handler `Reload sshd` validates with `sshd -t` first). |
| `roles/os_patching/` | Patching. Debian: `apt upgrade`, reboot when `/var/run/reboot-required` exists. Windows: disables automatic updates, then searches for and installs updates (`category_names: '*'`, `skip_optional: true`). There is a Molecule scenario stub (driver `molecule-proxmox`). |
| `roles/proxmox_iso/` | Builds an unattended Proxmox VE installer ISO on localhost (`answer.toml` + `proxmox-auto-install-assistant`). Asserts its required variables first. Root SSH keys come only from `proxmox_iso_root_ssh_keys` (empty by default). |
| `roles/vm_pve/` | **Deprecated.** Clones and configures a VM with `community.general.proxmox_kvm`. Fix bugs only; add no new features. |
| `meta/runtime.yml` | `requires_ansible: '>=2.15'` (`ansible.builtin.deb822_repository` in `proxmox_basics`) |
| `.devcontainer/` | Python 3.11 image, `ansible==7.7.0` (core 2.14), `ansible-lint==6.22.2`, molecule. Host `~/.ssh` is mounted read-only. |
| `.github/workflows/ansible-lint.yml` | CI: yamllint and ansible-lint on `roles/`, Python 3.10 and 3.11. |

Pinned dependencies (from `galaxy.yml`): `community.general` 9.x, `ansible.windows` ≤2.2.0,
`community.windows` ≤2.4.0, `chocolatey.chocolatey`. Use only module options that exist in these
versions.

## Commands

```bash
yamllint -c .yamllint roles/
ansible-lint -c .ansible-lint roles/          # profile: production, offline
ansible-galaxy collection build               # builds it4smart-infrastructure-<version>.tar.gz
cd roles/os_patching && molecule test         # needs the Proxmox lab (see Security)
```

Run both linters after every change; the `/lint` skill does this. **The current baseline is not
clean.** ansible-lint reports 44 violations, most of them `name[prefix]` in older task files plus
the unfinished `proxmox_iso` role. Introduce no new violations, and fix the existing ones in a file
whenever you touch it.

## Conventions

- **Task names**: every task has a `name`. Tasks in any file other than `main.yml` start with the
  file stem: `dotnet48 | Install …`, `windows | Reboot …` (this is `task_name_prefix: "{stem} | "`).
- **Variables**: use `snake_case` and prefix role variables with the role name (`os_basics_…`).
  Registered and internal variables start with `_` (`_result_ipv6`, `_os_basics_dotnet_release`).
  Some older variables lack the prefix and carry `# noqa: var-naming[no-role-prefix]`. Don't copy
  that pattern into new variables.
- **FQCN only**: `ansible.builtin.*`, `ansible.windows.*`, `community.windows.*`, `community.general.*`.
- **OS dispatch**: `tasks/main.yml` only runs `include_tasks` per OS, selected by
  `ansible_facts.os_family`. The actual tasks live in `windows.yml` and `debian.yml`.
- **YAML**: files have no `---` document start (except Molecule files), use `true`/`false`, and quote
  octal modes (`mode: "0644"`). Templates that render to config files start with `# {{ ansible_managed }}`.
- **Idempotency**: set `changed_when` on `command`/`shell` tasks and key reboots off registered
  results. Check installed state first: see `dotnet48.yml`, which compares the registry `Release`
  value instead of using `creates_path`.
- **Comments**: inline comments are written in German, as in the existing code. README, task names
  and commit messages are in English.
- **New role**: add it to the README table, put defaults in `defaults/main.yml`, and if it needs
  collections that `galaxy.yml` does not list yet, add them there and bump `version`.
- **Git**: `main` is protected (PR, 1 code-owner review). Branch first and do not push to `main`.

## Cryptography policy: post-quantum only

All cryptography that this collection configures, generates or relies on must be quantum-resistant.
Where a pure post-quantum algorithm is not yet available, use a **hybrid** that combines a PQC
algorithm with a classical one; it stays secure as long as either algorithm is unbroken. Classical-only
public-key cryptography (RSA, DH/ECDH, ECDSA, Ed25519 used alone) must not be introduced.

| Use | Allowed | Forbidden |
| --- | ------- | --------- |
| Key exchange / KEM | ML-KEM-768/1024 (FIPS 203). Hybrids: `mlkem768x25519-sha256`, `sntrup761x25519-sha512` (SSH), `X25519MLKEM768` (TLS) | `curve25519-sha256`, `ecdh-sha2-*`, `diffie-hellman-*`, RSA key transport |
| Signatures | ML-DSA-65/87 (FIPS 204), SLH-DSA (FIPS 205); LMS/XMSS for firmware | new RSA, ECDSA or Ed25519 keys (see the exceptions below) |
| Symmetric encryption | AES-256-GCM, `aes256-gcm@openssh.com`, `chacha20-poly1305@openssh.com`, Ansible Vault (AES-256) | AES-128, 3DES, RC4, CBC modes |
| Hash / MAC / checksums | SHA-384, SHA-512, SHA3; `hmac-sha2-512-etm@openssh.com` | MD5, SHA-1, and SHA-256 for **new** checksums or MACs |

Rules for code in this repo:

1. **SSH (sshd/ssh templates)**: configure `KexAlgorithms` explicitly with PQ hybrids only, plus
   `Ciphers`/`MACs` from the table. Which hybrids exist depends on the OpenSSH version:
   `mlkem768x25519-sha256` needs ≥9.9 (Debian 13, Ubuntu 25.04+, PVE 9), `sntrup761x25519-sha512`
   needs ≥8.5 (Debian 12, Ubuntu 22.04/24.04, PVE 8). Gate the setting on the installed version and
   validate it with `sshd -t` through the existing `Reload sshd` handler.
2. **TLS downloads** (`get_url`, `win_get_url`, API calls): HTTPS only, keep `validate_certs` on
   (never set it to `false`), and pin every artifact with a checksum. Use `sha512` (or `sha384`) when
   the vendor publishes one. Vendors that only publish SHA-256 (Proxmox ISO, Microsoft NDP) are a
   documented exception: pre-image resistance at 256 bits is still about 128-bit against Grover.
3. **Windows**: enable ML-KEM/ML-DSA via CNG/TLS policy only on systems that support it (Windows
   Server 2025 / Windows 11 24H2 with current updates). Gate it on the OS build and do not break
   older targets.
4. **Secrets**: never commit them in plain text. Use `ansible-vault` (AES-256) or variables that the
   consuming playbook provides, and set `no_log: true` on every task that handles them.
5. **Known gaps, exceptions to the rules above** (state them in a PR when you touch them; do not
   silently "fix" them by switching to another classical algorithm):
   - SSH user and host authentication keys: mainline OpenSSH has no PQ signature key type yet.
     Never hardcode keys in roles; take them from variables such as `proxmox_iso_root_ssh_keys`.
   - WinRM (NTLM/Kerberos/CredSSP) and the Proxmox API TLS depend on the vendor stack.
   - Molecule `molecule.yml` currently contains a plaintext Proxmox API token and an SSH password.
     These must be moved to environment variables or Vault and rotated.

Use the `/pqc-review` skill before finishing any change that involves SSH, TLS, keys, certificates,
checksums, passwords or tokens.

## Skills in this repo

- `/lint`: runs yamllint and ansible-lint the way CI does and compares the result against the baseline.
- `/pqc-review`: audits changed files against the post-quantum cryptography policy above.
- `/new-role`: scaffolds a role that follows the conventions above.
