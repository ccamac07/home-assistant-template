---
name: ha-diagnose
description: Find out why something in the house is behaving the way it is, without changing anything. Use for "X stopped working", "why did X happen", unavailable devices or automations that did not fire.
---

# Diagnose without changing

1. Read `PROJECT_STATE.md`: the cause may be a recorded known problem.
2. Pin down what should happen, what happens instead, and since when.
3. Search the live YAML and the project notes for everything that touches the
   device: automations, scripts, groups, templates, helpers.
4. Follow the chain from the trigger to the device, checking each link with
   `bin/ha-api state`, `history` and `logbook`: did the event arrive, did the
   automation trigger, did conditions pass, did the command reach the device, did
   the device report back?
5. Look for `unavailable` or `unknown` states, renamed or removed entities, power
   or connectivity faults, disabled automations, and anything changed around
   the date it broke (`git log`).
6. If a link can only be checked by a physical action, ask the user to do it once
   and then read the history.
7. Report the cause, the evidence, how sure you are, and the proposed fix. Do not
   call services, reload, restart or edit. Wait for a go-ahead.
