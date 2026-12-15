---
name: guide
description: Explain the SkillOpt-Sleep plugin, its commands, and which actions change project files or scheduling.
disable-model-invocation: true
---

# SkillOpt-Sleep guide

Answer in the user's language using the catalog below. This is a documentation
command. Explain the actions without invoking tools or starting a sleep cycle.

- **`skillopt-sleep` skill** guides Claude through a cycle that finds recurring
  tasks in past sessions, compares candidate instructions with the current
  instructions on held-out tasks, and prepares changes to skills or project memory.
- **`skillopt-sleep:skillopt-sleep` command** manages that cycle. Its default
  action is `status`.
- **`skillopt-sleep:skillopt-sleep-handoff` command** runs the cycle with the
  session handling model work through isolated subagents. It accepts `run`
  and `dry-run` and defaults to `run`.

| Action | What it does |
| --- | --- |
| `status` | Shows the cycle history and latest staged proposal. |
| `harvest` | Finds recurring tasks in past sessions. |
| `dry-run` | Runs a preview and produces a report without staging changes. A real backend can use model budget. |
| `run` | Runs the full cycle and stages proposals for review by default. |
| `adopt` | Applies reviewed staged changes to the target files and backs up the previous files. |
| `schedule` / `unschedule` | Adds or removes a scheduled cycle. |

Use `status` to inspect the current state. For a preview without model calls,
select the `mock` backend explicitly. Follow the project's authorization and
review rules for model runs, scheduling, and adoption.
