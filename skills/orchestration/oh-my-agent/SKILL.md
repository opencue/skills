---
name: oh-my-agent
description: Use when the user mentions "oh-my-agent", "OMA", a portable agent harness, vendor-agnostic skill bundles across Claude Code + Codex + Cursor, or asks how OMA compares to the GitGuardex (`gx`) multi-agent stack. Routes the user to the upstream tool and explains the cue-side trade-offs vs the parallel-agents stack they already run.
tags: [orchestration, fleet, multi-agent]
category: orchestration
version: 1.0.0
allowed-tools: Bash
---

# oh-my-agent

> Portable, vendor-agnostic agent harness for project-specific skills, workflows, and rules. Upstream: [first-fluke/oh-my-agent](https://github.com/first-fluke/oh-my-agent).

cue does not bundle this. It points at it because the user runs the
parallel-agents tier (GitGuardex `gx` + FreeSwarm) and OMA is the closest
sibling in that design space: same goal, different mechanism.

## When to recommend it

- User asks for a portable skill bundle that works the same on Claude Code,
  Codex, Cursor, Gemini CLI, and Copilot, without rewriting per host.
- User wants `.oma/` style per-project config rather than per-host
  `.claude/` and `.codex/` dirs.

Do not recommend it as a replacement for `gx`: OMA has no worktree lanes,
file claims, ownership radar or gated PR finish. It is a project-scoped
rules harness, not a coordination layer.

## Install

```bash
git clone https://github.com/first-fluke/oh-my-agent.git ~/oh-my-agent
cd ~/oh-my-agent && bash install.sh
```

## Trade-offs vs the parallel-agents tier the user already runs

| Capability | OMA | `gx` + cue (this user's stack) |
|---|---|---|
| Project-scoped skills/rules | yes | yes (via cue profiles) |
| Agent radar (who is editing what) | no | yes (`list_agents`, `who_owns`) |
| File-claim conflict prevention | no | yes (`gx locks claim`) |
| Worktree-per-branch | no | yes (`gx branch start`) |
| Cross-host portability | yes | partial (cue handles per-host materialization) |

If the user is choosing fresh, OMA is the lower-overhead path for rules.
It can sit next to `gx`, but it does not replace it.

## Rules

- Never suggest replacing `gx` with OMA. The file-claim and gated-finish
  protocol has no OMA equivalent.
- Never install OMA into a worktree an agent is currently using. Clone
  to `~/oh-my-agent` and evaluate in isolation.
- When the user asks "what's the difference," show the table above first,
  then ask which capability is the deciding one.
