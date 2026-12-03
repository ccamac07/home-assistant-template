# Prompting

Words in [brackets] are yours to replace. Nothing here assumes what you own.

## What a good request contains

1. **The outcome**, in household terms, not YAML. "[Device] should
   [do what] when [situation]."
2. **What you observed**, with when. "[Control] stopped
   working about [how long] ago."
3. **How far to go**: look, plan, or build.
4. **What must stay true**: manual control, times it must not run, things not to touch.

You do not need to know the entity names or the cause. Let the agent find out.

## First session

```text
Use the ha-setup skill. Interview me one question at a time for anything you
cannot find out yourself. Change nothing in Home Assistant.
```

## Diagnose

```text
[What should happen] stopped happening about [how long] ago. Find out why. Do not
change anything yet.
```

If the first answer is not convincing: `Check again, and show me the evidence.`

## Design before building

```text
I want [devices] to behave differently depending on [conditions]. Review what we
already have that touches them, then propose a plan. Ask me what you need, with
your suggested default for each. No live changes until I approve.
```

Useful follow-ups:

```text
Show the defaults as a table I can correct.
```

```text
Does this conflict with anything we already built?
```

```text
How do I override this by hand, and when does automation take back over?
```

## Build

```text
Build the approved plan, step 1 only, with those defaults. Validate, verify on the
real devices, update the project notes and stop.
```

## Evaluate and retire

```text
Evaluate how [feature] has performed since we turned it on, from history.
Recommend keep, tune or retire. Do not change it yet.
```

```text
Retire it: disable it, remove it from the plan and record why in settled, so we do
not rebuild it by accident.
```

## Dashboards

```text
Add a view to [dashboard] showing [what you want to see] and the controls for it. Show me the layout before saving it.
```

## Close the session

```text
Update the project notes with anything the next session needs, and tell me what is
still unverified.
```

## Habits that help

- Say "just look" or "go ahead" explicitly.
- Answer several open questions in one message.
- Name what you abandoned, so it is not rediscovered.
- Ask "wait, can't you ...?" when told something is impossible: there may be a
  supported API the agent did not try first.
