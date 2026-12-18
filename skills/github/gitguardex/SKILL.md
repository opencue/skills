---
name: gitguardex
description: >
  Use when user says "gx", "gitguardex", "start a lane", "gx branch start",
  "claim files", "finish the branch", "gx finish", or "repair gx". Only in
  GitGuardex-managed repositories: isolated worktree lanes, file claims,
  ownership checks, heavy-job queueing, compact handoffs, gated PR finish, and
  PR impact/risk scores. NOT for general Git help or code-quality review.
category: github
---

# GitGuardex agent workflow

Apply this only when `gx status` recognizes the repository or it contains
GitGuardex's managed `.omx` directory. Otherwise follow the repository's
ordinary Git rules. For the read-only agent radar and handoff format, see
`gx-agents`.

## Protocol

1. **Inspect.** Run `gx status`. Use `gx setup` only if the repo isn't set up;
   if status reports drift, run `gx doctor`, then `gx status --strict`.
2. **Choose the lane.** Worktree mode is `always` unless the repo opts into
   `adaptive` (`GUARDEX_WORKTREE_MODE=adaptive` in `.env`, or
   `git config --local multiagent.worktreeMode adaptive`).
   - `always`: every writer gets its own lane.
   - `adaptive`: stay on the current checkout only for bounded, single-agent
     work with no competing writer, claimed target or dirty-path overlap
     (check `list_agents` and `who_owns`). Pivot to a lane when the task grows,
     another writer appears, or you need custom executors, scripts or history
     rewrites. Carry over only your own known edits.
3. **Isolate.** `gx branch start --new --no-transfer "<bounded task>" "<agent>"`
   (add `--base <branch>` to override the base), then enter the printed
   worktree.
4. **Claim before editing.**
   `gx locks claim --branch "<agent-branch>" <file...>`. One writer per file.
   If another lane owns or is editing it, split the scope or hand off; never
   overwrite or race it.
5. **Verify.** Run focused checks. On Linux, wrap foreground builds,
   typechecks and full test suites in `gx run-heavy -- <command> [args...]`;
   Codex and Claude share one RAM-aware queue (`gx mem-doctor` explains a
   wait). Leave light reads and edits unwrapped.
6. **Finish once.** The owning lane commits, then runs
   `gx branch finish --branch "<agent-branch>" --via-pr --wait-for-merge --cleanup`.
   In multi-lane work only the integration owner runs the shared finish; other
   lanes hand off a verified commit or PR. Never start a second finish for the
   same branch while one is running.

## Watching a long finish

Add `--agent-quiet` to the finish command. It prints one run ID, keeps
warnings and blockers, and ends with a bounded summary; it skips no gates.
Read only new events with
`gx finish events --run <run-id> --wait-ms 30000`, passing the returned
`--cursor` on the next call (`--view state` gives merged stage state). Report
stage changes (prepare → preflight → push/PR → AI review → autofix → CI →
merge → cleanup) as a short checklist, not raw logs. Mark a stage done only on
a matching `✓` line or event. Treat cleanup as best effort and surface its
warnings. Events are observations, never merge authority.

## PR impact and risk scores

Prefer the repository's required review gate if it already posts the review.
Otherwise, only when publishing is authorized:

```sh
gx pr-review --pr <number> --provider <repository-reviewer> --post --artifact <local-path>
```

Without `--post` the review stays local. When both scores exist, GitGuardex
prefixes the PR title with `[I<impact> R<risk>]` (out of 100). Confirm with
`gh pr view <number> --json title,headRefOid,reviews` that this run's review
is on the current head and matches the prefix. Report verified scores next to
the PR link, or say why they are missing. Never invent scores or add the
prefix by hand. Scores are advisory, not approval. For diagrams see `pr-lens`.

## Cross-machine locks (opt-in)

Local worktree locks are the default. When agents on several machines share a
writable remote, `gx locks shared-enable --remote origin` makes `claim`,
`validate`, `release` and `status` also use atomic refs under
`refs/gitguardex/locks/*`, and the radar includes remote `agent/*` lanes.
Shared mode fails closed: if the remote is unreachable or rejects custom refs,
do not fall back to a local-only claim. Release locks before
`gx locks shared-disable` or abandoning a lane; remote locks are never reaped
automatically.

## OpenSpec boundary

Default to tier T1: commit, targeted test output and a compact handoff are the
task record. Use `--tier T2` (change workspace) or `--tier T3` (change + plan)
only when the user asks for OpenSpec or names an existing change.

## Token-lean output

- Load setup guidance in slices: `gx prompt --list-parts`, then
  `gx prompt --part <name>`. Do not strip the safety contract to save tokens.
- Prefer `rtk` wrappers for noisy reads (`rtk gx status`, `rtk git status`),
  but never wrap commands whose output is parsed (`--json`, `--porcelain`,
  `gx prompt --exec`).
- MCP `my_context` accepts `max_bytes`; if the result is not `complete`, fetch
  full peers only when needed.

## Repair path

When repository safety is already broken, use the smallest loop:
`gx status` → `gx doctor` → `gx status --strict`. Do not run repair commands
just because normal work is in progress.
