# E0 — Baseline

Two weeks of the current workflow, unchanged, measured. Every later experiment is compared
against these numbers; none are written down before they are collected.

## Rule

Nothing in the workflow changes during E0. No new bots, no new prompts, no new hooks. Only
recording is added, and recording is done after the fact from history plus one manual log.

## Period

Two consecutive weeks on the pilot repo(s). The start and end dates are written in the first
and last line of the E0 event file. If the period is interrupted (vacation, incident), the
interruption is logged and the period is extended by the same number of days.

## What to record

| Measure | Definition | Source |
|---|---|---|
| PRs opened | Count of PRs created in the period | Git host |
| PRs merged | Count of PRs merged in the period | Git host |
| Review rounds per PR | Number of distinct head SHAs that received at least one review comment or review | Git host: review events × commits |
| Time first review → merge | Timestamp of the first review event to the merge timestamp, per merged PR | Git host |
| Findings per round, by severity | Count of reviewer findings on each head SHA, bucketed `blocking / major / minor / nit`; a finding with no stated severity is counted as `major` and flagged `unlabelled` | Review comments, read by a human |
| Unverified approvals | Approvals whose SHA ≠ merged SHA, per merged PR (ARCHITECTURE.md §14) | Git host |
| Human interventions | Count of times the human had to step in outside normal review: correct a direction, stop an agent, re-explain a convention, fix something by hand | Manual log |
| Context-loss incidents | Times an agent lost open tasks, decisions or conventions | Manual log |

Severity is assigned by the human reading the comments, with the same scale E1 uses. That
cost is accepted for two weeks; it is also the control for E1's automatic classification.

## Manual log

One line per incident, appended to the E0 event file. Minimum content:

| Field | Content |
|---|---|
| `event` | `human_intervention` or `context_loss` |
| `outcome` | What was lost or what the human did, one sentence |
| `ref` | PR, task or session reference where it was noticed |
| date | In `ts`; the time it was noticed, not estimated time of loss |

For `context_loss` the outcome sentence names: what was lost (task, decision, convention), how it
was noticed (wrong action, repeated question, missing item in a report).

## Event file

`experiment = "E0"`. Events: `period_start`, `period_end`, `pr_opened`, `pr_merged`,
`review_round`, `human_intervention`, `context_loss`, `interruption`. History-derived events
may be appended in one batch at the end of the period; `ref` carries the Git host URL or SHA.

## Output

A short table with the eight measures, per repo, written once at the end of the period and
stored next to the event file. Totals and medians only; no interpretation in the table.

## Not done in E0

- No automation that changes agent behaviour.
- No numbers from memory or from before the period.
- No comparison yet; E0 has nothing to compare against.
