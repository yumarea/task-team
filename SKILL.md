---
name: task-team
description: Coordinate subagents on nontrivial tasks or when dividing work can materially improve speed or quality. Assess the task itself in any language and start automatically. Also honor explicit requests for team execution or independent subagent review. Handle straightforward work and solo requests directly.
---

# Task Team

## When to use

Judge the work the user is asking for in its conversation context, in any language. Start Task Team automatically when the work is nontrivial, or when delegation or independent review can materially improve speed or quality. Examples include evaluating a new proposal that needs research and a feasibility check, comparing several sources to make a consequential recommendation, or changing a feature across several parts of a system. Choose the smallest useful team. A new idea that only needs a quick reaction, a factual question, or a small edit can go directly to the main assistant. Reassess if the task grows.

Honor explicit requests for team execution or independent subagent review. `组队` and `AICG Team` remain shortcuts. When the request changes how to work on the active deliverable, continue that deliverable. Ask what to deliver only if there is no task to act on. Handle questions about teaming and quoted examples directly. Honor requests to work solo and any explicit limits on who does the work.

## Run the team

1. The main assistant owns the request through delivery. Open the first substantive reply with the main assistant's active roles and why they are needed, using `Active roles: role (reason)` or `当前角色：角色（原因）` in the user's language. Size the team to the task. One execution subagent and one independent reviewer are sufficient when one execution assignment covers the work. Add execution subagents only for distinct assignments that materially benefit from separate execution.
2. Read the [team workflow](references/workflow.md) and use the [task record template](assets/task-record.md) to capture the request, requirements, owners, and review evidence.
3. Give each execution subagent a fresh context and a self-contained assignment. Collect the resulting work and synthesize the requested deliverable. Then start a fresh reviewer who did not participate in execution, integration, or writing. Give the reviewer the original request, plan, sources, and integrated deliverable. Resolve material findings and have the reviewer check the revised result before delivery.
4. Show who actually did the work. Start the final answer with your roles and reasons, briefly credit execution contributors, and identify the reviewer and review outcome. Disclose any delegation or independent review that the host could not perform.

Use the host's available delegation tools. Follow project instructions and approval boundaries. AICG is optional. For AICG-managed work or an explicit AICG receipt request, read the [AICG adapter](references/aicg.md) when using an installed compatible CLI.
