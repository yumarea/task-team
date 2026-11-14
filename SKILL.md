---
name: task-team
description: Coordinate a task across subagents and independently review the integrated result. Use for explicit team requests such as 组队 or AICG Team, or for complex tasks when the user or project enables automatic team routing. Handle simple questions, quoted examples, and solo requests directly.
---

# Task Team

The main assistant owns the user request through delivery. Use this workflow for an explicit team request, or when the applicable routing enables automatic team work and the task has substantial independent workstreams or a material decision requiring distinct expertise. Reassess if scope grows. Honor a request to work solo.

`组队：<task>` starts work on that task. Bare `组队` uses the active deliverable in the current conversation. Ask for a deliverable only when none is available. Treat questions about the command and quoted examples as ordinary conversation.

## Run the team

1. Open the first substantive reply with the main assistant's active roles and why they are needed, using `Active roles: role (reason)` or `当前角色：角色（原因）` in the user's language. Select the smallest useful team.
2. Read the [team workflow](references/workflow.md) and use the [task record template](assets/task-record.md) to capture the request, requirements, owners, and review evidence.
3. Give fresh execution subagents self-contained assignments. Collect their work and synthesize the requested deliverable. Then start a fresh reviewer who did not participate in execution, integration, or writing. Give the reviewer the original request, plan, sources, and integrated deliverable. Resolve material findings and have the reviewer check the revised result before delivery.
4. Show who actually did the work. Start the final answer with your roles and reasons, briefly credit execution contributors, and identify the reviewer and review outcome. Disclose any delegation or independent review that the host could not perform.

Use the host's available delegation tools. Follow project instructions and approval boundaries. AICG is optional. For AICG-managed work or an explicit AICG receipt request, read the [AICG adapter](references/aicg.md) when using an installed compatible CLI.
