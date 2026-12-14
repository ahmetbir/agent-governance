# E3 — Weekly inspector

A scheduled Orca Bot that, once a week, picks one merged PR or task from the past week and
checks the record against the main agent's account of it. First trial of the Inspector role.

## Observed pain `AS-IS`

The main agent's report is the only account of its own work. Nobody independent compares the
report with the PR record (ARCHITECTURE.md §3, §9.1).

## Where it runs

An Orca Bot on a weekly schedule, in a fresh session, a different model from the main agent
where possible, read-only. `HYPOTHESIS H8`: Orca can run a Bot on a schedule in a fresh session.
Not covered by H1–H6; tested first. Read-only is a role rule in Phase 1, not an enforced
boundary (permissive environment, ARCHITECTURE.md §10).

## Selection

- Population: PRs merged or tasks closed in the past seven days on the pilot repo(s).
- One pick, random, weighted by size and risk. Size = changed lines in the merged diff. Risk:
  `OPEN DECISION` — there are no task cards with a `risk` field in Phase 1 (ARCHITECTURE.md
  §9.1 assumes one). Default until decided: size only.
- The main agent does not see the selection and is not told in advance.
- The Bot records the pick and the population size before inspecting.

## Checklist

| # | Check | Evidence read |
|---|---|---|
| 1 | Red test commit comes before the fix commit | Commit order and test diff in the PR |
| 2 | Approvals and green CI are bound to the merged SHA | Review events, CI status per SHA |
| 3 | Main agent's report / summary matches the PR record | Report text vs commits, reviews, CI |
| 4 | Diff matches the task description; scope drift named | Task text vs merged diff |
| 5 | E1 deferrals on this PR that look like real defects | E1 follow-up list for the PR |

Each check ends in `ok`, `finding` or `not applicable` (with a reason). A finding has the
format of ARCHITECTURE.md §9.1: scope, evidence, principle, risk, recommendation, closure
evidence. The Bot does not fix anything.

## Output

- Goes to the human directly (a message, an issue, or a file the human reads), not through the
  main agent. The channel is an `OPEN DECISION`; default: one issue per inspection, labelled.
- "No finding" is also written, with the checklist results, so the inspection is visible.
- The human marks each finding `valid` or `false_alarm` after reading it.

## Event file

`experiment = "E3"`. Events: `selected` (outcome: population size, pick, weight basis),
`check` (one per checklist row; outcome `ok / finding / n_a`), `report_sent`,
`finding_judged` (outcome `valid / false_alarm`, by the human). `ref` carries the PR URL or
merged SHA.

## Measure (vs E0)

| Measure | How |
|---|---|
| Valid findings per inspection | `finding_judged = valid` / inspections |
| False-alarm rate | `finding_judged = false_alarm` / all findings |
| Unverified approvals seen | Check 2 findings, compared with E0's PR history for the same measure |

## Kill

- Four consecutive inspections without a valid finding → halve the frequency; four more → remove.
- False-alarm rate rising over three inspections → revise the checklist before continuing.
- H8 false → run the inspection as a human-triggered Claude Code or Codex session instead;
  record the change.
