<!-- org-mr-template:begin version=1.4.0 -->
<!-- REQUIRED: the title must reference the ticket id, e.g. "ZEP-0042: <summary>". -->
<!-- With several tickets, put the primary id in the title and list all of them below. -->

## Tickets

- ZEP-0000 — <what this MR does for this ticket>
<!-- One line per ticket. Use "None — <reason>" only when no ticket applies. -->

## Why

<!-- What problem does this solve, and why is this approach appropriate? -->
<!-- Link the work item. Use "Closes #123" when this MR should close it. -->

## What changed

- 

## Review focus

<!-- Direct reviewers to risky, non-obvious, or architecture-sensitive parts. -->
<!-- Mention intentionally unchanged behavior or work left out of scope. -->

## Validation evidence

<!-- Done evidence: every command you ran and its real result. Never list a check you did not run. -->

| Command | Result |
| --- | --- |
| `exact command` | passed / failed — key output line |

- **Artifacts:** screenshots, logs, pipeline or report links, or N/A
- **Not run:** each skipped check and why, or None

## Risk and delivery

- **Risk:** Low / Medium / High — explanation
- **Rollout:** Immediate / staged / feature flag / migration sequence
- **Rollback:** Exact rollback or disablement path
- **Observability:** Logs, metrics, alerts, or N/A

## Impact assessment

<!-- Delete rows that do not apply. Explain every "Yes". -->

| Area | Yes/No | Notes |
| --- | --- | --- |
| Public API, schema, or compatibility |  |  |
| Database or data migration |  |  |
| Configuration or infrastructure |  |  |
| Security, privacy, or permissions |  |  |
| Dependencies or supply chain |  |  |
| UI or accessibility |  |  |
| Documentation or runbooks |  |  |

## Agent assistance

- **Tool(s):** None / Claude Code / Codex / Other
- **Human verification performed:**
- **Unverified assumptions or limitations:** None / describe

## Author check

- [ ] I reviewed the complete diff, including generated and lock files.
- [ ] The MR contains no unrelated refactors or formatting churn.
- [ ] Every command in Validation evidence was run, and its result is the real output.
- [ ] Required documentation, migrations, and operational changes are included.
- [ ] No secrets, credentials, personal data, or sensitive logs were introduced.

/assign me
<!-- org-mr-template:end -->
