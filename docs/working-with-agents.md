# Working with AI agents

Habits that keep this reliable. The agent's own rules are in
[AGENTS.md](../AGENTS.md); this page is for the person.

## Instructions, procedures, limits

| Kind | Where | When the agent sees it |
|---|---|---|
| Rules that always apply | `AGENTS.md` | Every session |
| Procedures for one kind of task | `.claude/skills/` | When the task matches |
| Facts and intentions | `PROJECT_STATE.md`, `docs/` | When needed |
| Hard limits | `.claude/settings.json` | Enforced, not read |

Keep `AGENTS.md` short: it is re-sent with every message, so long files cost money
and speed and get followed less well. Move detail into a skill or a document.

## Sessions

- One task per session. Start a fresh one when the subject changes.
- Do not rely on a chat transcript or an agent's memory. If the next session needs
  it, it belongs in a file.
- Have a broad search or investigation done by a subagent that returns only the
  conclusion, so the main session stays small.
- For a thread with several steps, one session can coordinate and give each step
  its own session, checking each commit before starting the next. Use a cheaper
  model for the step sessions unless a step needs a stronger one.
- When you hand a prompt to another session or person, ask for it in a code block.

## Branches

Most house changes are small and go straight to `main`, because `main` mirrors
what is live. If you work on a branch (documentation, a risky rewrite of the
mirror or scripts), give it its own `git worktree`; never switch the shared folder
to another branch while another session may be using it. A branch does not isolate
the live system: there is only one house.

## When the agent gets it wrong

Correct it once in chat. If it should never happen again, ask the agent to add the
rule to the file that owns it, with the reason. If it can be enforced by a script
or a permission rule, do that instead of writing it down.

## Looks

For anything judged by eye, such as a dashboard, ask for the options and what each
costs, pick one, change one thing at a time and look. Do not let the agent iterate
on its own taste.
