# E1 — Review exit rule

A deterministic rule that decides, per review round, which findings reopen a PR and which go
to a follow-up list. It targets the review loop: findings → fixes → new findings, with no exit.

## Observed pain `AS-IS`

- PRs cycle through many review rounds; each fix produces new findings.
- A verifier returned "pass" while listing MAJOR findings. A gate that reads the verdict field
  passes defects. The gate must read severity.

## Where it runs

Extension of the existing PR watcher bot `AS-IS`, which today finds the related session when
PR comments arrive and notifies it. E1 adds: read the review findings, normalize, apply the
rule table, post one comment, append events. `HYPOTHESIS H7`: the watcher can read review
comments and post a PR comment. H7 is not covered by H1–H6 and is tested first.

## Inputs

Findings from the three reviewers on a PR: CI bot, local reviewer, teammate's reviewer
(external; only PR events are available, ARCHITECTURE.md §12.3).

Each finding is normalized to:

```
id, reviewer, round, head_sha, file, line, claim,
severity   ∈ {blocking, major, minor, nit},
category   ∈ {correctness, security, other},
red_test_ref (optional),
status     ∈ {open, rework, deferred, rejected, dismissed, closed}
```

`rejected` = the human marks the claim invalid, or a red test written for the claim passes at
the current head. `dismissed` = auto-closed as a repeat of an earlier `rejected` or `deferred` finding.

Round = one review pass on a new head SHA. Counter per PR, starts at 1, increments only when a
review arrives on a head SHA not seen before.

## Classification `OPEN DECISION`

| Step | Who | Rule |
|---|---|---|
| Severity and category assigned | Reviewer | The reviewer prompt asks for both on every finding |
| Normalization | Watcher | Maps reviewer wording to the two enums; keeps the raw text in `claim` |
| Missing severity | Watcher | Treated as `major`, flagged `unlabelled`. Nothing is dropped silently |
| Missing category | Watcher | Treated as `correctness`, flagged `unlabelled` |
| Disagreement between reviewers on the same finding | Watcher | Highest severity wins |

Open: the teammate's reviewer may not follow the prompt; whether the watcher may classify its
findings itself, or whether they always count as `major / correctness`, is undecided.

## Rule table `PROPOSAL`

| Round | Severity | Category | Red test at current head | Decision |
|---|---|---|---|---|
| ≤ 2 | blocking, major | any | — | `rework`; red test written first, then fix |
| ≤ 2 | minor, nit | any | — | `deferred` → follow-up list |
| > 2 | any | correctness, security | fails | `rework` |
| > 2 | any | correctness, security | passes or none | `deferred`; PR proceeds |
| > 2 | any | other | — | `deferred`; PR proceeds |
| any | any | any | — | Matches a previously `rejected` or `deferred` finding (same file, overlapping lines, same claim) → `dismissed`, with a link to the earlier decision |

Invariants:

- The gate reads `severity`, never the reviewer's pass / fail field. "pass" + a `major` finding
  is a `major` finding.
- Approvals and test results count only at the current head SHA (ARCHITECTURE.md §5.2,
  `approval.sha ≠ head.sha → DENY`). An approval on an older SHA is listed as stale, not counted.
- "PR proceeds" means: E1 stops asking for rework. The human still merges.
- `red_test_ref` must point to a test run at `head_sha`; a red test on another SHA counts as none.

## Output

One PR comment per round:

```
E1 round N · head <sha7> · blocking/major → rework: k · deferred: m · dismissed: d
follow-up: <link>   stale approvals: <list or none>
```

Follow-up list `OPEN DECISION`: one issue per PR, or one file per repo. Default until decided:
one issue per PR, created on the first deferral, linked from every E1 comment.

## Event file

`experiment = "E1"`. Events: `round_opened`, `finding_normalized`, `finding_decided`,
`comment_posted`, `escape`. `outcome` carries the decision (`rework / deferred / dismissed`) or
the escape description; `ref` carries the finding id and head SHA.

## Measure (vs E0)

| Measure | How |
|---|---|
| Rounds per PR | Count of `round_opened` per PR vs E0 review rounds per PR |
| Time first review → merge | Same definition as E0 |
| Escapes | Deferred findings later shown real: a bug, incident or later PR traces back to a deferred finding id. Logged as `escape`, with category |
| Unlabelled rate | Findings flagged `unlabelled` / all findings |

## Kill / revise

- Any `escape` with category `correctness` or `security` → revise the rule table before the
  next PR; the revision is logged with reason.
- No reduction in rounds per PR after two weeks → remove E1.
- H7 false → E1 is not built on the watcher; stop and reconsider.
