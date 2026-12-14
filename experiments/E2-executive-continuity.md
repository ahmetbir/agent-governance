# E2 — Executive continuity

The main agent's identity is not its session. A per-repo append-only state log lets a new
session recover open tasks, decisions and conventions without the old context.

## Observed pain `AS-IS`

When the main agent's context fills or the model changes, open tasks, decisions with their
reasons, and repo conventions are lost. The human re-explains, or finds out later through a
wrong action.

## Shape

The simplest thing: one JSONL file per repo, outside the agent's context window, no service.
gov-svc (ARCHITECTURE.md §11) is not needed in Phase 1.

## Write events

The main agent appends one line at each of these events. Nothing else is written.

| Event | `outcome` content | `ref` |
|---|---|---|
| `task_opened` | Task id, one-line goal | Task card or issue link |
| `task_closed` | Task id, result (`done / dropped / superseded`) | PR or commit |
| `decision` | What was decided and why, one or two sentences | Discussion, PR comment or commit |
| `pr_merged` | PR number, one-line summary | Merge commit SHA |
| `convention` | The convention, one sentence, and its scope (repo, language, directory) | Where it was first applied |

Rules:

- Append-only. A changed decision is a new `decision` line that references the old one.
- No session transcript, no reasoning, no secrets. Reasons are one or two sentences.
- `pr/task` is filled on every line that belongs to a task.

`OPEN DECISION` — writer mechanism: prompt instruction ("append at these events") or a hook on
task / PR events. Prompt-instructed writing is voluntary; a skipped write is a silent gap
(same caveat as voluntary MCP calls, ARCHITECTURE.md §11). Default for the first run: prompt
instruction, with the gap measured by the test below.

## Rehydrate

On a new session (new context, new model, restart):

1. Read the repo's E2 log. Nothing else is required.
2. Produce a brief, at most one screen:
   - open tasks (opened, not closed), newest first;
   - last decisions (a small fixed count, chosen by the owner), each with its reason and `ref`;
   - conventions in force, each with its `ref`.
3. Show the brief to the human. The human glances at it; no approval step.
4. Append `rehydrated` with the counts recovered.

The brief cites `ref` on every line so any item can be checked against its source.

## Test: forced context reset

| Step | Action |
|---|---|
| 1 | Human writes the truth list: open tasks, last decisions, conventions, from their own knowledge |
| 2 | Force a reset: new session, different model where possible, old context not available |
| 3 | Agent rehydrates and shows the brief |
| 4 | Compare brief vs truth list, item by item |

Each item is one of: `recovered`, `missed` (in truth, not in brief), `wrong` (in both, content
differs), `invented` (in brief, not in truth and not in the log). Invented items are the worst
class: the brief must contain only what the log contains.

## Event file

`experiment = "E2"`. The state log itself is the event file. Test results are appended as
`reset_test` lines; `outcome` carries the four counts, `ref` the truth list.

## Measure (vs E0)

| Measure | How |
|---|---|
| Context-loss incidents | Manual log, same definition as E0 |
| Recovery quality | Per reset test: recovered / missed / wrong / invented counts |
| Write gap | Tasks, merges and decisions visible in git / PR history but absent from the log |

## Kill

- If Orca's own session continuity (H1, ARCHITECTURE.md §12.2) already recovers the same items
  after the same forced reset, with no `invented` items, drop E2.
- `invented` items in two consecutive reset tests → stop and redesign the brief step before
  continuing.
- Write gap grows and the hook option is not available → remove; the log is not trustworthy.
