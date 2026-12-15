# Architectural Decisions & Rejected Approaches (ADR Log)

Append-only record of settled decisions and rejected approaches for `tash-agentic/Kioku-fix-toolbar-to-editor`.

## Active Architecture Decisions

### ADR-001: Governed via `control-center` 4-Tier Compaction-Proof Memory
- **Decision**: Maintain a single root `AGENTS.md` (`<=150` lines), bounded `.agents/HANDOFF.md` (`<=120` lines), Open Agent Skills under `.agents/skills/`, subagent role specs under `.agents/agents/`, and Tier-3 invariant tests in `tests/test_repo_invariants.py`.
- **Why**: Keeps always-on context lean while preventing critical rules and session state from being lost to compaction.
