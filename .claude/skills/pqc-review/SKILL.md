---
name: pqc-review
description: Audit Ansible roles, templates and defaults against IT4smart's post-quantum-cryptography-only policy (ML-KEM/ML-DSA/SLH-DSA, PQ hybrids, AES-256, SHA-384+). Use before finishing any change that touches SSH, TLS, certificates, keys, checksums, passwords, tokens or Windows crypto settings, or when asked to check crypto compliance.
---

# Post-quantum cryptography review

The policy is in `.claude/CLAUDE.md` under "Cryptography policy: post-quantum only". This skill
checks a change against it.

## 1. Scope

Review the diff (`git diff main -- roles/` plus untracked files under `roles/`). When asked for a
full audit, review all of `roles/` and `.devcontainer/`.

## 2. Search for crypto-relevant spots

```bash
grep -rnIiE 'ssh-(rsa|dss|ed25519)|ecdsa|rsa|diffie|ecdh|curve25519|KexAlgorithms|Ciphers|MACs|HostKey' roles/
grep -rnIiE 'md5|sha1|sha-1|sha256|checksum' roles/
grep -rnIiE 'validate_certs|https?://|tls|ssl|cert' roles/
grep -rnIiE 'password|secret|token|api_key|private_key' roles/ | grep -v 'no_log'
grep -rnIiE '3des|rc4|aes128|aes-128|cbc' roles/
```

## 3. Classify every finding

| Verdict | Meaning |
| ------- | ------- |
| **OK** | PQC or a PQ hybrid (`mlkem768x25519-sha256`, `sntrup761x25519-sha512`, `X25519MLKEM768`, ML-DSA, SLH-DSA), or AES-256 / SHA-384+. |
| **Exception** | A documented gap: SSH authentication keys (OpenSSH has no PQ signature yet), WinRM, the Proxmox API TLS, and vendor checksums that are only published as SHA-256. Allowed, but name it in the report. |
| **Violation** | Any other classical-only public-key crypto, a weak symmetric algorithm or hash, `validate_certs: false`, plain HTTP, a missing checksum, a plaintext secret, or a task that handles a secret without `no_log: true`. |

## 4. Fix violations

- **sshd**: render a drop-in `/etc/ssh/sshd_config.d/05-pqc.conf` (prefix lower than other
  drop-ins, because sshd uses the first value it finds). Choose the hybrid by version:
  ```yaml
  - name: debian | Get OpenSSH version
    ansible.builtin.command: ssh -V
    register: _ssh_version
    changed_when: false
  # stderr like "OpenSSH_9.2p1 ..." → regex_search('OpenSSH_(\\d+\\.\\d+)', '\\1') | first
  ```
  If the version is 9.9 or later, use `mlkem768x25519-sha256,sntrup761x25519-sha512@openssh.com`.
  If it is 8.5 or later, use `sntrup761x25519-sha512@openssh.com,sntrup761x25519-sha512`. Set
  `Ciphers aes256-gcm@openssh.com,chacha20-poly1305@openssh.com` and
  `MACs hmac-sha2-512-etm@openssh.com`. Older versions have no PQ option: fail with a clear message.
  Always `notify: Reload sshd`, which runs `sshd -t` first.
- **Checksums**: `checksum: "sha512:<hex>"` / `checksum_algorithm: sha512` whenever the vendor
  publishes one.
- **Secrets**: move them to variables supplied by the playbook or by `ansible-vault`, and add
  `no_log: true`. A secret that was already committed must be **rotated**. Say so explicitly; removing
  it from the file does not remove it from git history.
- **Windows PQC (CNG/TLS ML-KEM)**: apply only when
  `ansible_facts.distribution_version is version('10.0.26100', '>=')` (Server 2025 / Win 11 24H2).

Never "fix" a finding by switching from one classical algorithm to another (for example RSA → Ed25519).
If a PQ option does not exist, record it as an exception.

## 5. Report

List every finding as `file:line`, with its verdict (OK / Exception / Violation) and the action
taken or the action required. Finish with `/lint`.
