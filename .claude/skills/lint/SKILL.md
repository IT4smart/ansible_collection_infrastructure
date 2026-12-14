---
name: lint
description: Run yamllint and ansible-lint on the collection's roles exactly as the GitHub CI does, and report only violations that are new compared to the main branch. Use after editing any role, template or defaults file, or before committing.
---

# Lint the collection

1. Run both linters from the repository root:

   ```bash
   yamllint -c .yamllint roles/
   ansible-lint -c .ansible-lint roles/ 2>&1 | tail -40
   ```

   ansible-lint runs with `offline: true` and the `production` profile. A "Failed: N failure(s)" line
   at the end means violations were found even when the exit code is 0.

2. The baseline on `main` is not clean (about 44 violations, mostly `name[prefix]`). To see only
   what your change adds, lint the changed files and compare them against `main`:

   ```bash
   git diff --name-only main -- roles/ ; git ls-files --others --exclude-standard roles/
   ansible-lint -c .ansible-lint <changed files>
   ```

3. Fix every violation in the files you changed, the older ones included. Common fixes:
   - `name[prefix]`: tasks outside `main.yml` must start with `<file stem> | `.
   - `risky-file-permissions`: add `mode: "0644"` (or stricter, such as `"0600"` for secrets).
   - `no-changed-when`: add `changed_when:` to `command`/`shell` tasks, for example
     `changed_when: false` for read-only checks.
   - `var-naming[no-role-prefix]`: rename the variable to `<role>_…`. Use `# noqa` only for existing
     public variables, because renaming those would break consumers.
   - `no-handler`: replace `when: x.changed` with `notify:` and a handler.

4. Report the remaining counts before and after the change. Do not claim that lint is clean unless the
   summary line says it passed.
