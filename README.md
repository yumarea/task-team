# Task Team

Task Team is an Agent Skill for coordinating subagents and independently reviewing the integrated result. It works in ordinary folders and in AICG-managed repositories.

## Install

Place the Skill folder under a Skill root supported by your client. For example, clone it to `~/.codex/skills/task-team` for personal use in Codex:

```sh
git clone https://github.com/YangYuHai-7/task-team.git ~/.codex/skills/task-team
```

For automated routing of complex tasks, enable team routing in your client or project instructions. AICG-managed repositories can get the Skill through the AICG initialization and sync flow. If a project already has a manually installed copy at the generated client path, move it to the client’s user-level Skill directory before running AICG.

## Use

- Say `组队：<任务>` to start a team for a new task.
- Say `组队` to team up on the current deliverable.
- Ask to work solo to keep a task in the main context.

The client runs the subagents. The Skill's [workflow](references/workflow.md) and [record template](assets/task-record.md) work without a CLI. A compatible AICG CLI can also check plans and review receipts using the [optional adapter](references/aicg.md).
