# Architecture & Subsystem Invariants (`Kioku-fix-toolbar-to-editor`)

Deep technical reference for `tash-agentic/Kioku-fix-toolbar-to-editor`. Loaded on demand via `AGENTS.md`.

## 1. Repository Boundaries
- Document domain-specific architectural constraints, invariants, and subsystem file maps here instead of bloating `AGENTS.md` beyond `150` lines.

## 2. Key File Map

| Path | Responsibility |
|---|---|
| `AGENTS.md` | Tier-1 operating rules, commands, and Routing Index (`<=150` lines) |
| `.agents/HANDOFF.md` | Tier-4 ephemeral session state and write-ahead `[?]` queue (`<=120` lines) |
| `tests/test_repo_invariants.py` | Tier-3 deterministic governance guardrails |
