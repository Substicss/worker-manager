# worker-manager

One skill that tells your AI how to work: which model takes which job, how much effort to spend, when to move up, how to check results and what to ask before doing.

## Install

### Claude Code (one line)

Works in PowerShell, macOS and Linux:

```
git clone https://github.com/Substicss/worker-manager "$HOME/.claude/skills/worker-manager"
```

Restart Claude Code. It then works in all your projects.

Claude loads a skill when it looks relevant. To have it used every time, add this line to `~/.claude/CLAUDE.md`:

```
Always use the worker-manager skill.
```

Update later with:

```
git -C "$HOME/.claude/skills/worker-manager" pull
```

### Claude chat

1. Download [SKILL.md](SKILL.md).
2. Put it in a new folder called `worker-manager`.
3. Compress that folder to a ZIP.
4. In Claude, go to Customize > Skills, click "+", then "Create skill", then "Upload a skill".

Code execution must be turned on.

### Codex

```
git clone https://github.com/Substicss/worker-manager "$HOME/.agents/skills/worker-manager"
```

### ChatGPT and other AI tools

If the tool supports skills, add the `worker-manager` folder there. If it reads `AGENTS.md` or has a system prompt, paste in [SKILL.md](SKILL.md) below its header.

ChatGPT custom instructions are too small for the full file, so paste this instead:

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

## What it does

- **Routing:** Haiku for simple work, Sonnet for normal coding, Opus for hard or risky work. Never Fable.
- **Effort:** high is the normal ceiling. Research runs at low.
- **Escalation:** two failures move a task up one tier.
- **Quality and safety:** root-cause debugging, verified results, and asking before anything hard to undo.

In Claude Code it also uses [ponytail](https://github.com/DietrichGebert/ponytail) and [napkin](https://github.com/blader/napkin). If one is missing, it offers to install it and waits for your OK.

## Limits

These are instructions, not enforced restrictions. Routing only works where your tool can run other agents.
