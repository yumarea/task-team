---
name: task-team
description: Coordinate work across subagents and independently review the integrated result. Use when the user asks in any language to form a team, delegate parts of a task, or arrange independent subagent review, including requests phrased without the Skill name. Also use for complex tasks when automatic team routing is enabled. Handle questions about teaming, quoted examples, and solo requests directly.
---

# Task Team

## When to use

Follow the intent of the request in its conversation context, in any language. A request to work as a team, delegate work to subagents, or have a separate subagent review the result activates the workflow. For example, “把分析和核验分给两个子代理”, “Have two agents split the work”, and “複数のエージェントに分担させて” are team requests. `组队` and `AICG Team` remain shortcuts. Generic requests to break work into steps, do work in parallel, or double-check a result need context that indicates delegation or independent review. Questions about teaming and quoted examples are handled directly. Honor requests to work solo and any explicit limits on who does the work.

If the request names a new task, use it. If it only asks for a team or a review arrangement, use the active deliverable from the conversation. Ask what to deliver only when there is no active deliverable. When the user or project enables automatic team routing, also use the workflow for substantial independent workstreams or a material decision requiring distinct expertise. Reassess if scope grows.

## Run the team

1. The main assistant owns the request through delivery. Open the first substantive reply with the main assistant's active roles and why they are needed, using `Active roles: role (reason)` or `当前角色：角色（原因）` in the user's language. Select the smallest useful team.
2. Read the [team workflow](references/workflow.md) and use the [task record template](assets/task-record.md) to capture the request, requirements, owners, and review evidence.
3. Give fresh execution subagents self-contained assignments. Collect their work and synthesize the requested deliverable. Then start a fresh reviewer who did not participate in execution, integration, or writing. Give the reviewer the original request, plan, sources, and integrated deliverable. Resolve material findings and have the reviewer check the revised result before delivery.
4. Show who actually did the work. Start the final answer with your roles and reasons, briefly credit execution contributors, and identify the reviewer and review outcome. Disclose any delegation or independent review that the host could not perform.

Use the host's available delegation tools. Follow project instructions and approval boundaries. AICG is optional. For AICG-managed work or an explicit AICG receipt request, read the [AICG adapter](references/aicg.md) when using an installed compatible CLI.
