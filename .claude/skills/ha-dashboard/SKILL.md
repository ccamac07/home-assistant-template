---
name: ha-dashboard
description: Read or change a UI-managed Home Assistant dashboard (Lovelace views and cards) through the websocket API with a backup first. Use for adding or editing dashboard views and cards.
---

# Dashboards

UI dashboards are not in the YAML. Never edit `.storage`. A YAML-mode dashboard is
an ordinary file: use `ha-change` instead.

1. `bin/ha-dashboard list` to find the dashboard's URL path (`default` for the
   main one).
2. `bin/ha-dashboard get URL_PATH > <temporary file>`.
3. Check every entity you plan to show exists (`bin/ha-api state`).
4. Describe the view or cards and get the user's agreement. Judging the look is
   theirs: change what they ask, one thing at a time.
5. Edit a copy of the JSON. Add to it; leave other views untouched.
6. Fetch again just before saving: if the user edited it in the UI meanwhile,
   redo your change on the new version. Saving replaces the whole dashboard.
7. `bin/ha-dashboard save URL_PATH <file>`. It writes the previous version to
   `archive/` first.
8. `get` again to confirm, ask the user to look, note the change in
   `PROJECT_STATE.md` and commit it with the backup.

To undo, `save` the backup file.
