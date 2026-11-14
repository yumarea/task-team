# Optional AICG receipt checks

Use the installed `aicg team` command in AICG-managed projects where available, or when requested. Use the task-team workflow directly if the CLI is absent or lacks task-plan support. Disclose a missing check when requested or required by project rules. The CLI validates recorded coverage, answer bytes, and review records. The host runs the agents and the reviewer assesses the claims against the sources.

## Check the plan

Copy the [plan template](../assets/team-plan.json) into a permitted working folder as `team-plan.json`. Replace its synthetic example with the real task and assignments. Record the user brief verbatim and use contiguous verbatim quotes from it. If a team instruction refers to an active task, use the verbatim active task request and applicable user clarifications as the brief. Record the team instruction separately. Give each requirement exactly one owner. Use lowercase hyphenated identifiers starting with a letter. The CLI reserves `delivery-reviewer` as its review role.

From the folder containing the plan, run:

```sh
aicg team . --config team-plan.json --json
```

If using an already installed project-local binary, run the same command through that installation. From the project root, a local npm installation can be used as `npm exec --call "aicg team . --config team-plan.json --json"`. If the files are in scratch space, pass the scratch folder as the command's root and keep the file arguments relative to it. Confirm `ready-for-host` and retain the returned `planDigest` before dispatch.

## Check the reviewed delivery

Save the reviewed answer or delivery summary as a nonempty UTF-8 text file alongside the plan. For a non-text artifact, the reviewer also reviews the artifact itself. Copy the [receipt template](../assets/team-receipt.json) as `team-receipt.json`. Replace the sample values with review results, the current plan digest, and the SHA-256 of the reviewed text bytes. Use the actual host actor identifiers consistently for the author, contributors, and reviewer. If an ID has unsupported characters, encode it consistently and reversibly, for example as `host:` followed by unpadded base64url. If you lack actual IDs, disclose the receipt limitation.

Record a contributor for each role that contributed. Mark each real role and requirement check as `pass`, `fail`, or `blocked`. A passing requirement quotes a contiguous excerpt of the reviewed answer. For a failed or blocked check, replace the excerpt with a `reason`. Use `openIssues` for other unresolved findings. Use `separate-context` only for a reviewer who took no part in execution or writing. If the only review used the main context, record `same-context`.

```sh
aicg team . --config team-plan.json --evidence team-receipt.json --enforce --json
```

- `delivery-checked` means the current recorded delivery passed the structural checks with a recorded separate reviewer.
- `review-limited` means the recorded checks passed with a same-context review. `incomplete` indicates missing evidence, failing checks, overlapping actors in a claimed separate review, or open issues. Both exit 1 with `--enforce`.
- Malformed input or a stale digest exits 2. Review the final version and update the receipt after material changes to the deliverable.
