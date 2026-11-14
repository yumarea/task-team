# Task Team

Task Team is an Agent Skill for coordinating subagents and independently reviewing the integrated result. It works in ordinary folders and in AICG-managed repositories.

## Install

Place the Skill folder under a Skill root supported by your client. For example, clone it to `~/.codex/skills/task-team` for personal use in Codex:

```sh
git clone https://github.com/YangYuHai-7/task-team.git ~/.codex/skills/task-team
```

The Skill description lets clients discover it from the task itself. In clients that use project or user instructions for routing, direct the assistant to assess each task and use Task Team automatically for nontrivial work or when delegation can materially improve speed or quality. AICG-managed repositories can get the Skill through the AICG initialization and sync flow. If a project already has a manually installed copy at the generated client path, move it to the client’s user-level Skill directory before running AICG.

## Use

Describe what you want done in any language. Task Team applies when the work is nontrivial or when splitting it up can materially improve speed or quality. For example, ask for a recommendation that weighs competing proposals against several sources and constraints. A quick fact check or a small edit goes directly to the main assistant. You can still explicitly ask for a team, say `组队`, or ask the assistant to work solo.

The client runs the subagents. One execution subagent and one independent reviewer can cover a task with a single execution assignment. Larger teams are used when separate assignments add value. The Skill's [workflow](references/workflow.md) and [record template](assets/task-record.md) work without a CLI. A compatible AICG CLI can also check plans and review receipts using the [optional adapter](references/aicg.md).
