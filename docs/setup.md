# Setup: the parts you do yourself

Do these before giving an agent access. Treat that access as access to your home.

## 1. Back up

Settings > System > Backups: turn on automatic encrypted backups, keep a copy off
the Home Assistant machine, and store the emergency kit somewhere safe. Git is not
a backup: it holds only a few YAML files.
[Backup docs](https://www.home-assistant.io/common-tasks/general/#backups).

## 2. A stable address

Give Home Assistant a fixed address in your router, and note its URL and IP.

## 3. Mount the configuration

On Home Assistant OS, install the Samba share app (Settings > Apps), set a strong
password, and connect to the `config` share (macOS Finder: Go > Connect to Server,
`smb://YOUR_HA_HOST`). Typical paths: `/Volumes/config` on macOS, a mapped drive on
Windows, `/mnt/z` under WSL, your chosen mount on Linux.

With Home Assistant Container, use the folder already mapped to `/config`. For any
other install type, find where its configuration folder is and how to check it.
[File access docs](https://www.home-assistant.io/common-tasks/os#configuring-access-to-files).

Never expose the share or the API to the public internet for a hosted agent.

## 4. Create a token

Ideally make a separate Home Assistant user for the agent. In that user's profile,
create a long-lived access token. Then, in this folder:

```sh
cp .ha.env.example .ha.env
```

Edit `.ha.env` in a text editor, then:

```sh
chmod 600 .ha.env
```

Never paste the token into a chat. Keep your backup encryption key out of this
file. A token has the full authority of its user; revoke it if it leaks.
[Token docs](https://developers.home-assistant.io/docs/auth_api/#long-lived-access-token).

Check it:

```sh
bin/ha-api ping
```

## 5. Give the agent its boundaries

Open this folder as the project. Add the mounted configuration folder as a second
folder only (Claude Code: `/add-dir YOUR_LIVE_CONFIG_DIR`). Start with a mode that
asks before acting. Never use a bypass-all-permissions mode for this.

- **Claude Code** reads `CLAUDE.md`, which imports `AGENTS.md`, and picks up the
  skills and `.claude/settings.json`.
- **Codex** reads `AGENTS.md`; the skills are plain Markdown it can follow.
  [AGENTS.md docs](https://learn.chatgpt.com/docs/agent-configuration/agents-md).
- **Other agents:** point their instruction file at `AGENTS.md`, do not copy it.
  The permission file does not apply to them: set their own limits.

## 6. Run `ha-setup`

It proves the API and the share are the same house, makes the first mirror and
fills in the notes.

## If something fails

| Symptom | Check |
|---|---|
| Host name does not resolve | Try the IP in `HA_URL`; check the agent's network permission |
| `401 Unauthorized` | Wrong URL or user; revoke the token and make a new one |
| API works, share missing | Remount; never create a local substitute folder |
| Valid YAML, no change in behavior | Reload or restart needed; is the file included? |
| Mirror differs before you start | Something changed outside the agent: resolve it first |
| Agent ignores the rules | Is it started in this folder? Ask it to summarize them |

## Retiring access

Revoke the token, change the share password and review the agent's saved approvals.
