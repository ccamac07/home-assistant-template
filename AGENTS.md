# Home Assistant: agent instructions

<!-- TEMPLATE: `ha-setup` fills in the lines marked TEMPLATE. -->

- Live configuration (the authority): `TEMPLATE_LIVE_CONFIG_DIR`
- This repository: TEMPLATE_PROJECT_DIR. Work here, never in a second copy made
  for one agent's convenience.

## Assume nothing about the home

Find out what exists from the live system and the user. Do not assume any device,
room, integration, person or routine because a document here uses it as an example.

## Read only what the task needs

Start with this file and [PROJECT_STATE.md](PROJECT_STATE.md). The rest is on
demand: search headings first (`grep -n '^##' <file>`), then read the section.

| When | Read |
|---|---|
| Finding out why something happens | `.claude/skills/ha-diagnose/SKILL.md` |
| Wanting new or different behavior | `.claude/skills/ha-design/SKILL.md` |
| Changing live YAML | `.claude/skills/ha-change/SKILL.md` |
| Changing a dashboard | `.claude/skills/ha-dashboard/SKILL.md` |
| Checking the system is healthy | `.claude/skills/ha-health/SKILL.md` |
| Designing or reviewing an automation | [docs/automation-guide.md](docs/automation-guide.md) |
| Work spanning more than one session | [docs/threads/README.md](docs/threads/README.md) |
| Reviving an idea, or before a structural change | [settled](docs/settled.md), [traps](docs/traps.md) |

## What a request authorizes

- A question or a diagnosis authorizes reading, not changing.
- "Plan" or "design" authorizes documents, not live edits.
- "Build" or "fix" authorizes the change through verification and a commit.
- Do exactly the task named, then stop and report. A problem found on the way is
  reported, not chased.
- Ask before anything that affects safety or security (anything that controls
  access, protection, or equipment that can cause harm or damage), deletes
  something, or goes beyond what was asked.
- When you must stop, ask every open question in that one stop. Never ask what a
  file, the live system or an earlier answer already settles.

## Live system

- Check the share is mounted and the API answers for the same house before editing.
- Validate with `bin/ha-api check-config` and gate on its exit code, never on a
  pipe. Never reload, restart, mirror or commit an invalid change.
- Reload the narrowest component that applies the change; restart only if needed.
- A change is done when the real behavior is verified, not when YAML is valid.
- One session writes to the live system at a time.
- Never edit `.storage` or the databases. UI-managed things go through the UI or a
  supported API.
- Never read, print, copy or commit `.ha.env`, `secrets.yaml`, tokens, `.storage`,
  databases, logs or backups. The helpers load the token themselves.

## Records and Git

- Truth order: the live system, then live YAML, then `PROJECT_STATE.md`, then
  other documents. A stale document never overrides what the house does.
- Update `PROJECT_STATE.md` when behavior or intention changes. One fact has one
  owner; link to it instead of copying it.
- After a validated, completed change, commit it without asking. Stage exact paths
  and read the staged diff. Changes you did not make belong to the user.
- Never amend, reset, rebase, force-push or push unless asked.

## Working habits

- Give every command that can hang a timeout. No unbounded wait loops.
- Never recursively delete a path built from variables.
- Report plainly: what changed, what was verified, what was not.
- A rule that must hold in later sessions is written here with its reason, not
  left to an agent's memory. Retire a rule that costs more than it prevents.

## House rules

<!-- TEMPLATE: your household's own rules, each as "what must hold, because why".
Leave the section empty if you have none. -->

- TEMPLATE
