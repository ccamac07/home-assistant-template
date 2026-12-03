---
name: ha-health
description: Read-only health check of the Home Assistant setup and this repository - drift, validity, unavailable devices, disabled automations, stale notes, backups. Use for periodic reviews or after an upgrade.
---

# Health check

Change nothing. Report findings ranked by risk, each with its evidence.

1. `bin/ha-api check-config`.
2. `bin/snapshot-ha-config --check <live dir>`.
3. From `bin/ha-api states`, list `unavailable` and `unknown` entities, low
   batteries where devices report them, and automations that are off. Filter with `jq`; do not dump it all.
4. Compare `PROJECT_STATE.md` with what is live: claims that are now false, and
   known problems that are fixed.
5. `git status`, and `git ls-files` for anything that should never be tracked.
6. Ask the user to confirm what you cannot see: a recent off-device backup, the
   emergency kit, and which tokens still exist.
7. After a major upgrade, also test `bin/ha-dashboard list`.
