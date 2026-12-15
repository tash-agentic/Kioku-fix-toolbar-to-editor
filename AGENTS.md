# AGENTS.md

Fixes the top toolbar to the top of the editor within Kioku (`tash-agentic/Kioku-fix-toolbar-to-editor`). Default branch: **`main`**.

## Commands

- **Cloud Linux / macOS** (from repo root):
  - `python3 tests/test_repo_invariants.py` — verify governance budgets, skills, handoff schema, and CI permissions
- **Windows PowerShell** (`;`-separated one-liners from repo root):
  - `python tests\test_repo_invariants.py`
- **Toolchain floor**: Python `3.12+`, `git`, and `gh`. Do not recreate a user's local `.venv` unless install fails.

## Load-Bearing Invariants (Rule + Why)

- **Zero committed secrets**: Reference secret env var names in config/scripts—never literal API keys or tokens.
- **No symlinks under `.agents/`**: Keep real files so Windows checkouts never fail without elevated privileges.

## Git, Review & Verification Policy

<!-- control-center:fragment id="git-and-review" version="4" -->
- **Branching**: Work on Conventional Branches (`feat/...`, `fix/...`, `chore/...`, or an exact user-supplied name).
- **Merging**: **Never merge to the default branch until the user explicitly approves.** Local CLI merges use `git merge --no-ff` (never squash) with commit message `merge: <what landed>`, a short body, and a `Co-authored-by: tash-agentic <tash-agentic@users.noreply.github.com>` trailer. GitHub UI or `gh pr merge` merges are exempt from the trailer because GitHub composes the commit message.
- **Verify live PR status before citing unmerged PRs**: Always check live GitHub state (`gh pr view <N> --json state,mergedAt` or `gh pr list --state open`, per the `verify-pr-status` skill) on the current turn before mentioning any PR as open, pending, or unmerged—users merge PRs between turns, so cached memory causes false "merge PR #X" prompts.
- **PR merge vs. verify recommendation**: Whenever opening or reporting a PR, output **strictly one** decisive recommendation plus a 1-line why—preventing ambiguity over when extra verification is needed:
  - **`Ready to merge (skip extra verification)`** — ONLY when all 3 hold: (1) diff touches only low-risk non-runtime files (Markdown docs, skills, `README.md`, comments, or adding a simple test check—no runtime code, hooks, `.github/workflows/`, or dependencies); (2) local checks (`scripts/verify.py` / repo tests) and GitHub CI are already green on the final commit; (3) no edits occurred after the last passing check and no unverified device/OS behavior is involved.
  - **`Verify before merging`** (`Run /verifier` or `Test manually on <target>`) — whenever ANY of these hold: (1) touches runtime code (`src/`, `tools/`, add-on JS/HTML/SCSS/Python), CLI/sync logic, auto-merge gates, hooks, `.github/workflows/`, or dependencies; (2) spans multiple modules/subsystems or fixes a tricky bug/edge case; (3) any commit happened after the last test run, CI is not green yet, or behavior depends on an environment unavailable here (e.g., Windows PowerShell, Desktop Anki, Kioku).
- **Honest verification boundaries**: Always separate what ran and passed here from untested environments, devices, or external integrations.
<!-- /control-center:fragment -->

## Context, Memory & Multi-Agent Rules

<!-- control-center:fragment id="memory-and-compaction" version="2" -->
- **Strict `<=150`-line budget** on `AGENTS.md` (no `CLAUDE.md` shadow file). Graduate enforceable rules into automated invariant tests first; put deep specs in `.agents/references/` and workflows in `.agents/skills/`.
- **"Never forget" trigger**: When the user asks to remember a rule permanently, invoke `.agents/skills/never-forget/SKILL.md` (never leave durable rules only in chat).
- **Session handoff & on-demand resume**: Before ending/pausing a session, run `.agents/skills/session-handoff/SKILL.md` (write-ahead `.agents/HANDOFF.md` `<=120` lines). Do NOT auto-run `.agents/skills/session-resume/SKILL.md` on Turn 1 or session start; invoke it only when the user explicitly runs `/session-resume` or asks to resume/restore a prior session.
<!-- /control-center:fragment -->

- **Subagent context firewall**: Delegate broad exploration to read-only `researcher` subagents; run a fresh-context `verifier` before opening non-trivial PRs. Prefer lean CLIs (`gh`, `git`, `pytest`, `jq`) over heavy MCP servers.

## Routing Index (Load On Demand)

| Need | Path |
|---|---|
| Active ephemeral session state & anti-compaction anchors | `.agents/HANDOFF.md` |
| Cloud VM startup bootstrap | `.agents/environment.json` |
| Subsystem specs & file map | `.agents/references/architecture-invariants.md` |
| Settled ADRs & rejected approaches | `.agents/references/decisions.md` |
| Multi-agent orchestration playbook | `.agents/references/multi-agent-architecture.md` |
| Subagent role prompts (`researcher`, `implementer`, `verifier`, `memory-steward`) | `.agents/agents/` |
| Lock a rule into durable memory ("never forget") | `.agents/skills/never-forget/SKILL.md` |
| Post-fix / post-PR memory distillation & pruning | `.agents/skills/memory-capture/SKILL.md` |
| End-of-session wrap-up & pre-compaction state saver | `.agents/skills/session-handoff/SKILL.md` |
| Session boot, drift check, anchor restore & queued question triage | `.agents/skills/session-resume/SKILL.md` |
| Fresh-context PR & invariant review checklist | `.agents/skills/pr-reviewer/SKILL.md` |
