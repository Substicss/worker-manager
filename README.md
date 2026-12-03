# cc-workers

Routing rules for Claude Code. At session start the main session loads `rules.md`, which tells it what to do itself, what to hand to a Haiku, Sonnet or Opus worker, and to check each report before saying work is done.

## Installation

| Where | How | What you get |
|---|---|---|
| Claude Code | Plugin | Full routing rules, every session |
| Claude chat | Plugin or instructions | General rules |
| ChatGPT | Custom instructions | General rules |
| Codex and other agents | `AGENTS.md` | General rules |

"General rules" means the text below the second `---` line in [SKILL.md](skills/work-rules/SKILL.md).

### Easy install with an agent

Paste this into a coding agent that can read web pages and edit files:

```
Install the rules from https://github.com/Substicss/cc-workers for the tool you are running in.
Read its README first. Show me what you will change and wait for my OK.
Add to my existing instruction files; do not overwrite them.
```

### Claude Code

Run these one at a time:

```
/plugin marketplace add Substicss/cc-workers
/plugin install cc-workers@cc-workers
```

Restart Claude Code afterwards. The rules use the `ponytail` and `napkin` skills if you have them. They are not included.

### Claude chat

- **Every chat:** paste the general rules into Settings, in your instructions for Claude.
- **Only when relevant:** download this repository as a ZIP and add it as a plugin from the Customize page. Chat uses the `work-rules` skill but does not run the routing hook.

### ChatGPT

Paste the general rules into custom instructions.

If the field is limited to 1,500 characters, use this:

```
Work out what "done" means first. Ask only if a wrong guess would be costly.
Make the smallest change that fully solves the task. Read before changing. Match the existing style.
Never invent facts, APIs or results. If unsure, check or say so.
Match effort to the task. Keep research focused.
Debugging: reproduce, find the root cause, change one thing at a time. Never weaken tests.
After two failed attempts, try a different approach or tell me what is blocking.
Verify before saying done, and say what was not checked.
Ask before anything hard to undo. Never expose secrets.
Lead with the result. Keep it short and plain.
```

### Codex

Add the general rules to `~/.codex/AGENTS.md` (on Windows, `%USERPROFILE%\.codex\AGENTS.md`).

### Other agents

- **Agents that read `AGENTS.md`** (such as Cursor, GitHub Copilot and Gemini CLI): add the general rules to `AGENTS.md` in your project's top folder. Some need a setting turned on.
- **Agents that support skills:** copy the `skills/work-rules` folder into the tool's skills folder.
- **Anything else:** paste the general rules into the system prompt.

## What it covers

- **Routing:** Haiku for simple work, Sonnet for normal coding, Opus for hard or risky work. Never Fable.
- **Effort:** high is the normal ceiling. Research always runs at low.
- **Escalation:** two failures move a task up one tier.
- **Delegation:** every worker gets a goal, files, constraints and a way to check the result.
- **Quality and safety:** debugging, verification, and asking before anything hard to undo.

## Requirements

Setting effort per worker needs Claude Code v2.1.292 or later.

## Limits

These are instructions Claude is asked to follow, not enforced restrictions. They do not change the model or effort of your main session.

## Customisation

Edit `rules.md` to change the routing. Keep it under 10,000 characters, or Claude Code will not load all of it at session start.
