---
name: ha-design
description: Plan new or changed home behavior before any live edit, or evaluate and retire a feature. Use for "I want the house to...", schedules, modes, overrides, or judging how an experiment went.
---

# Design before building

No live changes in this skill. Output is a plan the user approves.

1. Inventory what already drives the same devices: automations, modes, helpers,
   schedules, schedules inside the devices themselves. Name every overlap.
2. Ask, with a suggested default for each:
   - Which situations must it cover (other times of day or year, nobody home,
     exceptions the user knows of)? Do not build for only the one in front of you.
   - Automatic, manual, or automatic with an override?
   - How long does an override last, and what ends it?
   - What happens on restart, power loss or a missing sensor?
   - What must never happen?
3. Read the relevant parts of `docs/automation-guide.md`.
4. Present starting values as a table the user can correct.
5. Split into stages that are each safe to leave running, each with how it will be
   verified, how to turn it off and what would count as success.
6. Anything spanning sessions becomes a thread (`docs/threads/README.md`).

## Evaluating or retiring

Judge a running feature from history against the success measure, and recommend
keep, tune or retire. When retiring: disable it, remove its helpers and plan
entries as approved, and record why in `docs/settled.md`.
