# Team workflow

## Plan and delegate

- **Anchor brief.** Keep request verbatim; split deliverables, constraints, and decisions into IDs with verbatim quotes, observable criteria, and missing-baseline notes.
- **Size & offload context.** One owner per req. Use `Lite Team` (1 executor + 1 reviewer) for 1–2 coupled files or short comparable docs. Use `Full Team` for many/large files (context offload) or 2+ major streams: keep raw files out of main, inspect paths/sizes only, pass parallel subagents disjoint pointers + a uniform compact return cap (fixed fields, length cap, verbatim quotes) to absorb heavy reading and speed synthesis.
- **Minimal packets & anti-recursion.** Give executors only role, req IDs, criteria, disjoint paths/pointers, return cap, and this rule: stay in packet, never start nested teams, return `BLOCKED` if out of packet. Never pass chat logs or templates.
- **Collisions & cycle cap.** Run coupled edits sequentially. Record actor IDs. Cap same-defect loops at 2 rounds; escalate `BLOCKED` if unresolved.

## Integrate and review

- **Synthesize first.** Reconcile parallel digests against criteria and merge into ONE unified deliverable before starting review (never pass raw concatenated dumps).
- **Anti-rubber-stamp review.** Start a fresh `separate-context` reviewer (no authoring/editing) with brief, reqs, digests/sources, synthesized artifact, and runtime logs. Require:
  1. **Per-req verdict** (`PASS`/`FAIL`/`NOT_RUN`/`BLOCKED`/`NOT_APPLICABLE`) with verbatim quotes from the **final reviewed artifact** or non-empty observed test/UI output. Bare `file:line`, praise, or silent `exit 0` with blank output/no assertion log is invalid (`NOT_RUN`/`FAIL`).
  2. **Evidence class**: `static` (inspection/schema/type/lint), `runtime` (tests/simulated runs), `real-world` (live UI/E2E on final artifact). Never extrapolate `static` to `runtime`/`real-world`, nor `runtime`/mocks to `real-world`. Code/UI requires `runtime` proof (plus `real-world` when user flows/integrations are affected).
  3. **Defect hunt**: flag omissions, conflicts, gaps, or role overlap. Never return `PASS`/`CLEARED` while unresolved defects or unverified gaps remain.
- **Identity & post-edit invalidation.** Lock path+SHA-256 or build/commit/env ID. Any edit to artifact, code, config, or bound inputs after `PASS` invalidates `PASS` and forces targeted re-review on the new ID.
- **5-state gate & recovery.** `FAIL`/`NOT_RUN`/`BLOCKED` block delivery; `NOT_APPLICABLE` needs reviewer confirmation. After interrupted parallel runs, check `git status`/timestamps and quarantine partial writes. For L2/L3 fallbacks, read [clients](clients.md).
