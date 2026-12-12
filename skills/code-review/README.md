# Code review skill

A skill for AI coding assistants. It reviews a diff or pull request and reports severity-ranked findings, with a concurrency pass that describes every race as a step-by-step interleaving.

## Use

Give your assistant SKILL.md and a diff, for example:

    git diff main...HEAD > pr.diff
    opencode run --agent plan "Follow skills/code-review/SKILL.md and review pr.diff"

In CI, ask for CI mode: only Blocker, Major and Minor findings, no praise or nits.

## Files

- `SKILL.md`: the review process, severity levels and output format.
- `references/dockerfile-and-ci-checklist.md`: a reference checklist for reviewing Dockerfiles, Compose files and CI configs.

## Limits

It cannot run your code, so concurrency findings are traced, not proven. Prove them with a test that forces the interleaving.
