# Task Team

Task Team is an Agent Skill for coordinating subagents and independently reviewing the integrated result. It works in ordinary folders and in AICG-managed repositories.

## Install

Place the Skill folder under a Skill root supported by your client. For example, clone it to `~/.codex/skills/task-team` for personal use in Codex:

```sh
git clone https://github.com/YangYuHai-7/task-team.git ~/.codex/skills/task-team
```

For automated routing of complex tasks, enable team routing in your client or project instructions. AICG-managed repositories can get the Skill through the AICG initialization and sync flow. If a project already has a manually installed copy at the generated client path, move it to the client’s user-level Skill directory before running AICG.

## Use

Ask in any language to team up, delegate work to subagents, or have a separate subagent review the result. For example, “Have two agents split the research” and “安排独立子代理复核这份方案” activate Task Team. You can also say `组队：<任务>` for a new task or just `组队` to use the active deliverable. Ask for solo execution if you want the main assistant to work alone.

The client runs the subagents. The Skill's [workflow](references/workflow.md) and [record template](assets/task-record.md) work without a CLI. A compatible AICG CLI can also check plans and review receipts using the [optional adapter](references/aicg.md).
