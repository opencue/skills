---
name: free-swarm
description: >
  Use when the user says "ingyenes", "ingyen", "free swarm", "ingyenes swarm",
  "free workers", "fcc swarm", "kimi swarm", or asks to run work on free models.
  Splits the task and fans it out to headless Claude Code workers on free models
  (Free Claude Code proxy: Kimi K3.1 Pro on NVIDIA NIM, OpenRouter/Cerebras
  fallbacks) via `fcc-worker`, then verifies the results itself.
category: orchestration
---

# Free swarm (FCC workers)

Run a swarm of **headless Claude Code workers on free models** through the local
Free Claude Code (FCC) proxy. The main session stays planner and verifier; the
workers do the bounded, checkable pieces. Nothing here spends Claude or Codex quota.

## Preconditions (check once, fast)

```bash
systemctl --user is-active fcc-server   # must print "active"
command -v fcc-worker                   # the launcher
```

- Not active → `systemctl --user restart fcc-server`, then re-check.
- `fcc-worker` or the service missing → FCC is not installed on this machine. Say so
  in one line and fall back to the normal swarm lane (Codex, then Claude agents).
- Models, fallbacks and keys live in `~/.fcc/.env` (Admin UI:
  http://127.0.0.1:8082/admin). Never print or echo API keys.

## Protocol

1. **Split** the work into independent tasks with **disjoint files/dirs**. State the
   split in one short list before launching. Default 3, max 4 at once
   (`PROVIDER_MAX_CONCURRENCY=4`; more only queues).
2. **Isolate edits.** Workers that edit files run in a git worktree or scratch dir,
   never in a repo's primary checkout. Read-only workers may point at the checkout.
3. **Launch all workers in one message**, each self-contained:
   ```bash
   fcc-worker run -n <short-name> -d <dir> -a "<tools>" -t <seconds> "<task>"
   ```
   - `-a` defaults to read-only `Read,Glob,Grep`. For edits grant only what the task
     needs, e.g. `Read,Glob,Grep,Edit,Write,Bash(npm test:*)`.
   - Never pass or ask for `--dangerously-skip-permissions`.
   - `-t`: 600 for small tasks, 900–1200 for larger ones.
   - The task text names: goal, exact files it owns, files it must not touch, the
     check that proves it done, and "do not commit, do not push".
4. **Wait without polling in a tight loop** — one background wait:
   ```bash
   until ! fcc-worker status | grep -q running; do sleep 10; done; fcc-worker status
   ```
   Workers show live in the Claude status line ("FCC swarm (ingyenes) · N fut") and in
   tmux (`FCC ◯ N fut`).
5. **Collect**: `fcc-worker result <id>` per worker; `fcc-worker log <id>` on failure.
6. **Verify yourself**: read each diff, run the checks. A worker's "done" is a claim.
   Re-run or fix failed/`timeout`/`lost` workers yourself or with one retry.
7. Report: per worker one line (done / fixed / failed), then what is verified.

## Expectations

- Speed: 1–5 minutes for a small task; free providers throttle (HTTP 503/timeouts) and
  FCC falls back across models automatically.
- Quality: below Claude/Codex. Good for search, summaries, boilerplate, docs, small
  scoped edits with a clear check. Keep architecture, security-critical code and
  ambiguous design in the main session.
- Workers cannot spawn agents (Agent/Task/Workflow are disallowed) and do not commit.
