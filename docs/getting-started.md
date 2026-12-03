# Getting started

From nothing to your first question. Follow the steps in order and do not go on
until each check passes.

**This page is written for macOS, Claude Code and Home Assistant OS.** For anything
else, read [other setups](#other-setups) first; those paths are less tested.

## Before you start

- A working Home Assistant that you administer, on your own network.
- A Mac on that network, running a recent macOS.
- A paid Claude plan or API account. The free plan does not include Claude Code
  ([setup docs](https://code.claude.com/docs/en/setup)).
- Know what you are granting: the agent will be able to read your home's data and,
  with your approval, change how it behaves.

Commands below go in the **Terminal** app, one block at a time.

## 1. Back up Home Assistant

In Home Assistant: **Settings > System > Backups**. Turn on automatic backups, keep
a copy somewhere other than the Home Assistant machine, and save the emergency kit
([backup docs](https://www.home-assistant.io/common-tasks/general/#backups)).
Nothing in this template replaces a backup.

**Check:** a backup is listed, and you know where the emergency kit is.

## 2. Install the tools

Install [Homebrew](https://brew.sh), following the "Next steps" it prints. Then:

```sh
brew install git jq node
```

Install Claude Code ([quickstart](https://code.claude.com/docs/en/quickstart)):

```sh
curl -fsSL https://claude.ai/install.sh | bash
```

If you have never used Git, tell it who you are. Any name and address will do for
a repository that stays on your computer:

```sh
git config --global user.name "Your Name"
```

```sh
git config --global user.email "you@example.com"
```

**Check:** open a new Terminal window. Each of these prints a version, and Node is
22 or higher:

```sh
git --version && jq --version && node --version && claude --version
```

## 3. Make your own copy

Download the template (on GitHub: **Code > Download ZIP**) and unzip it. These
commands assume the folder is in Downloads and is named `home-assistant-template`;
change that part if yours differs, for example with `-main` on the end.

```sh
cp -R ~/Downloads/home-assistant-template ~/Documents/my-home
```

```sh
cd ~/Documents/my-home && rm -rf .git && git init && chmod +x bin/*
```

Files whose names start with a dot are hidden in Finder. They are there.

**Check:** `ls -a` shows `.claude`, `.ha.env.example`, `AGENTS.md` and `bin`.

## 4. Connect to your configuration files

In Home Assistant ([file access docs](https://www.home-assistant.io/common-tasks/os#configuring-access-to-files)):

1. **Settings > Apps**, install **Samba share**.
2. On its **Configuration** tab, set a username and a strong password. These are
   new, not your Home Assistant login. Keep the `config` share enabled.
3. On its **Info** tab, select **Start**.

On the Mac: Finder, **Go > Connect to Server**, enter
`smb://homeassistant.local` (or `smb://` and your Home Assistant's IP address),
sign in and choose `config`.

**Check:** this prints the file's path, not an error:

```sh
ls /Volumes/config/configuration.yaml
```

The share disconnects after a restart and sometimes after sleep. Reconnect the same
way. Never create a folder of that name yourself.

## 5. Create the agent's token

The token's user **must be an administrator**: checking the configuration and
saving dashboards both require it. That makes the token as powerful as you are.

1. Make a separate user for the agent, so you can switch it off without touching
   your own: **Settings > People**, **Users** tab, add a user with the
   **Administrator** switch on. (You can use your own account instead.)
2. Sign in as that user, open the user profile, go to **Security**, and create a
   long-lived access token. Copy it now: it is shown once.

Back in Terminal, in your copy:

```sh
cp .ha.env.example .ha.env && chmod 600 .ha.env && open -e .ha.env
```

Put your address after `HA_URL=` (for example `http://homeassistant.local:8123`)
and the token after `HA_TOKEN=`. Save and close. Never paste the token into a chat,
and keep your backup encryption key out of this file.

Giving Home Assistant a fixed address in your router saves trouble later.

**Check:**

```sh
bin/ha-api ping
```

prints `{"message":"API running."}`, and

```sh
bin/ha-api check-config
```

prints a result containing `"valid"`.

## 6. First session

```sh
cd ~/Documents/my-home && claude
```

Sign in when asked, and trust the folder if asked: it is your copy. Then type each
of these in Claude Code:

```text
/add-dir /Volumes/config
```

```text
/ha-setup
```

The agent asks to run things; read what it asks before approving. Do not switch off
permission prompts.

It will check that the share and the token belong to the same house, ask you a few
questions one at a time, fill in the blanks in `AGENTS.md` and `PROJECT_STATE.md`,
copy your configuration files into the repository and commit them. It changes
nothing in Home Assistant.

**Check:** no `TEMPLATE` lines are left, and `git log --oneline` shows a commit.

## 7. Ask your first question

Start with something that cannot change anything:

```text
Is anything broken or unavailable? Just report, do not change anything.
```

When you want a change, the shape is: you describe it, it proposes, you approve, it
edits and checks. It then asks you to reload or restart (**Settings > System**,
power icon) and verifies the result. [Prompting](prompting.md) has more examples.

You can ignore the rest of `docs/` until you need it. The automation design guide
is reference for the agent more than reading for you.

## Other setups

- **Home Assistant Container:** skip Samba; use the folder mapped to `/config`.
  Restart from your container tool if the UI cannot.
- **Windows:** run everything inside WSL, install the tools there, and mount the
  `config` share so WSL can see it. Use that path wherever this page says
  `/Volumes/config`.
- **Linux:** install the tools with your package manager and mount the share.
- **Codex or another agent:** point it at `AGENTS.md` and ask it to follow
  `.claude/skills/ha-setup/SKILL.md`. `.claude/settings.json` does not apply to it,
  so set its own limits.

Never expose the share or the API to the public internet for a hosted agent.

## If something fails

| Symptom | Try |
|---|---|
| `command not found` | Open a new Terminal window; redo the step 2 instructions Homebrew printed |
| Host name does not resolve | Use the IP address in `HA_URL` |
| `401` from `ping` | Wrong address or token; delete the token and make a new one |
| `ping` works, `check-config` refused | The token's user is not an administrator |
| `/Volumes/config` missing | Reconnect the share (step 4) |
| A change had no effect | Was it reloaded or restarted? Is the file included? |
| Mirror differs before you start | Something changed outside the agent: resolve that first |
| Agent ignores the rules | Start `claude` inside your copy; ask it to summarize its rules |

## Removing access

Delete the token (or the agent's user), change the Samba password and clear the
agent's saved approvals.
