# Optional AICG receipt checks

AICG (`aicg team`) is strictly an **optional structural receipt adapter**. Core `task-team` gating—including independent review, Final Artifact Identity binding, Post-Edit Invalidation, and the 5-state delivery gate—runs natively without AICG.

Use `aicg team` only in AICG-managed projects where a compatible CLI is installed, or when the user explicitly asks for an AICG plan/receipt check. If the CLI is missing or lacks `task-team` support, run the standard `task-team` workflow directly and note the omitted AICG receipt check only when required by project rules.

## Check the plan

Copy [team-plan.json](../assets/team-plan.json) into a permitted working directory as `team-plan.json`. Replace the sample with the verbatim task brief, contiguous verbatim quotes, requirement IDs, and one accountable owner per requirement (lowercase hyphenated IDs starting with a letter; `delivery-reviewer` is reserved by the CLI).

Run from the folder containing `team-plan.json` (or via `npm exec --call "..."` for project-local installs):

```sh
aicg team . --config team-plan.json --json
```

Confirm `ready-for-host` and retain the returned `planDigest` before dispatching subagents. If scratch space is used, pass the scratch folder as the command root and keep paths relative to it.

## Check the reviewed delivery

Save the reviewed answer or a structured UTF-8 delivery summary as `answer.md` alongside the plan. For code, UI, or binary deliverables, `answer.md` must record the **Final Artifact Identity** (commit, build ID, or package SHA-256) and link the reviewed artifacts, while the reviewer inspects those actual artifacts—not only the summary text.

Copy [team-receipt.json](../assets/team-receipt.json) as `team-receipt.json`, populate `planDigest`, `answerSha256` (exact SHA-256 of the final `answer.md` bytes), actual host actor IDs (encode unsupported characters consistently, e.g., `host:<unpadded-base64url>`), contributors, and review findings.

### Mapping core 5-state verdicts to CLI v1 (`pass` / `fail` / `blocked`)

To preserve `schemaVersion: 1` compatibility with current `aicg team` CLI checks, map core `task-team` requirement verdicts as follows:

| Core `task-team` verdict | `team-receipt.json` v1 `status` | Required receipt handling |
| --- | --- | --- |
| `PASS` | `pass` | Include a contiguous verbatim `excerpt` from `answer.md` matching the verified evidence. |
| `FAIL` | `fail` | Replace `excerpt` with a concrete `reason` and list defects in `openIssues`. Delivery remains blocked. |
| `NOT_RUN` | `blocked` | Replace `excerpt` with `reason: "[NOT_RUN] <pending check and owner>"`. Delivery remains blocked (`--enforce` exits `1`). |
| `BLOCKED` | `blocked` | Replace `excerpt` with `reason: "[BLOCKED] <missing dependency/baseline and unblock condition>"`. Delivery remains blocked. |
| `NOT_APPLICABLE` | *(prefer omitting from `team-plan.json`)* | Keep out-of-scope checks in `task-record.md` only and out of `team-plan.json`. If already frozen in `team-plan.json` before scope narrowing, either regenerate `team-plan.json` or record `status: "pass"` paired strictly with a verbatim `excerpt` quoting the reviewer-confirmed `"NOT_APPLICABLE (reviewer-confirmed): <rationale>"` statement in `answer.md` (never disguise it as an executed `PASS`). |

Use `separate-context` only when the reviewer took zero part in execution, integration, or writing; use `same-context` if only a main-context self-check ran.

```sh
aicg team . --config team-plan.json --evidence team-receipt.json --enforce --json
```

- `delivery-checked` (exit `0`): structural receipt valid with a recorded `separate-context` reviewer.
- `review-limited` or `incomplete` (exit `1` under `--enforce`): `same-context` review, missing evidence, `fail`/`blocked` checks, actor overlap, or non-empty `openIssues`.
- Exit `2`: malformed JSON or stale `planDigest` / `answerSha256`. Any post-review edit to `answer.md` or the bound artifact invalidates the receipt and requires re-review plus receipt regeneration.
