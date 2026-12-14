# Agent Governance

Research / design only — not implemented. It may not work.

## What

A design for a governance layer over an existing personal agent workflow built on Orca
(IDE / Bots / CLI), Claude Code and Codex. The human states the goal,
agents do the work, the human makes the final call. Not a new framework or IDE.

## Why

The current workflow keeps identity in LLM sessions, rules in plain text and enforcement in
best-effort hooks. Approvals are not bound to commits, and no independent role checks the agent
the human talks to. This design adds a persistent identity, an event record, SHA-bound approvals,
deterministic policy evaluation and independent oversight, and states plainly which boundaries
hold and which only warn.

The whole design is in one file: [ARCHITECTURE.md](ARCHITECTURE.md). Claims are tagged `AS-IS`,
`TO-BE`, `PROPOSAL`, `HYPOTHESIS` or `OPEN DECISION`; unverified tool capabilities are hypotheses.

Phase 1: experiments → [experiments/](experiments/README.md). Logic only (rules, inputs, outputs,
measurement, kill criteria); the default environment is permissive, the one hard boundary is remote.

## License

© 2026 Ahmet Birinci. Documents are licensed under CC BY 4.0 (see [LICENSE](LICENSE)).
Future code, if any, may use a separate license.
