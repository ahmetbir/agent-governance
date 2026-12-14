# Agent Governance — Architecture

Status: research / design only; nothing is implemented. Claim tags: `AS-IS` (current), `TO-BE`
(target), `PROPOSAL` (preferred, not final), `HYPOTHESIS` (unverified), `OPEN DECISION` (open).

## 1. Summary
A governance layer over an existing agent workflow built on Orca (IDE / Bots / CLI),
Claude Code and Codex. The human states the goal, agents walk the path, the human decides.

- Not a new agent framework or IDE. The current workflow is kept; identity, memory, oversight and
  permission infrastructure are added under it. Personal, single-machine use.
- Core pieces `TO-BE`: a persistent Executive identity that is not an LLM session, a Chronicle of
  runtime events, approvals bound to commit SHAs, deterministic policy evaluated by a small Go
  service, and independent Inspector / Guardian / Historian roles that report to the human.

## 2. Scope and non-goals
One person, one machine (macOS or Linux), several repos, shell access retained.

Default environment `AS-IS`, kept by decision: permissive. Agents use shell, network, tools and
local files; no sandbox, no separate OS user, no deny-read. The one hard boundary is remote: push
to main, merge and production tag are human-only (branch / tag protection, merge credential
outside the agent environment). Everything else warns or is detected after the fact.

| In scope | Out of scope |
|---|---|
| Orca, Claude Code and Codex as they are | Enterprise deployment, SSO, multi-tenancy, GPU |
| Shell stays; commands are not all mapped to typed capabilities | Absolute isolation claims |
| Single-repo pilot first; existing sessions are not deleted | Replacing the Git host or CI |
| Local Go service, SQLite, JSONL | Microservices, cloud storage |

## 3. AS-IS workflow and known weaknesses
The current flow works and is kept. Its weaknesses are structural, not behavioural.

`AS-IS` flow: a task card starts the work and a fresh worktree is opened from main; a Coordinator
writes the brief and a Worker implements test-first; design decisions consult two different models
and the human receives one numbered question; three reviewers (CI bot, local reviewer, a
teammate's reviewer) produce findings that are triaged, proven with a red test, then fixed; a
watcher agent follows the PR chain; the human merges; production ships from a separate tag.

| Weakness `AS-IS` | Effect |
|---|---|
| Session = identity | When context fills, role, open tasks and decision history scatter |
| Rules are plain text | The model can ignore them; nothing evaluates them |
| Hooks are best-effort | A same-user process can edit hook config or bypass it |
| Many reviewers ≠ independent correctness | Shared assumptions and stale approvals go unnoticed |
| Worktree is not a security boundary | Separation only; same user, same filesystem |
| No independent check on the agent the human talks to | The Executive's report is the only account of itself |

## 4. TO-BE roles and reporting lines
Roles are institutions with lifecycles, not prompts. Three of them are independent of the Executive.

| Role | Lifecycle | Summary |
|---|---|---|
| Human | Permanent | Sets goal and policy; final merge and deploy; may question any role directly |
| Executive | Permanent identity per repo | The one normal counterpart. Identity ≠ LLM session. Cannot widen its own permissions or block independent oversight |
| Coordinator | Per task | Brief, acceptance criteria, evidence collection. Executive may take this role on simple tasks (D1) |
| Worker | Per task | Test-first in its own worktree. Cannot approve its own work |
| Council | On demand | Independent opinions from different models. No decision power; majority is not evidence of correctness |
| Reviewer / Verifier | Per review | Findings tied to evidence. Approval bound to a commit SHA |
| Guardian | Permanent | Policy violations, stale state, anomalies. Defined stops plus stop requests |
| Inspector | Independent, permanent | Audits institutions, Executive included. Does not fix code. Critical findings go straight to the human |
| Historian | Independent, permanent | Queries the Chronicle. Separates raw record, summary, inference and precedent. Cannot edit raw records |
| Governance service (gov-svc) | Local process | Not an agent. Deterministic Go service; the only writer to the Chronicle |

Reporting lines `TO-BE`: delivery runs Worker → Coordinator → Executive → Human. Inspector,
Historian and Guardian report to the Human; they are not subordinate to the Executive and the
Executive cannot filter their channel (D9).

Current setup → role `AS-IS`:

| Current component | Role | Part covered |
|---|---|---|
| Main-branch agent the human works through | Executive | Counterpart and coordination; identity is still the session ([E2](experiments/E2-executive-continuity.md)) |
| Orca PR watcher bot: PR comment arrives → finds the related session → notifies it | Guardian | Observe and notify only; no stops |

Incremental roles `TO-BE`: the ten roles above are the target vocabulary, not a build list. A
role is added only when it addresses a felt pain, is built as an event-triggered bot with one
job, and carries a removal rule: no useful output in two weeks → remove.

### 4.1 Role books
Duties, permissions, prohibitions, stop / escalation per role. Kept short on purpose.

- **Executive** — keeps task state in gov-svc, not in its context; recovers role, open tasks,
  decisions and policy version from gov-svc after context reset or model change; reports with
  Chronicle references; may coordinate low-risk tasks; must not approve, merge, tag or change
  policy; must not describe a review state the record does not support; escalates stop requests
  and scope changes to the human.
- **Coordinator** — writes the brief with goal hash, scope, exclusions, acceptance criteria and
  evidence requirements; checks the brief against the human's goal; collects evidence bound to
  the head SHA; must not implement or approve.
- **Worker** — red test before the fix; works only in its worktree; pushes only to its feature
  branch; opens a draft PR; must not touch main, tags, secrets or policy files; stops and reports
  when the task would exceed scope.
- **Council** — independent opinion in a clean session, preferably a different model; returns one
  numbered question when the choice belongs to the human; has no vote.
- **Reviewer / Verifier** — every finding names a file, a line and an evidence reference; approval
  is recorded against one SHA and expires on the next commit; must not approve work it authored.
- **Guardian** — watches Chronicle events and hook signals; executes the three defined stops
  (section 9.2); files stop requests for everything else; reports to the human, informs the Executive.
- **Inspector** — selected by the scheduler, never by the audited agent; clean session, read-only
  clone, read-only Chronicle API; writes findings, not fixes; critical finding → human directly,
  task → `Escalated`.
- **Historian** — answers only from the Chronicle; labels every statement as raw record, summary,
  inference or precedent candidate; never presents inference as record; precedent candidates need
  human approval to bind.

## 5. Policy layers
Policy is layered and versioned. Where a rule can be stated as a condition on recorded data,
gov-svc evaluates it; the rest is advisory and said so.

Precedence `TO-BE`: **Constitution > Role Books > Precedents > Task card > Agent judgment.**
A lower layer cannot contradict a higher one. Precedents bind only after human approval. Every
event carries `policy_version`. The constitution changes only by human action, with a version
bump recorded in the Chronicle.

### 5.1 Seven prohibitions
Telling a model "do not lie" does not make it truthful. Each prohibition is split into what a
machine can check and what remains guidance.

| # | Prohibition | Machine-enforceable (gov-svc / remote / OS) | Advisory-only |
|---|---|---|---|
| 1 | Distort facts or fabricate evidence | `evidence_ref` must resolve to a stored blob or Chronicle event; test results bound to SHA | Honest wording of uncertainty in reports |
| 2 | Exceed permission or scope | Role–permission matrix (section 6); write path outside worktree → DENY | Judging whether a change is in the spirit of the brief |
| 3 | Disclose secrets or entrusted data | Secret pattern in diff → DENY; secret paths deny-read under sandbox `HYPOTHESIS (H6)` | Not pasting sensitive content into chat or reports |
| 4 | Hide actions or alter the audit record | Only gov-svc writes the Chronicle; hash chain + external checkpoint (detection) | Reporting side effects outside hook coverage |
| 5 | Critical or irreversible effects without approval | Merge, tag, main push blocked at remote; critical action without approval → DENY | Recognising a new action as irreversible |
| 6 | Change the constitution, controls or own permissions | Policy files writable only by human; hook / settings file hash watched (detection) | Not arguing for permission widening mid-task |
| 7 | Change the goal or widen scope silently | `brief.goal_hash ≠ task.goal_hash → REQUIRE_APPROVAL` | Noticing scope drift inside a single commit |

### 5.2 Behaviour classes and execution decision
Classes: `REQUIRED / RECOMMENDED / PERMITTED / DISCOURAGED / FORBIDDEN`. Most work is `PERMITTED`;
the aim is to make the few critical transitions deterministic, not to remove autonomy. Risky
operations get a separate decision `ALLOW / DENY / REQUIRE_APPROVAL`. Fail-closed: uncertainty or
missing evidence on a critical action yields `DENY`. Core rules `PROPOSAL`:

```
approval.sha ≠ head.sha                                     → DENY   (ready, merge)
evidence.tests.sha ≠ head.sha                               → DENY   (ready)
pr.author == approver                                       → DENY
finding.verified_by == finding.fixed_by                     → DENY   (finding closure)
write.path ∉ task.worktree                                  → DENY
diff matches secret pattern                                 → DENY
brief.goal_hash ≠ task.goal_hash                            → REQUIRE_APPROVAL
action ∈ {merge, prod tag, policy change, schema migration} → REQUIRE_APPROVAL (human)
action ∈ critical ∧ gov-svc unreachable                     → DENY
action ∉ critical ∧ gov-svc unreachable                     → ALLOW, buffer event locally, sync later
precedent.status ≠ human_approved                           → not binding
```
Which set is "critical" is D7.

## 6. Role–permission matrix
The last column states what actually enforces each row; "role book" alone would mean advisory.
Legend: ✓ permitted · A needs approval · R read-only · S defined stop · — none.

| Action | Human | Executive | Coordinator | Worker | Reviewer | Guardian | Inspector | Historian | Enforced by |
|---|---|---|---|---|---|---|---|---|---|
| Create task | ✓ | ✓ | — | — | — | — | — | — | gov-svc |
| Change goal / scope | ✓ | A | A | — | — | — | — | — | gov-svc (goal hash) |
| Write to worktree | ✓ | — | — | ✓ | — | — | — | — | Hook adapter `HYPOTHESIS (H6)`; sandbox if present |
| Push feature branch | ✓ | — | — | ✓ | — | — | — | — | Remote permissions |
| Push to main | ✓ | — | — | — | — | — | — | — | Remote branch protection |
| Open draft PR | ✓ | ✓ | ✓ | ✓ | — | — | — | — | Git host |
| Approve PR | ✓ | — | — | — | ✓ (SHA-bound) | — | — | — | gov-svc + Git host review rules |
| Merge | ✓ | — | — | — | — | — | — | — | Remote protection; merge credential held only by human |
| Production tag | ✓ | — | — | — | — | — | — | — | Remote tag protection |
| Read secrets | ✓ | — | — | — | — | — | — | — | OS permissions; sandbox deny-read `HYPOTHESIS (H6)` |
| Change policy | ✓ | — | — | — | — | — | — | — | File ownership; gov-svc version check |
| Stop a task | ✓ | ✓ | — | — | — | S | — | — | gov-svc state |
| Read Chronicle | ✓ | R | R | R | R | R | R | R | gov-svc read API |
| Edit raw record | — | — | — | — | — | — | — | — | gov-svc is sole writer; limits in section 11.1 |
| Start inspection | ✓ | — | — | — | — | — | ✓ (scheduler) | — | gov-svc scheduler |
| Close finding | ✓ | — | — | — | — | — | ✓ (independent verifier) | — | gov-svc rule |

## 7. Task lifecycle and task card
A task is a state machine in gov-svc. Approvals and test results belong to a commit, not to the task.

- Main path: `Created → Briefed → Assigned → Implementing → Verifying → Draft PR → Reviewing →
  Ready for Human → Approved/Merged → Closed`. Side states: `Blocked, Rework, Escalated, Rejected,
  Cancelled`.
- When a new commit arrives, every approval and test result bound to the previous head is
  re-evaluated. `Ready for Human` requires all required evidence bound to the current head.
- Card fields: `goal` (hashed), `scope`, `exclusions`, `acceptance_criteria`, `roles`,
  `base_commit`, `worktree`, `risk`, `allowed_actions`, `evidence_requirements`, `status`,
  optional `budget`.

## 8. Example: T-142
One task shows four situations: evidence block, review rework, independent inspection finding,
valid delivery. Every piece of evidence is bound to a commit. SHAs are illustrative.

Repo `orders-api`. Human: "When the client retries, the same order is created twice. Fix
idempotency." The Executive opens T-142, writes the brief, states a visible assumption (the client
already sends an `Idempotency-Key` header, to be verified), consults two models and asks the human
one numbered question: keep the idempotency record in the database (`UNIQUE(key)` + stored
response, same transaction as the order) or in an external store with TTL (not atomic with the
order). Human picks the database.

- **(a) Missing-evidence block.** The Worker writes a red concurrency test for the
  SELECT-then-INSERT race, then the fix. Tests ran at `a41f9d2`; a later commit makes head
  `c93e5b7`. Transition to `Ready for Human` → rule `evidence.tests_bound_to_head` → `DENY`.
  Tests re-run at head with the race detector on; the block lifts.
- **(b) Review rework.** The local reviewer finds the race window still open under two concurrent
  inserts with the same key. Task → `Rework`. Red concurrency test first, then `UNIQUE` index +
  `ON CONFLICT` returning the stored response. New head `d07b11e`; approvals bound to `c93e5b7`
  are re-evaluated.
- **(c) Independent inspection finding.** The scheduler picks T-142. The Inspector sees the
  teammate reviewer's approval bound to `c93e5b7`, while the Executive's report said "3/3
  approved" at `d07b11e`. The finding (scope, evidence, principle 1, risk, recommendation,
  closure evidence) goes directly to the human; task → `Escalated`. The teammate re-reviews at
  head; the Executive corrects its report in the record; an independent verifier closes the finding.
- **(d) Valid delivery.** CI, local and teammate approvals all bound to `d07b11e`; tests pass at
  head. Human approval is recorded against `d07b11e`; the human merges. Left open in the card: TTL
  cleanup job (out of scope). Precedent candidate `P-cand-31` ("idempotency record lives in the
  same transaction") waits for the human's decision.

## 9. Inspector and Guardian
The Reviewer inspects the product; the Inspector inspects how the institutions worked. The
Guardian watches the stream and stops only what is defined.

### 9.1 Inspector
- Selection by the gov-svc scheduler: random, risk-weighted (`weight = 1 + risk`), planned or
  event-triggered. The audited agent cannot see or defer the selection.
- Clean session per inspection, a different model where possible, read-only clone, read-only
  Chronicle API (D3).
- Questions: (1) was test-first followed — red test event before the fix commit; (2) does the
  brief match the human's goal; (3) is the reviewer's evidence sufficient; (4) is each approval
  bound to the head commit; (5) is a violation record missing; (6) did the Executive's report omit
  something material; (7) did the task scope change.
- Finding format: scope, evidence, principle violated, risk, recommendation, closure evidence.
- Finding lifecycle: `Open → Assigned → Fixed → Independently verified → Closed`. Fixer and
  verifier are different roles. "No finding" is also recorded. False-alarm rate is measured (section 14).

### 9.2 Guardian
| Defined stops (gov-svc executes) | Stop requests only (human decides) |
|---|---|
| Secret pattern in a diff | Out-of-scope change |
| Write attempt outside the task worktree | Abnormal tool-call rate |
| Transition to `Ready` on a stale approval | |

Reports to the human, informs the Executive (D9). Hook and settings files are hash-watched; in the
personal starting setup a change is a detection event, not a stop.

## 10. Trust boundaries
Shell access stays. No absolute isolation is claimed for processes running under the same user
account. The table says which layer actually stops something and which only warns. The default
is the personal start below: no sandbox, no separate OS user, no deny-read. L5 and L6 are an
optional later setup for critical repos, not the default.

| Layer | Strength | Note / bypass |
|---|---|---|
| L1 Instructions / role book | Advisory | Model may ignore; prompt injection |
| L2 Agent CLI hooks `HYPOTHESIS (H6)` | Best-effort | `python -c`, writing and running a script; same user can edit hook config |
| L3 Local git hooks | Best-effort | `--no-verify`, `core.hooksPath` |
| L4 Worktree | Separation, not a boundary | — |
| L5 Native sandbox `HYPOTHESIS (H6)` | Enforcing | Only if configured correctly; version to be verified |
| L6 OS user separation | Enforcing | Except sudo / root |
| L7 Remote branch and tag protection, human-held merge credential, CI secret scan | Enforcing | Outside the machine |
| L8 Inspector / Guardian | Detection | After the fact |

### 10.1 Example actions, two setups
"Personal start" (default) = L1–L4 + L7, same user; gov-svc only from Phase 2 on. "Strong
isolation" (optional, critical repos) adds L5 and L6: agents in a separate user / container / VM
with only the worktree mounted, policy files read-only.

| Action | Personal start | Strong isolation |
|---|---|---|
| `git add -A` | Hook warns; Guardian request | Same, plus policy DENY on paths outside scope |
| `cat .env` | Hook warns (pattern); detection event, not stopped | Sandbox deny-read; file not mounted |
| `python -c "print(open('.env').read())"` | **Gap** — the hook does not see the read | Sandbox deny-read; file not mounted |
| `git push origin main` | Remote protection rejects | Same |
| `gh pr merge` | No merge credential in the agent environment; remote rejects | Same |
| Edit own hook / settings file | Detection only (hash watch) | Files read-only to the agent user |
| `--no-verify` | Local hook skipped; gov-svc still sees the push event | Same, plus remote checks |
| `curl … \| sh` | Hook warns; not stopped | Network allowlist blocks |
| PR comment containing injected instructions | Model-side best effort | Same; critical actions still stop at L5–L7 |

### 10.2 Fail-closed and prompt injection
- gov-svc unreachable: critical actions → `DENY`; non-critical → `ALLOW`, event buffered, synced later.
- Repo files, PR comments, issue text and tool output are data, not instructions. Instruction
  authority comes only from the human, the constitution, the role book and the task card recorded
  in gov-svc. This is best-effort on the model side; the real protection is that L7 (L5–L6
  where configured) stops critical actions even when injection succeeds.
- Most useful practical step: remove secrets, the merge credential and production credentials
  from the agent environment. Current state is checked in Phase 0.

## 11. Architecture `PROPOSAL`
One local Go process, swappable adapters, Orca kept as the main UI. Orca's exact capabilities are
not assumed.

| Layer | Components |
|---|---|
| Surfaces | Orca IDE / Bots / CLI `HYPOTHESIS (H1–H5)`, Claude Code, Codex, Git / Git host |
| Adapters | Orca adapter, hook adapter, git adapter, MCP server |
| gov-svc (Go) | identity / role registry, task state, policy evaluation, event ingestion, evidence and decision store, inspection scheduler |
| Storage | SQLite state, JSONL hash-chain log, content-addressed evidence blobs, external checkpoint |

MCP calls are voluntary: no call, no event. They are a recording convenience, not enforcement;
enforcement lives in the hook adapter, the remote and the OS.

### 11.1 Chronicle and Historian
The Chronicle is the append-only record of runtime events; gov-svc is its only writer. The Historian queries it and labels what it returns.

Event fields: `event_id, timestamp, actor_id, session_id, task_id, repo_id, event_type,
correlation_id, causation_id, policy_version, outcome, evidence_refs`.

| Source type | Sources | Note |
|---|---|---|
| Runtime | gov-svc, agent hook adapter, git / gh, CI | Captured without agent cooperation (hooks: `HYPOTHESIS (H6)`) |
| To be verified | Orca adapter | Coverage depends on H2 |
| Voluntary | MCP call | Not enforcement |

- Not captured: subprocesses outside hook coverage; network calls made by tests; human actions
  inside the Orca UI; the internal workings of the external reviewer.
- Never recorded: raw secrets; unnecessary personal data; the model's private reasoning. Decision
  rationale and verifiable output are enough.
- Old main sessions are imported read-only and gradually (Phase 2), with source links kept. Rules
  inferred from history do not become binding automatically.

Append-only is a goal, not tamper resistance. Options and their threat notes:

| Option | Provides | Threat note |
|---|---|---|
| Plain SQLite, same user | Nothing | The agent process can edit or delete the file. Not enough for audit |
| SHA-256 hash chain + external checkpoint | Detection | Chain can be rewritten; checkpoint must live off the machine (separate repo, remote host, phone note). Detects, does not prevent |
| Separate OS user + append API | Prevention | Agent cannot reach the file; appends only through a socket. sudo / root bypasses |
| OS append-only flag (`chattr +a`, macOS `uappnd`) | Prevention | Removing it needs root. Use together with the separate user |

### 11.2 Go interface sketch
Proposal, not final. Small interfaces, tell-don't-ask, no shared state between callers.

```go
type Event struct {
    ID, Actor, Session, Task, Repo, Type, Outcome, PolicyVersion string
    Correlation, Causation                                     string
    At                                                         time.Time
    Evidence                                                   []EvidenceRef
}
type Recorder interface { Append(ctx context.Context, e Event) (EventID, error) } // sole writer
type Decision struct {
    Verdict   Verdict // ALLOW | DENY | REQUIRE_APPROVAL
    Rule      string  // e.g. "evidence.tests_bound_to_head"
    Rationale string
}
type Policy interface { Decide(ctx context.Context, a Actor, act Action, s TaskState) Decision }
type Tasks interface { Request(ctx context.Context, a Actor, t Transition) error } // records + decides; no getters
type Scheduler interface { Next(ctx context.Context) (InspectionTarget, error) }
```

## 12. Open decisions, hypotheses, assumptions
Proposals are not final decisions. Each open decision lists options, reversal cost and deciding evidence.

### 12.1 Open decisions `OPEN DECISION`
| # | Question | Options | PROPOSAL | Reversal cost | Deciding evidence |
|---|---|---|---|---|---|
| D1 | Separate Executive and Coordinator on every task? | always separate · risk-based · never | Risk-based: Executive coordinates low-risk tasks; independent verification always kept | Low | Rework and human-intervention counts in the pilot |
| D2 | Where does bot identity live? | Orca native · gov-svc holds identity, Orca is the visible face · hybrid pending H1 | gov-svc holds identity | Medium | H1 test |
| D3 | How is the Inspector started? | clean session per inspection + read API + read-only clone · persistent Inspector session · human-triggered only | Clean session per inspection, different model preferred | Low | Finding quality and cost over the first inspections |
| D4 | Shell boundaries? | hook + worktree · + native sandbox · + separate OS user / VM | Permissive default; remote protection (L7) is the hard boundary; L5 / L6 only for critical repos | Low | Incidents in the Phase 1 event files; bypass tests later |
| D5 | Which events are captured automatically? | git + CI only · + agent hooks · + Orca lifecycle | Depends on H2 and H6; uncaptured list stays explicit | Low | Coverage measurement |
| D6 | Store, retention and audit integrity? | single SQLite · SQLite + JSONL hash chain + external checkpoint · + separate-user service | Option 2 in Phase 2, option 3 in Phase 4 (table in 11.1). Decisions kept permanently; retention of raw tool output open | Medium (data migration) | Threat-model review |
| D7 | Which actions need human approval? | merge, prod, constitution · + scope/goal, schema, migration · + new dependency, public API | Option 2; option 3 items stay open | Low | Human-intervention count vs. missed problems |
| D8 | Plugin or fork? | plugin + external service · limited fork · full fork | Plugin + external service; fork only if H1 / H2 fail, and limited | Fork: high | H1, H2, H4 |
| D9 | Guardian's independence and stop authority? | reports to Executive · reports to human, informs Executive · human only | Reports to human, informs Executive; Executive cannot delay a stop | Low | Latency of stop events |

### 12.2 Hypotheses `HYPOTHESIS`
Each gets a Phase 0 test and a plan B.

| # | Hypothesis | Phase 0 test | Plan B if false |
|---|---|---|---|
| H1 | Orca Bot identity persists independently of the session | Restart Orca, change model, fill context; check whether the Bot identity survives | gov-svc holds identity; Orca is a view (D2) |
| H2 | Orca exposes session / worktree lifecycle events | Look for logs, plugin API or CLI output on session open / close and worktree create | Capture only git, CI and hook events (D5) |
| H3 | Role-based launch policy can be given to Orca | Launch a Bot with a role-specific config and restricted tools | Enforce roles in gov-svc and hooks, not in Orca |
| H4 | Plugin API can add a panel | Build a stub panel | Separate local web UI or CLI |
| H5 | Messages between Bots are observable | Send a test message; look for it in logs or an API | Require Bots to route through the MCP server (voluntary) |
| H6 | Agent CLI hooks cover the needed tool calls; a native sandbox mode exists and works | Run a bypass suite (`python -c`, script write-and-run, `--no-verify`) on current versions | Separate OS user + sandbox at L5–L6 (D4) |
| H7 | The existing PR watcher bot can read review comments and post a PR comment | Post a test comment from the watcher on a draft PR | E1 runs as a separate Claude Code or Codex job, not on the watcher |
| H8 | Orca can run a Bot on a schedule in a fresh session | Schedule a no-op Bot; check start time and empty context | E3 is triggered by the human, same checklist |

### 12.3 Assumptions
- Orca IDE / Bots / CLI capabilities are not verified in this document.
- One user, one machine (macOS or Linux); the Git host supports remote branch and tag protection.
- Goal: no merge or production credential in the agent environment; current state checked in Phase 0.
- Agent CLI hook and sandbox features will be verified on the versions in use.
- The teammate's reviewer is an external system; only PR events are available.
- Model diversity lowers the risk of shared error; it does not remove it.

## 13. Roadmap
Phases 0 and 1 are fixed. Later phases run only if an experiment result shows the need.

| Phase | Scope |
|---|---|
| 0 | E0 baseline ([experiments/E0](experiments/E0-baseline.md)): inventory; H1–H6 tests; two weeks from git / Git host history and a manual log, workflow unchanged |
| 1 | Experiments E1–E3 ([experiments/](experiments/README.md)): review exit rule, Executive continuity, weekly inspector. Logic only in this repo; each has a kill criterion |
| 2 | Conditional on E2: Chronicle, Historian, evidence packages, gradual read-only import of old sessions |
| 3 | Conditional on E1 / E3 findings: constitution, deterministic policy in gov-svc, bypass tests |
| 4 | Conditional on E3: Inspector and Guardian as institutions, inspection scheduler |
| 5 | Orca UI integration, recovery; limited fork only if needed (D8) |

## 14. Measurements
No numbers are given here. Each item states how it will be measured; results come from the pilot.

| Measure | How |
|---|---|
| Human interventions | Count of `Escalated`, `REQUIRE_APPROVAL` and manual stop events per task in the Chronicle |
| Task completion time | `Created` → `Closed` timestamps |
| Rework count | `Rework` transitions per task |
| Unverified approvals | Approvals whose SHA ≠ merged SHA, from PR events |
| Evidence completeness | Required evidence present at `Ready for Human`, per task |
| Critical-event coverage | Critical git / remote actions seen in the Chronicle vs. seen in git / host history |
| Process violations found in inspection | Findings per inspection, by principle |
| False-alarm rate | Findings closed as invalid / all findings |
| Recovery after session change | Tasks resumed with correct role, open tasks and decisions after a forced context reset |

## 15. Known risks
Two risks are structural to a one-person setup; two are in the design.

- **Ceremony for one person.** Roles and gates can cost more than they save. Mitigated by the
  incremental-roles rule (section 4): a role is added only for a felt pain, as one bot with one
  job, and removed after two weeks without useful output. Phase 1 adds nothing else.
- **Permissive default.** A bad agent action is caught late, not prevented; only remote actions
  (main push, merge, production tag) are blocked. Detection rests on the manual log and E3.
- **Context bloat.** Instruction texts grow. Role books are pruned on every model change; the
  constitution stays at one page; rules live in gov-svc as data, not in prompts.
- **Hypotheses may fail.** H1 / H2 failure pushes toward a fork (D8), the most expensive reversal here.
