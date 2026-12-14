# Experiments — Phase 1

Phase 1 of the governance design is a set of small, measurable experiments on the existing
workflow. This folder holds only their logic; nothing here is implemented yet.

## Index

| Id | Name | Pain it targets | Trigger | Builds on |
|---|---|---|---|---|
| [E0](E0-baseline.md) | Baseline | No numbers to judge any change against | Calendar: two weeks, workflow unchanged | git / Git host history, manual log |
| [E1](E1-review-exit.md) | Review exit rule | PRs cycle: findings → fixes → new findings; verdict fields hide MAJOR findings | Review comment arrives on a PR | Existing PR watcher bot `AS-IS` |
| [E2](E2-executive-continuity.md) | Executive continuity | Context fill or model change loses open tasks, decisions, conventions | Defined task events; new session start | Main-branch agent `AS-IS` |
| [E3](E3-weekly-inspector.md) | Weekly inspector | Nobody independent checks the agent the human talks to | Weekly schedule | Orca Bot scheduling `HYPOTHESIS` |

E0 runs first. E1–E3 can start after E0 has data, one at a time or together; each is judged
against E0 on its own.

## Common rules

Every experiment follows these rules. An experiment file states only what differs.

| Rule | Statement |
|---|---|
| Environment | Permissive `AS-IS`: agents use shell, network, tools and local files. No sandbox, no separate OS user. The one hard boundary is remote: push to main, merge and production tag are human-only (ARCHITECTURE.md §2, §10) |
| One job | One bot, one job. A bot that needs a second job becomes a second experiment |
| Trigger | Event-triggered or scheduled. Not always-on, not polling |
| Record | Each experiment appends to its own JSONL file. No central Chronicle in Phase 1 |
| Kill criterion | Each experiment names the condition under which it is removed or revised |
| Baseline | Each experiment is judged against E0, same measures, same period length |
| Orca capabilities | Every Orca capability used is `HYPOTHESIS` until tested (ARCHITECTURE.md §12.2, H1–H6). Capabilities not covered by H1–H6 are named as new hypotheses in the experiment file |
| Removal | No useful output in two weeks → remove (ARCHITECTURE.md §4). An experiment file may state a longer window (E3, weekly cadence); the file's criterion wins |

### Event file

One file per experiment per repo, append-only, one JSON object per line. Fields:

| Field | Meaning |
|---|---|
| `ts` | Timestamp, UTC, RFC 3339 |
| `experiment` | `E0` … `E3` |
| `repo` | Repository name |
| `pr/task` | PR number or task id the event belongs to; empty when none |
| `event` | Short event name defined in the experiment file |
| `outcome` | Short result of the event, defined in the experiment file |
| `ref` | Link or SHA that lets a human verify the line |

Lines are never edited or deleted. A correction is a new line that references the earlier one
in `ref`. Location of the file (inside the repo, ignored by git, or outside the repo) is an
`OPEN DECISION` per experiment; the default is outside the repo so the agent's own context and
diffs stay clean.

## What Phase 1 does not include

- No gov-svc, no SQLite, no hash chain, no MCP server (ARCHITECTURE.md §11 stays `PROPOSAL`).
- No new roles beyond the two already present `AS-IS` and the one tried in E3.
- No change to the merge path: the human still merges and tags.
