# Home Assistant with an AI coding agent: a starter template

A private repository layout, three small scripts, agent rules, skills and prompts
for running your own Home Assistant with an AI coding agent. It holds no house's
configuration and assumes no particular devices: you and your agent fill it in from
yours.

The agent runs on your computer, not inside Home Assistant. It reads runtime state
through the API, edits YAML through a mounted `/config`, and keeps the history and
the reasons in this repository.

## Start here

1. Copy this folder to a new private location and make it your own repository:

   ```sh
   cp -R home-assistant-template my-home
   cd my-home && rm -rf .git && git init
   ```

2. Do the parts only you can do in [docs/setup.md](docs/setup.md): backups, the
   file share, the access token.
3. Open the folder in your agent and run the `ha-setup` skill (in Claude Code,
   type `/ha-setup`; in another agent, ask it to follow
   `.claude/skills/ha-setup/SKILL.md`).
4. From then on, ask for what you want. [docs/prompting.md](docs/prompting.md)
   shows how.

You need Git, `curl`, `jq`, Node 22 or newer (for dashboards) and an agent that
can work in a local folder and run commands.

## What is here

| Path | What it is |
|---|---|
| `AGENTS.md` | The rules every agent session loads (`CLAUDE.md` imports it) |
| `PROJECT_STATE.md` | What YAML cannot tell you: intentions, decisions, known problems |
| `.claude/skills/` | Step-by-step procedures: set up, diagnose, design, change, dashboards, health |
| `.claude/settings.json` | Enforced limits: what runs without asking, what is never read |
| `bin/ha-api` | Read-mostly API helper and configuration check |
| `bin/ha-dashboard` | Read and save UI dashboards, backing up first |
| `bin/snapshot-ha-config` | Mirror allowlisted YAML into `ha-config/` |
| `docs/` | Setup, prompting, working habits, automation design, work in progress |
| `examples/` | Optional personal preferences for your agent |

## Keep it private

Once filled in, this repository describes your house: devices, schedules, habits.
Share the empty template, never your copy.

## License

[MIT](LICENSE). It comes with no warranty: you are responsible for what runs in your house.
