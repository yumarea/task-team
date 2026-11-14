# Task Team

Task Team lets your AI assistant split a task among subagents and ask a separate reviewer to check the combined result. It works in any folder on a client that supports subagents. AICG is optional.

## Quick start

Install the Skill for your client using the instructions below, then paste either prompt into your assistant:

> Use task-team to compare these proposals and have a separate subagent review the recommendation.

> 组队：比较这两套方案，汇总后请独立子智能体复核。

To team up on a task already in progress, say `组队`. For solo work, say “请你单独完成”.

## Install

For Cursor, import this repository as a local plugin from Customize after cloning it:

```sh
git clone https://github.com/yumarea/task-team.git
```

For other clients, place the repository in a Skill root. For example, clone it to `~/.codex/skills/task-team` for personal use in Codex:

```sh
git clone https://github.com/yumarea/task-team.git ~/.codex/skills/task-team
```

The npm package contains the Skill and its supporting files. Add it to your project, then copy the installed package folder into a Skill root your client reads, such as `.agents/skills/task-team` for Codex. Installing the package places the files under `node_modules/task-team`.

```sh
npm install --save-dev task-team
mkdir -p .agents/skills
cp -R node_modules/task-team .agents/skills/task-team
```

The Skill description lets clients discover it from the task itself. In clients that use project or user instructions for routing, direct the assistant to assess each task and use Task Team automatically for nontrivial work or when delegation can materially improve speed or quality. AICG-managed repositories can get the Skill through the AICG initialization and sync flow. If a project already has a manually installed copy at the generated client path, move it to the client’s user-level Skill directory before running AICG.

## When it runs

Task Team applies automatically to nontrivial work or when delegation or independent review can materially improve the result. It also runs on explicit requests. A quick fact check or small edit goes directly to the main assistant.

The client runs the subagents. One execution subagent and one independent reviewer can cover a task with a single execution assignment. Larger teams are used when separate assignments add value. The Skill's [workflow](references/workflow.md) and [record template](assets/task-record.md) work without a CLI. A compatible AICG CLI can also check plans and review receipts using the [optional adapter](references/aicg.md).
