# Task record (Full)

## 1. Brief & anchors
- **Request (verbatim):** <verbatim brief + clarifications; note separate active-work trigger>
- **Scope & baseline:** <in-scope modules/pages; spec/design/data baseline>
- **Final Artifact Identity:** <path+SHA-256, commit/tree, build ID, deployed versions + env>

## 2. Requirements
| ID | Quote | Criterion | Req class | Owner |
| --- | --- | --- | --- | --- |
| `<id>` | `<quote>` | `<criterion>` | `<static\|runtime\|real-world>` | `<role>` |

## 3. Execution packets (per assignment)
- **Scope:** `<role>` | Reqs `<ids>` | Disjoint paths `<paths>` | Mode `<parallel|sequential>`
- **Pointers & cap:** File pointers `<paths>` | Compact return cap `<e.g. <=1200 chars + quotes>`
- **Guardrails:** Minimal inputs only (no chat logs); no nested teams; escalate `BLOCKED` if out of packet
- **Outcome:** Actor `<host ID>` | Output `<refs>` | Gaps `<none|details>`

## 4. Review & post-edit check
- **Reviewer:** `<role/ID>` (`separate-context|same-context`) | Limits `<none|detail>`
- **Reviewed ID:** `<must match Sec 1>` | Round `<1|2>` | Post-edit `<None|Invalidated>`

| Req ID | Class | Verdict | Quoted evidence / output / blocker | Recheck |
| --- | --- | --- | --- | --- |
| `<id>` | `<class>` | `<PASS\|FAIL\|NOT_RUN\|BLOCKED\|NOT_APPLICABLE>` | `<evidence or reason>` | `<fix + ID>` |

## 5. Delivery gate
- **Gate:** `<CLEARED | BLOCKED (FAIL/NOT_RUN/BLOCKED/unverified items)>`
- **Credits & limits:** <links, contributors, reviewer outcome, disclosed limits>
