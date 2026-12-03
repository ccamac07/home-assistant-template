# Threads: one file per larger piece of work

For work longer than one sitting, such as a subsystem built in stages. Small work
needs no thread: its commit is the record. Add one row to
[the hub](../handoff.md) and a file here.

```markdown
# Thread: <deliverable>

**Opened:** YYYY-MM-DD, <why>
**Current step:** <number and name>
**Half-built:** Nothing.
**Live system:** <what is already deployed or switched on>
**Next action:** <one concrete action or decision>
**Required reading:** <exact sections, not whole documents>

<One paragraph defining what done means.>

**This thread does not own:** <neighboring concerns and where they belong>

| # | Step | Status |
|---|---|---|
| 1 | <first step> | Next |
| 2 | <later step> | - |
```

Status is one of **Done** (with date or commit), **Doing**, **Next**, **Blocked**
(on something external), **Gated** (on your decision) or **-**.

- A thread is the plan and where to resume, not a log. Rewrite it in place and
  keep it short: every resuming session reads all of it. Git holds the history.
- Each step ends validated, committed and safe to leave running overnight.
- To close: move lasting knowledge to `PROJECT_STATE.md`, traps or settled, then
  delete the thread and its row.
