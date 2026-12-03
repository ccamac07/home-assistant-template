---
name: ha-setup
description: First run of this template against a new Home Assistant - prove access, interview the user, make the first mirror and fill in every TEMPLATE line. Use only while TEMPLATE markers remain in AGENTS.md or PROJECT_STATE.md.
---

# First-time setup

Read-only toward Home Assistant throughout. The user's own steps are in
`docs/getting-started.md`; if backups, the share or `.ha.env` are missing, say which and stop.

1. `bin/ha-api ping` and `bin/ha-api config`. Never open `.ha.env`.
2. Get the live config path. Confirm it holds `configuration.yaml` and is the
   mounted share. Prove it is the same house as the API: compare facts both show
   (time zone, location name, an automation's alias against its entity).
3. Run `bin/ha-api check-config`. If `ping` works but this is refused (`401` or
   `403`), the token's user is not an administrator: say so and stop. If the
   existing configuration is already invalid, report it and stop.
4. Read `configuration.yaml` to find the files and packages this installation
   includes. Add those that exist to `ha-config/allowlist.txt`, inspecting each for
   secrets first.
5. List what the installation actually has (domains and areas from the API) and
   assume nothing beyond it. Then interview the user, one question at a time, only
   for what the system cannot tell you: what matters most, manual-control expectations, safety limits, what
   is broken or unwanted.
   Also ask who reloads and restarts. The default: the user does, in the UI, when
   you ask (Settings > System > power icon > Quick reload, or Restart Home
   Assistant). Record the answer on the "Reload and restart" line.
6. Fill every `TEMPLATE` line in `AGENTS.md` and `PROJECT_STATE.md` with verified
   facts. Delete those that do not apply; leave no placeholder.
7. `bin/snapshot-ha-config <live dir>`, then read every copied file for secrets,
   addresses or coordinates before staging.
8. `git check-ignore .ha.env` must print it. Commit the baseline.
9. Report what you found, including problems, without fixing them.
