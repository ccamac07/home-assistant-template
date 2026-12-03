---
name: ha-change
description: Safely change live Home Assistant YAML - drift check, edit, validate, reload, verify on the real system, mirror, record and commit. Use for any approved edit to the live configuration.
---

# Changing the live configuration

The live path is in `AGENTS.md`. Stop at the first failure and report it.

1. `git status`. Changes you did not make are the user's; leave them.
2. `bin/ha-api ping`, then `bin/snapshot-ha-config --check <live dir>`. Drift means
   the live system changed outside Git: show it and resolve it first.
3. Read the whole live file being changed. Note the current states you will
   compare against, and how to roll back.
4. Make the smallest coherent edit to the live file, preserving the rest. Give
   automations stable ids. Handle `unknown` and `unavailable`.
5. `bin/ha-api check-config`, unpiped. Non-zero exit: fix or revert. Do not go on.
6. Activate it. The helpers cannot reload or restart, by design: follow the
   "Reload and restart" line in `PROJECT_STATE.md`. If it is missing, ask the user
   to do it: Settings > System > power icon > Quick reload, or Restart Home
   Assistant when a reload does not apply the change. Say which one, warn what a
   restart interrupts, and wait for them to confirm before verifying.
7. Verify the real behavior: states, a trace or logbook entry, and the physical
   device where it matters. Say what you could not verify.
8. Add a new file to `ha-config/allowlist.txt` if you made one, then
   `bin/snapshot-ha-config <live dir>`.
9. Read the diff. Update `PROJECT_STATE.md` if behavior or intention changed.
10. Commit exactly this task's files. Report the commit, validation, activation and
    what remains unverified.
