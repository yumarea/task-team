---
name: task-team
description: Coordinate scoped subagents and require fresh independent review before delivery. Use for multi-part tasks, many/large files needing context offload, parallel research, cross-file edits, or key decisions, and on 组队 or independent review. Handle simple or solo work directly.
---

# Task Team

- **New:** "组队 / Use task-team to compare these options and review separately."
- **Active:** "组队" applies team execution/review to the active deliverable.
- **Solo:** "Work solo / 请你单独完成" keeps work with main assistant.

Standalone, client-agnostic, runs without AICG.

## Route before acting

| Work shape | Route | Team & record |
| --- | --- | --- |
| Quick Q&A, 1-file trivial edit, or solo request | **Solo** | Main only; load no extra files |
| 1–2 coupled files, short comparable docs, or 1 execution pass + check | **Lite Team** | 1 executor + 1 fresh reviewer ([compact](assets/task-record-compact.md)) |
| Many/large files (context offload), 2+ major streams, or release | **Full Team** | Pointer-only executors + synthesis + 1 reviewer ([full](assets/task-record.md)) |
| User supplies existing work for review only | **Direct + Review** | 1 fresh reviewer ([compact](assets/task-record-compact.md)) |

Guardrails: Never replace required execution with `Direct + Review` (reviewer-only). Subagents stay in their packet and never start nested teams. Upgrade `Solo` if scope grows.

## Run the team

1. **Own & disclose.** Start first reply and final answer with `Active roles: role (reason)` or `当前角色：角色（原因）`.
2. **Load on demand.** For `Lite`/`Full`/`Direct+Review`, read [workflow](references/workflow.md) and the matched record only. Read [clients](references/clients.md) only on L2/L3 hosts, and [aicg](references/aicg.md) only for AICG receipts.
3. **Offload & dispatch.** For many/large files, **keep raw files out of main**; inspect paths/sizes only, pass parallel subagents disjoint pointers + a compact return cap so each reads its own files and returns a concise digest. Never pass chat logs or templates. Keep coupled edits sequential.
4. **Synthesize & verify.** Merge parallel digests into one unified deliverable before launching a fresh non-authoring reviewer (no raw dumps). Require verbatim quotes from the final artifact or non-empty observed test output (silent `exit 0` with blank output/no assertion log is `NOT_RUN`). Separate `static` (incl. lint), `runtime` (tests), and `real-world` (live UI/E2E); never claim `real-world` from `runtime`/mocks alone.
5. **Bind identity & invalidate on edit.** Record **Final Artifact Identity** (path+SHA-256, commit, or build ID). **Any edit to artifact, code, config, or bound inputs after `PASS` invalidates `PASS`** and forces targeted re-review on the new ID.
6. **Enforce 5-state gate.** Mark checks `PASS`, `FAIL`, `NOT_RUN`, `BLOCKED`, or `NOT_APPLICABLE`. Block completion claims on any `FAIL`, `NOT_RUN`, `BLOCKED`, missing identity, or unresolved defects/gaps.
7. **Degrade honestly.** L1: isolated subagents; L2: sequential/1-worker + read-only reviewer; L3: `same-context` self-check, disclose no independent review, keep required-review items `BLOCKED`/candidate-only.
