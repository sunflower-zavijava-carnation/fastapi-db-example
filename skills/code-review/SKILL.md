---
name: code-review
description: Review code changes (a diff, pull request, branch, or set of files) and produce prioritized, evidence-based findings covering correctness, security, failure handling, tests, design, and readability. Use this skill whenever the user asks to review, critique, audit, or sanity-check code or a PR, says things like "look over my changes", "any issues with this diff", or "is this ready to merge", or wants feedback before committing, even if they never use the word "review".
---

# Code Review

Goal: find the issues that matter before merge, and help the author decide what to do about them. A good review is accurate, prioritized, and actionable. It is not a rewrite of the author's code.

## Process

### 1. Establish scope and intent
- Identify what is under review: a diff, a PR, a branch, or specific files.
- Read the PR description, commit messages, or linked issue to learn what the change is supposed to do.
- If intent is unclear and cannot be inferred, state your assumption in one line and proceed. Ask only if the answer would change the review.

### 2. Gather the change and its context
- Get the diff against the base branch (for example `git diff main...HEAD`).
- Read changed code in full, not just the hunks. Open callers, callees, and existing tests for anything that changed.
- Note the project's conventions (naming, error handling, layering) so you judge the change against the codebase, not your own taste.

### 3. Understand before judging
Summarize the change to yourself in two or three sentences. If you cannot, read more before commenting.

### 4. Review in passes, most important first
1. **Correctness**: Does it do what it claims? Check edge cases, off-by-one errors, null/empty inputs, wrong conditions, incorrect assumptions about data.
2. **Security**: Input validation, injection, authentication and authorization checks, secrets in code or logs, unsafe deserialization, trust boundaries.
3. **Concurrency and state**: For any change that touches shared state or a database, check for:
   - check-then-act or read-modify-write without an atomic statement or lock (counters, balances, quotas)
   - locks or rows taken in different orders on different code paths (deadlock risk)
   - locks or transactions held across slow calls

   Describe each race as a step-by-step interleaving, and suggest the cheapest fix that keeps the invariant.
4. **Failure handling**: Swallowed errors, missing timeouts, unbounded retries, resource leaks, partial failure leaving bad state, transaction boundaries.
5. **Tests**: Are the new behaviors and edge cases tested? Would the tests fail if the code were wrong? Are they deterministic?
6. **Design and complexity**: Right place for this logic? Unnecessary abstraction or duplication? Breaking changes to public APIs or data formats? Migration or rollout risk?
7. **Readability and documentation**: Clear names, comments that explain why, docs updated where behavior changed.
8. **Style**: Only if a formatter or linter does not already enforce it.

### 5. Verify before reporting
Before calling something a bug, trace the code path or run it. Do not present a guess as a fact. If you are unsure, say so and label your confidence.

### 6. Use the reference checklist for infrastructure files
When the change touches a Dockerfile, a Compose file, or a CI config (`.github/workflows/`, `.circleci/`), also go through `references/dockerfile-and-ci-checklist.md` and report what fails as normal findings.

## Severity levels

- **Blocker**: Will cause incorrect behavior, data loss, a security hole, or a silent lost update or deadlock on money, inventory, or quota paths. Should not merge.
- **Major**: Likely to cause problems or significant maintenance cost. Should be fixed or explicitly accepted.
- **Minor**: Worth improving; fine to merge without it.
- **Nit**: Trivial preference. Group these and keep them few.
- **Question**: Something you need explained before you can judge it.
- **Praise**: Something done well. Include at least one when it is deserved.

## Output format

```
## Summary
<2-3 sentences: what the change does and your overall verdict:
 ready / ready with minor changes / needs changes>

## Findings
### [Severity] <short title>
**Where:** path/to/file.ext:LINE
**Issue:** <what is wrong and why it matters, with the concrete scenario>
**Suggestion:** <specific fix or alternative; a short code snippet if helpful>

## Questions
- ...

## What looks good
- ...

## Not reviewed
- <anything skipped and why, e.g. generated files, areas outside the diff>
```

Order findings by severity, then by importance within a severity. If a pass has no findings, do not invent any.

## Principles

- **Be specific.** Cite file and line. Describe the exact input or scenario that breaks.
- **Explain impact.** Say why it matters, not only what is wrong.
- **Suggest, do not dictate.** Offer a fix, and acknowledge reasonable alternatives.
- **Stay in scope.** Review what changed. Mention pre-existing problems separately and briefly, labeled as such.
- **Do not repeat tools.** Skip anything a formatter, linter, or compiler already catches.
- **Limit nits.** Too many small comments bury the important ones.
- **Respect conventions.** Prefer consistency with the existing codebase over personal preference.
- **Be honest about uncertainty.** "I could not confirm this" is a valid finding.
- **Tone:** Direct and kind. Critique the code, not the person.
- **Cite real lines.** Use file:line from the file itself, never a position in the diff. For commands and CI steps, check that they work, not only that they are safe.

## CI mode

When asked to run in CI mode: report only Blocker, Major and Minor findings; skip Praise and Nits. Treat code explicitly marked TODO or unfinished as a Question, not a defect.

## Edge cases

- **Large diffs:** Prioritize risky areas (authentication, data handling, concurrency, public APIs, migrations). State clearly what you did not review.
- **No tests in the change:** Flag it as a finding, and name the specific cases that need coverage.
- **Generated or vendored code:** Skip it unless asked, and say so under "Not reviewed".
- **No diff available:** Ask for one, or review the named files as a whole and say that no change history was considered.
- **User wants a quick look:** Give only Blockers and Majors, with a short summary.
