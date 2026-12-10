# Cross-client execution and degradation

Route via capability levels rather than hardcoded host flags:

| Level | Host capability | Pattern | Required disclosure |
| --- | --- | --- | --- |
| **L1** | Isolated subagents or native teams (Codex, Claude Code, Cursor, DSH, Antigravity) | Scoped executor(s) + coordinator synthesis + fresh `separate-context` reviewer | Credit contributors, reviewer role/ID, and review outcome |
| **L2** | Read-only review subagent or single-thread sequential subagent | Sequential execution in main or 1 worker, then fresh read-only reviewer (`separate-context`) | State sequential/single-worker limit and separate review actor |
| **L3** | No delegation (`same-context`) | Main-context execution + structured self-audit against brief, Final Artifact Identity, and evidence classes | Explicitly disclose `same-context`; **never** claim independent review; keep required-review delivery `BLOCKED`/candidate-only |

Hygiene: respect native surfaces (`AGENTS.md`, `.agents/skills/`, client dirs) and approvals; scope reviewers read-only when supported; keep records in deliverable folder, scratch, or inline chat; keep private sources within scope.
