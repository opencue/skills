---
name: pr-lens
description: >
  Use when user asks for PR diagrams, "pr lens", or an architecture/data-flow
  view of a pull request during a GitGuardex review. Renders local light/dark
  SVGs from the same `gx pr-review` call. NOT a whole-repository map.
category: github
---

# PR Lens diagrams for GitGuardex reviews

Install the optional renderer once (Node >= 20.11):

```bash
npm install -g @coldtea/pr-lens-cli@0.6.1
gx pr-review --pr 123 --provider codex --pr-lens   # or --provider claude
```

`gx pr review` takes the same flags. No extra API key or second model call:
the review returns findings and the PR Lens graph together, then PR Lens
validates the graph and renders SVGs locally.

## Options

- `GUARDEX_PR_LENS_BIN=/path/to/pr-lens` if the CLI is not on PATH.
- `GUARDEX_REVIEW_PR_LENS=1` adds diagrams to `gx branch finish --gate-review`.
  `--no-pr-lens` overrides it for a direct review. Default is off.
- `--artifact` changes the findings Markdown path only; diagrams always go to
  the Git common-directory artifact store and survive worktree cleanup. The
  printed manifest names the SVGs.

## What to expect

- The diagram covers the supplied diff only. PR metadata and line counts come
  from GitHub, never from the model.
- A moving PR, truncated diff, missing CLI or graph, or a render failure fails
  the review instead of reporting success. Findings are saved first; report
  the saved Markdown path and the separate diagram failure.
- A schema-validation failure gets at most one bounded graph-only repair; it
  cannot change the findings, and the PR head is re-checked afterwards.
- `--post` posts the normal findings only. Diagrams stay local: no upload,
  no public hosting, no auto-install.

## Linking a CI-built artifact (publish only)

After a configured GitHub Actions workflow uploaded the diagram directory:

```bash
gx pr-review --pr 123 --post --pr-lens-publish \
  https://github.com/OWNER/REPO/actions/runs/RUN_ID/artifacts/ARTIFACT_ID
```

This runs no review or render. Do not combine it with `--fix`, `--pr-lens`,
`--no-pr-lens` or `--artifact`. Only same-repository HTTPS artifact URLs for
the current PR head are accepted. It needs a user token with Actions read and
issue-comment write access; installation-only tokens fail closed.

Upstream: https://github.com/coldteadotai/pr-lens (MIT), CLI 0.6.1, graph
schema 0.2.0.
