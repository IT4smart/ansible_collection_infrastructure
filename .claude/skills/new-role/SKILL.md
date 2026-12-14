---
name: new-role
description: Scaffold a new Ansible role in the it4smart.infrastructure collection following its conventions (OS dispatch, role-prefixed variables, stem-prefixed task names, README and galaxy.yml updates). Use when asked to add or create a role.
---

# Create a new role

The argument is the role name in `snake_case`, for example `/new-role backup_agent`.

1. Create the layout. Add only the directories the role needs:
   ```
   roles/<role>/defaults/main.yml   # all public variables, prefixed <role>_
   roles/<role>/tasks/main.yml      # dispatch only
   roles/<role>/tasks/windows.yml   # optional
   roles/<role>/tasks/debian.yml    # optional
   roles/<role>/handlers/main.yml   # optional
   roles/<role>/templates/*.j2      # config templates start with "# {{ ansible_managed }}"
   ```
   Do not put `---` at the start of role YAML files.

2. `tasks/main.yml` follows the existing pattern:
   ```yaml
   - name: Windows
     ansible.builtin.include_tasks: windows.yml
     when: ansible_facts.os_family == "Windows"

   - name: Debian | Ubuntu
     ansible.builtin.include_tasks: debian.yml
     when: ansible_facts.os_family == "Debian"
   ```

3. In `windows.yml` / `debian.yml`, every task name starts with the file stem (`windows | …`,
   `debian | …`). Use FQCN modules, `become: true` for privileged Debian tasks, quoted `mode`, and
   `changed_when` on commands.

4. Defaults must not contain real secrets, IPs or hostnames. Mark required inputs with a comment and
   check them early with `ansible.builtin.assert`.

5. Any cryptography must follow the post-quantum policy in `.claude/CLAUDE.md`. Run `/pqc-review`.

6. Add a row to the roles table in `README.md`. If you use a new collection, add it to
   `galaxy.yml` `dependencies` and bump `version` (patch for fixes, minor for a new role).

7. Run `/lint`. The new role must have zero violations.
