# Home Assistant with an AI coding agent: a starter template

Ask an AI agent to find out why something in your home misbehaves, plan new
behavior with you, and make the change carefully, with history you can undo.

This is a starting point, not a set of automations. It assumes no particular
devices. The agent runs on your computer, not inside Home Assistant.

## Start here

**[Getting started](docs/getting-started.md)** walks you from nothing to your first
question. It is written for macOS, Claude Code (paid) and Home Assistant OS, with
notes for other setups.

## What you can then ask

| You say | It does |
|---|---|
| "[Something] stopped working. Why?" | Traces the cause, changes nothing |
| "I want [devices] to behave differently when [situation]." | Checks for conflicts, asks, proposes a plan |
| "Build step 1." | Edits, validates, has you reload, verifies, records, commits |
| "Add [something] to my dashboard." | Shows the plan, backs up, saves |
| "Is anything broken?" | Reports, changes nothing |

## Keep your copy private

Once filled in, it describes your house: devices, schedules, habits. Share the
empty template, never your copy.

## What is inside

`AGENTS.md` (the agent's rules), `.claude/` (procedures and permission limits),
`bin/` (three small helper scripts), `PROJECT_STATE.md` (your home's notes) and
`docs/` ([prompting](docs/prompting.md),
[working with agents](docs/working-with-agents.md),
[automation design](docs/automation-guide.md)).

## License

[MIT](LICENSE). It comes with no warranty: you are responsible for what runs in your
house.
