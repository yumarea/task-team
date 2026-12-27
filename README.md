# Task Team

Give Task Team a question, the material to review and the criteria for a good answer. Your assistant assigns separate parts to subagents, combines their findings and asks a fresh reviewer to check the result. The skill works without AICG. Independent review requires a client that can run a separate reviewer.

## Try it

> Use task-team to compare these two database migration proposals. Assign downtime and rollback analysis to different subagents. Combine their findings and have a fresh reviewer check the recommendation against both proposals.

> 组队：比较这两套方案，汇总后请独立子智能体复核。

Look for the combined recommendation and a review of that exact version. If your client can only run a self-check, the review stays open. To team up on work in progress, say `组队`. For solo work, say “请你单独完成”.

## Install with npm

From the project root, use Bash or zsh to install the package and copy it from `node_modules` into the skill directory your client reads. This example uses `.agents/skills` and stops before copying if the skill folder already exists.

```sh
npm install --save-dev task-team &&
mkdir -p .agents/skills &&
mkdir .agents/skills/task-team &&
cp -R node_modules/task-team/. .agents/skills/task-team/ &&
grep -Fx 'name: task-team' .agents/skills/task-team/SKILL.md
```

The last command prints `name: task-team` when the entry file is in place. Open a new session in this project and check that your client lists `task-team` before trying a prompt.

## Install with Git instead

For Cursor, clone this repository and import the local plugin from Customize. The plugin manifest ships in the Git repository.

```sh
git clone https://github.com/yumarea/task-team.git
```

For personal use in Codex, clone the repository into your user skills directory.

```sh
git clone https://github.com/yumarea/task-team.git ~/.codex/skills/task-team
```

## When it runs

You can ask for Task Team explicitly. For automatic routing, use your client's project or user instructions to request delegation for complex tasks and independent review where it helps. The main assistant handles a quick fact check or small edit directly.

AICG can discover a skill you already installed. `aicg init` and `aicg sync` do not install Task Team. See [client capabilities](references/clients.md) for the review options your host supports.

For a single assignment, one worker and one independent reviewer are enough. Add workers when they can take on separate tasks. The Skill's [workflow](references/workflow.md) and [record template](assets/task-record.md) work without a CLI. A compatible AICG CLI can also check plans and review receipts using the [optional adapter](references/aicg.md).
